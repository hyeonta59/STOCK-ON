# 📦 STOCK:ON

## 📌 Overview

<img width="2154" height="1004" alt="그림14" src="[https://github.com/user-attachments/assets/54bec5b3-8324-4c3a-be99-1a6dfcec8b27](https://github.com/user-attachments/assets/54bec5b3-8324-4c3a-be99-1a6dfcec8b27)" />

중소 유통기업의 발주, 전자결재, 입고, 출고 및 재고 관리 업무를 통합하여 관리하는 웹 기반 시스템입니다.

- **개발 기간:** 2026.11.24 – 2026.12.10
- **개발 인원:** 4명
- **담당 역할:** 품목 관리, 입고 처리, 재고 관리 및 재고 실사 기능 개발
- **주요 기능:** 품목·거래처 관리, 발주 및 전자결재, 입고·출고, LOT 기반 재고 관리, 재고 실사, 감사 로그

---

## 🛠️ Tech Stack

| 구분 | 기술 |
| --- | --- |
| **Frontend** | Node.js, React, TypeScript, Vite, Axios |
| **Backend** | Java 21, Spring Boot 4.0.10, Spring Web, Spring Security, JWT, BCrypt, MyBatis |
| **Database** | MySQL 8.0 |
| **Build Tool** | Gradle Wrapper, npm |
| **Tool & VCS** | Visual Studio Code, Git, GitHub, MySQL 관리 도구 |

---

## 💡 Contribution

프로젝트에서 **품목 관리, 입고 처리, 재고 관리 및 재고 실사 기능**을 담당했습니다. 입고 및 재고 데이터가 업무 흐름에 따라 처리되고, LOT 단위의 재고 정보를 확인할 수 있도록 관련 기능을 구현했습니다.

- **품목 관리:** 품목 정보 조회 및 관리 기능 구현
- **입고 처리:** 입고 대상 데이터 조회 및 입고 처리 기능 구현
- **재고 관리:** 입고 데이터를 기반으로 재고 현황 및 LOT 정보 조회 기능 구현
- **재고 실사:** 실사 대상 재고 확인 및 실사 업무 기능 구현
- **재고 데이터 처리:** 재고 데이터 조회 및 일괄 처리 로직 구현
- **협업 및 형상 관리:** 도메인별 `feature/inventory` 브랜치에서 기능 개발 및 통합 브랜치(`integration/abcd` 등) 연계, Pull Request 기반 병합, 팀원 1명 이상 코드 리뷰 승인 및 통합 테스트 후 `main` 반영

---

## 🔄 Pipeline

### 1. Pipeline

<img width="5581" height="2489" alt="1" src="[https://github.com/user-attachments/assets/2510c4a7-2a96-4314-b075-8f3ebdbe5dfc](https://github.com/user-attachments/assets/2510c4a7-2a96-4314-b075-8f3ebdbe5dfc)" />

일반사원·부서관리자·총괄관리자·시스템관리자 역할에 따라 발주, 결재, 입고, 재고 관리, 출고, 재고 실사 업무가 이어지는 구조입니다. 기본 결재는 부서관리자가 처리하며, 부서관리자 기안이나 비상대결 요청 시 총괄관리자가 결재 예외 처리를 담당합니다.

- **01 발주 기안:** 일반사원이 필요한 품목을 선택해 발주 등록
- **02 발주 결재:** 부서관리자가 발주 내용을 검토하고 승인/반려(반려 시 수정 후 재기안, 예외 시 총괄관리자 결재)
- **03 입고 처리:** 승인된 발주 건에 대해 입고 검수 및 전량 입고 조건 확인 후 LOT 등록·재고 반영
- **04 재고 관리:** 품목별·LOT별 재고 현황 조회 및 안전재고·유효기간 관리
- **05 출고 기안:** 일반사원이 출고 품목과 수량을 입력해 출고 등록
- **06~07 출고 결재 및 처리:** 결재 승인 및 가용 재고 검증 후 FIFO/FEFO 기준으로 LOT를 자동 배정해 재고 차감

### 2. Detailed Business Process

<img width="691" height="398" alt="3" src="[https://github.com/user-attachments/assets/fa7f88ca-5da1-4d8b-aaf2-a6ee5260acd9](https://github.com/user-attachments/assets/fa7f88ca-5da1-4d8b-aaf2-a6ee5260acd9)" />

**발주 및 입고 프로세스**

