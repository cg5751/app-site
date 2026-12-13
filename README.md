# app-site

모든 앱의 개인정보 처리방침과 지원(문의) 페이지를 모아 GitHub Pages 하나로 공개하는 곳. 앱스토어는 앱마다 개인정보 처리방침 주소와 지원 주소를 요구한다.

- 저장소: `cg5751/app-site` (공개). 주소: https://cg5751.github.io/app-site/
- 주소 형태: `/<앱 폴더 이름>/privacy/`, `/<앱 폴더 이름>/support/` (앱 폴더 이름 = `_apps\<이름>`. 앱스토어 이름이 바뀌어도 주소는 그대로)
- 모양은 `assets/site.css` 하나를 같이 쓴다. 웹 폰트·스크립트·분석 도구를 넣지 않는다(처리방침에 "쿠키·스크립트·분석 없음"이라고 적었다).
- 연락처는 스튜디오 메일 gogstudio210327@gmail.com (닌자캣 페이지와 같음).
- 게임(닌자캣) 페이지는 따로 `cg5751/gog-studio` 저장소에 있다.

## 앱

| 앱 | 지원 | 개인정보 처리방침 |
|---|---|---|
| Bubbly: Sourdough Starter Log (`sourdough`) | https://cg5751.github.io/app-site/sourdough/support/ | https://cg5751.github.io/app-site/sourdough/privacy/ |

## 새 앱을 더할 때

1. `<이름>/privacy/index.html`, `<이름>/support/index.html`을 Bubbly 것을 본떠 만든다. 처리방침은 그 앱이 실제로 하는 일(저장하는 것, 연결하는 곳)만 사실대로 쓴다.
2. 맨 위 `index.html` 목록과 이 표에 더한다.
3. 앱 안 링크(결제 화면·설정)와 앱스토어 커넥트의 개인정보 처리방침·지원 주소에 넣는다.
