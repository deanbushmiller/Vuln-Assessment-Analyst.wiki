# Start here

You have been hired by **Brock Peter, SecDevOps and CTO of EXPSEC** (jabba_hutt@expsec.us). His question:

> "Tell me what is wrong with our company's security."

Today you answer him, one lab at a time, using only your browser.

## What you need

- A browser. Chrome, Edge, Firefox or Safari all work.
- A Google account, so you can make your own copy of the artifact sheet.
- An email address you are willing to use for one social engineering lab (Lab 05). **Never use your work address.** A personal address or a new free one is fine.
- This wiki. Every lab has its own page in the sidebar.

You do **not** need Kali, a VPN or a lab VM. Dean shows every terminal step as a recorded demo and gives you the output. You repeat those demos in an AI tool of your choice, so have one open in a browser tab (any one you are allowed to use).

## Your artifact sheet

1. Open the 2027 artifact sheet: https://docs.google.com/spreadsheets/d/1rdfS_fUI5Jcg8pzxSVRVFMpO7CGOvmtSytgwoUO3KP8/copy
2. Click **Make a copy** and name it `VA-2027-<your initials>`.
3. Work only in your copy. Do not request edit access to Dean's sheet, and do not share your copy with other students.

Each lab tells you which tab to fill. By the end of class your sheet is a complete engagement record.

> In a real engagement you never put client data in an online sheet, a public AI tool or a chat. Today's client is fictional and Dean owns the target, so we can.

## Rules of engagement

**In scope**

- The website https://expsec.us and its pages.
- Logging in at https://expsec.us/wp-login.php, **only after Dean says GO** in Lab 06.
- The 15 @expsec.us mailboxes listed on the company directory page, plus one made-up @expsec.us address in Lab 05.
- The EXPSEC.US support server on Discord (invite links are on the Extranet: technical support page). Read only, with your own personal Discord account, never a work one. No direct messages to other members.

**Out of scope**

- Other students and their accounts or sheets.
- Denial of service: no floods, no automated login tools, no scanners pointed at expsec.us.
- Machine-in-the-middle attacks.
- AWS infrastructure behind the site.
- Defacing, deleting or changing anything on the site except the one proof post Lab 07 allows.
- Real people. EXPSEC's employees are fictional; their real-world namesakes are off limits.
- Any other website, domain or Discord server.

Before you start, type this in chat: **I agree to stay in scope**

If you are unsure whether something is in scope, ask in Q&A first. In real life that question keeps you out of jail.

## How scoring works

Each lab lists badges with points. When you earn one:

1. Type it in chat: `BADGE <name> – <one-line proof>`
2. Mark it in your sheet's **Scoreboard** tab (column C = Y).

Dean names the leaders at every break. The total possible is 300 points.

## AI assist

Every lab has an optional **AI assist** box. The rules are the same every time:

- AI drafts, you verify. Check every fact it gives you against what you found yourself.
- Use AI only for general help (wordlists, wording, explaining a CVE). Never paste client data into a public AI tool. Today the data is fictional, so practise the habit anyway: describe the pattern, not the person.
- Log what you used it for in the **AI-Log** tab, including what it got wrong.

## The labs

| Block | Lab | You will |
|---|---|---|
| 1 | [Lab 00 – Sign the contract](Lab-00-Sign-the-Contract) | Copy the sheet, fill in the engagement, agree to scope |
| 1 | [Lab 01 – First look](Lab-01-First-Look) | Notice three things about the target |
| 2 | [Lab 02 – Footprint with a browser](Lab-02-Footprint-with-a-Browser) | Find hosting, DNS, mail, CMS and exposed paths |
| 3 | [Lab 03 – Who works here?](Lab-03-Who-Works-Here) | Build the people list and the username list |
| 4 | [Lab 04 – Think like a bad password](Lab-04-Think-Like-a-Bad-Password) | Build a targeted password list |
| 5 | [Lab 05 – Is anyone there?](Lab-05-Is-Anyone-There) | Find live mailboxes, collect hints, send one pretext email |
| 6 | [Lab 06 – Knock knock](Lab-06-Knock-Knock) | Test credentials safely |
| 7 | [Lab 07 – What can I do now?](Lab-07-What-Can-I-Do-Now) | Map what each account can do |
| 8 | [Lab 08 – Read the scans](Lab-08-Read-the-Scans) | Build the services inventory from two scans |
| 9 | [Lab 09 – CVE hunt](Lab-09-CVE-Hunt) | Research and rank the worst vulnerabilities |
| 10 | [Lab 10 – Tell the client](Lab-10-Tell-the-Client) | Write findings Brock can act on |
| After | [Your next 30 days](Your-Next-30-Days) | Keep going after class |
