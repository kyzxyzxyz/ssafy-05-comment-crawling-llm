# 05-pjt · 데이터 크롤링 프로젝트 — 댓글 증강 시스템

Django 서버에서 **토스증권 커뮤니티 댓글을 실시간 크롤링**(Selenium)하고, 정규식 전처리와
**GMS LLM 기반 필터링·증강·요약**을 거쳐 단계별 결과를 하나의 화면과 DB 에 통합하는 웹 서비스입니다.

```
입력(회사명) → 크롤링(Selenium) → 전처리(정규식 + 길이 + LLM 필터) → 증강(LLM) → 통합 저장/출력 (+ 요약)
```

## 실행 방법

```bash
pip install -r requirements.txt
cp .env.example .env        # GMS_KEY 값 입력
python manage.py migrate
python manage.py runserver
```

브라우저에서 http://127.0.0.1:8000 접속 → 회사명 입력 → 검색.
Chrome 이 설치되어 있어야 하며, ChromeDriver 는 Selenium Manager / webdriver-manager 가 자동으로 관리합니다.

## 프로젝트 구조

```
config/                     Django 프로젝트 설정 (.env 로드)
comments/
├── models.py               CrawlResult — 단계별 결과 통합 저장 모델
├── views.py                index / crawl(스트리밍) / result
├── services/               단계별로 분리해 재사용 가능한 처리 모듈
│   ├── crawler.py          Selenium 크롤러 (검색 → 최상단 종목 → 커뮤니티 → 댓글 20개)
│   ├── preprocess.py       정규식 정제, 길이 필터(5~76자), IQR 통계
│   ├── llm.py              GMS API: 부적절 댓글 판정, 데이터 증강, 요약
│   └── pipeline.py         전체 파이프라인 (진행 상황을 yield 하는 제너레이터)
├── templates/comments/     base / index / result
└── static/comments/        app.js (스트리밍 수신), style.css
```

## 주요 기능

| 번호 | 기능 | 구현 내용 |
|---|---|---|
| F601 | 회사명 입력 및 검증 | 입력창 제공. 공백/빈 값이면 클라이언트·서버 모두 아무 동작도 하지 않음. 입력 시 서버 터미널에 `[입력 회사명] 삼성` 출력. 일부 문자열 입력 가능 |
| F602 | DB 스키마 구성 | `CrawlResult` 모델: 실제 종목명, 원본/정제/증강 댓글 목록, 통합 데이터, IQR 임계값 정보, 요약, 생성 일시. 마이그레이션 완료 |
| F603 | 회사 검색 및 선택 | 토스증권 메인 → 검색창(“/를 눌러 검색하세요”) 클릭 → 회사명 입력 → 자동 포커싱된 최상단 결과를 Enter 로 선택. 실제 종목명은 `og:title` 메타 태그에서 추출 (예: “삼성” → “삼성전자”) |
| F603 ⑧ | 진행 상황 스트리밍 | `StreamingHttpResponse` 로 NDJSON 진행 이벤트를 전송하고, 프론트엔드가 `fetch` + `ReadableStream` 으로 실시간 표시 |
| F604 | 커뮤니티 댓글 수집 | 종목 상세의 커뮤니티 탭 클릭 후 가상 스크롤 목록을 내려가며 게시글 ID 기준 중복 없이 20개 수집 |
| F605 | 댓글 정제 | URL·자모 반복(ㅋㅋ, ㅠㅠ)·이모지/특수문자·반복 문장부호 제거, 공백 정리 → 길이 5~76자 필터 → LLM 으로 부적절 댓글 번호(JSON 배열) 판정 후 제거 |
| F606 | 텍스트 증강 | 남은 댓글 각각을 의미·감정을 유지한 자연스러운 문장으로 LLM 증강 (개수 검증) |
| F607 | 데이터 통합 | 원본 댓글별로 `원본 → 정제 → 증강` 또는 `제거 사유`를 묶은 통합 레코드를 DB 에 저장하고 4열(원본/전처리/증강/통합) 화면으로 출력 |
| F610 (심화) | 댓글 요약 | 전체 댓글을 바탕으로 투자 분위기·주요 이슈를 3~4문장으로 요약해 결과 상단에 표시 |
| F611 (심화) | 예외 안내 | 검색 결과 없음, 댓글 없음, 페이지 로딩 시간 초과, 브라우저 오류를 사용자 메시지로 안내. GMS 키 누락/호출 실패 시 해당 단계만 생략하고 경고 표시 |

