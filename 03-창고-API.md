# 03. 창고 API (W1~W4)

> **이 페이지에서 알 수 있는 것**
> - 창고 API 4개가 컨트롤러 → 서비스 → 리포지토리를 어떻게 지나가는지
> - 지점과 공급 본사 사이의 규칙(공급 창고 규칙)과, 그 규칙을 동시 요청에서도 지키는 락 순서
> - 다른 재고 기능이 창고를 검사하는 방법 (`FOR SHARE`)
>
> 코드 기준: `develop` [`6f8f373`](https://github.com/Hyundai-Autoever-4th-ERP/erp-inventory/tree/6f8f37311b8eb723a9c16ad0587762d024a0f165) (팀원 송승준의 성능 개선 #68, #70, #72 반영 후, `main`과 같은 내용). 줄 번호는 이 커밋 기준입니다.
>
> **⚡ 성능 개선 표시:** 송승준 님이 성능 개선 PR로 바꾼 코드를 설명할 때는 이 표시를 붙입니다. 이 페이지에서는 7절(공급 본사 조회 내부 API, #70)이 해당합니다. W1~W4는 성능 개선으로 바뀌지 않았습니다.

---

## 1. 한눈에 보기

| ID | 요청 | 권한 | 컨트롤러 | 서비스 메서드 | 성공 |
|---|---|---|---|---|---|
| W1 | `POST /api/inventory/warehouses` | ADMIN, HQ_MANAGER | 54\~60줄 | `createWarehouse` 61\~83줄 | 201 |
| W2 | `GET /api/inventory/warehouses` | 토큰 검사 없음 | 76\~80줄 | `getWarehouses` 43\~51줄 | 200, 배열 |
| W3 | `GET /api/inventory/warehouses/{warehouseId}` | 토큰 검사 없음 | 111\~114줄 | `getWarehouse` 54\~58줄 | 200 |
| W4 | `PATCH /api/inventory/warehouses/{warehouseId}` | ADMIN, HQ_MANAGER | 131\~137줄 | `updateWarehouse` 86\~139줄 | 200 |

- 컨트롤러는 [`WarehouseController`](https://github.com/Hyundai-Autoever-4th-ERP/erp-inventory/blob/6f8f37311b8eb723a9c16ad0587762d024a0f165/src/main/java/erp/inventory/warehouse/presentation/WarehouseController.java), 서비스는 [`WarehouseService`](https://github.com/Hyundai-Autoever-4th-ERP/erp-inventory/blob/6f8f37311b8eb723a9c16ad0587762d024a0f165/src/main/java/erp/inventory/warehouse/application/WarehouseService.java)입니다.
- 컨트롤러 파일은 W1 → W2 → W3 → W4 순서로 적혀 있습니다. 이 페이지도 같은 순서로 읽습니다.
- W2, W3에는 `@LoginUser`가 없어서 Inventory는 토큰을 검사하지 않습니다. W1, W4는 `@LoginUser(roles = {ADMIN, HQ_MANAGER})`로 401/403을 판단합니다 (01 페이지의 인증 흐름).

### 파일 지도

| 층 | 파일 | 하는 일 |
|---|---|---|
| presentation | `warehouse/presentation/WarehouseController` | W1~W4 주소, 권한, 요청 검증 |
| presentation | `warehouse/presentation/internal/SupplyWarehouseController` | 공급 본사 조회 내부 API (7절, ⚡ 성능 개선 #70) |
| application | `warehouse/application/WarehouseService` | 규칙 검사, 락, 엔티티 변경 |
| application/dto | `WarehouseCreateRequest`, `WarehouseUpdateRequest`, `WarehouseSearchRequest`, `WarehouseSort`, `WarehouseResponse` | 요청, 응답 모양 |
| domain | `Warehouse`, `WarehouseType`, `WarehouseRepository` | 엔티티, 유형, 조회 쿼리와 락 |

### 지점과 공급 본사

모든 규칙의 바탕이 되는 관계입니다. 지점(`BRANCH`)은 물건을 받을 본사(`HQ`)를 하나 가집니다. 그 코드가 `supply_warehouse_code`입니다.

```
WH-HQ-001 (본사, supply_warehouse_code = null)
 ├─ WH-BR-001 (지점, supply_warehouse_code = WH-HQ-001)
 └─ WH-BR-002 (지점, supply_warehouse_code = WH-HQ-001)
```

**공급 창고 규칙** (`WarehouseService.validateSupplyWarehouse` 174~192줄)
- 본사: 공급 창고가 없어야 합니다.
- 지점: 공급 창고가 꼭 있어야 하고, 그 창고는 존재하는 **활성 본사**여야 합니다.
- 어기면 400 `INVALID_SUPPLY_WAREHOUSE`.

W1(등록), W4(공급 창고 변경, 재활성화)가 이 메서드를 부릅니다.

---

## 2. W1 창고 등록

```
POST /api/inventory/warehouses
{"code": "WH-BR-901", "name": "테스트 지점", "type": "BRANCH",
 "address": "서울", "supplyWarehouseCode": "WH-HQ-001"}
```

### ① 컨트롤러 (`WarehouseController` 54~60줄)

```java
@PostMapping
@ResponseStatus(HttpStatus.CREATED)                       // 성공 시 201
public ApiResponse<WarehouseResponse> createWarehouse(
        @LoginUser(roles = {Role.ADMIN, Role.HQ_MANAGER}) AuthUser loginUser,  // 401, 403
        @Valid @RequestBody WarehouseCreateRequest request) {                  // 400
```

- 파라미터는 **앞에서부터** 처리됩니다. 그래서 토큰이 없으면 본문이 틀렸어도 401이 먼저 나갑니다.
- `loginUser`는 메서드 안에서 쓰지 않습니다. 권한 검사만을 위해 받습니다.

### ② 요청 검증 (`WarehouseCreateRequest` 15~25줄)

| 필드 | 검증 | 이유 |
|---|---|---|
| `code` | `@NotBlank` + `@Pattern("[A-Za-z0-9-]+")` | `WH-HQ-001` 형식이라 하이픈 허용. 공백이 섞이면 `"WH-HQ-001 "`이 다른 창고가 되므로 거부 |
| `name` | `@NotBlank @Size(max = 50)` | 화면 안내서 기준 |
| `type` | `@NotNull` | enum이라 공백 개념이 없음 |
| `address` | `@NotBlank @Size(max = 200)` | 화면 안내서 기준 |
| `supplyWarehouseCode` | 없음 | 본사면 없어야 하고 지점이면 필수라서, 유형을 아는 서비스가 검사 |

어기면 `MethodArgumentNotValidException` → `GlobalExceptionHandler` → 400 `INVALID_INPUT_VALUE`.

### ③ 서비스 (`WarehouseService.createWarehouse` 61~83줄)

| 순서 | 줄 | 하는 일 | 실패 |
|---|---|---|---|
| 1 | 64~66 | `existsByCode`로 코드 중복 검사 | 400 `DUPLICATE_WAREHOUSE_CODE` |
| 2 | 69 | `validateSupplyWarehouse` (공급 본사 행에 `FOR UPDATE` 락) | 400 `INVALID_SUPPLY_WAREHOUSE` |
| 3 | 72\~74 | `Warehouse.create(...)`로 엔티티 생성. `active`는 항상 `true`로 시작 (`Warehouse` 57\~70줄) | |
| 4 | 75~82 | `saveAndFlush`로 INSERT를 바로 실행. 유니크 위반이면 잡아서 400으로 바꿈 | 400 `DUPLICATE_WAREHOUSE_CODE` |

**왜 중복 검사를 두 번(1번, 4번) 할까?**
- 같은 코드로 두 요청이 동시에 오면 둘 다 1번을 통과할 수 있습니다. 둘 다 저장하기 전이라 "아직 없음"으로 보이기 때문입니다.
- 이때 DB의 `code UNIQUE` 제약(`master.sql` 6줄)이 늦은 요청의 INSERT를 막습니다. 그대로 두면 500이므로, 4번에서 잡아 400으로 바꿉니다.
- `saveAndFlush`는 INSERT를 그 자리에서 DB에 보내도록 보장합니다. 그래서 유니크 위반이 커밋 때가 아니라 `try` 안에서 납니다.
  - 일반적으로 `save`만 하면 INSERT가 커밋 직전까지 미뤄질 수 있습니다. 이 엔티티는 id를 DB가 만드는 IDENTITY라 `save`도 바로 INSERT하지만, 코드는 그 동작에 기대지 않고 flush를 명시했습니다 (76줄 주석).

중복 코드가 409가 아니라 400인 이유는 화면 안내서가 "코드 입력 칸 아래에 에러 표시"로 정했기 때문입니다 (`ErrorCode` 24줄 주석).

---

## 3. W2 창고 목록

```
GET /api/inventory/warehouses?keyword=서울&type=BRANCH&active=true&sort=NAME&direction=DESC
```

### ① 쿼리 파라미터 → record (`WarehouseSearchRequest` 15~38줄)

컨트롤러는 `@ParameterObject @Valid @ModelAttribute WarehouseSearchRequest`로 받습니다 (77~78줄). 쿼리 파라미터가 record 필드에 하나씩 들어갑니다.

| 파라미터 | 없을 때 | 틀린 값 |
|---|---|---|
| `keyword` | 조건 없음. `?keyword=`(빈 값)도 조건 없음 (35줄) | 50자 초과면 400 |
| `type` | 전체 | `DEALER`처럼 없는 값이면 400 |
| `active` | 전체 | `abc`처럼 불리언이 아니면 400 |
| `sort` | `CODE` (36줄) | 없는 값이면 400 |
| `direction` | `ASC` (37줄) | 없는 값이면 400 |

- 34~38줄은 **compact constructor**입니다. 값이 필드에 저장되기 전에 빈 값을 `null`로, 빠진 정렬 값을 기본값으로 바꿉니다.
- 틀린 값은 모두 400 `INVALID_INPUT_VALUE`입니다 (`WarehouseControllerTest` 224~235줄). W3의 `abc` id가 `INVALID_TYPE_VALUE`인 것과 다른 점에 주의하세요. `@ModelAttribute`는 값을 못 바꾸면 검증 실패(`MethodArgumentNotValidException`)로 모으고, `@PathVariable`은 형식 오류(`MethodArgumentTypeMismatchException`)를 던지기 때문입니다.

### ② 서비스 (`WarehouseService.getWarehouses` 43~51줄)

```java
return warehouseRepository.findAllByOrderByCodeAsc().stream()   // 1. 전부 코드 순으로 읽기
        .filter(... matchesKeyword ...)                          // 2. 검색어 (코드 또는 이름, 대소문자 무시)
        .filter(... type ...)                                    // 3. 유형
        .filter(... active ...)                                  // 4. 활성 여부
        .sorted(comparator(request.sort(), request.direction())) // 5. 정렬
        .map(WarehouseResponse::from)                            // 6. 엔티티 → DTO
        .toList();
```

- **DB에서 거르지 않고 메모리에서 거릅니다.** 창고는 85개뿐이라 전부 읽어도 부담이 없고, 조건 조합마다 쿼리를 만들 필요가 없습니다.
- **같은 값끼리는 항상 코드 오름차순입니다** (154~165줄). 입력이 이미 코드 순이고, `sorted`는 같은 값의 원래 순서를 바꾸지 않기(stable) 때문입니다. 예를 들어 `sort=TYPE&direction=DESC`여도 같은 지점끼리는 코드 오름차순입니다.
- **값이 없는 칸은 방향과 상관없이 맨 뒤입니다** (168~172줄 `Comparator.nullsLast`). 본사는 공급 창고가 `null`이라 `SUPPLY_WAREHOUSE` 정렬에서 항상 뒤에 옵니다.

### ③ 응답은 배열

`ApiResponse<List<WarehouseResponse>>`이고, 페이지를 나누지 않습니다 (S1, M1의 `PageResponse`와 다름).
- 다른 화면의 창고 드롭다운이 이 API로 전체 목록을 받습니다.
- 배포 후 자동 점검이 이 API의 `data`가 배열인지 확인합니다 (`WarehouseService` 42줄 주석). **응답 모양을 바꾸면 배포 점검이 실패하므로 배열을 유지해야 합니다.**
- 아무 조건 없이 부르면 비활성 창고까지 포함한 전체 목록을 줍니다. 창고 관리 화면의 기본값 "활성"은 프론트가 `active=true`를 보내서 맞춥니다 (`WarehouseSearchRequest` 12~13줄 주석).

---

## 4. W3 창고 상세

```java
// WarehouseController 111~114줄
@GetMapping("/{warehouseId}")
public ApiResponse<WarehouseResponse> getWarehouse(@PathVariable Long warehouseId)

// WarehouseService 54~58줄
Warehouse warehouse = warehouseRepository.findById(warehouseId)
        .orElseThrow(() -> new BusinessException(ErrorCode.WAREHOUSE_NOT_FOUND));
return WarehouseResponse.from(warehouse);
```

| 요청 | 결과 | 어디서 |
|---|---|---|
| `/warehouses/1` | 200 | |
| `/warehouses/abc` | 400 `INVALID_TYPE_VALUE` | `Long`으로 못 바꿈 → `GlobalExceptionHandler` 25~27줄 |
| 없는 id | 404 `WAREHOUSE_NOT_FOUND` | 서비스 55~56줄 |

- 상세와 수정(W4)은 주소에 `id`를 쓰고, 다른 테이블과 다른 서비스는 `code`로 참조합니다 (02 페이지 7절). 목록 응답에 `id`와 `code`가 모두 들어 있습니다.
- `WarehouseResponse.from`(22~32줄)이 엔티티를 응답 record로 바꿉니다. `type`은 JSON에 `"HQ"`/`"BRANCH"` 문자열로 나갑니다.

---

## 5. W4 창고 수정, 비활성화

```
PATCH /api/inventory/warehouses/12
{"name": "새 이름"}          → 이름만 변경
{"active": false}           → 비활성화
{"supplyWarehouseCode": "WH-HQ-002"} → 공급 본사 변경
```

### ① PATCH: 보낸 값만 바꾼다 (`WarehouseUpdateRequest` 11~33줄)

- 모든 필드가 선택입니다. 보내지 않은 필드는 `null`이고, `null`이면 바꾸지 않습니다.
- `code`, `type` 필드는 record에 아예 없습니다. 그래서 이 API로는 코드와 유형을 바꿀 수 없습니다.
- `active`가 `boolean`이 아니라 **`Boolean`**인 이유: 기본형 `boolean`은 `null`을 못 담아서, 보내지 않으면 `false`가 되고 "비활성화 요청"으로 잘못 읽힙니다 (30~32줄 주석).
- `name`, `address`의 `@Pattern("(?s).*\\P{javaWhitespace}.*")`는 "보냈다면 공백이 아닌 글자가 하나는 있어야 한다"는 뜻입니다. `null`은 통과시키고(변경 안 함) 공백만 있는 값은 거부해서, W1의 `@NotBlank`와 같은 판단을 합니다. `(?s)`는 여러 줄 주소를 통과시키기 위해 붙였습니다 (13~17줄 주석).

### ② 서비스 (`WarehouseService.updateWarehouse` 86~139줄)

| 순서 | 줄 | 하는 일 | 실패 |
|---|---|---|---|
| 0 | 94~98 | **본사 비활성화 요청일 때만** 활성 본사 전체를 id 순으로 잠금 (`findAllActiveByTypeForUpdate`) | |
| 1 | 103~104 | 대상 창고를 `findByIdForUpdate`로 잠그며 조회 | 404 `WAREHOUSE_NOT_FOUND` |
| 2 | 107 | `changeInfo(name, address)`: `null`이 아닌 값만 변경 (`Warehouse` 73~80줄) | |
| 3 | 111~114 | 공급 창고를 보냈으면 공급 창고 규칙 검사 후 변경 | 400 `INVALID_SUPPLY_WAREHOUSE` |
| 4-a | 118~121 | `active=true`: 지점이면 공급 본사가 지금도 활성 본사인지 다시 검사 후 `activate()` | 400 `INVALID_SUPPLY_WAREHOUSE` |
| 4-b | 122~134 | `active=false`: 이 창고에서 물건을 받는 활성 지점이 있으면 거부 → 마지막 활성 본사면 거부 → `deactivate()` | 409 `WAREHOUSE_IN_USE`, 409 `LAST_ACTIVE_HQ_WAREHOUSE` |
| 5 | 138 | 바뀐 엔티티를 그대로 응답 | |

- `save`를 부르지 않습니다. `@Transactional` 안에서 조회한 엔티티의 값을 바꾸면, 커밋할 때 JPA가 바뀐 필드를 찾아 UPDATE합니다 (**변경 감지**).
- **비활성화 규칙 두 가지**
  - `WAREHOUSE_IN_USE`: 지점이 물건을 받을 본사가 꺼지면 안 되기 때문입니다 (124~126줄).
  - `LAST_ACTIVE_HQ_WAREHOUSE`: 활성 본사가 0개가 되면 입고, 출고를 받을 창고가 없기 때문입니다 (128~132줄).
- 이미 비활성인 본사에 다시 `active=false`를 보내면 130줄의 `warehouse.isActive()`가 `false`라 검사를 건너뛰고 200입니다 (변경 없음).

### ③ 락: 왜 이 순서로 잠글까

창고 규칙은 **두 행을 함께 봐야** 지킬 수 있습니다 (지점과 공급 본사, 본사들끼리). 그래서 동시 요청이 서로의 검사를 엇갈려 통과하지 않게 행을 잠급니다.

| 사용하는 곳 | 잠그는 순서 |
|---|---|
| W1 지점 등록 | 공급 본사 |
| W4 지점 수정, 재활성화 | 지점(대상) → 공급 본사 (`validateSupplyWarehouse`의 `findByCodeForUpdate`, 187줄) |
| W4 본사 비활성화 | 활성 본사 전체(id 순) → 대상 |
| W4 지점 비활성화 | 지점(대상)만 |

**예 1. 본사 비활성화 vs 그 본사를 쓰는 지점 재활성화가 동시에 올 때**

```
요청 A (본사 끄기)                          요청 B (지점 켜기)
본사 행 잠금                                 지점 행 잠금
"이 본사를 쓰는 활성 지점 없음" → 통과       공급 본사 행 잠금 시도 → A가 잡고 있어서 대기
deactivate(), 커밋 → 락 풀림                 (이제 진행) 공급 본사 = 비활성 → 400
```

락이 없다면 A는 "활성 지점 없음", B는 "공급 본사 활성"을 동시에 보고 둘 다 성공합니다. 그러면 **꺼진 본사에서 물건을 받는 활성 지점**이 생깁니다.

**예 2. 남은 본사 두 곳을 동시에 끌 때**

0번 단계가 없다면 두 요청이 서로 "다른 활성 본사가 있다"고 보고 둘 다 성공해 활성 본사가 0개가 됩니다. 본사 비활성화 요청은 활성 본사 **전체**를 먼저 잠그므로 한 요청씩 차례로 검사합니다. 모든 요청이 id 순으로 잠그기 때문에 서로 엇갈려 기다리는 데드락도 없습니다 (`WarehouseRepository` 58~62줄 주석).

**지점 비활성화는 왜 본사 목록을 잠그지 않을까?**
지점 수정은 "지점 → 공급 본사" 순서로 잠급니다. 지점 비활성화가 "본사 목록 → 지점" 순서로 잠그면 순서가 엇갈려, 두 요청이 서로 상대의 락을 기다리는 데드락이 생길 수 있습니다 (90\~93줄 주석). 그래서 0번 단계는 본사 비활성화일 때만 실행됩니다. 그 판단에 쓰는 `findTypeById`(95줄)는 엔티티가 아니라 유형 값만 읽습니다. 엔티티를 락 없이 먼저 읽어 두면, 뒤에서 락을 걸고 다시 조회해도 먼저 읽은 옛 값이 쓰이기 때문입니다 (`WarehouseRepository` 52\~56줄 주석).

---

## 6. 다른 기능이 창고를 검사하는 방법: `FOR SHARE`

입고, 출고, 예약, 조정, 안전재고도 "활성 창고인지", "본사인지"를 검사합니다. 이때는 `findByCodeForShare`(`WarehouseRepository` 64~66줄, `PESSIMISTIC_READ` = `SELECT ... FOR SHARE`)를 씁니다.

| 락 | 같은 행에 다른 `FOR SHARE` | 같은 행에 `FOR UPDATE` (W4) |
|---|---|---|
| `FOR SHARE` (재고 기능) | 함께 잡을 수 있음 → 입고끼리 서로 안 기다림 | 재고 트랜잭션이 끝날 때까지 기다림 |
| `FOR UPDATE` (W4) | 기다림 | 기다림 |

- 그래서 "입고 검사는 활성이라고 통과했는데, 입고가 끝나기 전에 창고가 꺼지는" 일이 생기지 않습니다.
- 사용하는 곳: `InboundService` 225, 253줄, `OutboundService` 124줄, `ReservationService` 184줄, `AdjustmentService` 110줄, `SafetyStockService` 47줄. 자세한 흐름은 04~07 페이지에서 봅니다.
- `WarehouseRepository` 49\~51줄의 `FOR SHARE` 설명 주석은 `findByCodeForShare`(64\~66줄)에 대한 것입니다. 사이에 다른 메서드가 끼어 있어 위치가 떨어져 있습니다.

---

## 7. ⚡ 공급 본사 조회 내부 API (성능 개선 #70, 송승준)

```
GET /internal/inventory/supply-warehouse?branchCode=WH-BR-001
→ {"success": true, "data": "WH-HQ-001", "error": null}
```

- 송승준 님이 성능 개선 PR #70("예약 출고 일괄 차감과 공급 창고·부품 재고 조회 최적화")에서 추가했습니다. 테스트 이름이 "판매 승인 시 ..."라서, 판매 승인 때 지점의 공급 본사를 알아내는 용도로 보입니다 (`WarehouseControllerTest` 67~80줄).
- 함께 추가된 것: `WarehouseService.getSupplyCode`, `WarehouseRepository.findActiveSupplyCode`, `WarehouseControllerTest.supplyWarehouse`. W1~W4 코드는 바뀌지 않았고, 서비스 맨 위에 메서드가 끼어서 `WarehouseService`의 나머지 줄 번호가 5줄 밀렸습니다.
- 흐름: `SupplyWarehouseController` 18\~21줄 → `WarehouseService.getSupplyCode` 35\~38줄 → `WarehouseRepository.findActiveSupplyCode` 28\~33줄.
- 쿼리 하나로 **지점이 활성 지점이고, 공급 창고가 활성 본사인 경우에만** 본사 코드를 돌려줍니다. 아니면 404 `WAREHOUSE_NOT_FOUND`입니다.
- `/internal/**`이라 토큰을 받지 않고, `@Hidden`이라 Swagger 문서에도 나오지 않습니다. Home의 내부 API 표(I1~I6)에는 아직 ID가 없습니다.

---

## 8. 설계 결정

| 결정 | 이유 |
|---|---|
| 창고는 `code`로 참조, `supplyWarehouseCode`는 `String` | FK가 `id`가 아니라 `code`를 참조해서 연관관계 대신 값으로 둠 (`Warehouse` 47~50줄) |
| 삭제 대신 비활성화 | 창고의 재고와 이력을 남기기 위해 |
| 목록은 메모리에서 거르고 정렬 | 85개뿐이라 단순한 쪽을 선택 |
| 목록은 배열 응답 | 드롭다운과 배포 점검이 배열을 기대 |
| 중복 코드는 400 | 화면 안내서 기준 (입력 칸 아래 에러) |
| 검사 + DB 제약 + 예외 변환 | 동시 요청에서도 500 대신 의미 있는 400 |
| 두 행을 함께 보는 규칙은 비관적 락 | 동시 요청이 검사를 엇갈려 통과하지 않게. 잠그는 순서를 고정해 데드락 방지 |

---

## 9. 확인 질문

**Q1. W1에서 `existsByCode`로 중복 검사를 했는데, 왜 `saveAndFlush`를 `try`로 감싸 한 번 더 막을까?**

답: 같은 코드로 두 요청이 동시에 오면 둘 다 `existsByCode`를 통과합니다. 늦은 요청은 DB의 `UNIQUE` 제약에 걸리는데, 그대로 두면 500입니다. 그래서 그 예외를 잡아 400 `DUPLICATE_WAREHOUSE_CODE`로 바꿉니다. `saveAndFlush`는 INSERT를 그 자리에서 실행해서 예외가 `try` 안에서 나게 합니다.
- 핵심: 앞의 검사는 대부분의 경우를 친절하게, DB 제약은 동시 요청까지 확실하게.

**Q2. 본사 비활성화와 지점 재활성화가 동시에 오면 무엇이 잘못될 수 있고, 코드는 어떻게 막을까?**

답: 락이 없으면 본사 쪽은 "활성 지점 없음", 지점 쪽은 "공급 본사 활성"을 동시에 보고 둘 다 성공해서, 꺼진 본사에서 물건을 받는 활성 지점이 생깁니다. 지점 재활성화가 공급 본사 행을 `FOR UPDATE`로 잠그려 하면 본사 비활성화가 끝날 때까지 기다리고, 끝난 뒤에는 비활성 본사를 보고 400이 됩니다.
- 핵심: 두 행을 함께 보는 규칙은 두 행을 모두 잠그고, 잠그는 순서를 정해 둔다.

---

## 10. 관련 테스트

| 테스트 | 확인하는 것 |
|---|---|
| `WarehouseControllerTest` 268~376줄 | W1: 201, 401, 403, 코드 형식, 길이, 공급 창고 규칙, 저장 시 중복(367줄: `existsByCode`가 거짓으로 답하게 해서 동시 요청 재현) |
| `WarehouseControllerTest` 83\~90줄, 140\~235줄 | W2: 배열 응답, 검색, 필터, 정렬, 같은 값 순서, 본사 맨 뒤, 틀린 조건 400 |
| `WarehouseControllerTest` 93~127줄 | W3: 200, 400 `INVALID_TYPE_VALUE`, 404 |
| `WarehouseControllerTest` 397~585줄 | W4: 부분 수정, 비활성화/재활성화, 409 두 가지, 여러 줄 주소, 공백 값 |
| ⚡ `WarehouseControllerTest` 67~80줄 | 공급 본사 조회 내부 API (성능 개선 #70에서 추가) |
| `WarehouseConcurrencyTest` 83, 107, 136, 161줄 | 동시 수정 갱신 손실 방지, 예 1, 예 2, 지점 비활성화가 본사 목록 락을 기다리지 않음 |
| `InboundConcurrencyTest` 230, 253줄 | 6절 `FOR SHARE`: 입고 중이면 창고 비활성화가 기다리고, 비활성화 중이면 입고가 기다렸다가 400 |

---

이전: [02. 데이터 모델](02-데이터-모델) · 다음: [04. 입고 (I1, I6)](04-입고)
