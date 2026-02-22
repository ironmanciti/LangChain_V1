---
name: make-template
description: 지정된 .py 파일에서 수강생용 실습 템플릿(x 접두사)을 생성합니다. 코드를 빈 줄로 대체하고 주석만 남깁니다.
---

지정된 .py 파일을 읽고 수강생용 실습 템플릿을 생성하세요.
인자로 파일 경로가 주어지면 해당 파일만 처리합니다. 인자가 없으면 사용법을 안내하세요.

## 처리 규칙
1. `#` 주석 줄 → 그대로 유지
2. 빈 줄 → 그대로 유지
3. 나머지 코드 줄 → 빈 줄로 대체

## 파일명 규칙
- 원본: `050_ChatGPT.py` → 템플릿: `x050_ChatGPT.py`
- 동일한 폴더에 저장

## 제외 대상
- x로 시작하는 파일은 처리하지 않음

## 사용 예시
```
/make-template streamlit-llm_LangChain/050_ChatGPT.py
/make-template streamlit-llm_LangChain/220_SQL_Chatbot.py
```