- 일반사원이 발주서를 작성·기안하면 결재권자(부서관리자/총괄관리자)가 검토 후 승인 또는 반려 처리
- 반려 시 사유 기록 후 기안자가 수정하여 재기안 진행
- 발주 승인 완료 후 부서관리자가 입고 상품을 검수하고 전량 입고 조건 충족 여부 확인(미충족 시 `입고 처리 제한`)
- 조건 충족 시 품목·LOT 단위 재고를 생성·증가시키고 입고 이력 저장

**출고 프로세스**

- 일반사원이 출고서를 작성·기안하면 결재권자 검토 후 승인 또는 반려 처리(반려 시 수정 후 재기안)
- 승인 후 요청 수량 대비 가용 재고를 검증하며, 재고 부족 시 `출고 처리 제한`
- 재고가 충분하면 FIFO/FEFO 우선순위에 따라 LOT를 배정하고 재고를 차감한 뒤 출고 이력 저장

**재고 관리 기준**

- **FEFO:** 유통기한이 빠른 LOT부터 우선 출고
- **FIFO:** 먼저 입고된 LOT부터 우선 출고
- 입출고 내역, LOT 정보, 담당자 및 재고 변동 이력 관리

---

## 🏗️ Architecture

<img width="5581" height="2489" alt="1" src="[https://github.com/user-attachments/assets/63788945-cb5c-4a56-a4eb-4afcafbca507](https://github.com/user-attachments/assets/63788945-cb5c-4a56-a4eb-4afcafbca507)" />

일반 직원·부서 관리자·총괄 책임자·시스템 관리자가 사용하는 React 웹 화면과 Spring Boot 백엔드, 업무 모듈, MySQL 데이터베이스로 구성된 구조입니다. 요청은 API Router·Service Layer·Data Access Layer를 거쳐 업무 모듈과 DB에 반영됩니다.

- **Frontend:** React, TypeScript, Vite 기반 웹 인터페이스(Web UI Rendering) 및 REST API 통신
- **Backend:** Spring Boot 기반 `API Router`, `Service Layer`(업무 로직·트랜잭션), `Data Access Layer`(MyBatis Mapper XML) 및 인증·권한 처리
- **Business Modules:** 시스템 관리, 기준정보 관리, 발주 관리, 전자결재, 입고 관리, 재고 관리, 출고 관리, 재고 실사, 대시보드
- **Database Tier:** MySQL `8.0.46` (InnoDB, 18개 테이블) 기반 LOT 재고·입출고 이력·전자결재·권한 데이터 관리

---

### Database ERD

<img width="3532" height="1934" alt="ERD" src="[https://github.com/user-attachments/assets/8f021e60-05ae-4bf5-81ac-b9dedfc3e032](https://github.com/user-attachments/assets/8f021e60-05ae-4bf5-81ac-b9dedfc3e032)" />

총 18개 테이블로 구성된 관계형 스키마이며, 기준정보·결재·입출고·LOT·재고실사·감사로그가 외래키로 연결되어 있습니다.

- **기준정보, 조직 및 채번:** `users`, `departments`, `suppliers`, `items`, `supplier_items`, `identifier_sequences`를 통해 사용자·부서·거래처·품목 정보 및 식별자 채번 관리
- **발주 및 전자결재:** `purchase_requests`, `purchase_request_items`, `approval_histories`를 통해 발주 기안·품목 상세·승인/반려 이력 관리
- **입고, 출고 및 LOT 재고:** `inbound_receipts`, `inbound_receipt_items`, `outbound_requests`, `outbound_request_items`, `outbound_lot_details`, `inventory_lots`를 통해 LOT별 수량·유통기한 및 출고 LOT 배정 관리
- **재고 실사, 변동 이력 및 감사 로그:** `stocktakes`, `inventory_movements`, `audit_logs`를 통해 실사 조정, 수량 변동 이력(`before_qty` / `change_qty` / `after_qty`) 및 업무 감사 로그 관리

---

## 🖼️ UI & Visualization

시스템 사용자(일반 직원, 부서 관리자, 총괄 책임자, 시스템 관리자) 권한에 따라 필요한 메뉴와 요약 정보를 구분해 제공하고, 발주·결재·입출고·재고 실사 업무를 웹 화면에서 처리할 수 있도록 구성했습니다.

- **통합 대시보드:** 일반 직원·부서 관리자·총괄 책임자·시스템 관리자별 권한에 맞춘 업무 현황 및 주요 지표 확인

  <img width="1342" height="487" alt="그림15" src="[https://github.com/user-attachments/assets/1f8996bd-2255-44d5-ad8a-7937f35f8948](https://github.com/user-attachments/assets/1f8996bd-2255-44d5-ad8a-7937f35f8948)" />

