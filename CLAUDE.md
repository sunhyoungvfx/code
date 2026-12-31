# CLAUDE.md — Luna · code

이 저장소는 Unreal FX 아티스트 Luna(한국의 AI & 3D 랩)의 크리에이티브 코딩 인터랙티브 웹 작품 모음입니다. 작업을 시작하기 전에 이 문서와 루트 `README.md`를 읽습니다. 설명과 응답은 한국어로 작성합니다.

## 공통 규칙

- 포트폴리오: https://sunhyoungvfx.github.io/ — 메뉴 `unreal / code / image`마다 저장소가 하나씩 있습니다. [unreal](https://github.com/sunhyoungvfx/unreal), [code](https://github.com/sunhyoungvfx/code), [image](https://github.com/sunhyoungvfx/image).
- 기본 테마는 한국의 문화유산과 자연유산입니다. 한지, 먹, 수묵에 한정하지 않으며 실사 자연 풍경, 식물 성장 등 다양한 표현을 사용할 수 있습니다. 모든 작품에 특정 소재를 억지로 붙이지 않습니다.
- 폴더와 파일 이름은 소문자 영문, 숫자, `-`(필요하면 `_`)만 씁니다. 작품 폴더는 `ccNN-<slug>` 형식이며, 번호는 두 자리(01, 02, …)로 기존 최대 번호 다음 번호를 씁니다. 공유된 링크가 깨지지 않도록 공개한 작품의 폴더 이름은 바꾸지 않습니다.
- README는 한국어로 쓰고 내부 링크는 상대 경로를 사용합니다. 날짜는 `YYYY-MM-DD (KST)`로 적습니다. 확인되지 않은 내용은 지어내지 말고 "미정" 또는 "기록 없음"으로 적습니다.
- 공개 저장소입니다. 다른 사람의 저작물인 참고 자료(이미지, 영상 등)는 올리지 않고 원작자와 원작 링크만 남깁니다. 후보 작업, 비밀 정보(토큰, 키, `.env`), 개인 정보, 용량이 큰 원본 파일도 올리지 않습니다.
- GitHub의 파일당 용량 제한은 100MB입니다. 이미지는 필요한 해상도로 JPG나 WebP를 써서 압축하고, 장당 2MB 이하를 권장합니다.
- 작품을 추가하면 루트 `README.md`의 작품 목록에 같은 형식으로 한 행을 추가합니다.
- 커밋 메시지는 짧은 영어 명령형으로 씁니다. 예: `Add cc04 moon pond`, `Fix cc01 description`.

## 폴더 구성

```text
ccNN-<slug>/
├── index.html     # 작품 전체
├── README.md
└── preview.jpg    # 선택, 세로 3:4 (예: 900×1200)
```

