# Lab 10 – Tell the client

**Block 10 · 10 minutes · Sheet tabs: Findings, AI-Log**

## Mission

Answer Brock's question: "What is wrong with our company's security?" Write three findings he can act on next week.

## A good finding has six parts

| Part | Example |
|---|---|
| Title | Staff passwords follow a guessable company pattern |
| What we found | 2 of 15 accounts logged in with passwords built from public company facts |
| Evidence | Credentials tab, rows 4 and 9; proof post link |
| Impact | An attacker gets an Editor account and can publish on the company site under staff names |
| Likelihood | High: the facts are public and no MFA is required |
| Fix | Turn on MFA for every WordPress account, block passwords that contain company words, enable lockout |

## Steps

1. In **Findings**, write your three most important findings, one row each, using the six parts. Pick from what you found on EXPSEC today: the website, the people, the passwords and the email. The scans and CVEs (Labs 08 and 09) were Dean's practice lab, not EXPSEC, so they don't go in Brock's report.
2. Give each one a priority: Critical, High, Medium or Low.
3. Every finding must point to evidence in your sheet. No evidence means no finding.
4. Optional: let an AI tool draft the **Fix** column. Check it, correct it, and log the correction in **AI-Log**.
5. Paste your best finding's title and fix into chat.

## Done when

Three complete rows in Findings, each with evidence.

## Hints

- Write for Brock and for his CFO. If a finding needs a CVE number to make sense, it isn't written for the CFO yet.
- The most important finding is often not the most technical one.

## Real world

The report is the product. The client never sees your terminal, only this document. A real report adds an executive summary, a methodology section, and the full evidence, delivered as an encrypted PDF. Raw artifacts are destroyed when the test ends, as agreed in the contract.

## Take this to the next lab

1. Your three **Findings** rows, each with evidence, a fix and a priority: this is your answer to Brock's question, the report he acts on next week.
2. The six-part finding format in **Findings**: [Your next 30 days](Your-Next-30-Days) Mission 3 asks for one new finding a week in that format. Pick and date your missions in the **Next-30-Days** tab.
