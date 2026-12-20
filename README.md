# 확증과 비평 · 하루하루 필사

「확증과 비평」 1~6호(58편·713일)를 하루 한 조각씩(약 950~1,250자, 문단 경계 유지) 공책에 옮겨 적는
아이폰 홈 화면용 독립 웹앱입니다. GitHub Pages: <https://1997sees.github.io/affirmation-critique/>

## 쓰는 법
- **오늘의 필사**: 오늘 Day 원문을 읽고, 공책에 다 옮겨 적은 뒤 **"오늘 공책 필사 완료"** 버튼으로 완료를 남깁니다. 완료된 날은 같은 버튼(완료 취소)으로 되돌릴 수 있고, 날짜별 완료 기록·연속 일수·누적 글자 수가 자동으로 쌓입니다. (화면 안에 직접 타이핑하는 필기란은 없습니다.)
- **책장**: 1~6호 58편의 진도율과 Day 목록. 원하는 편·Day를 눌러 바로 시작.
- **필사 기록**: 누적 일수·연속 일수·총 글자 수, 날짜별 완료 기록 모아보기, JSON 내보내기/가져오기.
- 기록은 기기의 `localStorage`(`affirmation_critique_transcribe_v1`)에만 저장됩니다.
- Day 분할이 바뀌어도 기존 완료 기록은 그대로 남고, 저장된 위치의 Day가 범위를 벗어나면 1일차로 안전하게 돌아옵니다.

## 구조
```
index.html           앱 전체 (HTML/CSS/JS 한 파일)
manifest.json        홈 화면 추가용 PWA 매니페스트
apple-touch-icon.png 180×180 / icon-192.png / icon-512.png / favicon.png
data/catalog.json    호수 목록 — 5~15호를 추가할 때 여기에 한 줄만 더하면 책장에 자동으로 뜹니다.
data/issue_01.json ~ issue_06.json
```

## 7호 이후 추가 방법
1. `work_ac` 정제 스크립트(`build_app_data.py`)에 새 호를 넣어 `data/issue_07.json`을 만듭니다.
2. `data/catalog.json`의 `issues` 배열에 `{ "no": 7, "file": "data/issue_07.json", "title": "...", "date": "...", "articleCount": ..., "dayCount": ..., "chars": ... }`를 추가합니다.
3. 커밋·푸시하면 책장이 자동으로 새 호를 불러옵니다.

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