- `cc01-nakhwa/`는 첫 크리에이티브 코딩 작품 「낙화 한 줄」을 위해 예약된 폴더입니다. 이 작품은 포트폴리오 사이트의 code 페이지에도 첫 번째로 올라갑니다. 그다음 새 작품은 `cc02-<slug>/`부터 시작합니다.
- Claude가 낙화를 등록할 때는 아래 순서와 이 문서의 규칙을 따릅니다.
  1. 사용자가 Claude로 만든 원본 [`sunhyoungvfx/claude`의 `nakhwa/`](https://github.com/sunhyoungvfx/claude/tree/main/nakhwa) 파일을 `cc01-nakhwa/`에 복사합니다. `index.html`과 작품에 필요한 모든 자산을 포함하고, 이 문서의 README 형식에 맞춰 `cc01-nakhwa/README.md`를 작성합니다(제목: 낙화 한 줄, 만든 도구: Claude, 날짜: 2026-12-31, 라이브 링크: https://sunhyoungvfx.github.io/code/cc01-nakhwa/). 기존 README의 출처와 `poster.jpg`도 보존하고, 원본 라이브 주소 https://sunhyoungvfx.github.io/claude/nakhwa/를 함께 적습니다. 다른 비교용 버전은 사용하지 않습니다.
  2. 경로는 상대 경로로 맞추고, `cc01-nakhwa/index.html`에 favicon이 없으면 아래의 인라인 favicon을 추가합니다. 그 밖의 작품 코드는 바꾸지 않습니다. 선택 사항으로 세로 3:4 `preview.jpg`를 넣을 수 있습니다.
  3. 루트 `index.html` 갤러리와 루트 `README.md` 작품 목록의 **첫 번째 항목**으로 추가하고, 등록 예정 안내와 빈 목록 안내를 지웁니다.
  4. 기존 `sunhyoungvfx/claude`의 원본은 삭제하거나 이동하지 않습니다. 사용자가 그 원본을 수정하면 `cc01-nakhwa/`에도 반영합니다.
- 작품은 빌드 없이 실행되는 `index.html` 한 파일로 만드는 것을 우선합니다. WebGL2 또는 버전을 고정한 CDN의 Three.js를 import map으로 불러와도 됩니다. 꼭 필요한 자산만 같은 폴더의 `assets/`에 두고 라이선스를 README에 적습니다.
- GitHub Pages의 하위 경로에서 동작하도록 모든 경로는 상대 경로로 씁니다(`/assets/...` 같은 루트 절대 경로 금지).
- 모든 `index.html`에 인라인 SVG 등 favicon을 넣어 `/favicon.ico` 404 오류를 막습니다. 예:

```html
<link rel="icon" href="data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 32 32'%3E%3Cpath d='M22 4a13 13 0 1 0 6 22A13 13 0 0 1 22 4z' fill='%23262626'/%3E%3C/svg%3E">
```

## README 항목

```markdown
# 제목

- 한 줄 설명:
- 조작법: PC(마우스, 키보드) / 모바일(터치)
- 사용 기술: 예) WebGL2, Three.js r170
- 라이브 링크: [작품 보기](https://sunhyoungvfx.github.io/code/cc02-<slug>/)
- 만든 도구: 예) Claude, Grok
- 날짜: YYYY-MM-DD (KST)

---

[← 전체 작품 목록](../README.md)
```

참고한 작품이나 외부 자산이 있으면 원작자와 링크를 크레딧으로 추가합니다.

## 디자인과 성능

- 한 작품에 하나의 핵심 경험만 담고, 여백을 넉넉히 두며 UI는 최소한으로 만듭니다. 조작 안내는 짧고 읽기 쉽게 씁니다.
- 휴대폰에서도 실행되어야 합니다. viewport 메타 태그를 넣고 마우스와 터치(Pointer Events 등)를 모두 지원하며, 세로·가로 화면과 창 크기 변경에 대응합니다.
- 사용자가 요청하지 않으면 카메라, 마이크, 기울기 센서를 사용하지 않습니다.
- 렌더링 해상도는 `Math.min(window.devicePixelRatio, 2)`로 제한합니다(모바일이 무거우면 1.5 이하). 파티클 수와 연산량을 모바일 기준으로 조절합니다.
- `visibilitychange`에서 `document.hidden`이면 렌더링 루프를 멈추고, 다시 보이면 재개합니다. 재개할 때 큰 시간 차이로 시뮬레이션이 튀지 않도록 시간을 보정합니다.

## 배포

- 라이브 주소: `https://sunhyoungvfx.github.io/code/ccNN-<slug>/`
- GitHub Pages는 **main / (root)**에서 배포하도록 활성화되어 있습니다. 설정 위치는 저장소의 **Settings → Pages**입니다.
- 루트 `index.html`은 간단한 정적 갤러리입니다. 작품을 추가하면 `<!-- works -->` 아래에 항목을 추가합니다. 미리보기가 없으면 `img` 요소를 생략합니다.
- 첫 작품을 추가할 때 루트 `README.md`와 `index.html`의 빈 목록 안내를 지웁니다. 루트 `.nojekyll`은 유지합니다.

## 작업 끝나면

- [ ] 로컬 정적 서버(예: python3 -m http.server)로 열어 PC와 모바일 화면에서 조작을 확인했습니다.
- [ ] 브라우저 콘솔에 오류나 favicon 404가 없고, DPR 제한과 화면이 숨겨졌을 때의 일시 정지가 적용되어 있습니다.
- [ ] 작품 README.md의 필수 항목과 라이브 링크를 확인했습니다.
- [ ] 루트 index.html 갤러리를 갱신했습니다.
- [ ] 루트 `README.md`의 작품 목록을 갱신했습니다.
- [ ] `git status`와 `git diff`로 변경 내용을 확인했고, 참고 자료, 후보, 비밀 정보, 대용량 파일이 포함되지 않았습니다.
- [ ] 완성된 작업은 필요한 파일만 선택해 커밋하고 `main`에 푸시합니다. 사용자가 초안만 원하거나 다른 브랜치를 지정했다면 그 요청을 따릅니다.
- [ ] 푸시 전에 원격 `main`의 변경을 확인하고, 변경이 있으면 덮어쓰지 않고 통합합니다. 강제 푸시는 하지 않습니다. 직접 푸시할 수 없는 환경에서는 파일을 정리해 사용자에게 전달합니다.
