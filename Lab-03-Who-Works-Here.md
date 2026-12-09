# Lab 03 – Who works here?

**Block 3 · 15 minutes · Sheet tabs: People, Usernames**

## Mission

People are the way in. Ransomware crews got their initial access through valid accounts in about 69% of the cases Cisco Talos handled in 2024 ([Talos year in review](https://blog.talosintelligence.com/year-in-review-ransomware/)). Build EXPSEC's people list and turn it into a list of usernames to try.

## Steps

### A. The directory

1. Open https://expsec.us/company-directory/
2. In the **People** tab, add one row per employee: Name · Position · Email · Notes.
3. Look hard at the names and the email addresses. What's odd? Write it in the Notes column of the first row and in chat.

### B. Pages that leak

4. Open the job listing, technical support and About Us pages from the menu, plus any page you found only through `wp-json` in Lab 02.
5. The **job listing** names technologies the company runs and tells you about its culture. List the technologies in **Recon-Tech**. Write the culture details in the People tab notes. They matter in Lab 04.
6. The **technical support** page tells you how employees get help and reset passwords. Who is named, and through which channels? Record it.
7. The **About Us** page: record the location, ZIP code and area code.
8. The **posts**: who writes them? Open any post and click the author's name. Look at the address bar: `https://expsec.us/author/<something>/`. That `<something>` is usually the account's real login name. Collect the author name for every post you can find (the home page and the monthly archives list them all). Compare them with the mailbox names in the directory.

### C. From people to usernames

9. Admins build usernames from a pattern. Common patterns: `first_last`, `first.last`, `firstlast`, `flast`, the mailbox name, the full email address, and whatever the author pages just showed you.
10. Open the **Usernames** tab. It builds the common patterns for you from the People tab with formulas. Check that each row looks right, then add any pattern the formulas missed.
11. Mark the 5 usernames you would try first, and why.

## Done when

- All directory employees are in People.
- The Usernames tab has at least 40 candidates, and you've marked your top 5.

## Badges

| Badge | Points | Proof in chat |
|---|---|---|
| Mismatch Spotter | 10 | What's odd about the directory, in one sentence |
| Head Hunter | 10 | "People = 15, Usernames = N" |
| Leak Finder | 10 | One thing the job ad or the support page leaks that an attacker would use |
| Username Oracle | 10 | How many real login names the author pages gave you, even though the users API is blocked |

## Hints

- WordPress lets people log in with a username **or** an email address.
- Blocking one door (the users API) doesn't help if another door (author pages) shows the same thing.
- The person who posts about data entry probably does data entry.
- A support process that runs over chat is a process someone can impersonate.

## AI assist (optional)

Ask an AI tool to "list 10 common corporate username formats with examples for the name Jane Doe". Compare it with the Usernames tab. Did it find a pattern the sheet missed? Log it in **AI-Log**.

## Real world

LinkedIn, job ads, conference talks and the company's own website give you the org chart. Tools such as theHarvester and Maltego automate this, but a tester who reads the pages still finds what the tools miss, such as a pattern in the names.
