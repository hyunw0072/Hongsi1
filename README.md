# 홍실당 사주풀이 · 배포용 파일

## 파일 구조

```
hongsil/                      ← GitHub 저장소 이름 (주소가 https://아이디.github.io/hongsil/ 이 됨)
├─ index.html                 사주 프로그램 본체 (링크 미리보기 메타 태그 포함)
├─ og-image.png               링크 미리보기 썸네일 1200x630
├─ og-image.html              썸네일 원본 디자인 (수정용, 배포에 꼭 필요하진 않음)
├─ nuna2x.webp                홍연 일러스트
├─ blinkL.png, blinkR.png     눈 깜빡임 이미지
├─ vendor/
│  └─ astronomy.browser.min.js   절기 계산 라이브러리 (Astronomy Engine 2.1.19, MIT)
└─ .nojekyll                  GitHub Pages가 파일을 그대로 서비스하도록
```

## GitHub Pages 배포 순서

1. GitHub에서 **New repository** → 이름 `hongsil` → **Public** → Create.
2. 저장소 화면에서 **Add file → Upload files** → 이 폴더의 파일을 **폴더째** 끌어다 놓기 → **Commit changes**.
   (`vendor` 폴더도 꼭 같이 올리세요.)
3. **Settings → Pages** → Source: **Deploy from a branch**, Branch: **main** / **/(root)** → Save.
4. 1~2분 뒤 `https://아이디.github.io/hongsil/` 에서 열리는지 확인.
5. `index.html`을 열어 `YOUR-ID` 4곳(canonical, og:url, og:image, twitter:image)을 내 GitHub 아이디로 바꾸고 다시 Commit.
   - 미리보기 이미지는 **절대 주소**여야 카톡·SNS가 읽어요. 예: `https://hong123.github.io/hongsil/og-image.png`
6. 링크 미리보기 확인
   - 카카오톡: developers.kakao.com → 도구 → **공유 디버거**에 주소 입력 → 캐시 초기화
   - X(트위터)·페이스북도 같은 메타 태그를 읽어요. 페이스북은 Sharing Debugger에서 "다시 스크랩".

## Vercel로 올릴 때

vercel.com → **Add New → Project** → 이 폴더를 올린 GitHub 저장소 선택 → Framework: **Other** → Deploy.
주소가 `https://프로젝트명.vercel.app/` 로 바뀌므로 메타 태그의 `https://YOUR-ID.github.io/hongsil/` 부분을 그 주소로 바꾸세요.

## 아티팩트 버전과 달라진 점

- **"홍연에게 묻기" 채팅은 뺐어요.** Claude 아티팩트 안에서만 돌아가는 기능이라 외부 사이트에선 작동하지 않아요.
- **이미지 저장**은 브라우저 기본 다운로드로 바꿨고, 휴대폰에서는 **링크 공유** 버튼(시스템 공유창)이 추가로 떠요.
- **결과 문구 복사**에 사이트 주소가 같이 붙어요.
- 절기 계산 라이브러리를 CDN 대신 `vendor/`에 넣어 두어서 외부 서버 장애에 영향을 받지 않아요.

## 썸네일을 고치고 싶으면

`og-image.html`을 브라우저로 열고 문구를 고친 뒤, 1200x630 영역을 캡처해 `og-image.png`로 덮어쓰면 돼요.
