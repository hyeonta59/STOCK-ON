# 📦 STOCK:ON

## 📌 Overview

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

## 🔄 Pipeline & Flow

### 1. Pipeline

<img width="5581" height="2489" alt="1" src="https://github.com/user-attachments/assets/2510c4a7-2a96-4314-b075-8f3ebdbe5dfc" />

전자결재를 통해 승인된 발주 정보를 기준으로 입고가 진행되고, 입고된 품목은 LOT 단위로 재고에 반영됩니다. 이후 출고 요청 및 승인에 따라 재고가 차감되며, 재고 실사를 통해 실제 재고와 시스템 재고를 확인하는 구조입니다.

- **1단계 (발주):** 품목 및 거래처 선택 → 발주 등록
- **2단계 (전자결재):** 발주 요청 → 부서 관리자 승인 → 총괄 책임자 승인
- **3단계 (입고):** 승인된 발주 확인 → 입고 처리 → LOT 생성 및 재고 반영
- **4단계 (재고):** 품목별 재고 현황 및 LOT 정보 조회
- **5단계 (출고):** 출고 요청 → 전자결재 → LOT 기준 재고 차감
- **6단계 (재고 실사):** 실사 대상 확인 → 실물 재고 대조 → 실사 결과 관리

### 2. Detailed Business Process

<img width="691" height="398" alt="3" src="https://github.com/user-attachments/assets/fa7f88ca-5da1-4d8b-aaf2-a6ee5260acd9" />

**입고 및 재고 관리**

- 승인 완료된 발주 정보를 기반으로 입고 대상 확인
- 발주 수량과 입고 수량을 기준으로 입고 처리
- 입고 데이터에 따라 LOT 단위 재고 정보 관리
- 품목별 재고 현황 및 LOT별 수량 조회

**전자결재 및 출고 관리**

- 일반 사원은 부서 관리자에게 승인 요청
- 부서 관리자는 승인 요청을 검토하고 결재 처리
- 긴급 출고는 사유 입력 후 총괄 책임자에게 승인 요청
- 출고 승인 후 FIFO 또는 FEFO 기준으로 LOT 재고 차감

**재고 관리 기준**

- FEFO: 유통기한이 빠른 LOT부터 우선 출고
- FIFO: 먼저 입고된 LOT부터 우선 출고
- 재고 변경 내역을 통해 입출고 및 재고 변동 이력 확인

---

## 🏗️ Architecture

<img width="5581" height="2489" alt="1" src="https://github.com/user-attachments/assets/63788945-cb5c-4a56-a4eb-4afcafbca507" />

일반 직원·부서 관리자·총괄 책임자·시스템 관리자가 사용하는 React 웹 화면과 Spring Boot 백엔드, 업무 모듈, MySQL 데이터베이스로 구성된 구조입니다. 요청은 API Router·Service Layer·Data Access Layer를 거쳐 업무 모듈과 DB에 반영됩니다.

- **Frontend:** React, TypeScript, Vite 기반 웹 인터페이스(Web UI Rendering) 및 REST API 통신
- **Backend:** Spring Boot 기반 `API Router`, `Service Layer`(업무 로직·트랜잭션), `Data Access Layer`(MyBatis Mapper XML) 및 인증·권한 처리
- **Business Modules:** 시스템 관리, 기준정보 관리, 발주 관리, 전자결재, 입고 관리, 재고 관리, 출고 관리, 재고 실사, 대시보드
- **Database Tier:** MySQL `8.0.46` (InnoDB, 16개 테이블) 기반 LOT 재고·입출고 이력·전자결재·권한 데이터 관리
```[cite: 7]

---

## 📊 Performance

### 1. 주요 기능 구현 현황

| 구분 | 주요 구현 기능 |
| --- | --- |
| **인증 및 권한** | JWT 기반 인증 및 사용자 권한 관리 |
| **품목 관리** | 품목 정보 조회 및 관리 |
| **발주 및 전자결재** | 발주 요청 및 승인 처리 |
| **입고 관리** | 승인된 발주 기반 입고 처리 |
| **재고 관리** | 품목별 재고 및 LOT 정보 관리 |
| **출고 관리** | 승인 기반 출고 및 LOT 재고 차감 |
| **재고 실사** | 실사 대상 확인 및 실사 결과 관리 |
| **감사 로그** | 주요 업무 처리 이력 관리 |

### 2. 재고 관리 및 출고 처리 기준

| 항목 | 처리 기준 | 설명 |
| --- | --- | --- |
| **LOT 관리** | LOT 단위 관리 | 입고 건별 재고 추적 |
| **FEFO** | 유통기한 우선 | 유통기한이 빠른 재고부터 출고 |
| **FIFO** | 입고 순서 우선 | 먼저 입고된 재고부터 출고 |
| **입고 수량** | 발주 수량 기준 | 발주 수량과 동일한 수량으로 입고 처리 |
| **긴급 출고** | 별도 승인 절차 | 긴급 사유 입력 후 총괄 책임자 승인 |

---

## 🖼️ UI & Visualization

<!-- 실제 구현한 UI 화면 이미지 삽입 -->

**대시보드**

- 사용자 권한에 따른 주요 업무 현황 및 요약 정보 확인

**품목 및 거래처 관리**

- 품목 및 거래처 정보 조회와 관리

**발주 및 전자결재**

- 발주 요청 및 결재 진행 상태 확인
- 승인 요청 및 결재 결과 확인

**입고 관리**

- 승인된 발주 정보 확인 및 입고 처리

**재고 및 LOT 관리**

- 품목별 재고 현황 조회
- LOT별 수량 및 유통기한 정보 확인

**출고 및 재고 실사**

- 출고 요청 및 처리 상태 확인
- 재고 실사 대상 및 결과 확인

---

## 📂 Structure

```text
STOCK-ON/
├── backend/
│   ├── src/
│   │   ├── main/
│   │   │   ├── java/com/stockon/
│   │   │   └── resources/
│   │   └── test/
│   ├── gradle/
│   ├── build.gradle
│   ├── gradle.properties
│   ├── gradlew
│   ├── gradlew.bat
│   └── .env.example
├── frontend/
│   ├── src/
│   ├── package.json
│   └── vite.config.ts
├── database/
│   └── stockon_schema.sql
├── docs/
├── .gitignore
└── README.md
