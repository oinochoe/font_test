# font_test
 1.58 / 1.60 / 1.64MB |
다국어(KR / JP / CN / TW / AR / TH / LATIN·Cyrillic) 사이트에 쓸 웹 폰트를 **포맷·용량·서브셋 방식별로 비교**하기 위한 테스트 저장소.
 8,434 |
- 기본 폰트: **Noto Sans** (언어별 분리) + **Roboto** (숫자/영문)
- font-weight 기준: Light `300` / Regular `400` / Medium `500` / Bold `700`
- 각 페이지의 `@font-face` 선언은 devtools에서 확인
 있음 |
## 버전 한눈에 보기
 있음 |
| 폴더 | 포맷 | 용량 | 굵기 | 특징 | 테스트 페이지 |
| --- | --- | --- | --- | --- | --- |
| `font/` | ttf / otf / eot / woff / woff2 | 약 90MB | 폰트별 상이 | 2020년 초기 실험. 세리프·장식체 | `index_cd.html` |
| `font360/` | woff2 (360개 조각) | 9.3MB | 400 | Google Fonts의 **Noto Sans KR**을 `unicode-range` 단위로 쪼갠 조각 | (페이지 없음) |
| `font_v2/` | woff2 + woff + ttf/otf | 108MB | 300·400·500·700 | **웹 폰트 경량화(서브셋) 버전**. woff2 → woff → ttf 순 fallback | `index_web.html`, `index_local.html`, `index_cdn.html` |
| `font_v3/` | ttf / otf (+ JP만 woff2) | 105MB | 300·400·500·700 | **원본(풀 글리프) 데스크톱 폰트 버전**. 서브셋 없음 → 가장 무거움. JP(2.004)는 woff2 변환본 추가 | `index_ttf.html`, `index3.html`, `index_local.html`(JP 2.004) |
| `font_cjk/` | woff2 + otf | 90MB | 400·500·700 | **Noto Sans CJK JP** (공식 noto-cjk `Sans2.004`). 일본어 이체자·기호까지 전부 포함. **일본어 서브셋(`_sub`, 굵기당 ≈1.6MB) 추가** | `index_local.html` (CDN 버전: `index_cdn.html`) |
 전각 너비 |
## 버전별 상세
 없음 |
### `font/` — 초기 세리프/장식체 테스트 (2020)
- 신문 스타일 레이아웃 테스트용. Noto Serif SC/TC, Source Han SC/TC, Spectral, Cormorant, Adelon, JSLikhit, tbm 등.
- font squirrel로 eot / woff / woff2 변환.
- `new_*.ttf`, `newstrong*.ttf`, `newenwnew.ttf`는 임시 테스트 파일.

### `font360/` — Google Fonts 분할 다운로드
- `font.css`(Google Fonts가 내려주는 Noto Sans KR CSS, `@font-face` 360개)를 `index.js`(axios)로 받은 결과물 `font1~360.woff2`.
- 조각당 약 20~40KB. 브라우저는 화면에 나온 글자의 조각만 받으므로 **실제 전송량이 가장 작음**.

### `font_v2/` — 웹 폰트 경량화 버전 (기준 버전)
- 언어별 **서브셋** 폰트를 woff2 / woff / ttf(otf) 3종으로 제공.
- 굵기 1개당 용량 (woff2 기준)
  - TW ≈ 2.8MB, JP ≈ 1.7MB, CN ≈ 1.4MB, KR ≈ 1.0MB
  - LATIN(Noto Sans, Latin·Cyrillic·Greek) ≈ 180KB, Roboto ≈ 65KB, AR ≈ 55KB, TH ≈ 27KB
- RU / TR은 Regular만 있음 (`notosans_ru_regular`, `notosans_tr_regular`).
- 페이지별 차이
  - `index_web.html`: Light 포함 4굵기, 전체 용량 합계 메모
  - `index_local.html`: **직접 서빙 기준 최신**. Regular·Medium·Bold 3굵기, 흰 배경
  - `index_cdn.html`: `index_local` + **KR만 Google Fonts CDN**(`Noto Sans KR 400;500;700`)으로 교체, 로컬 `customKR` 선언은 주석 처리

