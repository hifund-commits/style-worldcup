# Security Policy

Style World Cup (16) is a single-file, client-side tournament app: one `index.html`
(plus 24 static WebP portraits) runs entirely in your browser. There is **no backend, no
account, no server-side storage and no analytics**. The page keeps only small settings and
score counters (gender/age filter, language, win counts) in your own browser's
`localStorage` / `sessionStorage` under the `swcpub_` key prefix, and sends nothing over the
network. This page explains which versions receive security fixes and how to report a
security problem privately.

## Supported Versions

| Version | Supported |
|---|---|
| Latest `main` (currently `v1.0`, the single artifact [`index.html`](index.html), served at <https://hifund-commits.github.io/style-worldcup/>) | Supported |
| Older snapshots / forks | Not supported |

Only the latest `main` version on <https://hifund-commits.github.io/style-worldcup/>
receives security fixes. Older copies are provided as-is and are not updated.

## Reporting a Vulnerability

**Please do not open a public GitHub issue for a security problem.** Report it privately by
email to **hello@ollalab.com**.

Please include:

- where you ran it (live GitHub Pages URL, the repository's `index.html`, or a copy);
- the browser and platform (name and version, e.g. "Chrome 131 on Windows 11" or "Safari on
  iOS 18");
- reproduction steps;
- what happened and, if you can, what you expected instead.

**Do not attach or paste real personal data** (real names, phone numbers, addresses,
photos of real people, credentials). Use synthetic examples only.

What to expect:

- **We aim to acknowledge reports as soon as possible.** No fixed turnaround time is
  guaranteed; this is an open-source project maintained by Olla Lab (hifund-commits).
- We will confirm the report, ask for clarification if needed, and tell you whether it is
  accepted as a fix or documented as a known limitation.
- Once a fix is ready, it is published on `main`. Please agree with us before any public
  disclosure.

## Scope and Honest Limitations

### In scope

- Anything that makes the page send data over the network or store data outside
  `localStorage` / `sessionStorage` (an unexpected external request, cookie, IndexedDB or
  service-worker use);
- script execution or injection through the UI, URL parameters, or the saved PNG report
  (for example HTML/script not staying plain text);
- defects in the "save report as PNG" feature that leak data beyond what is shown on screen;
- unexpected third-party assets or trackers in `index.html` or the PNG files.

### Out of scope

- Data stored locally by the browser's own `localStorage` / `sessionStorage` under the
  `swcpub_` prefix — it never leaves the device;
- your own browser extensions or modified copies of the page;
- the fictional character portraits themselves — all 24 are 100% original AI-generated
  fictional illustrations, not photographs of real people. Any resemblance to a real person
  is coincidental;
- social engineering or physical access to a device.
