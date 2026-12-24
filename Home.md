# erp-inventory (재고 서비스)

ERP 프로젝트의 **Inventory 서비스**입니다.
창고와 재고 수량을 관리하고, 다른 서비스(구매, 판매)의 입고, 출고, 예약 요청을 받아 재고에 반영합니다.

| 항목 | 내용 |
|---|---|
| 기술 | Java 25, Spring Boot 4.1, Spring Data JPA, PostgreSQL 17 |
| 포트 | 8083 (외부 요청은 Gateway의 `/api/inventory/**`로 들어옴) |
| 호출하는 서비스 | Item (부품명, 활성 여부) |
| 호출받는 서비스 | Procurement (본사 입고), Sales (예약, 지점 입고), 프론트 (조회, 조정, 창고 관리) |

## API 목록

### 공개 API (프론트 → Gateway → Inventory, JWT 필요)

| ID | 메서드, 경로 | 기능 | 권한 |
|---|---|---|---|
| W1 | `POST /api/inventory/warehouses` | 창고 등록 | ADMIN, HQ_MANAGER |
| W2 | `GET /api/inventory/warehouses` | 창고 목록 | 제한 없음 |
| W3 | `GET /api/inventory/warehouses/{warehouseId}` | 창고 상세 | 제한 없음 |
| W4 | `PATCH /api/inventory/warehouses/{warehouseId}` | 창고 수정, 비활성화 | ADMIN, HQ_MANAGER |
| S1 | `GET /api/inventory/stocks` | 재고 목록 (검색, 필터, 정렬, 페이지) | 로그인 (지점은 자기 창고만) |
| S5 | `GET /api/inventory/stocks/summary` | 재고 화면 KPI 카드 4개 | 로그인 (지점은 자기 창고만) |
| S2 | `GET /api/inventory/stocks/{stockId}` | 재고 한 행 | 로그인 (지점은 자기 창고만) |
| S3 | `GET /api/inventory/items/stocks?sku=` | 부품 상세 (창고별 재고, 최근 이동 5건) | 로그인 (지점은 자기 창고만) |
| S4 | `PUT /api/inventory/stocks/safety-stock` | 안전재고 설정 | ADMIN, HQ_MANAGER, HQ_STAFF |
| A1 | `POST /api/inventory/adjustments` | 재고 직접 추가, 조정 | ADMIN, HQ_MANAGER |
| M1 | `GET /api/inventory/movements` | 재고 이동 이력 | 로그인 (지점은 자기 창고만) |
| D1 | `GET /api/inventory/dashboard/kpi` | 대시보드 재고 KPI | ADMIN, HQ_MANAGER, HQ_STAFF |

### 내부 API (서비스 → Inventory, Gateway에 노출하지 않음, 토큰 없음)

| ID | 메서드, 경로 | 기능 | 호출 서비스 |
|---|---|---|---|
| I1 | `POST /internal/inventory/inbounds` | 본사 입고 반영 (현재고 +) | Procurement |
| I2 | `POST /internal/inventory/outbounds` | 즉시 출고 (현재고 −) | 구현했지만 현재 사용하지 않음 |
| I3 | `POST /internal/inventory/reservations` | 재고 예약 (예약 +) | Sales |
| I4 | `POST /internal/inventory/reservations/{id}/confirm` | 예약 확정 (예약 −, 현재고 −) | Sales |
| I5 | `POST /internal/inventory/reservations/{id}/cancel` | 예약 해제 (예약 −) | Sales |
| I6 | `POST /internal/inventory/outbounds/{referenceNo}/receive` | 지점 입고 반영 (지점 현재고 +) | Sales |

## 읽는 순서

전체 구조 → 데이터 → API 묶음 → 공통 패턴 순서로 읽으면 됩니다.

1. [01. 전체 구조](01-전체-구조): 패키지, 요청 한 건의 흐름, 공통 응답과 에러, 인증
2. [02. 데이터 모델](02-데이터-모델): 테이블, 재고 숫자, 상태, 이력 규칙, SQL 초기화
3. [03. 창고 API](03-창고-API): W1~W4, 공급 창고 규칙과 락 순서
4. [04. 입고](04-입고): I1, I6, 입고 번호 선점, 재고 증가 SQL
5. [05. 출고와 예약](05-출고와-예약): I2~I5, 예약 → 확정 → 해제, 가용 재고와 락
6. [06. 재고 조회](06-재고-조회): S1~S3, 부품명 합치기, 트랜잭션 밖 Item 호출, 같은 시점으로 읽기
7. [07. 재고 변경](07-재고-변경): S4, A1, 갱신 손실과 락, 요청 키, 동시 수정 충돌
8. [08. 재고 이력](08-재고-이력): M1, DB에서 검색·정렬·페이지, 한국 날짜 기준 기간, 인덱스
9. [09. KPI](09-KPI): S5, D1, 세는 단위의 차이, Item 장애 때의 동작, 같은 시점으로 세기
10. [10. 동시성과 멱등성](10-동시성과-멱등성): 번호 선점, 재고 행 락, 락 순서, 보호 장치를 뺀 실험, 발표용 요약
11. [11. 테스트 전략](11-테스트-전략): 진짜 DB로 테스트하는 이유, "동시에"를 만드는 방법, 비어 있는 테스트, Jenkins