### `font_v3/` — TTF/OTF 원본 버전
- 서브셋하지 않은 원본 폰트. 웹 포맷(woff/woff2)은 JP Regular·Medium·Bold의 woff2만 있음 (2.004, 굵기당 ≈ 2.3MB).
- 굵기 1개당 용량: CN ≈ 8MB, JP ≈ 5.7MB(ttf), TW ≈ 5.5MB, KR ≈ 4.7MB, LATIN ≈ 490KB, AR ≈ 159KB, TH ≈ 46KB
- 페이지 문구 기준 합계: 3굵기 약 71MB(`index_ttf.html`), 4굵기 약 95MB(`index3.html`)
  - `index3.html`은 `index_ttf.html`을 다시 스타일링한 버전 (배경색, 글자 크기 등)
- 글리프 커버리지 비교용이며 실서비스용으로는 부적합.

### `font_cjk/` — Noto Sans CJK JP (일본어용)
- 출처: https://github.com/notofonts/noto-cjk `Sans2.004` 태그의 `Sans/OTF/Japanese/NotoSansCJKjp-{Regular,Medium,Bold}.otf`, woff2는 직접 변환.
- 굵기 1개당: otf ≈ 16.5MB, woff2 ≈ 11.5MB (`font_v2`의 Noto Sans JP woff2 ≈ 1.7MB의 약 7배)
- **`notosans_cjk_jp_sub_{regular,medium,bold}.woff2`** — CJK JP 원본을 일본어 글자만 남기고 자른 버전 (1.58 / 1.60 / 1.64MB)
  - 글자 범위 8,434자 (`jp_subset_unicodes.txt`): Noto Sans JP 1.004 글자 + Shift_JIS(Windows-31J, NEC·IBM 확장 포함) 전체 + 기호(①, ㈱, ㊤, ㍉, ★, →, 전각 영숫자 등) + 인명 이체자(髙 𠮷 鷗 瀨 𩸽 﨑 등)
  - OpenType 기능은 `palt, vert, vrt2, vkna, halt, vhal, kern, ccmp, liga`만 유지. **`locl`은 제외** (한국어·중국어용 대체 글리프 약 1.5MB를 끌고 와서 `lang="ja"`에서는 쓰이지 않음)
  - CFF 외곽선과 힌팅은 그대로 둠 → `lang="ja"`에서 원본 CJK JP와 **10~24px, 400·500·700 모두 픽셀 단위로 동일**
  - 생성 명령: `pyftsubset NotoSansCJKjp-Regular.otf --unicodes-file=jp_subset_unicodes.txt --layout-features=palt,vert,vrt2,vkna,halt,vhal,kern,ccmp,liga --flavor=woff2`
## 일본어(JP) 폰트 비교

| | Noto Sans JP 1.004 (`font_v2`) | Noto Sans JP 2.004 (`font_v3`) | Noto Sans CJK JP 2.004 (`font_cjk`) | CJK JP 서브셋 (`font_cjk/_sub`) |
| --- | --- | --- | --- | --- |
| woff2 용량 (Regular / Medium / Bold) | 1.70 / 1.72 / 1.77MB | 2.28 / 2.31 / 2.33MB | 11.44 / 11.72 / 12.14MB | **1.58 / 1.60 / 1.64MB** |
| 지원 글자 수 | 6,992 | 16,732 | 44,810 | 8,434 |
| 髙 𠮷 瀨 鷗 𩸽 (인명 이체자) | 없음 → 시스템 폰트로 대체 | 있음 | 있음 | 있음 |
| ① ㈱ ㊤ ㍉ (기호) | 없음 | 있음 | 있음 | 있음 |
| ★ ☆ → ※ ≠ ∞ (Shift_JIS 기호) | 없음 | 있음 | 있음 | 있음 |
| 「」『』 괄호 | 좁게 붙어 보임 | 전각 너비 | 전각 너비 | 전각 너비 |
| 한글 / 간체자 | 없음 | 없음 | 있음 | 없음 |
| 외곽선 | CFF | **TrueType** (glyf·힌팅) | CFF | CFF (원본 그대로) |
| 작은 글자·굵은 글자 렌더링 | CJK와 다름 (1.x 디자인) | **CJK와 다름** (TrueType 힌팅) | 기준 | **CJK와 픽셀 동일** |

