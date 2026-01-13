# 02. P8: Agent Master (멀티에이전트 오케스트레이터)

## 📌 목적

P8은 시스템의 **상위 오케스트레이터(Meta Agent)** 로서,
사용자 질문을 분석하고(P8), 필요한 전문 에이전트(P2~P7)를 선택 실행한 뒤,
결과를 통합하여 **구조화된 의사결정 리포트**를 생성한다.

---

## 🧩 오케스트레이션 흐름

1. 사용자 자연어 질문 입력
2. 질문 키워드 기반으로 실행할 에이전트 계획 수립 (`_initial_planning`)
3. 의존성(Dependencies) 고려하여 에이전트 순차 실행
4. 중간 결과에 따라 재계획 (`_evaluate_and_replan`)
5. 최종 보고서 생성 (`_generate_structured_report`)
6. Streamlit 대시보드 형태로 결과 렌더링 (`render_dashboard`)

---

## ⚙️ 실행 위치

* `mypages/p8_agent.py` 의 `p8_agent_main(user_question)`
* Streamlit 챗 UI에서 입력 받은 `prompt`를 그대로 전달하여 실행

---

## ✔️ 1. 실행 에이전트 맵핑(Agent Map)

P8은 `agent_map`으로 P2~P7 실행 함수를 등록하고 필요할 때 호출한다.

💻 code | agent_map(p8_agent.py)

```python
self.agent_map = {
    'p2': run_p2_purchase,
    'p3': run_p3_customs,
    'p4': run_p4_logistics,
    'p5': run_p5_quality,
    'p6': run_p6_finance,
    'p7': run_p7_inventory,
}

# 의존성 예시: p6는 p2, p3, p7 결과가 필요
self.agent_dependencies = {'p6': ['p2', 'p3', 'p7']}
```

---

## ✔️ 2. 질문 의도 기반 계획 수립(Initial Planning)

사용자 질문에 포함된 키워드(재고/가격/통관/물류/품질/원가 등)를 기반으로
실행할 에이전트를 선정한다.

💻 code | 계획 수립 로직(p8_agent.py)

```python
user_question = self.state['user_question'].lower()
plan = set()
if any(k in user_question for k in ['재고','수량']): plan.add('p7')
if any(k in user_question for k in ['가격','시세','구매']): plan.add('p2')
if any(k in user_question for k in ['통관','관세']): plan.add('p3')
if any(k in user_question for k in ['물류','운송']): plan.add('p4')
if any(k in user_question for k in ['품질']): plan.add('p5')
if any(k in user_question for k in ['원가','비용','재무']): plan.add('p6')

# 종합/전체 요청이면 기본 묶음 실행
if not plan or any(k in user_question for k in ['종합','전체','분석']):
    plan.update(['p7', 'p2', 'p4', 'p6'])
```

---

## ✔️ 3. 중간 결과 기반 재계획(Re-plan)

특정 에이전트 결과에서 리스크가 탐지되면, 관련 분석을 추가로 실행하도록 계획을 확장한다.

💻 code | 재계획 예시(p8_agent.py)

```python
if outputs.get('p7', {}).get('risk_level') == 'warning':
    for agent in ['p2', 'p6', 'p4']:
        newly_added.add(agent)
```

---

## ✔️ 4. 최종 통합 리포트 생성

P7(재고)와 P2(가격/뉴스) 결과를 결합하여 종합 결론(conclusion)과 권고사항(recommendations)을 만든다.

💻 code | 결론 생성 예시(p8_agent.py)

```python
if p7_out.get('risk_level') == 'warning':
    if p2_out.get('price_trend') == 'up':
        conclusion = {
            "level": "critical",
            "message": "재고 부족과 가격 상승 위험이 동시에 발생하여 즉각 대응이 필요합니다."
        }
        recs = ["[권고] 안전재고 확보를 위해 즉시 구매를 시작하세요."]
```

---

## ✔️ 5. 결과 출력(UI 대시보드)

P8 결과는 카드 형태로 요약되며, 각 에이전트별 상세 결과는 expander로 확인할 수 있다.

💻 code | 대시보드 렌더링(p8_agent.py)

```python
render_dashboard(final_state)

# 카드 요약 + 상세보기(expander)
with st.expander("자세히 보기"):
    render_details_content(name, data['details'])
```