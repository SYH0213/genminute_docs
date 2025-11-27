# 📚 Minute AI 문서 가이드

이 폴더는 **Minute AI 프로젝트의 전체 문서**를 담고 있습니다.

---

## 🎯 사용 방법

### 1️⃣ **브라우저로 문서 보기**

```bash
# 1. 이 폴더 위치로 이동
cd docs/

# 2. index.html 파일을 브라우저로 열기
# (Windows)
start index.html

# (Mac)
open index.html

# (Linux)
xdg-open index.html
```

또는 **파일 탐색기에서 `index.html`을 더블클릭**하세요!

---

### 2️⃣ **로컬 서버로 실행** (추천)

더 나은 경험을 위해 간단한 HTTP 서버를 사용할 수 있습니다:

```bash
# Python 3 내장 서버 (포트 8000)
python3 -m http.server 8000

# 그 다음 브라우저에서:
# http://localhost:8000
```

---

## 📂 폴더 구조

```
docs/
├── index.html                 # 📌 메인 페이지 (여기서 시작!)
├── 01_overview.html           # 개요
├── 02_architecture.html       # 아키텍처
├── ...                        # (12개 문서)
│
├── assets/                    # 정적 파일
│   └── css/
│       └── main.css           # 스타일시트
│
├── *.md                       # 원본 Markdown 파일들
└── README.md                  # 이 파일
```

---

## 📋 문서 목록

| 번호 | 제목 | 레벨 | 읽기 시간 | 설명 |
|------|------|------|-----------|------|
| 00 | 홈 | - | - | 전체 문서 목록 및 시작 페이지 |
| 01 | 프로젝트 개요 | 레벨 1 | 5분 | 처음 접하는 사람을 위한 빠른 가이드 |
| 02 | 시스템 아키텍처 | 레벨 2 | 15분 | 전체 구조와 계층별 역할 |
| 03 | 인증 시스템 | 레벨 3 | 30분 | Firebase 인증 및 권한 관리 |
| 04 | 파일 업로드 & STT | 레벨 3 | 30분 | Gemini STT 처리 |
| 05 | 요약 & 회의록 | 레벨 3 | 30분 | AI 요약 및 회의록 생성 |
| 06 | 챗봇 (RAG) | 레벨 3 | 30분 | RAG 기반 질의응답 |
| 07 | 데이터베이스 | 레벨 3 | 30분 | SQLite & ChromaDB 스키마 |
| 08 | 라우트 상세 | 레벨 4 | 1시간 | 모든 HTTP 엔드포인트 분석 |
| 09 | 유틸리티 상세 | 레벨 4 | 1시간 | utils/ 헬퍼 함수 및 매니저 |
| 10 | 서비스 상세 | 레벨 4 | 30분 | 파일 업로드 서비스 레이어 |
| 11 | API 명세 | 레벨 5 | 참고 | 전체 API 명세서 |
| 12 | 코드 리뷰 | 레벨 5 | 참고 | 코드 리뷰 체크리스트 |

---

## 🎓 추천 학습 경로

### **입문자**
```
index.html → 01_overview.html → 02_architecture.html
```

### **백엔드 개발자**
```
02_architecture.html → 관심 기능 (03~07) → 상세 분석 (08~10)
```

### **코드 리뷰어**
```
12_code_review_checklist.html → 08~10 (상세 분석)
```

---

## 🔄 문서 업데이트 방법

원본 Markdown 파일(`*.md`)을 수정한 후:

```bash
# 1. 프로젝트 루트로 이동
cd ..

# 2. 생성 스크립트 실행
python3 generate_docs.py

# 3. 브라우저 새로고침
```

---

## 💡 특징

- ✅ **사이드바 네비게이션**: 모든 문서를 한눈에
- ✅ **코드 하이라이팅**: Prism.js로 구문 강조
- ✅ **이전/다음 링크**: 순서대로 읽기 편함
- ✅ **반응형 디자인**: 모바일에서도 OK
- ✅ **깔끔한 디자인**: 읽기 편한 타이포그래피

---

## 🛠️ 기술 스택

- **Markdown → HTML 변환**: Python (정규표현식)
- **코드 하이라이팅**: [Prism.js](https://prismjs.com/)
- **스타일링**: 순수 CSS (no framework)
- **아이콘**: 이모지 (no dependencies)

---

## 📞 문의

문서에 오류가 있거나 개선 제안이 있으면:
1. `../markdown/*.md` 파일 수정
2. `python3 generate_docs.py` 실행
3. Pull Request 생성

---

**Minute AI Team** 📚✨
