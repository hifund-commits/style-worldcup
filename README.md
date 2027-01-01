# Style World Cup (16) · 16강 스타일 월드컵

[![첫선 Verified Debut](https://cheotseon.com/expo/verified/entry-myb6b2g2-1s62r.svg)](https://cheotseon.com/expo/cert/CS-R1-E1582)

**Live demo:** <https://hifund-commits.github.io/style-worldcup/>

An interactive, 9-language A/B taste & style tournament. Twenty-nine **100% original
AI-generated characters** (watercolor 01–24, oil painting 25–29) make up the pool; every game draws **16 distinct cards
at random (Fisher–Yates shuffle)** and they face off in a 16 → 8 → 4 → final bracket, and
you pick your favorite in each pair. A one-page taste report and a champion ranking are
yours at the end. **Zero backend, MIT licensed.**

Preview: 29 fictional characters, 3:4 portraits — soft watercolor ones 01–24, impasto oil
paintings 25–29. Each tournament fields a random 16 of the 29-card pool — no duplicates in one
bracket.

## Languages

`KO · EN · ES · ZH · JA · AR (RTL) · FR · PT · VI`

The interface switches language on the page; Arabic flips the layout to right-to-left
automatically.

## Features

- Filters: gender, same-gender preference, age group
- **29-card pool → random 16-card draw (Fisher–Yates) every game** → 16 → 8 → 4 → final bracket tournament
- Reaction-time timer (seconds) — fast "unconscious" picks and the closest-match insight
- Win counters, champion ranking per filter, and a 29-character gallery
- One-page taste report, saved as a PNG image
- One-tap 9-language switch (Arabic RTL automatic)
- Single self-contained `index.html` + 29 static WebP portraits — no build step, no dependencies

## Privacy

- **100% original AI-generated fictional portraits** — no real-person photos are used or
  included anywhere in this repository.
- **Zero tracking**: no analytics, no cookies, no ads, no external requests.
- **Zero backend**: nothing is uploaded or collected. The app only reads and writes small
  counters and preferences in your own browser's `localStorage` / `sessionStorage`
  (key prefix `swcpub_`).
- See [`SECURITY.md`](SECURITY.md) for the security policy and private reporting.

## Character roster

| ID | Image | Look | Vibe |
|---|---|---|---|
| 01 | `char-01.webp` | Long waves · cream knit scarf | Warm · Classic |
| 02 | `char-02.webp` | Black bob · cream tailored jacket | Chic·Intellectual · Classic |
| 03 | `char-03.webp` | Low bun · rose-gold octagon glasses | Chic·Intellectual · Warm |
| 04 | `char-04.webp` | High ponytail · pink sporty hood | Bright energy · Casual |
| 05 | `char-05.webp` | Short pixie cut · round dark glasses | Chic·Intellectual · Casual |
| 06 | `char-06.webp` | Sleek bob · emerald blazer | Classic · Warm |
| 07 | `char-07.webp` | Ivory ball cap · loose hoodie | Casual · Bright energy |
| 08 | `char-08.webp` | See-through bangs · mint lounge cardigan | Warm · Casual |
| 09 | `char-09.webp` | Shoulder layers · navy stripe knit | Classic · Bright energy |
| 10 | `char-10.webp` | Brown curl half-up · yellow floral dress | Bright energy · Warm |
| 11 | `char-11.webp` | Rose-pink ombre · camel open cardigan | Bright energy · Chic·Intellectual |
| 12 | `char-12.webp` | Neat straight hair · clear-frame glasses | Chic·Intellectual · Classic |
| 13 | `char-13.webp` | Blush-pink silk hijab · embroidered blouse | Warm · Classic |
| 14 | `char-14.webp` | Natural curls · denim jacket | Casual · Bright energy |
| 15 | `char-15.webp` | Box-braid updo · camel trench | Classic · Chic·Intellectual |
| 16 | `char-16.webp` | Golden blonde · olive knit | Chic·Intellectual · Casual |
| 17 | `char-17.webp` | Layered wolf cut · mustard knit vest | Bright energy · Casual |
| 18 | `char-18.webp` | Jasmine low braid · terracotta tunic | Warm · Classic |
| 19 | `char-19.webp` | Voluminous dark curls · sage wrap blouse | Warm · Bright energy |
| 20 | `char-20.webp` | Lavender chiffon hijab · cream wool coat | Classic · Chic·Intellectual |
| 21 | `char-21.webp` | Short tapered natural hair · ivory turtleneck | Chic·Intellectual · Casual |
| 22 | `char-22.webp` | Strawberry-blonde loose braid · slate-blue cashmere | Chic·Intellectual · Classic |
| 23 | `char-23.webp` | Airy wavy shoulder hair · coral cotton blouse | Bright energy · Warm |
| 24 | `char-24.webp` | Silver-streaked bob · charcoal blazer & cream scarf | Classic · Chic·Intellectual |
| 25 | `char-25.webp` | Long dark waves · black & oatmeal striped knit | Warm · Casual |
| 26 | `char-26.webp` | Black turtleneck · gold hoop earrings | Chic·Intellectual · Classic |
| 27 | `char-27.webp` | Blonde waves · light denim jacket | Bright energy · Casual |
| 28 | `char-28.webp` | Long black hair, sheer bangs · gray crewneck | Warm · Chic·Intellectual |
| 29 | `char-29.webp` | Sunglasses on head · chocolate linen jacket | Chic·Intellectual · Casual |

All portraits: 864×1152 (3:4), no text, no logos, no watermarks (WebP, quality 92).
01–24 are soft watercolor illustrations; 25–29 are impasto oil paintings added on 2027-01-01.

## How the draw works

Every new tournament shuffles a copy of the full 29-card pool with Fisher–Yates and takes
the first 16, so each game fields a different, duplicate-free 16-card bracket. "Play Again"
draws a fresh bracket. Pool hint and gallery labels ("29 cards · random 16") are localized in
all 9 languages.

## Files

| File | Description |
|---|---|
| `index.html` | The whole app — 9 languages, single file, no dependencies |
| `char-01.webp` ~ `char-29.webp` | 29 fictional character portraits (864×1152, WebP) |
| `SECURITY.md` | Security policy (zero backend, client-side storage only) |
| `LICENSE` | MIT |

## Run locally

Download or clone the repository and open `index.html` in any modern browser. That's it —
there is nothing to install or build.

```bash
git clone https://github.com/hifund-commits/style-worldcup.git
cd style-worldcup
# open index.html in your browser
```

## Portrait Submissions & Contact

Want to join a future bracket? Email a photo of **yourself** to **hello@ollalab.com**, and we
may transform it into an AI watercolor character for Style World Cup. Four simple rules
apply to every submission:

- **Free, non-exclusive display license — Style World Cup only.** We reply by email first,
  and only after you confirm (opt in) do you grant Olla Lab a **free, non-exclusive license**
  to transform your photo into an AI illustration and display that artwork inside Style
  World Cup. Nothing beyond that is licensed.
- **Yourself, 18 or over.** Only photos of **yourself as an adult (18+)** can be submitted;
  third-party photos are not accepted.
- **Original deleted within 7 days; removal on request.** The original photo is
  **permanently deleted within 7 days** after conversion, and you can ask for your character
  to be removed at any time.
- **No external AI training, no selling.** Your photo is **not sold** and **not used to train
  external AI models**.

Bugs, feature requests, removal requests and any other questions are welcome anytime at
**hello@ollalab.com**.

## 한국어 요약

29명의 **100% 창작 AI 가상 캐릭터**(수채화 01~24 + 유채화 25~29, 실존 인물 사진 없음)로 즐기는 9개 언어 지원
16강 스타일 월드컵입니다. 매 게임 29장 풀에서 **Fisher–Yates 셔플로 16장을 무작위 추첨**해
서로 다른 16명이 16강→8강→4강→결승을 치릅니다(한 대진 안 중복 없음). 서버·백엔드가 없고,
어떤 추적·분석 도구도 쓰지 않으며, 기록은 브라우저의 `localStorage` / `sessionStorage`
(`swcpub_` 접두사)에만 저장됩니다.

- 라이브: <https://hifund-commits.github.io/style-worldcup/>
- 언어: KO · EN · ES · ZH · JA · AR(RTL) · FR · PT · VI
- 기능: 성별·연령·동성 선호 필터, 29장 풀에서 무작위 16장 추첨, 16강→8강→4강→결승 무작위 대진,
  반응 속도 타이머, 누적 승수·우승 랭킹, 29장 갤러리, 한 장 취향 리포트(PNG 저장)
- 이미지: 모두 텍스트 프롬프트만으로 새로 생성한 가상 캐릭터 초상화(864×1152, WebP), 실존 인물·기존
  사진·로그·워터마크 없음
- 라이선스: MIT

## 캐릭터 참여 · 문의

본인의 가장 멋진 사진을 **hello@ollalab.com**으로 보내 주시면, AI 수채화 캐릭터로 변환해
월드컵 후보 등록을 검토해 드립니다. 모든 제출에는 아래 네 가지 원칙이 적용됩니다.

- **무상·비독점 게시 이용 허락 (Style World Cup 한정)** — 사진을 받으면 먼저 확인 메일을
  보내고, 회신으로 동의(opt-in)해 주신 경우에만 Style World Cup 안에서 AI 일러스트로
  변환·게시하는 **무상·비독점 이용 허락**을 받습니다. 그 밖의 용도로는 이용하지 않습니다.
- **본인·성인 확인** — 만 18세 이상 **본인 사진만** 제출할 수 있으며, 제3자 사진은 받지
  않습니다.
- **원본 즉시 파기 + 삭제 요청 보장** — 변환 후 원본 사진은 **7일 이내 영구 삭제**하며,
  요청하시면 언제든 해당 **캐릭터를 내려 드립니다**.
- **외부 AI 학습·판매 미사용** — 보내 주신 사진은 판매하지 않으며 외부 AI 학습에도 쓰지
  않습니다.

오류 제보, 기능 요청, 삭제 요청 및 기타 문의는 언제든지 **hello@ollalab.com**으로 보내
주세요.

## License & Credits

MIT © 2026 **Olla Lab** ([ollalab.com](https://ollalab.com)) · GitHub
[`@hifund-commits`](https://github.com/hifund-commits)

Built by Olla Lab. Portraits were generated as original AI illustrations; the app is
provided as-is under the MIT License (see [`LICENSE`](LICENSE)).
