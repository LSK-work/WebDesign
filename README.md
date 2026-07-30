# 웹디자인 포트폴리오 사이트

이미지 중심의 웹디자인 포트폴리오입니다. 코드/설치 없이 `index.html` 파일 하나만으로 동작합니다.

## 1. 내 작업물로 교체하기

`index.html`을 텍스트 편집기(메모장, VS Code 등)로 열고 아래 부분을 찾아 수정하세요.

### 프로젝트 이미지 넣기
각 프로젝트 카드에는 아래처럼 되어 있는 부분이 있습니다.

```html
<div class="shot">
  <span class="placeholder-tag">이미지를 이 영역에 교체하세요 · 1600×1000</span>
</div>
```

이 부분을 아래처럼 실제 이미지 태그로 바꾸면 됩니다.

```html
<div class="shot">
  <img src="images/project-01.jpg" alt="그린테이블 파머스마켓 웹사이트 스크린샷"
       style="width:100%;height:100%;object-fit:cover;">
</div>
```

1. `index.html`과 같은 위치에 `images` 폴더를 만들고 프로젝트 스크린샷을 넣으세요. (권장 비율: 16:10, 최소 가로 1200px)
2. 카드마다 프로젝트명, 태그, 컬러 스와치(`.swatches` 안의 `background` 값)도 실제 작업물에 맞게 바꿔주세요.
3. 프로젝트 카드는 `<article class="card">...</article>` 블록을 통째로 복사/붙여넣기 하면 개수를 늘릴 수 있습니다.

### 텍스트 수정
- 이름/타이틀: `<a href="#" class="logo">` 와 `<h1>` 부분
- 소개 문구: `.hero-sub`, `about` 섹션 안의 `<p>`
- 연락처: `mailto:hello@example.com` 을 본인 이메일로, Instagram/Behance/LinkedIn 링크를 실제 주소로 교체

## 2. 무료로 배포하기 (택 1)

### 방법 A — GitHub Pages (추천, 안정적)
1. github.com 에서 새 저장소(repository) 생성
2. `index.html`, `README.md`, `images` 폴더를 업로드
3. 저장소 **Settings → Pages** 에서 Branch를 `main`으로 설정 후 저장
4. 몇 분 후 `https://내아이디.github.io/저장소이름` 주소로 접속 가능

### 방법 B — Netlify Drop (가장 빠름, 가입 후 드래그 앤 드롭)
1. app.netlify.com/drop 접속
2. `index.html`이 들어있는 폴더 전체를 페이지에 드래그
3. 즉시 `https://무작위이름.netlify.app` 주소 생성 (나중에 이름 변경 가능)

### 방법 C — Vercel
1. vercel.com 가입 후 New Project
2. 폴더를 업로드하거나 GitHub 저장소 연결
3. 자동 배포 후 `https://프로젝트명.vercel.app` 주소 제공

세 서비스 모두 개인 포트폴리오 용도로는 완전 무료입니다.

## 3. 커스텀 도메인 연결 (선택)
GitHub Pages, Netlify, Vercel 모두 무료 요금제에서 본인 소유의 도메인(예: yujinkim.com)을 연결할 수 있습니다.
각 서비스의 "Custom domain" 설정 메뉴에서 안내를 따라 도메인 등록업체(가비아, Route53 등)의 DNS 설정을 변경하면 됩니다.
