# 숙명매점: 웹 키오스크와 재고 관리

손님은 **웹에서 주문**하고 관리자는 **데스크톱 프로그램으로 재고와 매출을 관리**하는 매점 시스템입니다. 두 프로그램이 같은 데이터베이스를 쓰므로 한쪽의 변경이 다른 쪽에서도 조회됩니다. (2022년 데이터베이스 수업 프로젝트)

```mermaid
flowchart LR
    C[손님] --> W[웹 키오스크<br>PHP]
    M[관리자] --> P[관리 프로그램<br>Python, tkinter]
    W <--> D[(SQL Server)]
    P <--> D
```

## 기능

| 손님 (웹) | 관리자 (데스크톱) |
|---|---|
| 상품, 가격, 남은 수량 조회 | 재고·매출 현황 조회 |
| 주문하면 재고 차감, 매출 기록 | 재고 입고, 신상품과 공급자 등록 |
| 재고 부족, 잘못된 이름·수량이면 주문 거절 | 기준보다 재고가 적은 상품의 주문서를 만들어 CSV로 저장 |

## 데이터베이스

```mermaid
erDiagram
    supplier ||--o{ product : "공급"
    product ||--|| stock : "재고"
    product ||--|| wholesale : "도매 조건"
    product ||--o{ salesSlip : "판매"
    supplier { int snum PK "공급자번호" }
    product { int pnum PK "상품번호" }
    stock { int qty_current "현재 수량" }
    wholesale { int wprice "도매가격" }
    salesSlip { datetime ordertime "주문일시" }
```

재고 주문서는 `product`, `stock`, `wholesale`, `supplier` 네 테이블을 조인해, 현재 수량이 기준 수량보다 적은 상품만 뽑습니다.

## 파일

| 파일 | 내용 |
|---|---|
| [main.php](main.php) | 상품 목록과 주문 입력 |
| [process_order.php](process_order.php) | 주문 검사, 재고 차감, 매출 기록 |
| [main.py](main.py) | 관리자 프로그램 |
| [Web-Report.pdf](Web-Report.pdf), [HLL-Report.pdf](HLL-Report.pdf) | 화면과 쿼리 설명 |

## 한계

- 입력값을 SQL 문자열에 그대로 넣어 SQL 인젝션에 취약합니다. 매개변수 바인딩이 필요합니다.
- 재고 차감과 매출 기록이 하나의 트랜잭션으로 묶여 있지 않아, 동시에 주문하면 재고가 어긋날 수 있습니다.
- 테이블 생성 스크립트가 없어 저장소만으로는 바로 실행할 수 없습니다. 구조는 보고서를 참고해 주세요.