- **실서비스 static font.css의 `customJP`** (`static.pearlcdn.com/asset/static/global/font/web/notosans_regular_jp.woff2`, 1.56MB)
  - `font_v2`와 같은 1.004지만 6,856자로 더 적음. 반각 가타카나(ｱ ｢ ｣), 전각 ～ － ＂, 﨑 塚 같은 호환 한자, ㇰ 같은 작은 가나가 빠져 있음
  - **Regular 1굵기만 선언** → Medium·Bold는 브라우저가 가짜 굵게(faux bold)로 그림
  - `index_local.html`에서 CDN 주소를 그대로 불러와 비교 (파일은 저장소에 넣지 않음)
- 2.004는 글자 범위는 CJK와 같지만 **외곽선이 TrueType이라 12~16px·Bold에서 글자 밀도(획 두께·간격) 표현이 CJK와 다름**. 큰 글자에서만 비슷함.
- **CJK JP 서브셋이 CJK와 똑같이 보이면서 1.004보다도 작음** → 일본어 실서비스 교체 후보. CJK JP에만 있는 나머지 글자는 대부분 한글·중국어 한자.
- 1.004 → 2.004 차이는 굵기당 약 +0.6MB.
- 테스트 페이지
  - `index_local.html`: 다섯 폰트를 나란히 비교 (`customJP` / `customJPSTATIC`(실서비스 CDN) / `customJP2` / `customJPCJK` / `customJPSUB`, 박스마다 `lang="ja"`). 긴 안내문·괄호·가나·인명 이체자·기호 문장으로 테스트, 제목 옆에 굵기별 용량 표시
  - `index_cdn.html`: CJK JP를 jsDelivr로 공식 저장소 otf 사용 (`cdn.jsdelivr.net/gh/notofonts/noto-cjk@Sans2.004/...`, 전송 시 압축되어 굵기당 약 11.5MB)

## 통합 이력 (파일 내용 기준)

| 삭제한 것 | 이유 | 영향 |
| --- | --- | --- |
| `font_v5/` 전체 | `font_v2/`와 102개 파일 모두 바이트 단위로 동일 | (당시 `index4.html` 경로를 `font_v2`로 변경) |
| `font_v4/` 전체 | 24개 파일 모두 `font_v2`·`font_v3`에 동일 파일 존재, 참조 페이지 없음 | 없음 |
| `font/jslik.*` | `JSLikhit-Normal.*`의 예전 변환본 (otf는 동일), 참조 없음 | 없음 |
| `font/adelon.*` | `Adelon-Regular.*` 이전 버전, 참조 없음 | 없음 |
| `font/new_new_font_bold.ttf` | `new_bold.ttf`와 동일 | `index_cd.html`의 해당 `@font-face`가 `new_bold.ttf`를 참조 |
| `index2.html`, `index4.html` | `index_local`과 폰트 구성이 같고 스타일만 다른 이전 버전 | 없음 |

## 페이지 이름 변경

| 현재 | 이전 |
| --- | --- |
| `index_cd.html` | `index.html` |
| `index_local.html` | `index2-1.html` |
| `index_cdn.html` | `index2-2.html` |

- `index_cd.html`의 깨진 경로(Adelon, Spectral 대소문자, 없는 sourcehan eot 참조)는 수정 완료.
- `font/notoserif_tc.woff`, `.woff2`, `.eot`는 1~2KB로 사실상 깨진 파일이라 참고만 할 것.

## 용량 관련 메모 (페이지 본문에서 발췌)

- Latin·Cyrillic 포함 Noto Sans는 기존 russia(32KB)·turkey(22KB) 폰트보다 Regular 기준 약 6배 무거움.
  - Regular + Medium + Bold + Roboto 3종 합산 시 러시아 페이지 폰트가 32KB → **약 739KB (≈23배)**.
- TW가 가장 무거움: 기존 16MB → 서브셋 woff2 3굵기 약 9MB + Roboto.
- `index_web.html` 상단 합계(약 17.6MB)의 KR 192KB 수치는 현재 `font_v2` KR woff2(≈1MB)와 다름. 작성 시점 기준 값으로 보임.

# CopyRight

-   기본적으로 web font는 font squirrel을 통해서 추출
-   KR
    -   https://github.com/oinochoe/noto-sans-korean-webfont
-   LATIN
    -   https://github.com/oinochoe/noto-latin
-   JP
    -   https://github.com/oinochoe/webfonts-noto-sans-jp
-   SC, TC
    -   https://github.com/oinochoe/webfont-noto
