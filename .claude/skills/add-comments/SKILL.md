---
name: add-comments
description: .py 파일에 통일성 있는 한국어 주석을 추가합니다. 기존 100~210 파일의 주석 스타일을 따릅니다.
---

지정된 .py 파일을 읽고 아래 규칙에 따라 한국어 주석을 추가하세요.
인자로 파일 경로가 주어지면 해당 파일만 처리합니다. 인자가 없으면 사용법을 안내하세요.

**중요**: 기존 코드는 절대 수정하지 마세요. 주석만 추가합니다. 이미 주석이 있는 곳에는 추가하지 마세요.

## 주석 규칙

### 규칙 1: 함수/도구 정의
- docstring(`"""..."""`)이나 `@tool`의 description이 **이미 있으면** → 주석 추가하지 않음
- 설명이 **없는 경우에만** → `def` 바로 위에 기능을 설명하는 한 줄 주석 추가
- 예:
  ```python
  # 고객 데이터베이스에서 정보를 검색하는 함수
  def search_customer(name: str) -> str:
      return f"결과: {name}"
  ```

### 규칙 2: for 루프 앞
- for 루프 바로 위(같은 들여쓰기)에 해당 루프의 목적을 설명하는 주석 한 줄 추가
- 이미 바로 위에 주석이 있으면 추가하지 않음
- 예:
  ```python
  # 전체 메시지 이력 확인
  for i, msg in enumerate(result["messages"], 1):
  ```
  ```python
  # 스트리밍 방식으로 실행
  for event in agent.stream(...):
  ```

### 규칙 3: try 블록 앞
- try 블록 바로 위에 해당 블록의 목적을 설명하는 주석 한 줄 추가
- 이미 바로 위에 주석이 있으면 추가하지 않음
- 예:
  ```python
  # 안전한 쿼리 실행
  try:
      result = eval(query, ...)
  ```

### 규칙 4: 인라인 주석 (같은 줄)
- 복잡하거나 비자명한 코드에만 `  # 설명` 형태로 인라인 주석 추가
- 단순/자명한 코드(`print()`, 기본 대입, `load_dotenv()` 등)에는 추가하지 않음
- 함수 호출의 인자가 여러 줄일 때 각 인자의 역할을 설명
- 예:
  ```python
  result = eval(
      query,                    # 실행할 파이썬 코드 문자열 (사용자 입력)
      {"__builtins__": {}},     # 전역 네임스페이스: 내장 함수 차단
      safe_dict                 # 로컬 네임스페이스: 허용된 객체만 제공
  )
  ```

### 규칙 5: 변수 대입
- 목적이 불명확한 변수 대입 위에 한 줄 주석 추가
- 자명한 대입(`model = init_chat_model(...)` 등)은 `# 모델 초기화` 정도로 간결하게
- 예:
  ```python
  # DataFrame을 전역 변수로 저장 (도구에서 접근 가능하도록)
  _global_df = df
  ```
  ```python
  # 대화 설정 (thread_id로 대화 식별)
  config = {"configurable": {"thread_id": "conversation_1"}}
  ```

### 규칙 6: 주석 스타일
- **한국어** 사용, 존댓말(~합니다) 톤
- **간결하게** 한 줄 (5~20자 내외)
- 영어 기술 용어는 괄호 안에 병기 가능: `벡터 스토어 (vector store)`
- 이미 있는 주석은 수정하지 않음

### 규칙 7: 주석을 추가하지 않는 곳
- `import` 문 자체
- jupytext 마크다운 셀 (`# %% [markdown]`) — 이미 충분한 설명 존재
- `# %%` 셀 구분자 바로 아래의 import 블록
- `load_dotenv()`, `print()` 같은 자명한 한 줄 호출
- docstring이나 description이 이미 있는 함수/도구
- 바로 위에 이미 주석이 있는 코드

## 참고 파일 (주석 스타일 레퍼런스)
이미 주석이 추가된 파일들을 참고하여 동일한 스타일을 유지하세요:
- `100_Models_Messages_Context.py`
- `101_Tools_Agents.py`
- `102_Memory_Concepts.py`
- `110_Semantic_Search.py`
- `120_RAG_Agent.py`
- `210_Data_Analysis_Agent.py`
- `220_SQL_Agent.py`

## 작업 흐름
1. 지정된 파일을 Read 도구로 읽음
2. 위 규칙에 따라 주석이 필요한 위치를 식별
3. Edit 도구로 주석을 추가 (기존 코드는 절대 수정하지 않음)
4. 추가한 주석의 위치와 내용을 사용자에게 요약 보고

## 사용 예시
```
/add-comments 310_Subagents_Pattern.py
/add-comments streamlit-llm_LangChain/350_Human_In_The_Loop_App.py
```
