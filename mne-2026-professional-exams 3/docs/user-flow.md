# User flow

![User flow from the research phase](user-flow.png)

## Screens, in order

1. **Download** – download for iPhone or Android (simulated install), or *Continue in the browser*.
2. **Sign in / Register** – e-mail and password, or name, e-mail and password (at least 8 characters).
3. **Home** – *Apply for an exam*, then *My applications and news*:
   * **In progress** – drafts that have not been sent; the Ministry cannot see them.
   * **Pending** – sent applications and their status.
   * **News** – notices from gov.me.
   * Session timeout warning (30 minutes of inactivity).
4. **Type of exam** – bar, notary, trainees, bankruptcy trustees, public bailiffs, court interpreters.
5. **Exam** – service card (competent authority, who applies, how to apply, identification, data from registers, exam language, deadline, costs, outcome) and *For everyone*: deadlines, costs, place and method of submission, regulations, plus Literature, Contact and Questions.
   * *Do you want to apply for this exam?* → **Yes, apply** / **No, go back** (to the menu).
6. **Electronic identification** – eID card or digital certificate.
7. **Retrieving data from registers** – Central Population Register (Ministry of the Interior) and register of issued diplomas (Ministry of Education, Science and Innovation).
8. **Application form** – personal data from the register, locked.
9. **Diploma** – from the register, or upload by hand (e.g. a foreign, recognised diploma).
10. **Other certificates** – only what no register holds.
11. **Payment** (only for exams with a known amount: bar, bankruptcy trustees, interpreters) – pay now by card, attach a slip, or pay later.
12. **E-mail and phone** – with confirmation of the data processing notice and of the accuracy of the data.
13. **Review** → **Submit application** → request number.

Every step can be saved as a draft. Every screen has *Back* and *Home*.

## Statuses after submission

```
Sent ─► Completeness check ─┬─► Documents needed ─► (candidate sends documents) ─► Completeness check
                            └─► Application complete ─┬─► Exam approved ─► Exam date set
                                                      └─► Application rejected
```

| Status | Colour | What the candidate sees |
|---|---|---|
| Application received | blue | Next: document check |
| Being checked | blue | Nothing to do – wait for the check |
| Documents needed | red | Which document, why, deadline, upload on the same screen, *Send documents* |
| Application complete | blue | Waiting for the decision |
| Exam approved | green | For the notary and bailiff exams: the cost amount from the decision and *Pay by card* |
| Application rejected | grey | Reason, and that the decision explains how and by when to appeal |
| Exam date set | green | Date, time, place, what to bring, *Copy exam details* |

Every change is added to *Messages from the Ministry* and, in the real service, sent by e-mail and SMS. The home screen shows an alert when the candidate has to act (documents, payment) or has an exam date.

## Payment by exam

| Exam | When | Amount |
|---|---|---|
| Bar exam | with the application, or later | €400 (written resit €50) |
| Bankruptcy trustee exam | with the application, or later | €220.75 (latest published amount) |
| Court interpreter exam | with the application, or later | 20% of the previous year's average gross wage |
| Notary exam | after approval | set in the decision |
| Public bailiff exam | after approval | set in the decision |
| Exam for trainees | – | no cost to the candidate set by law |

The legal basis for each line is in [`sources.md`](sources.md) and in the app (*Legal basis for payment*).
