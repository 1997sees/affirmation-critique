# 말씀 필사 · 하루하루 필사

「확증과 비평」 1~15호(128편·1,734일)와 『믿는이들』(신약의 결론 제01~20장, 주제별 별1~별5 5권·20편·179일)을
하루 한 조각씩(약 950~1,250자, 문단 경계 유지) 공책에 옮겨 적는 아이폰 홈 화면용 독립 웹앱입니다.
모두 20권·148편·1,913일. GitHub Pages: <https://1997sees.github.io/affirmation-critique/>

## 쓰는 법
- **상단 전환 탭**: `📚 호별 필사`(오늘의 필사·책장·필사 기록)와 `✨ 핵심 구절`을 오갑니다.
- **오늘의 말씀 카드**: 앱 맨 위(홈 맨 위·책장 바로 위)에 핵심 구절 650개(책 본문 600개 + 말씀 녹음 50개) 중 하나가 열 때마다/새로고침할 때마다 `Math.random()`으로 진짜 랜덤하게 `✦ 오늘의 말씀`으로 떠오릅니다. `다른 구절`을 누르면 직전과 다른 구절로 바뀌고, 구절을 누르면 4줄 제한이 풀려 전체가 펼쳐지며, `보러 가기 →`를 누르면 `✨ 핵심 구절` 탭의 해당 구절로 바로 이동합니다.
- **오늘의 필사**: 오늘 Day 원문을 읽고, 공책에 다 옮겨 적은 뒤 **"오늘 공책 필사 완료"** 버튼으로 완료를 남깁니다. 완료된 날은 같은 버튼(완료 취소)으로 되돌릴 수 있고, 날짜별 완료 기록·연속 일수·누적 글자 수가 자동으로 쌓입니다. (화면 안에 직접 타이핑하는 필기란은 없습니다.)
- **책장**: 1~15호 + 「믿는이들」 별1~별5(4단 선반, 20권 148편)의 진도율과 Day 목록. 원하는 편·Day를 눌러 바로 시작.
- **✨ 핵심 구절**: 「확증과 비평」 1~15호와 「믿는이들」 별1~별5 본문에서 고른 핵심 문단 600개(권당 30개)에 2026 가을 장로·책임형제 훈련집회·추수감사절 집회 말씀 녹음에서 고른 구절 50개를 더해 모두 650개를 필터 없이 한 목록으로 훑어봅니다. 제목을 누르면 원문·출처와 **"공책 필사 완료"** 체크가 펼쳐지고, 왼쪽 체크 칸으로 바로 완료를 남길 수도 있습니다.
- **필사 기록**: 누적 일수·연속 일수·총 글자 수, 날짜별 완료 기록 모아보기, JSON 내보내기/가져오기.
- 기록은 기기의 `localStorage`에만 저장됩니다 — 하루 필사 기록은 `affirmation_critique_transcribe_v1`, 핵심 구절 완료 체크는 `affirmation_critique_highlights_v1`.
- Day 분할이 바뀌어도 기존 완료 기록은 그대로 남고, 저장된 위치의 Day가 범위를 벗어나면 1일차로 안전하게 돌아옵니다.

## 구조
```
index.html           앱 전체 (HTML/CSS/JS 한 파일)
manifest.json        홈 화면 추가용 PWA 매니페스트
apple-touch-icon.png 180×180 / icon-192.png / icon-512.png / favicon.png
data/catalog.json    책 목록 — 새 책을 추가할 때 여기에 한 줄만 더하면 책장에 자동으로 뜹니다.
data/issue_01.json ~ issue_15.json   확증과 비평 1~15호
data/issue_16.json ~ issue_20.json   믿는이들 별1~별5 (제01~20장, series/badge/chapters 필드)
data/highlights.json ✨ 핵심 구절 650개 — 확증과 비평 1~15호 450개 + 믿는이들 별1~별5 150개(권당 30개; issue, issueTitle, articleId, articleTitle, author, day, topic, text) + 2026 가을 장로·책임형제 훈련집회 1·2·3·4·6편 · 2026 추수감사절 1·2·3·4·6편 말씀 녹음 50개(편당 5개; recording, source, issueTitle, ref, topic, text)
```

## 새 책 추가 방법 (`work_ac/build_mideul.py` 참고)
1. `work_ac` 정제 스크립트(`build_app_data.py`)를 돌려 `data/issue_16.json`을 만듭니다(1호·4호는 blocks, 나머지는 paragraphs 스키마).
2. `data/catalog.json`의 `issues` 배열에 `{ "no": 16, "file": "data/issue_16.json", "title": "...", "date": "...", "articleCount": ..., "dayCount": ..., "chars": ... }`를 추가합니다.
3. `work_ac/build_highlights.py`의 `SEL`에 새 호의 핵심 구절 3~4개를 (호, 편 id, 문단 시작 접두어, 한 줄 주제)로 더해 `data/highlights.json`을 다시 만듭니다.
4. 커밋·푸시하면 책장이 자동으로 새 호를 불러옵니다.

## 데이터 스키마
```json
{
  "no": 1, "title": "삼일 하나님을 앎", "date": "2015년 가을",
  "articles": [{
    "id": "1-01", "no": 1, "title": "환영합니다", "subtitle": "...", "author": null,
    "pages": "6–10",
    "days": [{ "n": 1, "chars": 991, "blocks": [{ "t": "h|p|q|v|c", "text": "..." }] }],
    "notes": ["[1] ..."], "references": ["..."]
  }]
}
```
`t`: `h` 제목 · `p` 본문 · `q` 인용/명구 · `v` 시/찬송 · `c` 출처 캡션(필사 대상 아님).
`box: true`가 있으면 참고 상자(사이드바) 문단입니다. `notes`/`references`는 "참고 · 각주 보기" 접기 안에 표시됩니다.
