# Handoff – Law app prototype

**Version:** v10 · 4 December 2026 · **Branch:** `main` (one branch per exam: see README)

## 1. What you are getting

A single-file, mobile-first clickable prototype (`index.html`, ~180 KB) of the e-service for professional exams at the Ministry of Justice. It runs in any modern browser and on GitHub Pages. Everything a user can do is real in the interface, but the data stays in the browser and all external systems are simulated.

## 2. Run and test

* Open `index.html`, or publish with GitHub Pages.
* Direct links to exams: `#bar`, `#notary`, `#trainee`, `#trustee`, `#bailiff`, `#interpreter` (opens after sign-in).
* Test path: *Continue in the browser* → *Register* → *Apply for an exam* → pick an exam → *Yes, apply* → any identification method → *Retrieve data* → *Use sample file* on uploads → payment → submit → *Pending* → *Open* → *Simulate the Ministry's response*.
* Reset: footer → *Cookies and local storage* → *Delete all accounts and data*.

## 3. How it is built

| Part | Where in `index.html` |
|---|---|
| Design tokens (flag red `#C40308`, gold `#D4AF37`, status colours), type (EB Garamond, 20/23/26 px) | `:root` and `html` / `html.lg1` / `html.lg2` in `<style>` |
| Logo | SVG `<symbol id="logo">`, reused in header, footer and download screen |
| Screens | `<section class="screen" id="…">` – one is `.active` at a time |
| Texts | `T.me` and `T.en` (plus `Object.assign(T.me, …)` blocks) – Cyrillic is made automatically from `T.me` |
| Exams | `EXAMS` (who, how, documents, regulations, fees, links), `SUMS`, `WHOS`, `PAYLAW`, `EPAY` |
| News, sources | `NEWS`, `SOURCES`, `SRC` (links) |
| Rendering | `render()` redraws the visible content from state; `renderDetail()`, `renderPay()`, `renderFetch()` |
| Navigation | `stack`, `go(id)`, `back()`, `home()`; Home button is added to every `.has-back` screen at start |
| Cyrillic | `toCy()` + `cyPass()` – transliterates text nodes and `aria-label`/`title`; e-mails, links, file names and codes stay in Latin |

### Screens

`download` · `tester` (sign in / register) · `home` · `exams` · `exam` · `ident` · `fetch` · `s1` (form) · `s2` (diploma) · `s3` (other certificates) · `pay` · `paycard` · `s4` (e-mail and phone) · `review` · `done` · `news` · `progress` (drafts) · `pending` · `appd` (application detail) · `terms` · `privacy` · `cookies` · `access` · `contact` · `sources`

### Data model (browser `localStorage`)

| Key | Content |
|---|---|
| `lawapp-v5` | `{ cur, testers: { "u:<email>": { name, email, apps[], seenNews, created } } }` |
| `lawapp-lang` / `lawapp-script` | `me` · `cy` · `en` / `lat` · `cy` |
| `lawapp-size` | `0` · `1` · `2` (20 / 23 / 26 px) |

Application object: `id, exam, status (draft|sent), step, files{}, fname, dob, pob, addr, mail, tel, ckPriv, ckTrue, reg, regDocs, dipManual, payWhen (card|now|later), paid{sum, at, tx}, feeSum, no, sent, st, msgs[], unread, needs[], due, examAt{date, time}`.

### Status machine (`st`)

`received → review → needs → review → complete → approved → scheduled`, or `complete → rejected`.

| Status | Colour | What the candidate sees |
|---|---|---|
| Application received | blue | Next: document check |
| Being checked | blue | Nothing to do – wait for the check |
| Documents needed | red | Which document, why, deadline; upload on the same screen and *Send documents* |
| Application complete | blue | Waiting for the decision |
| Exam approved | green | (Notary and bailiff exams: cost amount from the decision and *Pay by card*) |
| Application rejected | grey | Reason; the decision explains how and by when to appeal |
| Exam date set | green | Date, time, place, what to bring, *Copy exam details* |

## 4. What is simulated – and what to connect

| In the prototype | In the real service | Owner / route |
|---|---|---|
| Register with e-mail and password (not stored) | Sign-in through eUprava | Ministry of Public Administration |
| eID / digital certificate choice | Electronic identification (eID card, qualified certificate) | Law on Electronic Identification and Electronic Signature |
| *Retrieve data* with sample data | Central Population Register look-up | Ministry of the Interior, via GSB / JSERP |
| Diploma card with sample data | Register of issued diplomas | Ministry of Education, Science and Innovation, institutions |
| Upload of bar exam certificate (notary, bailiff) | Look-up in the Ministry's records of passed exams | Ministry of Justice |
| Test card, fake transaction number | Card payment provider, electronic confirmation | Ministry of Justice / Ministry of Finance |
| *Simulate the Ministry's response* | Back-office case management for the exam secretariat | Ministry of Justice |
| Messages in the app | E-mail and SMS notifications | Ministry of Justice |
| Download progress bar | App store listing | – |

Engineering steps noted at the GSB session: request for data retrieval in the **JSERP admin portal** → entry in the **central catalogue of registers (meta-register)** and the **web services catalogue** → **client configuration and TLS authentication** → testing → logging in the **logging system**; needs a responsible authority, JSERP access and network infrastructure.

## 5. Content to verify before real use

* Amounts: bar exam €400; trustee €220.75 (2023); interpreter 20% of average gross wage (€216.60 vs €197.40 in 2024 source).
* Notary and bailiff exam costs – not published; set in the decision.
* Trainee exam – no cost found in the law.
* Deadlines from earlier calls (bar 30 days, bailiff 10 days).
* Article numbers against the current consolidated texts.
* Whether a readable diploma register exists.
* All legal texts (terms, privacy) – drafts for the prototype, to be reviewed by a lawyer / data protection officer.

## 6. Accessibility

Done: text size steps, read-aloud (Web Speech API), labels and `aria-*` on controls, visible focus, 44 px targets, errors next to fields, reduced-motion support, Latin/Cyrillic/English.
Not tested: real screen readers (VoiceOver, TalkBack, NVDA), contrast of every state with a tool, keyboard-only walkthrough of every screen.

## 7. Known limitations

* One HTML file – fine for a prototype; split into components for production.
* Uploaded files are not kept – only their names.
* Cyrillic is automatic transliteration – review texts with a proof-reader.
* Exam dates and deadlines in the simulation are relative to today (deadline +8 days, exam +21 days).

## 8. Next steps

1. Usability test with candidates for at least two exams (one with payment, one without).
2. Confirm register access and payment with the Ministry of Public Administration and the Ministry of Justice.
3. Design the back-office screens for the exam secretariat.
4. Verify the content list in section 5.

---

> **Prototype – not an official service.** Not a service of the Government of Montenegro or the Ministry of Justice. Nothing is sent to a server; sign-in, electronic identification, register look-ups, payments and the Ministry's responses are simulated, and all personal data in the examples is invented.
