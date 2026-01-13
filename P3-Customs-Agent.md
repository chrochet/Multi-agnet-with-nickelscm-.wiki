
# P3: Customs Agent (Tool Call + Tariff RAG)

## 📌 목적

수입 통관 업무를 위해 **HS Code / MFN 관세율 / 관세 계산** 질의에 대해
**Tool Call + RAG**를 결합해 근거 기반 답변을 제공한다.

* **Tariff Table 조회**: 국가/HS/품목명 필터링
* **RAG Q&A**: ChromaDB 기반 검색(키워드+벡터 Hybrid)로 정확도 강화
* **Tool Call(2개)**: 관세율 조회 / 관세액 계산
<img width="1553" height="941" alt="image" src="https://github.com/user-attachments/assets/b12d6783-a6b2-4e60-9573-d12c7cc27085" />
<img width="808" height="278" alt="image" src="https://github.com/user-attachments/assets/4b12f8fb-40a9-408a-920a-6b6cf916613b" />
<img width="1230" height="611" alt="image" src="https://github.com/user-attachments/assets/fc7dad52-addd-4e85-9c10-5750a2dadc85" />
<img width="1351" height="602" alt="image" src="https://github.com/user-attachments/assets/9b0bc6b1-79ae-4e3a-94fd-8b5da716d0b8" />

---

## 🧩 처리 흐름

1. `관세율2/data/*.csv` 관세 데이터 로드
2. ChromaDB 컬렉션 확인 → 없으면 구축(`build_chroma`)
3. RAG 엔진 생성(`get_rag_engine(df, collection)`)
4. 사용자가 자연어로 질문 입력
5. 엔진이 **RAG 검색 + Tool Call 라우팅**으로 답변 생성

---


## ✔️ 1. 관세율표 조회(UI)

* 국가 / HS Code / 품목(desc)로 필터

💻 code | 필터링 로직(요약)

```python
if selected_country != "전체":
    df = df[df["country"] == selected_country]
if hs_code_query:
    df = df[df["hs_code"].astype(str).str.startswith(hs_code_query)]
if product_query:
    for token in product_query.split():
        df = df[df["desc"].str.contains(token, case=False, na=False)]
```

---

## ✔️ 2. ChromaDB + RAG 엔진 초기화

* 컬렉션이 없으면 자동 구축
* df + collection으로 RAG 엔진 생성

💻 code | 초기화 핵심

```python
client = get_chroma_client()
existing = [c.name for c in client.list_collections()]
if COLLECTION_NAME not in existing:
    build_chroma()
collection = client.get_collection(COLLECTION_NAME)
engine = get_rag_engine(df, collection)
```

---

## ✔️ 3. Tool Call (2개)

P3 Q&A는 아래 두 Tool을 상황에 따라 자동 호출한다.

* `TOOL_SEARCH_TARIFF` : 국가 + 품목 기반 MFN 관세율 조회
* `TOOL_CALCULATE` : CIF(과세가격) + 세율 기반 관세액 계산

💻 code | ToolCall 사용 예(설명)

```text
질문: "일본에서 nickel 수입 시 MFN 관세율은?"
→ TOOL_SEARCH_TARIFF 호출 + RAG 근거 문서 결합

질문: "CIF 20000달러, MFN 10%면 관세?"
→ TOOL_CALCULATE 호출
```

---

## ✔️ 4. 리스크 요약(포트폴리오 포인트)

* 분석 결과에서 `mfn_rate`를 추출해 **low/medium/high**로 단순 리스크 레벨을 생성

💻 code | 리스크 레벨 산정

```python
if mfn_rate_float > 8.0:
    risk_level = "high"
elif mfn_rate_float > 3.0:
    risk_level = "medium"
else:
    risk_level = "low"
```

---

## 📌 출력 예시

* 질문 분석 결과(JSON)
* 답변(근거 포함)
* 참고 데이터(조회된 관세 레코드)
* (선택) 관세 리스크 레벨(low/medium/high)
