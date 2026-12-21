# Don't Book It Yet: IT Cert Verification Tracker 📚

## Prove You Know It Before You Pay

*Understanding starts where memorizing stops.*

A free certification objectives tracker that asks the only study question that matters:

**Can you explain this out loud, or do you only recognize the words?**

Recognizing feels like knowing. Explaining is knowing.

![Status](https://img.shields.io/badge/status-draft-8E4A6B) ![License](https://img.shields.io/badge/license-CC%20BY--NC%204.0-4B2E4F) ![Exams](https://img.shields.io/badge/exams-11%20IT%20certs-C97C8B)

---

## Why this exists

Exam objective lists are vague on purpose. "Troubleshoot common network problems" could mean anything, so how are you supposed to know when you are actually ready to book?

No Blind Spots strips out the guesswork. Every objective gives you:

- **What it really covers** — the actual ports, commands, tools, and symptoms the exam is getting at
- **A cold self-test** — *"You're a 2 if you can..."* so you can rate yourself honestly without peeking at your notes.
- **Built-in accountability: a rating dropdown, a Yes/No check, and space to write your own explanation**

Example, A+ Core 1 objective 2.1:

> Port numbers cold: DNS 53, DHCP 67/68, HTTP 80, HTTPS 443, SSH 22, RDP 3389, SMB 445, plus TCP (reliable) vs UDP (fast). You're a 2 if you can match the service to its port without a list.

No guessing what the objective means. Read it, test yourself, rate it, move on.

## The rating scale

| Rating | Meaning |
| --- | --- |
| **0 — Never seen it** | No shame. This just tells you where to start. |
| **1 — Recognize it** | You've seen the words. You might pick it out of a list, but you couldn't explain it cold. |
| **2 — Can explain it** | You can say what it is and why it matters, in your own words, without peeking. |
| **3 — Can do / teach it** | You could run the task hands-on or walk someone else through it. |

**Goal line:** every objective at 2 or better before you book. 3s are gravy.

## How to use it

1. Download [`no-blind-spots-cert-tracker.xlsx`](vscode/no-blind-spots-cert-tracker.xlsx) and open it in Excel, LibreOffice, or Google Sheets.
2. Read **Start Here** (one page, no fluff).
3. Pick your exam tab. For each objective, read **What it really covers** first, then pick a rating from the dropdown.
4. Answer **Can I explain it?** Yes or No. If it's a yes, prove it in **My explanation**.
5. Attack the **0s and 1s in the heaviest domains first**. A 1 in a 28% domain matters more than a 1 in an 11% domain.
6. Use the column filter arrows to view only your 0s and 1s, or drill into one domain at a time.
7. Check the **Dashboard**. It counts itself as you rate: how many 0/1/2/3 per exam, and your percent at 2 or better.
8. Use **Study Planner** for domain-weighted readiness and due-review counts. In **Study Queue**, filter **Focus** to `Study` and sort **Priority score** high to low. Review dates use 1, 3, 7, or 14 days after the last-studied date for ratings 0, 1, 2, or 3.
9. In **Source Tracker**, enter each official objectives URL and last-verified date. It shows **Not checked** until both are entered, then **Review due** when the date is more than 365 days old.

Be honest with the ratings. Nobody's grading the spreadsheet. They're grading the exam.

## What's inside

| Sheet | Contents |
| --- | --- |
| **Start Here** | The idea, the scale, and the study rule |
| **Pick Your Path** | Entry/support, networking/sysadmin, cloud, cybersecurity — plus a cost and renewal comparison |
| **Dashboard** | Live counts and percent at 2 or better, per exam |
| **Study Planner** | Domain-weighted readiness and objectives due for review |
| **Study Queue** | Filterable objective list with low-rating priorities and review dates |
| **Source Tracker** | Exam codes, official outline URLs, and freshness status |
| **Google IT Support** | Google IT Support Professional — 28 topics, 5 courses, no proctored final |
| **A+ Core 1 / Core 2** | CompTIA A+ (220-1201 / 220-1202) — 27 + 36 objectives |
| **Linux Essentials** | LPI Linux Essentials (010-160) — 19 objectives |
| **Network+** | CompTIA Network+ (N10-009) — 25 objectives |
| **CCNA** | Cisco CCNA (200-301) — 35 topics |
| **RHCSA** | Red Hat RHCSA (EX200) — 34 hands-on tasks |
| **Azure AZ-104** | Microsoft Azure Administrator — 32 topics |
| **AWS SAA-C03** | AWS Solutions Architect Associate — 31 topics |
| **Security+** | CompTIA Security+ (SY0-701) — 28 objectives; check which version is current |
| **CISSP** | CISSP — 36 topics across 8 domains; 5 years experience required |

Every exam sheet has the same clean columns:

`Domain | Weight | # | Objective | What it really covers (example) | Rating | Can I explain it? Yes/No | My explanation | Next step | Date last studied`

Dropdowns, filters, frozen headers, and color-coded ratings (0 red → 3 green) are already set up. Nothing is pre-rated.

## Pick your path

Employers weigh hands-on skill beside the credential, so pick the cert that points at the job you want instead of collecting badges.

- **Entry / support:** Google IT Support → CompTIA A+
- **Networking / sysadmin:** Network+ or CCNA; Linux Essentials → RHCSA
- **Cloud:** AZ-104 or AWS Solutions Architect Associate
- **Cybersecurity:** Security+ first, CISSP much later

The CompTIA trifecta (A+ → Network+ → Security+) is the classic foundation run. Rough US costs and renewal cycles are on the **Pick Your Path** tab — check the vendor for current pricing, versions, and rules before booking.

## Make it yours

Studying for something else? Copy an exam tab, swap in your objectives, write the examples in your own words, and point the Dashboard formulas at the new tab. The method works for any cert: objectives in, honest ratings out.

Issues and pull requests are welcome — especially new exam tabs and sharper examples.

## Disclaimer

This is an independent study tool, currently a draft. It is **not affiliated with, sponsored by, or endorsed by CompTIA, LPI, Cisco, Red Hat, Microsoft, Amazon Web Services, Google, or ISC2**. Objective numbers and weights come from the publicly available exam outlines; all wording and examples here are shortened and paraphrased. Always check the **current official objectives** for your exact exam version before you study or book.

All certification names are trademarks of their respective owners.

## License

[CC BY-NC 4.0](LICENSE) — use it, share it, remix it, help somebody else pass. Credit @ladyredd-coder, and do not sell it or use it commercially without permission.

---

Created by [@ladyredd-coder](https://github.com/ladyredd-coder)

*Understanding starts where memorizing stops.*
