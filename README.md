# Law app – Professional exams in the judiciary (MNE 2026)

Clickable prototype of an e-service for applying for the professional exams run by the **Ministry of Justice of Montenegro**. Made in the UX Design Bootcamp, service design track (MNE 2026).

**Version:** v10 · 4 December 2026

![Home](docs/screenshots/03-home.png)

## Documents

| File | For whom | What is in it |
|---|---|---|
| [`SERVICE_BRIEF.md`](SERVICE_BRIEF.md) | Ministry, stakeholders, team | Problem, users, goals, scope, journey, principles, legal basis |
| [`HANDOFF.md`](HANDOFF.md) | Designers and developers who continue the work | How the prototype is built, data model, what is simulated, what must be connected, open questions |
| [`docs/user-flow.md`](docs/user-flow.md) | Everyone | Screens and statuses, step by step |
| [`docs/data-and-registers.md`](docs/data-and-registers.md) | Engineers | Registers, data exchange, questions for engineers |
| [`docs/sources.md`](docs/sources.md) | Everyone | Laws, rulebooks and notices used |
| [`law-app-docs-html/`](law-app-docs-html/index.html) | Everyone | The same documents as HTML pages with a menu – open in a browser or on GitHub Pages |

## Try it

* **Online:** *Settings → Pages → Deploy from a branch → `main` / root*, then open `https://majajovic-ux.github.io/Law-App/`.
* **Locally:** open `law-app-docs-html/app.html` in a browser – no build step, no installation.
* **Documentation as web pages:** `law-app-docs-html/index.html` (on GitHub Pages: `https://majajovic-ux.github.io/Law-App/law-app-docs-html/`).
* **Straight to one exam:** add the exam to the address, e.g. `app.html#bar`. After sign-in the app opens that exam.

## One branch per exam

Each branch has the same app and its own `README.md`, `HANDOFF.md` and `SERVICE_BRIEF.md` written only for that exam.

| Exam | Branch | Direct link |
|---|---|---|
| Bar exam (Pravosudni ispit) | `exam/bar-exam` | [`app.html#bar`](law-app-docs-html/app.html#bar) |
| Notary exam (Notarski ispit) | `exam/notary-exam` | [`app.html#notary`](law-app-docs-html/app.html#notary) |
| Exam for trainees (Ispit za pripravnike) | `exam/trainee-exam` | [`app.html#trainee`](law-app-docs-html/app.html#trainee) |
| Bankruptcy trustee exam (Ispit za stečajne upravnike) | `exam/bankruptcy-trustee-exam` | [`app.html#trustee`](law-app-docs-html/app.html#trustee) |
| Public bailiff exam (Ispit za javne izvršitelje) | `exam/public-bailiff-exam` | [`app.html#bailiff`](law-app-docs-html/app.html#bailiff) |
| Court interpreter exam (Ispit za sudske tumače) | `exam/court-interpreter-exam` | [`app.html#interpreter`](law-app-docs-html/app.html#interpreter) |

```
git checkout exam/bar-exam      # switch to the bar exam branch
```

## What the prototype does

Download → sign in → home → type of exam → service card and information → electronic identification → **data from registers** (Central Population Register, register of issued diplomas) → form, diploma, other certificates → **payment** (card, payment slip or later) → e-mail and phone → review → submit → **status tracking** (documents needed, decision, exam date, messages from the Ministry).

Montenegrin in Latin and Cyrillic script and English · text size A− / A+ · read-aloud · Home button on every screen.

## Repository structure

```
.
├── index.html            # start page – opens the documentation
├── README.md
├── HANDOFF.md
├── SERVICE_BRIEF.md
├── law-app-docs-html/   # documents as HTML + the app (app.html)
└── docs/
    ├── user-flow.png / user-flow.md
    ├── data-and-registers.md
    ├── sources.md
    └── screenshots/
```

---

> **Prototype – not an official service.** Not a service of the Government of Montenegro or the Ministry of Justice. Nothing is sent to a server; sign-in, electronic identification, register look-ups, payments and the Ministry's responses are simulated, and all personal data in the examples is invented.
