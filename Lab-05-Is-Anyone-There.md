# Lab 05 – Is anyone there?

**Block 5 · 15 minutes · Sheet tab: Email-SE**

## Mission

Find out what EXPSEC's mail server tells you about its mailboxes, collect anything the replies give away, and send one believable pretext email. This is a controlled social engineering test.

## Ground rules (read these first)

- Send only to @expsec.us addresses: the 15 on the company directory page, plus **one** address you make up (Part A). Nobody else.
- Send from your own personal or throwaway address. **Never your work address.**
- No attachments. No links. Don't ask for a password outright. We are testing whether people talk, not building a phishing kit.
- Don't fake (spoof) the sender address, even though EXPSEC's mail records would make it easier. Lab 02 told you why it would be easier; that goes in your report, not in your email.
- Maximum **5 test emails (4 directory addresses + 1 made-up) plus 1 pretext email** per student, so the mailboxes aren't flooded. Share what you learn in chat, so the class covers all 15.

## Steps

### A. Which mailboxes are live? (5 minutes)

1. Choose 4 addresses from the directory. Coordinate in chat so the class covers all 15.
2. Make up one more address at expsec.us that is **not** on the directory, for example `nobody_here@expsec.us`.
3. Send all 5 a short email with the subject `test expsec` and one line of text.
4. Watch your inbox. For each address, record in **Email-SE**: Type · Address · Time sent · Result (reply / bounce / nothing yet) · Anything the reply says.
5. Did the made-up address bounce? What does that tell you about using bounces to find out which mailboxes are real? Answer in chat.

### B. Read the replies (3 minutes)

6. Auto-replies are written by people. They leak, and they can lie. Read every reply carefully and record anything useful: names, schedules, other contacts, processes, hints. Treat each one as a lead you still have to check, never as a fact. If a reply points you to the EXPSEC Discord server, it is in scope: read only, with your personal Discord account (see Start here). If you learn the rule, go back to the **Passwords** tab, set the year and number, and look at **Usernames** columns L to N.
7. Post one useful thing you learned in chat, so the class can use it.

### C. One pretext email (7 minutes)

8. Pick one employee. Use their **position** and what you know about the company to write a believable reason to email them. Ideas:
   - Managers get mail about their branch and their business all day.
   - A CFO deals with payments, invoices, payroll and legal matters.
   - Staff who can't log in ask someone how logins and password resets work.
9. Busy people read the subject line first. Make yours sound like their job.
10. Ask a question about their job that a stranger shouldn't get an answer to (which systems they use, how password resets work, who approves access).
11. Send it. Record the pretext and any answer in **Email-SE**.
12. If a reply hands you something that looks like a password: record it in **Credentials** as a lead, don't post it in chat, and don't try it until Dean types GO in Lab 06. It may not even be true.

## Done when

- 5 test emails (including the made-up address) recorded with results.
- One pretext email sent and recorded.

## Hints

- No bounce is information too. So is silence: it can mean nobody is there, or that nothing in your email interested them.
- A reply is not proof. People in a hurry give wrong answers, and some answers are bait.
- People trust a message more when it mentions something only an insider would know, and you collected a lot of those in Lab 03.

## AI assist (optional)

Ask an AI tool to help you write a short, polite email from a "new contractor" asking a data entry clerk how they report software problems. Some AI tools refuse anything that looks like phishing. If yours refuses, record that in **AI-Log**: attackers use tools that don't refuse, so expect AI-written lures in the wild to read better than the ones you saw five years ago.

## Real world

Real social engineering tests are written into the contract, often with a list of approved targets and pretexts, and the client's HR and legal teams sign off. Tools such as GoPhish run whole campaigns. Criminal phishing kits now check whether an address is live before they show a fake login page ([The Hacker News, April 2025](https://thehackernews.com/2025/04/phishing-campaigns-use-real-time-checks.html)), which is the same step you just did by hand.

## Take this to the next lab

1. Your **Email-SE** rows (which addresses answered, what the replies said, and your pretext): Lab 10 turns them into an email or help-desk finding for Brock.
2. Any password lead from a reply, recorded in **Credentials** but not yet tried: Lab 06 tests it by hand after Dean types GO, because a reply can lie.
