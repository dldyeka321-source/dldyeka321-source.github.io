# 퇴근과 퇴사의 굴레 — GitHub Pages 블로그

퇴근길엔 정치·시사 쟁점을 짚고, 돈·제도와 퇴근 후 즐길 게임까지 궁금했던 이야기를 카드뉴스로 쉽게 풀어내는 정적 블로그입니다.

- 사이트 주소: https://dldyeka321-source.github.io/
- 저장소: https://github.com/dldyeka321-source/dldyeka321-source.github.io

## 구조

```
.
├── index.html                    # 홈: 히어로, 카테고리 필터(전체/정치·시사/게임/돈·제도), 글 목록
├── posts.json                    # 글 목록 데이터 (새 글 발행 시 여기에 추가)
├── assets/
│   └── style.css                 # 공용 스타일 (모바일 우선, 다크/라이트 자동 대응)
├── posts/
│   └── 2027-01-01-jan-game-releases/
│       ├── index.html            # 글 상세: 카드뉴스 6장(가로 스와이프/세로 보기), 본문, 해시태그
│       └── card1.png ~ card6.png # 카드뉴스 이미지 (1080x1080)
└── .nojekyll                     # GitHub Pages Jekyll 처리 생략
```

## 새 글 발행하는 법

1. `posts/{YYYY-MM-DD}-{slug}/` 폴더를 만들고 `card1.png`~`cardN.png`와 `index.html`을 넣습니다.
   - 기존 글의 `index.html`을 복사해 제목·날짜·카테고리·카드·본문·해시태그만 바꾸면 됩니다.
2. `posts.json` 배열 맨 앞(또는 원하는 위치)에 글 항목을 추가합니다.

```json
{
  "slug": "2027-01-02-example",
  "title": "어그로 질문형 제목",
  "date": "2027-01-02",
  "category": "정치·시사",
  "summary": "두 줄 요약 첫째 줄\n두 줄 요약 둘째 줄",
  "tags": ["태그1", "태그2", "태그3", "태그4", "태그5"],
  "cover": "posts/2027-01-02-example/card1.png",
  "images": [
    "posts/2027-01-02-example/card1.png",
    "posts/2027-01-02-example/card2.png"
  ]
}
```

- 카테고리는 `정치·시사`, `게임`, `돈·제도` 중 하나(없으면 가장 가까운 것 또는 기본 배지).
- `cover` 이미지가 홈 목록의 썸네일로 쓰입니다.
- 3. 커밋 후 `main` 브랜치에 push하면 GitHub Pages가 1~2분 안에 자동 반영합니다.

```bash
git add . && git commit -m "Add post: {제목}" && git push
```

## 로컬 미리보기

```bash
python3 -m http.server 8000
# 브라우저에서 http://localhost:8000/ 열기
```

(`posts.json`을 fetch로 읽기 때문에 `index.html`을 파일로 직접 여는 대신 간단한 서버로 여는 것을 권장합니다.)
