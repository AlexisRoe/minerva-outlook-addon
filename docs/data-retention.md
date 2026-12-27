---
type: Policy
title: "Data retention"
description: "How long every kind of collected data is kept, why, how it is deleted, and which GDPR rules apply."
tags: [privacy, retention, gdpr]
status: draft
generated: { by: claude-code/claude-opus-5-6, at: "2026-12-27T22:57:58Z" }
sources:
  - id: R24
    resource: https://learn.microsoft.com/en-us/graph/api/message-permanentdelete?view=graph-rest-1.0
    title: "message: permanentDelete"
  - id: R67
    resource: https://eur-lex.europa.eu/eli/reg/2016/679/oj/eng
    title: "General Data Protection Regulation, Regulation (EU) 2016/679"
  - id: R68
    resource: https://www.gesetze-im-internet.de/betrvg/__87.html
    title: "Betriebsverfassungsgesetz (BetrVG), § 87"
  - id: R69
    resource: https://www.edpb.europa.eu/news/news/2024/edpb-opinion-ai-models-gdpr-principles-support-responsible-ai_en
    title: "EDPB: opinion on AI models"
---

# Data retention

How long the Outlook add-in and its backend keep data, why, and how it is deleted.

Related: [Architecture](architecture.md#5-security-and-privacy) · [Data model](data-model.md) · [Daily cleanup](user-flows.md#daily-cleanup) · [Decisions and open points](decisions.md) · [References](references.md)

**This is not legal advice.** The company that uses Minerva is responsible for the data and has to confirm purposes, legal basis and periods, for example with its data protection officer.

**Status of each period:** *Decided* means confirmed by the project owner. *Proposal* means that nobody has decided it yet. *Operator* means that the company running the servers decides, and this design sets no period.

## 1. Overview

### Reports

| Data | Personal data of | Kept for | Then | Status |
|---|---|---|---|---|
| Raw email with attachments | Reporting user, sender, other recipients, persons named in it | 1 year after the report was received | Deleted | Decided (D14) |
| Raw email that staff found harmless | Same | Until staff delete it, at most 1 year | Deleted | Decided (D16) |
| Report details: subject, sender, recipients, received date, free text, reasons, language, screen, Outlook version | Same | 1 year after the report was received | Deleted | Assumed (A1) |
| Copy in the quarantine mailbox | Same | 1 year after the report was received | Deleted, see [section 5](#5-limits-of-deletion) | Decided (D17) |
| Report entry: user, mailbox, email IDs, inspecting person, times, type, action, result | Reporting user, staff | 1 year after the report was received | Anonymized | Decided (D28) |
| Withdrawn report: raw email and details | Same as raw email | Until the undo is finished | Deleted | Decided (D9) |
| Withdrawn report: remaining entry | Reporting user | 1 year after the report was received | Anonymized | Assumed, same as other entries |
| Unfinished report: user, email IDs, time | User who opened the add-in | 1 year after it was created | Anonymized | Decided (D35) |

### Why raw emails are kept for a year

The project owner named two purposes (D14):

1. **Investigations by security or helpdesk.** They need the complete original data, because headers, links and attachments are what shows an attack.
2. **Training of internal models.** This is a purpose of its own with additional requirements, see [section 3](#3-training-of-internal-models).

### Accounts and sign-in

| Data | Personal data of | Kept for | Then | Status |
|---|---|---|---|---|
| Link between Microsoft and Minerva account | User | Until logout, or until the Minerva account is deleted | Deleted | Logout: decided (D13). Account deletion: proposal |
| Session: user, Microsoft IDs, hash of the token | User | 1 hour, only in a cache. Logout ends it earlier | Removed from the cache automatically | Decided (D2) |
| Microsoft access token | User | Only in memory while the request is checked | Not stored | Decided |
| Username and password during linking | User | Only in memory while the request is checked | Not stored. The Minerva account itself is outside this document | Decided |
| Language, font size, colour mode | User | In the user's own mailbox, until the mailbox is deleted | Not controlled by Minerva | Decided (D7) |

### Operation

| Data | Personal data of | Kept for | Then | Status |
|---|---|---|---|---|
| Audit log: linking, logout, inspection, deletion, mail actions | Users, staff | 1 year | Deleted | Decided (D36) |
| Server logs: correlation ID, session ID, status, duration, IP address if the web server records it | User | – | – | Operator |
| Error reports in Sentry: Minerva user ID, session ID, technical details | User | – | – | Operator |
| Failed jobs in the queue: report ID | Indirectly the user | – | – | Operator |
| Backups | Everything above | – | – | Operator |
| Statistics from anonymized entries | Nobody, if the anonymization is complete | No limit | Kept | Decided (D28) |
| Settings, reasons, lessons | Nobody | Until changed | Kept | Not personal data |

The retention period is one setting per installation, `retentionDays`, with 365 days as default. Raw email, details, quarantine copy and report entry use the same setting.

## 2. What the GDPR requires

| Rule | Source [^R67] | What it means here |
|---|---|---|
| Data may only be kept in a form that identifies people for as long as the purpose requires (storage limitation) | [Art. 5](https://eur-lex.europa.eu/eli/reg/2016/679/oj/eng#art_5)(1)(e) | Every period needs a reason. The GDPR names **no fixed number of days** |
| Set time limits for erasure or regular review | [Recital 39](https://eur-lex.europa.eu/eli/reg/2016/679/oj/eng#rct_39) | The table above, checked once a year |
| Only as much data as necessary (data minimisation), only for defined purposes (purpose limitation) | [Art. 5](https://eur-lex.europa.eu/eli/reg/2016/679/oj/eng#art_5)(1)(b) and (c) | The two purposes of the raw emails are named above. Data is not used for anything else |
| The company must be able to prove that it follows the rules | [Art. 5](https://eur-lex.europa.eu/eli/reg/2016/679/oj/eng#art_5)(2) | Cleanup results and early deletions are logged |
| A legal basis is required | [Art. 6](https://eur-lex.europa.eu/eli/reg/2016/679/oj/eng#art_6) | Often considered for IT security: legitimate interests, [Art. 6](https://eur-lex.europa.eu/eli/reg/2016/679/oj/eng#art_6)(1)(f), after weighing them against the interests of the persons concerned. [Recital 49](https://eur-lex.europa.eu/eli/reg/2016/679/oj/eng#rct_49) names network and information security as such an interest |
| Protective default settings, also for the storage period | [Art. 25](https://eur-lex.europa.eu/eli/reg/2016/679/oj/eng#art_25)(2) | Deletion runs automatically and does not have to be switched on |
| Tell people how long data is stored | [Art. 13](https://eur-lex.europa.eu/eli/reg/2016/679/oj/eng#art_13)(1) and (2) for users. [Art. 14](https://eur-lex.europa.eu/eli/reg/2016/679/oj/eng#art_14) for senders and other recipients, with exceptions | The privacy notice contains the periods from this document |
| List the time limits in the record of processing activities | [Art. 30](https://eur-lex.europa.eu/eli/reg/2016/679/oj/eng#art_30)(1)(f) | The table above can be used for it |
| Right of access and right to erasure | [Art. 15](https://eur-lex.europa.eu/eli/reg/2016/679/oj/eng#art_15), [Art. 17](https://eur-lex.europa.eu/eli/reg/2016/679/oj/eng#art_17) | See [section 4](#4-requests-from-individuals) |
| Impact assessment if a high risk is likely | [Art. 35](https://eur-lex.europa.eu/eli/reg/2016/679/oj/eng#art_35) | To be checked before the first use, because emails of employees are stored for a year |
| Processors delete or return the data at the end | [Art. 28](https://eur-lex.europa.eu/eli/reg/2016/679/oj/eng#art_28)(3)(g) | Applies if hosting, Sentry or backups are run by another company |
| Special rules for employees are possible | [Art. 88](https://eur-lex.europa.eu/eli/reg/2016/679/oj/eng#art_88) | In Germany, the works council has a say in technical systems that are intended to monitor behaviour or performance: § 87 (1) no. 6 BetrVG [^R68] |
| Anonymous data is not covered | [Recital 26](https://eur-lex.europa.eu/eli/reg/2016/679/oj/eng#rct_26) | Only if nobody can be identified any more, see below |

### When a report entry is really anonymous

Removing the name is not enough. As long as somebody can find out again who is meant, the entry still contains personal data ([Recital 26](https://eur-lex.europa.eu/eli/reg/2016/679/oj/eng#rct_26)). For the report entries this means:

- User, mailbox, email IDs, correlation ID, inspecting person and all IDs of mail actions are removed.
- **Proposal:** the report also gets a new random ID, and its times are shortened to the day. Otherwise the audit log, server logs or backups could still lead back to the person.
- The entry only counts as anonymous when the backups and logs with the old ID have expired as well.
- In very small companies, type and day alone could point to a person. There, only totals should be kept.

## 3. Training of internal models

**Before training starts, the company has to clarify whether it is allowed.** The design only provides the data and contains no training.

- **Separate purpose:** it needs its own legal basis. If the emails were collected for security, the company has to check whether training is compatible with that ([Art. 6(4)](https://eur-lex.europa.eu/eli/reg/2016/679/oj/eng#art_6)) [^R67].
- **Senders and other recipients** do not know about it and did not choose to report anything. The privacy notice has to name the training.
- **Deleting the email does not delete it from the model.** Whether a model is anonymous has to be assessed case by case. It must be very unlikely that persons can be identified or their data extracted from the model [^R69].
- **Employees:** in Germany, include it in the talks with the works council [^R68].

**Proposed rules,** not decided yet:

| Rule | Reason |
|---|---|
| Train on data without names, addresses and other personal content where possible | Then storage limits and deletion requests hardly affect the model |
| Do not use withdrawn reports. Start with automatic reports only after the undo time | The user did not want to report them |
| Do not use emails that were found harmless, unless they are anonymized first | They are often private or confidential |
| Copies for training have the same deletion date as the original | Otherwise the 1 year would be bypassed |
| Record which reports each model was trained with, as long as they are not anonymized | To answer requests and retrain if needed |
| Models stay inside the company | "Internal" is part of the purpose |

## 4. Requests from individuals

- **Access:** a user's data can be found through the Minerva user ID. Senders and other recipients can only be found by searching the report details and raw emails.
- **Erasure:** raw email, details and quarantine copy can be deleted before the period ends. Whether a request has to be granted is decided by the company, because [Art. 17](https://eur-lex.europa.eu/eli/reg/2016/679/oj/eng#art_17)(3) contains exceptions, for example for legal claims.
- **Employee leaves the company:** nothing is deleted automatically today. **Proposal:** remove the account link immediately, and let reports run until their normal date.
- **Legal dispute or ongoing investigation:** single reports may have to be kept longer. The design has no function for this. The project owner left it out for now.

Anonymized entries can no longer be assigned to a person, so they cannot be included in such requests.

## 5. Limits of deletion

- **Quarantine mailbox:** `permanentDelete` moves the copy to an area that mail programs cannot open. Exchange removes it later according to its own settings, or keeps it if a hold is set on the mailbox [^R24]. The company checks these settings.
- **The user's mailbox:** emails in Junk or Deleted Items follow the rules of the company, not those of Minerva.
- **Backups:** deleted data remains in them until they are overwritten. After restoring a backup, the daily cleanup has to run **before** the system is used again.
- **What people already know or copied** cannot be deleted. Automatic reports are visible to staff at once (D29), also if they are withdrawn later.

## 6. Open points

| # | Question | Who decides |
|---|---|---|
| 1 | May raw emails be used for training, on which legal basis, and with which of the [proposed rules](#3-training-of-internal-models)? | Project owner with the data protection officer |
| 2 | How long are server logs, Sentry events, failed jobs and backups kept? They contain personal data, so they need a period too | Operator |
| 3 | Should anonymized entries also get a new random ID and shortened times? | Project owner |

**Left out for now:** a function to keep single reports longer, for example for a legal dispute.

[^R24]: [message: permanentDelete](https://learn.microsoft.com/en-us/graph/api/message-permanentdelete?view=graph-rest-1.0)
[^R67]: [General Data Protection Regulation, Regulation (EU) 2016/679](https://eur-lex.europa.eu/eli/reg/2016/679/oj/eng)
[^R68]: [Betriebsverfassungsgesetz (BetrVG), § 87](https://www.gesetze-im-internet.de/betrvg/__87.html)
[^R69]: [EDPB: opinion on AI models](https://www.edpb.europa.eu/news/news/2024/edpb-opinion-ai-models-gdpr-principles-support-responsible-ai_en)
