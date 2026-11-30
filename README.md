# font_test

다국어(KR / JP / CN / TW / AR / TH / LATIN·Cyrillic) 사이트에 쓸 웹 폰트를 **포맷·용량·서브셋 방식별로 비교**하기 위한 테스트 저장소.

- 기본 폰트: **Noto Sans** (언어별 분리) + **Roboto** (숫자/영문)
- font-weight 기준: Light `300` / Regular `400` / Medium `500` / Bold `700`
- 각 페이지의 `@font-face` 선언은 devtools에서 확인

## 버전 한눈에 보기

| 폴더 | 포맷 | 용량 | 굵기 | 특징 | 테스트 페이지 |
| --- | --- | --- | --- | --- | --- |
| `font/` | ttf / otf / eot / woff / woff2 | 약 90MB | 폰트별 상이 | 2020년 초기 실험. 세리프·장식체 | `index.html` |
| `font360/` | woff2 (360개 조각) | 9.3MB | 400 | Google Fonts의 **Noto Sans KR**을 `unicode-range` 단위로 쪼갠 조각 | (페이지 없음) |
| `font_v2/` | woff2 + woff + ttf/otf | 108MB | 300·400·500·700 | **웹 폰트 경량화(서브셋) 버전**. woff2 → woff → ttf 순 fallback | `index_web.html`, `index2.html`, `index2-1.html`, `index2-2.html`, `index4.html` |
| `font_v3/` | ttf / otf 만 | 98MB | 300·400·500·700 | **원본(풀 글리프) 데스크톱 폰트 버전**. 서브셋 없음 → 가장 무거움 | `index_ttf.html`, `index3.html` |

## 버전별 상세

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
  - `index2.html`: Regular·Medium·Bold 3굵기, 검정 배경
  - `index2-1.html`: `index2`와 같은 구성, 흰 배경 + 색상 변경
  - `index2-2.html`: `index2-1` + **KR만 Google Fonts CDN**(`Noto Sans KR 400;500;700`)으로 교체, 로컬 `customKR` 선언은 주석 처리
  - `index4.html`: `index2`와 같은 구성 + "KR 각 1MB 짜리 woff2로 개선" 메모

### `font_v3/` — TTF/OTF 원본 버전
- 서브셋하지 않은 원본 폰트. 웹 포맷(woff/woff2) 없음.
- 굵기 1개당 용량: CN ≈ 8MB, JP ≈ 5.7MB(ttf), TW ≈ 5.5MB, KR ≈ 4.7MB, LATIN ≈ 490KB, AR ≈ 159KB, TH ≈ 46KB
- 페이지 문구 기준 합계: 3굵기 약 71MB(`index_ttf.html`), 4굵기 약 95MB(`index3.html`)
  - `index3.html`은 `index_ttf.html`을 다시 스타일링한 버전 (배경색, 글자 크기 등)
- 글리프 커버리지 비교용이며 실서비스용으로는 부적합.

## 통합 이력 (파일 내용 기준)

| 삭제한 것 | 이유 | 영향 |
| --- | --- | --- |
| `font_v5/` 전체 | `font_v2/`와 102개 파일 모두 바이트 단위로 동일 | `index4.html` 경로를 `font_v2`로 변경 |
| `font_v4/` 전체 | 24개 파일 모두 `font_v2`·`font_v3`에 동일 파일 존재, 참조 페이지 없음 | 없음 |
| `font/jslik.*` | `JSLikhit-Normal.*`의 예전 변환본 (otf는 동일), 참조 없음 | 없음 |
| `font/adelon.*` | `Adelon-Regular.*` 이전 버전, 참조 없음 | 없음 |
| `font/new_new_font_bold.ttf` | `new_bold.ttf`와 동일 | `index.html`의 해당 `@font-face`가 `new_bold.ttf`를 참조 |

## 알려진 문제 (`index.html`, 통합 이전부터 있던 것)

- `font/Adelon-Regular.ttf` 참조 → 실제 파일명은 `AdelonRegular.ttf`
- `font/spectral-medium.ttf` 참조 → 실제 파일명은 `Spectral-Medium.ttf` (Windows에선 되지만 대소문자 구분 서버에선 404)
- `font/sourcehan_sc.eot`, `font/sourcehan_tc.eot` 참조 → 파일 없음
- `font/notoserif_tc.woff`, `.woff2`, `.eot`는 1~2KB로 사실상 깨진 파일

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
