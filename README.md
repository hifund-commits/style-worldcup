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
| 13 | `char-13.png` | Blush-pink silk hijab · embroidered blouse | Warm · Classic |
| 14 | `char-14.png` | Natural curls · denim jacket | Casual · Bright energy |
| 15 | `char-15.png` | Box-braid updo · camel trench | Classic · Chic·Intellectual |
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
