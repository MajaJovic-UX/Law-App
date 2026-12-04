# Data and registers

What the government would need behind the screens of this service.

## 1. Registers this service uses

| Register (Crnogorski and English) | Kept by | Reads or writes | Screen | What data |
|---|---|---|---|---|
| Centralni registar stanovništva / Central Population Register | Ministry of the Interior | Reads | Retrieving data from registers, Application form | Name, personal ID number (JMB), date and place of birth, place of residence, ID card number and expiry, citizenship |
| Registar stečenih diploma / Register of issued diplomas *(concept)* | Ministry of Education, Science and Innovation and higher education institutions | Reads | Retrieving data from registers, Diploma | Institution, study programme, title, qualification level, date and number of the diploma |
| Evidencija o položenim ispitima / Records of passed exams | Ministry of Justice | Reads and writes | Other certificates; status after the exam | Bar exam passed (needed for the notary and bailiff exams); exam result |
| Prijave za stručne ispite / Exam applications *(new)* | Ministry of Justice | Writes | Review, Submit, Pending | Application, documents, status, messages, payment confirmation |

A field no register holds is one the candidate must type or upload: e-mail, phone, work experience certificates, CV, language certificate, health certificate, court certificate.

## 2. How they would connect

| From | To | What passes | When |
|---|---|---|---|
| Central Population Register | Exam application | Name, JMB, date and place of birth, residence, ID card, citizenship | After electronic identification, with the candidate's confirmation |
| Register of issued diplomas | Exam application | Diploma data | After electronic identification, with the candidate's confirmation |
| Records of passed exams | Exam application | Bar exam passed (yes/no, date, number) | When the candidate applies for the notary or bailiff exam |
| Bank / payment service provider | Exam application | Amount, date, transaction number (no card data) | When the candidate pays by card |
| Exam application | Candidate (app, e-mail, SMS) | Status changes, requested documents, decision, exam date | Each time the status changes |

## 3. Questions only an engineer can answer

1. Can the Ministry of Justice read the Central Population Register directly, or only through the government service bus (GSB / JSERP)?
2. Is there a register of issued diplomas that can be read electronically, and who keeps it – the Ministry of Education, Science and Innovation or each institution?
3. What is needed, in order, to connect the service: request for data retrieval in the JSERP admin portal, entry in the central catalogue of registers and the web services catalogue, client configuration and TLS authentication, testing?
4. Which card payment provider can the Ministry of Justice use, and how does the electronic payment confirmation reach the application?
5. How are personal data protected and logged (who retrieved what and when), in line with the Law on Personal Data Protection and the GDPR?

## Legal basis for retrieving data

* **Law on Administrative Procedure, Art. 13** – the public authority obtains data from official records and registers ex officio.
* **Law on the Central Population Register** – the register is kept by the Ministry of the Interior.
* **Law on Electronic Administration** and **Law on Electronic Identification and Electronic Signature** – electronic submission and identification.

See [`sources.md`](sources.md).
