# 논문 리더 — Claude 버전 소스 (0.3.0)

Claude 구독으로 동작하는 논문 리더의 소스 보관본이다. 기능 설명은 [저장소 README](../README.md#1-논문-리더-읽기)에 있다.

## 동작 조건

이 페이지는 **Claude의 아티팩트(웹 페이지)로 게시했을 때만** 동작한다. AI 호출, 파일 내려받기, 맥 앱 기능을 Claude가 제공하기 때문이다. GitHub Pages나 로컬 파일로 열면 화면만 뜬다. Claude 없이 쓰려면 `gh-pages` 브랜치의 API 키 버전을 쓴다.

## 게시할 때 필요한 것

- 파일: 이 폴더의 `index.html`, `*.min.js`, `katex.min.css`, `fonts/` (`licenses/`와 문서 파일은 동작에 필요 없다)
- 아티팩트 권한 선언: `sample`(이미지 입력 포함), `db`, `user`, `desktop`, `downloads`
- 맥 앱 권한: `index.html` 안의 선언대로 `full-access` (맥북 폴더 저장, Zotero 연결에 사용). 맥 앱으로 설치한 뒤 처음 쓸 때 허용을 묻는다.

## 자료가 저장되는 곳

- 논문, 대화, 메모, 카드, 보드, 프로젝트는 브라우저 저장소에, 맥 앱에서 폴더를 고르면 그 폴더에 저장된다. 이 저장소에는 올라가지 않는다.
- "전체 백업"으로 zip 하나로 내려받고 다시 가져올 수 있다.

## Zotero

- Zotero 10 이상의 로컬 API(`localhost:23119`)를 맥 앱에서 `curl`로 호출한다. 읽기는 허용 없이, 쓰기는 Zotero의 허용 창을 거친다.
- 쓰는 것은 논문 리더가 만든 노트와 형광펜뿐이며 `논문리더` 태그를 붙인다. 그 태그가 있는 자기 항목만 고치거나 지운다.
- 형광펜(주석) 쓰기는 Zotero 공식 문서에 없는 방식이다. Zotero 10.0.9에서 동작을 확인했고, 이후 버전에서 달라질 수 있다.

## 라이선스

`index.html`은 [MIT](../LICENSE). 함께 들어 있는 라이브러리와 글꼴은 [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) 참고.