- **품목 및 거래처 관리:** 품목·공급업체 정보 조회 및 등록·수정 관리

  <img width="3301" height="1864" alt="거래처" src="[https://github.com/user-attachments/assets/52612d86-abac-4b6f-9066-64a3ae1f18b3](https://github.com/user-attachments/assets/52612d86-abac-4b6f-9066-64a3ae1f18b3)" />

- **발주 및 전자결재:** 발주 등록·조회·취소와 부서 관리자·총괄 책임자 결재(승인·반려·위임 등) 진행 상태 확인

  <img width="3283" height="1589" alt="발주" src="[https://github.com/user-attachments/assets/c64ee41d-47df-46f8-babe-43ecc77c3724](https://github.com/user-attachments/assets/c64ee41d-47df-46f8-babe-43ecc77c3724)" />
  <img width="3321" height="1871" alt="전자결재" src="[https://github.com/user-attachments/assets/97b4c2c4-2931-4f8e-928f-76663f60fd82](https://github.com/user-attachments/assets/97b4c2c4-2931-4f8e-928f-76663f60fd82)" />

- **입고 관리:** 승인된 발주 기준 입고 대상 확인 및 입고 등록 처리

  <img width="3391" height="1851" alt="입고" src="[https://github.com/user-attachments/assets/bc7feca4-b610-4471-97fa-0d369d98e29e](https://github.com/user-attachments/assets/bc7feca4-b610-4471-97fa-0d369d98e29e)" />

- **재고 및 LOT 관리:** 품목별 재고 현황과 LOT별 수량·유통기한 정보 및 입출고 변동 이력 조회

  <img width="3433" height="1891" alt="재고현황" src="[https://github.com/user-attachments/assets/d538c165-df7d-4291-91fa-111db5825cd8](https://github.com/user-attachments/assets/d538c165-df7d-4291-91fa-111db5825cd8)" />
  <img width="3349" height="1809" alt="lot" src="[https://github.com/user-attachments/assets/7fa80fdd-28e1-4fcf-8544-b8bfc2cee229](https://github.com/user-attachments/assets/7fa80fdd-28e1-4fcf-8544-b8bfc2cee229)" />

- **출고 및 재고 실사:** 출고 요청·긴급 출고 승인 처리(FIFO/FEFO 기준 차감) 및 재고 실사 등록·조정 확인

  <img width="2714" height="2205" alt="그림22" src="[https://github.com/user-attachments/assets/8395ef10-3441-477a-bb99-f0641d69909d](https://github.com/user-attachments/assets/8395ef10-3441-477a-bb99-f0641d69909d)" />

- **시스템 및 감사 로그:** 사용자·부서·권한 관리와 주요 업무 처리 및 접속 이력 확인

  <img width="2787" height="1191" alt="그림23" src="[https://github.com/user-attachments/assets/602c3cd4-f803-4672-83bf-16d02009d345](https://github.com/user-attachments/assets/602c3cd4-f803-4672-83bf-16d02009d345)" />

---

## ⚙️ API & Execution Guide

### 주요 API

| Method | Endpoint | 설명 |
| --- | --- | --- |
| `POST` | `/api/auth/login` | 로그인 및 JWT 토큰 발급 |
| `GET` | `/api/items` | 품목 목록 및 상세 조회 |
| `POST` | `/api/orders` | 발주 등록 및 전자결재 요청 |
| `POST` | `/api/inbound` | 입고 검수 및 LOT 재고 반영 |
| `GET` | `/api/inventory` | 품목별·LOT별 재고 현황 조회 |
| `POST` | `/api/outbound` | 출고 요청 및 FIFO/FEFO 재고 차감 |
| `POST` | `/api/stock-counts` | 재고 실사 등록 및 재고 조정 |

### 실행 및 환경 설정 참고

- **사전 준비:** Java 21, Node.js 및 npm, MySQL 8.0 필요
- **DB 스키마 적용:** MySQL 8.0 실행 후 `database/stockon_schema.sql` 적용
- **환경변수 관리:** `backend/.env.example` 참고하여 로컬 환경변수 및 DB·JWT 설정 구성(민감 정보 Git 커밋 금지)

~~~powershell
# 1. Backend 실행 (backend/)
.\gradlew.bat test
.\gradlew.bat bootRun

# 2. Frontend 실행 (frontend/)
npm install
npm run dev
npm run build
