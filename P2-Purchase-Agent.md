# P2: Purchase Agent (ML + SHAP + Google News RAG)

## 📌 목적

니켈 구매 의사결정을 위해 **7일 후 니켈 가격을 예측**하고, 예측 변동의 **원인(설명가능성) + 관련 뉴스 근거**를 함께 제공한다.

* **ML 예측**: 저장된 모델/스케일러로 7일 후 가격 예측
* **뉴스 RAG(근거)**: Google Custom Search API로 기간 기반 뉴스 검색 → 관련도 재정렬 → 링크 요약(OpenAI)

---

## 🧩 처리 흐름

1. 모델/데이터 로드 (`df_model.pkl`, `final_model.pkl`, `scaler.pkl`, `feature_cols.pkl`)
2. 선택한 기준일(or 최신일) 기준 **현재 가격 vs 예측 가격** 계산
3. (변동이 큰 경우) SHAP으로 **영향 상위 변수 3개** 추출
4. SHAP 키워드로 **Google 뉴스 검색(최근 14일)**
5. 뉴스 제목/스니펫을 키워드 매칭으로 **관련도 점수화** 후 Top-3 제시
6. 사용자가 링크를 입력하면 **본문 크롤링 → OpenAI 요약 + 인사이트** 제공

---

## ⚙️ 실행 방법

### 1) 환경 변수 준비 (.env)

```bash
OPENAI_API_KEY=발급받은_API_KEY
GOOGLE_API_KEY=발급받은_GOOGLE_API_KEY
GOOGLE_CSE_ID=발급받은_CSE_ID
```

### 2) 실행 위치

* Streamlit UI: `mypages/p2_purchase.py`의 `page2()`
* P8 호출용: `run_p2_purchase(state)`

---

## ✔️ 1. 가격 예측(ML)
예측값이 현재보다 1% 이상 높다 → 상승

예측값이 현재보다 1% 이상 낮다 → 하락

그 사이 → 안정
구매 의사결정 제공

<details>
<summary>💻 code | 가격 예측</summary>
<div markdown="1">
```python
predicted_price = predict_price(model, feature_cols, current_context_data, scaler)
current_price = current_context_data["Ni_price"]

price_trend = "stable"
if predicted_price > current_price * 1.01:
    price_trend = "up"
elif predicted_price < current_price * 0.99:
    price_trend = "down"
```
</div>
</details>

---

## ✔️ 2. SHAP 기반 원인(Top Features) 추출


* 예측 변동의 주요 원인을 설명 가능한 변수 Top-3로 제공 

ex) 7일 후 가격이 올라간다고 예측했는데, 그 원인이 된 변수 3개를 뽑아줘.

<details>
<summary>💻 code | SHAP Top-3 </summary>
<div markdown="1">

```python
top_features = get_top_shap_features(explainer, input_data_df, feature_cols, top_n=3)
```
</div>
</details>

---

## ✔️ 3. Google News 기반 RAG(근거 뉴스 검색)

* SHAP 키워드로 검색 쿼리를 만들고
* 기간 필터(최근 14일)로 Top-3 뉴스만 노출

<details>
<summary>💻 code | </summary>
<div markdown="1">

```python
service = build("customsearch", "v1", developerKey=GOOGLE_API_KEY)
sort_by_date = f"date:r:{start_date:%Y%m%d}:{end_date:%Y%m%d}"
res = service.cse().list(q=query, cx=GOOGLE_CSE_ID, num=5, sort=sort_by_date, lr='lang_ko').execute()
```
</div>
</details>

---

## ✔️ 4. 링크 요약(기사 본문 → OpenAI 요약)

* 사용자가 URL을 입력하면 본문을 추출(BeautifulSoup)
* OpenAI로 2~3문장 요약 + AI 인사이트를 생성

<details>
<summary>💻 code | URL 요약  </summary>
<div markdown="1">

```python
url_match = re.search(r'https?://\S+', prompt)
if url_match:
    summary = summarize_url_content(url_match.group(0))
```
</div>
</details>

---

## 📌 출력 예시(포맷)

<img width="1414" height="500" alt="image" src="https://github.com/user-attachments/assets/160f2a50-1fa0-4e59-bf4f-7284ebfde7f7" />

<img width="1668" height="250" alt="image" src="https://github.com/user-attachments/assets/2c30ea99-7ad8-40b6-a8ce-02ab164272d0" />
