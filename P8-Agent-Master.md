
# 02. P8: Agent Master (멀티에이전트 오케스트레이터)

## 📌 목적

P8은 시스템의 **상위 의사결정 에이전트(Agent Master)** 로서,
사용자 질문/요청을 분석하여 **적절한 에이전트(P1~P7)를 선택 호출**하고,
각 결과를 통합해 **최종 의사결정 리포트** 형태로 제공한다.

---

## 🧩 오케스트레이션 흐름

1. 사용자 질문 입력
2. 질문 의도(Intent) 분류
3. 관련 에이전트 라우팅 및 실행 (P1~P7)
4. 결과들을 구조화하여 종합 리포트 생성

---

## ⚙️ 실행 위치

* Streamlit 멀티페이지 중 `mypages/p8_agent.py`에서 실행
* P8은 단일 에이전트가 아닌 **에이전트 실행 순서를 조정하는 컨트롤러 역할**

---

## ✔️ 1. 질문 의도 분류(Intent Classification)

* 사용자의 질문을 분석하여 어떤 에이전트를 호출할지 결정
* 예: 가격/구매 → P2, 통관/관세 → P3, 물류/ETA → P4

💻 code | 의도 분류 예시

```python
def classify_intent(user_query: str) -> str:
    q = user_query.lower()
    if "관세" in q or "hs" in q or "통관" in q:
        return "customs"  # P3
    if "가격" in q or "구매" in q or "타이밍" in q:
        return "purchase"  # P2
    if "물류" in q or "운송" in q or "eta" in q:
        return "logistics"  # P4
    return "general"
```

---

## ✔️ 2. 에이전트 라우팅 + 결과 통합 리포트

* 분류된 intent에 따라 특정 에이전트 함수 실행
* 실행 결과를 통합하여 최종 보고서 형태로 출력

💻 code | 라우팅 + 통합 예시

```python
def route_and_run(intent: str, state: dict):
    if intent == "purchase":
        return run_purchase_agent(state)
    elif intent == "customs":
        return run_customs_agent(state)
    elif intent == "logistics":
        return run_logistics_agent(state)
    else:
        return run_summary_agent(state)


def build_final_report(agent_result: dict) -> str:
    return f"""
## ✅ 최종 의사결정 리포트(P8)

- 핵심 결론: {agent_result.get('conclusion','')}
- 근거 요약: {agent_result.get('evidence','')}
- 추천 액션: {agent_result.get('action','')}
"""
```

---

## 📌 출력 예시

* **최종 구매 권고 (Buy / Hold)**
* **권장 구매 수량**
* **관세/통관 리스크 요약**
* **물류 리드타임/ETA 반영**
* **재고 위험도 및 안전재고 충족 여부**