추가 기능: 최근 분석 기록 목록, IQR(Q1/Q3/상·하한) 길이 분포 표, 제거된 댓글의 제거 사유 표시, Django admin 등록.

## 실행 결과 캡처

### F601 회사명 입력 및 검증

입력 화면

![F601 입력](screenshots/F601_input.png)

입력값 없이 검색 → 아무 동작도 하지 않음

![F601 빈 값 제출](screenshots/F601_empty_submit.png)

서버 터미널 출력 — 빈 값 요청은 출력 없이 리다이렉트(302), 입력 시 회사명과 진행 단계 출력

![F601 터미널 출력](screenshots/F601_terminal_output.png)

### F602 DB 스키마 구성 및 마이그레이션

![F602 마이그레이션](screenshots/F602_db_migration.png)

저장된 IQR 임계값 정보

![F602 IQR 정보](screenshots/F602_iqr_info.png)

### F603 회사 검색 및 크롤링 진행 상황 스트리밍 ("삼성" → "삼성전자")

![F603 스트리밍](screenshots/F603_streaming_progress.png)

### F604 ~ F607 댓글 수집 · 전처리 · 증강 · 통합 결과

![F604-F607 결과](screenshots/F604-F607_result_full.png)

### F610 댓글 요약 (심화)

![F610 요약](screenshots/F610_summary.png)

### F611 예외 상황 안내 (심화) — 존재하지 않는 회사 검색

![F611 예외 안내](screenshots/F611_company_not_found.png)

## 학습 내용

- **Selenium 동적 크롤링**: 해시된 CSS 클래스 대신 `data-section-name`, `data-post-anchor-id` 같은 의미 있는 속성으로 셀렉터를 잡아야 안정적이다. 가상 스크롤 목록은 스크롤할 때마다 DOM 이 다시 그려져 `StaleElementReferenceException` 이 발생하므로, `execute_script` 한 번으로 읽기와 스크롤을 원자적으로 처리했다.
- **Django 스트리밍 응답**: 파이프라인을 진행 메시지를 `yield` 하는 제너레이터로 설계하면 `StreamingHttpResponse` 에 그대로 연결할 수 있다. 크롤러도 제너레이터로 만들고 최종 결과는 `return` 값(`StopIteration.value`)으로 받았다.
- **정규식 전처리**: 자모 반복, URL, 이모지, 반복 문장부호를 단계별 패턴으로 나누어 제거하고 길이 분포를 IQR 로 확인했다.
- **LLM 활용**: 응답을 JSON 배열로 강제하고, 코드블록이 섞여도 배열 부분만 추출해 파싱하며, 증강 결과 개수를 검증하는 방식으로 LLM 출력을 프로그램에서 안전하게 사용했다.

## 느낀 점

### 최재호

- 실제 서비스 페이지를 크롤링하니 문서에 없는 구조(가상 스크롤, 해시 클래스명)를 직접 분석하는 과정이 가장 중요했다.
- 스크롤할 때마다 목록이 다시 그려져 요소를 놓치는 문제를 겪으면서, 크롤링은 코드보다 페이지 동작을 먼저 이해해야 한다는 것을 배웠다.

### 최기영

- 입력 → 처리 → 출력 단계를 독립 모듈로 나누어 두니 LLM 키가 없거나 크롤링이 실패해도 단계별로 원인을 찾고 대응하기 쉬웠다.
- LLM 응답이 항상 원하는 형식으로 오지 않아서, 출력 형식을 강제하고 결과를 검증하는 코드가 생성형 AI를 서비스에 쓰는 데 꼭 필요하다는 것을 느꼈다.
