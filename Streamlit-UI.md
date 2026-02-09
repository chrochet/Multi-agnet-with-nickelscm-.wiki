# 01. Streamlit UI (app.py)

## 📌 목적

Streamlit 기반으로 **SRM & SCM 통합 관리 시스템**을 구현&nbsp
P1~P7(분석 페이지)와 P8(의사결정 Agent) 제공

---

## 🧩 UI 구성 흐름

1. 앱 실행 시 프로젝트 루트 경로를 `sys.path`에 등록하여 내부 모듈을 안정적으로 import
2. Streamlit 페이지 설정(`st.set_page_config`)을 통해 Wide 레이아웃 적용
3. 사이드바 라디오 메뉴에서 단계 선택
4. 선택된 메뉴에 따라 해당 페이지 함수 실행
5. P8 선택 시 챗 UI(st.chat_message / st.chat_input)로 자연어 질문 입력 → `p8_agent_main()` 실행

---

## ⚙️ 실행 방법

### 1) 환경 변수 준비 (.env)

프로젝트 루트에 `.env` 파일을 만들고 아래와 같이 작성한다.

```bash
OPENAI_API_KEY=발급받은_API_KEY
```

### 2) 실행 명령어

```bash
streamlit run app.py
```

---

## ✔️ 1. 멀티페이지 구조

`mypages/` 폴더에서 단계별 페이지를 분리하여 관리한다.

💻 code | 프로젝트 구조 예시

```text
app.py
mypages/
  __init__.py
  p1_plan.py
  p2_purchase.py
  p3_customs.py
  p4_logistics.py
  p5_quality.py
  p6_finance.py
  p7_inventory.py
  p8_agent.py
```

</div>
</details>



## ✔️ 2. 사이드바 라우팅

앱의 사이드바에서 단계별 프로세스를 선택하고 선택 결과에 따라 해당 페이지 함수가 실행된다.

<details>
<summary>💻 code | explanation_prompt_template</summary>
<div markdown="1">

```python
st.sidebar.title("📦 프로세스 선택")

menu_options = {
    "📝 계획(수요/발주 계획)": "1.",
    "🛒 구매": "2.",
    "📄 수입 통관 준비": "3.",
    "🚚 운송·물류 진행": "4.",
    "✅ 품질 관리": "5.",
    "💰 재무·회계 처리": "6.",
    "🏭 재고 및 생산 투입 관리": "7.",
    "🤖 의사결정 agent": "8."
}

selected_page_title = st.sidebar.radio("업무 단계", list(menu_options.keys()))
menu = menu_options[selected_page_title]

if menu.startswith("1."):
    page1()
elif menu.startswith("2."):
    page2()
elif menu.startswith("3."):
    page3()
...
elif menu.startswith("8."):
    st.title("8. 🤖 AI 의사결정 에이전트")
    p8_agent_main(prompt)
```

</div>
</details>
---

## ✔️ 3. P8 챗봇 UI 인터페이스

P8은 일반 페이지가 아니라 **챗봇 스타일 UI**로 구현되어, 사용자가 자연어로 질문하면 `p8_agent_main()`이 실행된다.

<details>
<summary>💻 code |대화UI </summary>
<div markdown="1">

```python
if "agent_messages" not in st.session_state:
    st.session_state.agent_messages = [
        {"role": "assistant", "content": "안녕하세요! 구매 의사결정에 필요한 분석을 도와드리겠습니다. 무엇을 분석해드릴까요?"}
    ]

for message in st.session_state.agent_messages:
    with st.chat_message(message["role"]):
        st.markdown(message["content"], unsafe_allow_html=True)

if prompt := st.chat_input("여기에 질문을 입력하세요..."):
    st.session_state.agent_messages.append({"role": "user", "content": prompt})
    with st.chat_message("assistant"):
        p8_agent_main(prompt)
```

</div>
</details>