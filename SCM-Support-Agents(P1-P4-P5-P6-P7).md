

# SCM Support Agents Overview (P1/P4/P5/P6/P7)

## 📌 목적

구매 의사결정(니켈)에서 필요한 **SCM 전체 흐름(Plan → Logistics → Quality → Finance → Inventory)** 을멀티페이지 에이전트(P1~P7) 구조로 구현

> P1~P7은 “핵심 구매 의사결정”을 보조하는 **Support Agents**
> 실제 기업 프로세스에서 사용하는 SCM 단계 흐름을 **한 화면에서 시뮬레이션/점검**할 수 있도록 설계했다.

---

## 🧩 SCM 흐름(직관 요약)

1. **P1 Plan**: 수요/재고/리드타임 기반 발주 시점 계산
2. **P4 Logistics**: PO 기반 운송 상태/ETA 확인 (RAG 형태)
3. **P5 Quality**: COA(PDF) 추출 → 품질 합격/불합격 → SRM 리스크
4. **P6 Finance**: 공급사 시나리오 비교 + 총원가(관세/부가세/환율) 계산
5. **P7 Inventory**: FIFO 재고관리 + 재주문점(ROP) 기반 발주 권고

---


---
# P1: Plan Agent (Demand & Ordering Simulation)

## 📌 목적

수요/재고/안전재고/리드타임을 입력하면 **권장 발주일**, **재고 소진 시점**, **부족 위험**을 계산한다.

<img width="1715" height="1000" alt="image" src="https://github.com/user-attachments/assets/5d56fc70-b89c-4d34-831f-02e5266a88fe" />


## 🧩 핵심 기능

* 주간 소요량 → 일간 소요량 변환(7일=1주)
* 안전재고 도달일, 완전 소진일 계산
* 입고일(리드타임 반영) 기준 부족 예상 여부 계산
* 재고 추이 시뮬레이션(그래프)

---

# P4: Logistics Agent (PO Tracking RAG)

## 📌 목적

발주 번호(PO) 기반으로 운송 단계(선적~통관)를 **타임라인 형태로 시각화**하고,
챗봇 질문으로 ETA/현황/서류/수량을 조회할 수 있다.

<img width="2130" height="1112" alt="image" src="https://github.com/user-attachments/assets/bd0b1181-ff96-435b-9c28-abdfbbba9b9b" />


## 🧩 핵심 기능

* PO별 상태 로그(status_log) 기반 상태 업데이트
* ETA 기준 남은 일수 계산 → **지연 위험(delay_risk) 등급화**
* 챗봇 질의 시 PO 정보를 검색하는 **RAG 형태 Retrieval 함수** 제공

> ※ 현재는 프로토타입(가상 데이터 기반)으로 구성되어 있으며,
> 실제 기업 환경에서는 ERP/물류 API로 데이터 연동 확장 가능

---
# P5: Quality Agent (COA Parsing & SRM Risk)

## 📌 목적

공급사 성적서(COA PDF)를 업로드하면 품질 정보를 추출하고,
스펙 기준 합격/불합격 판정 + 공급사 SRM 리스크를 산출한다.


<img width="2072" height="1305" alt="image" src="https://github.com/user-attachments/assets/a66fe57d-6cef-43b0-b068-152c12902192" />
<img width="828" height="371" alt="image" src="https://github.com/user-attachments/assets/5c3d05ca-2cd5-438b-b718-8c52e5900463" />
<img width="2145" height="1165" alt="image" src="https://github.com/user-attachments/assets/727c9e00-b8e0-498d-b01b-f83c9ad2c860" />


## 🧩 핵심 기능

* COA(PDF) 데이터 추출 → 항목별 수치 입력/검증
* 스펙 기준 자동 판정 + 결과 저장
* 불합격 시 SRM 단계/권고조치 제시
* (옵션) 품질 이력 조회 + 변화 추이 시각화

---

# P6: Finance Agent (Total Cost & Journal Draft)

## 📌 목적

예측 단가/발주량 기반으로 공급사 시나리오를 비교하고,
관세/환율/부가세를 반영한 총 원가를 계산한다.



## 🧩 핵심 기능

* 공급 옵션(예: LME 연동/현물/장기계약) 생성
* 가격·리드타임·결제조건 기반 **추천 점수** 산출
* 총 원가 계산(관세/부가세/환율)
* 회계 전표(Dr/Cr) + 인보이스 초안 자동 생성

---

# 07. P7: Inventory Agent (FIFO Stock & ROP Recommendation)

## 📌 목적

현재고를 FIFO로 관리하고, 최근 사용량 기반으로 재주문점(ROP)을 계산해
발주 필요 여부를 자동 추천한다.


<img width="1727" height="1178" alt="image" src="https://github.com/user-attachments/assets/77f504c1-1e85-4192-9bcc-ea785da86404" />

## 🧩 핵심 기능

* Lot별 재고 관리(잔여수량)
* 생산 투입 처리(FIFO 차감)
* 최근 7일 소모량 기반 일평균 사용량 계산
* ROP 계산 → 발주 필요/부족 수량 분석
* (옵션) 구매 요청 메일 초안 생성(OpenAI)
