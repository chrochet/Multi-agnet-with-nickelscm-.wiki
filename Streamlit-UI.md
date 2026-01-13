
# 01. Streamlit UI (app.py)

## 📌 목적

사용자 입력(재고/수요/리드타임 등)을 기반으로 **니켈 구매 의사결정 지원 프로세스(P1~P8)** 를 Streamlit 멀티페이지 UI로 제공한다.

* **P1~P7 에이전트 기능을 탭/페이지 형태로 제공**
* 사용자가 입력한 값은 세션 상태로 관리되며, 각 에이전트 분석의 공통 기준으로 활용

---

## 🧩 UI 구성 흐름

1. 사용자가 재고, 수요, 안전재고, 리드타임 등 입력
2. 입력값을 `st.session_state`에 저장하여 전체 페이지에서 공유
3. 사이드바/멀티페이지 구조로 P1~P7 접근
4. 필요 시 P8에서 전체 에이전트 결과를 통합하여 리포트 생성

---

## ⚙️ 실행 방법

### 1) 환경 변수 준비 (.env)

프로젝트 루트에 `.env` 파일을 생성하고 아래 형식으로 작성한다.

```bash
OPENAI_API_KEY=발급받은_API_KEY
# (필요 시) 추가 API 키
# NAVER_CLIENT_ID=
# NAVER_CLIENT_SECRET=
```

### 2) 실행 명령어

```bash
python -m streamlit run app.py
```

---

## ✔️ 1. 멀티페이지 구성

* `mypages/` 폴더에 P1~P8 페이지를 구성
* Streamlit 사이드바에서 페이지 선택 가능

💻 code | 멀티페이지 구조 예시

```text
app.py
└─ mypages/
   ├─ p1_plan.py
   ├─ p2_purchase.py
   ├─ p3_customs.py
   ├─ p4_logistics.py
   ├─ p5_quality.py
   ├─ p6_finance.py
   ├─ p7_inventory.py
   └─ p8_agent.py
```

---

## ✔️ 2. 사용자 입력 → 공통 상태(Session State) 관리

사용자 입력값은 `st.session_state`에 저장하여 **P1~P7 전 페이지에서 동일하게 활용**한다.

💻 code | 세션 상태 예시

```python
import streamlit as st

def init_state():
    if "inventory" not in st.session_state:
        st.session_state.inventory = 0
    if "demand" not in st.session_state:
        st.session_state.demand = 0
    if "leadtime" not in st.session_state:
        st.session_state.leadtime = 0

init_state()

st.session_state.inventory = st.number_input("현재 재고", min_value=0)
st.session_state.demand = st.number_input("예상 수요", min_value=0)
st.session_state.leadtime = st.number_input("리드타임(일)", min_value=0)
```

---
