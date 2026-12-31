# Style World Cup (16) · 16강 스타일 월드컵

**Live demo:** <https://hifund-commits.github.io/style-worldcup/>

An interactive, 9-language A/B taste & style tournament. Sixteen **100% original
AI-generated watercolor characters** face off in a random 16 → 8 → 4 → final bracket, and
you pick your favorite in each pair. A one-page taste report and a champion ranking are
yours at the end. **Zero backend, MIT licensed.**

Preview: 16 fictional characters, 3:4 watercolor portraits, soft cream→blush gradient
backgrounds.

## Languages

`KO · EN · ES · ZH · JA · AR (RTL) · FR · PT · VI`

The interface switches language on the page; Arabic flips the layout to right-to-left
automatically.

## Features

- Filters: gender, same-gender preference, age group
- 16 → 8 → 4 → final random bracket tournament
- Reaction-time timer (seconds) — fast "unconscious" picks and the closest-match insight
- Win counters, champion ranking per filter, and a 16-character gallery
- One-page taste report, saved as a PNG image
- One-tap 9-language switch (Arabic RTL automatic)
- Single self-contained `index.html` + 16 static PNGs — no build step, no dependencies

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
| 01 | `char-01.png` | Long waves · cream knit scarf | Warm · Classic |
| 02 | `char-02.png` | Black bob · cream tailored jacket | Chic·Intellectual · Classic |
| 03 | `char-03.png` | Low bun · rose-gold octagon glasses | Chic·Intellectual · Warm |
| 04 | `char-04.png` | High ponytail · pink sporty hood | Bright energy · Casual |
| 05 | `char-05.png` | Short pixie cut · round dark glasses | Chic·Intellectual · Casual |
| 06 | `char-06.png` | Long straight hair · pearl-button tweed jacket | Classic · Warm |
| 07 | `char-07.png` | Ivory ball cap · loose hoodie | Casual · Bright energy |
| 08 | `char-08.png` | See-through bangs · mint lounge cardigan | Warm · Casual |
| 09 | `char-09.png` | Shoulder layers · navy stripe knit | Classic · Bright energy |
| 10 | `char-10.png` | Brown curl half-up · yellow floral dress | Bright energy · Warm |
| 11 | `char-11.png` | Rose-pink ombre · camel open cardigan | Bright energy · Chic·Intellectual |
| 12 | `char-12.png` | Neat straight hair · clear-frame glasses | Chic·Intellectual · Classic |
| 13 | `char-13.png` | Long black hair · blush-pink embroidered blouse | Warm · Classic |
| 14 | `char-14.png` | Short auburn waves · denim jacket | Casual · Bright energy |
| 15 | `char-15.png` | Side part · camel trench collar | Classic · Chic·Intellectual |
| 16 | `char-16.png` | Golden blonde · olive knit | Chic·Intellectual · Casual |

All portraits: 864×1152 (3:4), no text, no logos, no watermarks.

## Files

| File | Description |
|---|---|
| `index.html` | The whole app — 9 languages, single file, no dependencies |
| `char-01.png` ~ `char-16.png` | 16 fictional character portraits (864×1152) |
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

## 한국어 요약

16명의 **100% 창작 AI 가상 캐릭터**(수채화풍, 실존 인물 사진 없음)로 즐기는 9개 언어 지원
16강 스타일 월드컵입니다. 서버·백엔드가 없고, 어떤 추적·분석 도구도 쓰지 않으며, 기록은
브라우저의 `localStorage` / `sessionStorage`(`swcpub_` 접두사)에만 저장됩니다.

- 라이브: <https://hifund-commits.github.io/style-worldcup/>
- 언어: KO · EN · ES · ZH · JA · AR(RTL) · FR · PT · VI
- 기능: 성별·연령·동성애 필터, 16강→8강→4강→결승 무작위 대진, 반응 속도 타이머,
  누적 승수·우승 랭킹, 16장 갤러리, 한 장 취향 리포트(PNG 저장)
- 이미지: 모두 텍스트 프롬프트만으로 새로 생성한 가상 캐릭터 초상화(864×1152), 실존 인물·기존
  사진·로그·워터마크 없음
- 라이선스: MIT

## License & Credits

MIT © 2026 **Olla Lab** ([ollalab.com](https://ollalab.com)) · GitHub
[`@hifund-commits`](https://github.com/hifund-commits)

Built by Olla Lab. Portraits were generated as original AI illustrations; the app is
provided as-is under the MIT License (see [`LICENSE`](LICENSE)).
