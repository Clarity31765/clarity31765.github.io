# clarity31765.github.io

개인 사이트 소스. HTML·CSS만으로 만든 정적 사이트라 빌드 과정이 없고, 외부 폰트·스크립트를 쓰지 않아 중국에서도 같은 방식으로 열립니다.

```
index.html                     홈 (소개·경력·툴킷·글·AI 활용)
notes/au-ta-standards.html     Au·Ta ICP-MS 표준용액 불안정 원인
notes/8d-ai-6d.html            AI가 혼자 쓴 8D는 6D다 (AI 8D 자동화 검토)
notes/nelson-rules.html        Nelson Rule 판정 도구 (코드: notes/code/)
notes/detection-limits-*.html  검출한계 시리즈 3편 (Currie / EPA / SEMI C10)
notes/detection-limits.html    예전 합본 글 주소 → 시리즈 1편으로 자동 이동
notes/img/                     노트 그림 (SVG)
assets/style.css               전체 스타일 (색·글꼴 토큰은 파일 맨 위)
assets/favicon.svg             탭 아이콘
assets/og-image.png            링크 공유 미리보기 이미지 (1200×627)
tools/make_writing.py          writing/ 페이지 생성 (메인 페이지 #writing·#ai 섹션에서 만듦)
404.html                       없는 주소로 들어왔을 때
.nojekyll                      GitHub의 Jekyll 변환을 끄는 빈 파일 (지우지 말 것)
robots.txt, sitemap.xml        검색엔진용
```

---

## 1. 올리기 전에 확인할 것

채워 넣을 자리표시자는 없습니다. ("AI in the lab" 섹션은 2026-10-14에 노트 3건의 실제 작업으로 교체)

- 경력의 직함·기간은 2026년 6월 이력서(Resume_DongChoonLee_Oliver.docx) 기준으로 채웠습니다. 이후 바뀐 게 있으면 수정하세요.
- 이력서 PDF는 올리지 않습니다. 공개 저장소에 올린 파일은 링크가 없어도 누구나 GitHub에서 받을 수 있기 때문입니다. 사이트에서는 "CV on request"로 이메일 요청을 받습니다.
- 사이트는 공개 저장소에 올라가므로 **회사 내부 데이터·기밀 표기는 절대 넣지 마세요.**

## 2. GitHub에 올리기 (브라우저만으로 가능)

1. GitHub 우측 상단 **+ → New repository**
2. 이름을 정확히 **`사용자명.github.io`** (전부 소문자)로, **Public** 선택 → **Create repository**
   - 무료 계정은 공개 저장소에서만 Pages가 동작합니다.
3. 저장소 화면에서 **Add file → Upload files** → 이 폴더 안의 **내용물 전체**를 끌어다 놓기 → **Commit changes**
   - `.nojekyll`처럼 점으로 시작하는 파일은 숨김 파일이라 안 보일 수 있습니다. 업로드 후 목록에 없으면 **Add file → Create new file**로 이름만 `.nojekyll`인 빈 파일을 만들어주세요.
4. **Settings → Pages** → Source에서 브랜치 **main**, 폴더 **/ (root)** → **Save**
5. 최대 10분 뒤 `https://사용자명.github.io` 에서 열리는지 확인

## 3. 도메인

oliverlee.me는 다른 사람이 쓰는 블로그 주소로 확인되어 사용하지 않습니다(2026-12). 주소는 `https://clarity31765.github.io`로 유지합니다.

## 4. 올린 뒤 확인

- [ ] `https://clarity31765.github.io` 와 `/ko/` 둘 다 열림
- [ ] 휴대폰에서 열어 경력·글 목록이 한 줄로 쌓이는지
- [ ] 없는 주소(`/abc`)에서 404 페이지가 뜨는지
- [ ] 중국에 있는 지인이나 헤드헌터에게 열리는지 한 번 확인 요청
- [ ] LinkedIn 연락처 정보 → 웹사이트에 `https://clarity31765.github.io` 추가

## 5. 글 추가하는 법

1. `notes/detection-limits.html`을 복사해 `notes/새-글-이름.html`로 저장
2. `<title>`, `description`, `canonical`, 본문을 교체
3. `index.html`의 `<ul class="posts">` 안에 `<li>` 하나를 복사해 날짜·제목·요약·링크 수정
4. `sitemap.xml`에 `<url>` 한 줄 추가
5. `python3 tools/make_writing.py .` 로 writing/ 페이지 다시 생성

## 6. 고쳐 쓰기

- 색을 바꾸려면 `assets/style.css` 맨 위 `:root`의 값만 바꾸면 전체에 반영됩니다. 강조색은 `--plasma`.
- 사이드바 스펙트럼 그림은 예시용 그래프(실제 측정 데이터 아님)이며, 페이지 캡션에도 그렇게 적혀 있습니다.
