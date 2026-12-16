# html-pages

단일 HTML 파일을 올려서 링크로 공유하는 용도의 레포입니다. GitHub Pages로 배포됩니다.

- 공개 주소: https://yourffiesta.github.io/html-pages/
- 레포: https://github.com/yourffiesta/html-pages

## 새 HTML 올리는 법

페이지 하나당 폴더 하나를 만들고 그 안에 `index.html`을 넣습니다.

```
html-pages/
├── index.html          # 목록 페이지 (루트)
├── README.md
└── k1/
    └── index.html      # → https://yourffiesta.github.io/html-pages/k1/
```

1. 폴더를 만듭니다. 예: `새페이지이름/index.html`
2. 만든 파일(들)을 그 폴더에 넣고 커밋·푸시합니다.
   - HTML 파일 하나만 있으면 그 파일을 `index.html`로 이름을 바꿔 넣으면 됩니다.
   - 이미지가 필요한 HTML이면 이미지도 같은 폴더에 넣고 상대경로로 참조합니다.
3. 1~2분 뒤 `https://yourffiesta.github.io/html-pages/새페이지이름/` 로 접속합니다.
4. 루트 목록에도 추가하려면 루트 `index.html`의 목록에 한 줄을 더합니다. (필수는 아님 — 링크만 알면 바로 공유 가능)

## 수정하는 법

해당 폴더의 `index.html`을 고쳐서 커밋·푸시하면 자동으로 다시 배포됩니다.

## 주의

- 이 레포는 **public**입니다. private한 내용(개인정보, 내부 자료)이 들어간 HTML은 올리지 마세요. 링크를 몰라도 주소만 맞히면 누구나 볼 수 있습니다.
- 파일명이 `index.html`이 아니면 주소가 `.../파일명.html`이 됩니다. 예: 레포 루트에 `foo.html`을 넣으면 `https://yourffiesta.github.io/html-pages/foo.html`
