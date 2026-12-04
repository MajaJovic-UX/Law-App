# Service brief – Applying for professional exams in the judiciary

**Service owner:** Ministry of Justice of Montenegro · **Delivery channel:** e-service (mobile app and web), alongside the registry office  
**Status:** prototype, v10 · 4 December 2026 · **Team:** UX Design Bootcamp, MNE 2026

## 1. The service in one sentence

A candidate can find out what an exam requires, apply, pay and follow the application to the exam date – from a phone, without bringing to the Ministry data the state already holds.

## 2. Exams covered

| Exam | Payment | Outcome |
|---|---|---|
| Bar exam | Known amount – payment step in the application | Bar exam certificate |
| Notary exam | Amount set in the decision – payment after approval | Notary exam certificate |
| Exam for trainees | No payment | Exam certificate |
| Bankruptcy trustee exam | Known amount – payment step in the application | Professional exam certificate |
| Public bailiff exam | Amount set in the decision – payment after approval | Public bailiff exam certificate |
| Court interpreter exam | Known amount – payment step in the application | Interpreter licence (30–45 days) |

## 3. The problem

Research (interviews with candidates and Ministry officials) looked at how exams are organised today. The prototype responds to these pain points:

* Information on conditions, deadlines and costs is spread over notices, rulebooks and laws.
* Applications are made on paper at the registry office, with certified copies of documents the state already holds (diploma, citizenship, bar exam certificate).
* Payment is by slip, and proof of payment is brought separately.
* After applying, the candidate does not know where the application is, whether something is missing, or when the exam is.
* For officials: incomplete applications, follow-up calls and manual lists of eligible candidates.

## 4. Users

* **Candidates** – law graduates, trainees, notary and bailiff candidates, bankruptcy trustees, interpreters; including people with low vision and Cyrillic or English readers.
* **Ministry of Justice officials** – exam secretariat: check completeness, request documents, prepare decisions and lists of candidates.
* **Exam commissions** – receive the list of eligible candidates.
* **Data owners** – Ministry of the Interior (Central Population Register), Ministry of Education, Science and Innovation and higher education institutions (diplomas), Ministry of Public Administration (government service bus).

## 5. Goals and how we would measure them (proposed)

| Goal | Measure |
|---|---|
| Fewer incomplete applications | Share of applications complete at first check |
| Less effort for the candidate | Time to apply; number of documents uploaded |
| Fewer visits and calls | Registry office visits and phone calls per exam term |
| Faster processing | Days from application to decision |
| Online payment | Share of costs paid by card |

## 6. Scope

**In:** information per exam · electronic identification · data from registers · application with documents · payment · status, requests for documents, decision, exam date, notifications · Latin, Cyrillic, English · accessibility.
**Out (for now):** exam results and certificates, the officials' back-office screens, appeals, exam scheduling for the commission.

## 7. Journey

1. **Find out** – type of exam, service card, conditions, costs, literature, contact, questions.
2. **Apply** – identification → data from registers → only the missing documents → payment → contact details → review → submit.
3. **Wait and act** – status, messages, documents needed, payment after approval.
4. **Take the exam** – date, time, place, what to bring.

## 8. Principles

* **Once only** – data the state holds is retrieved, not asked for (Law on Administrative Procedure, Art. 13).
* **Plain language** and one task per screen; every step can be saved as a draft.
* **Accessible to everyone** – WCAG 2.1 AA as a target, text size, read-aloud, Latin and Cyrillic, English.
* **Transparent** – legal basis shown next to every cost; the candidate always sees what happens next.
* **Privacy by design** – only the data needed for the exam; card data never reaches the Ministry.

## 9. Legal basis

* Laws and rulebooks for each exam – see [`docs/sources.md`](docs/sources.md).
* Law on Administrative Procedure, Art. 13 – obtaining data ex officio.
* Law on Administrative Fees, Art. 11 – proof of payment may be electronic.
* Law on Electronic Administration; Law on Electronic Identification and Electronic Signature.
* Law on Personal Data Protection (new GDPR-aligned law applies from 19 March 2027).

## 10. Dependencies, risks and assumptions

* Access to the Central Population Register and a diploma register through the government service bus (GSB / JSERP) – **assumption to confirm**.
* An electronically readable register of issued diplomas – **may not exist yet**.
* A card payment provider for the Ministry of Justice and a legal confirmation that electronic proof applies to exam costs.
* Exam costs for the notary and bailiff exams are not published – set in the decision.
* Foreign diplomas need manual upload (recognition procedure).

---

> **Prototype – not an official service.** Not a service of the Government of Montenegro or the Ministry of Justice. Nothing is sent to a server; sign-in, electronic identification, register look-ups, payments and the Ministry's responses are simulated, and all personal data in the examples is invented.
