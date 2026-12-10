# Lab 04 – Think like a bad password

**Block 4 · 15 minutes · Sheet tab: Passwords**

## Mission

Build a short, targeted password list from what you know about EXPSEC. A big generic list might take days against one login page. A list built from recon often works in minutes.

## Why short?

The old version of this class did the math: with a 10-million-word list, one login page and a sensible delay between tries, getting in takes about 122 hours. In Lab 06 you get **20 tries per username**, by hand. Every guess has to earn its place.

## Steps

### A. Find the ingredients

1. Go back through your **Recon-Tech** and **People** tabs. List every word an EXPSEC employee might build a password from. Look for:
   - Things the company loves (culture, hobbies, events in the job ad)
   - Places and numbers (city, ZIP code, street number, area code)
   - The company name and product words
   - Years and seasons, including the years people joined the company, not just this year
   - Email addresses and login names (yes, those are ingredients too)
2. Put each ingredient in column A of the **Passwords** tab, with the source in column B. Put one year and one number in the two yellow cells at the top.

### B. Find the recipe

3. Passwords follow recipes. Some people follow the complexity rules: a word, a capital letter, a number, a symbol, for example `Summer2027!`. Others glue long lowercase pieces together: a name, the company, a number, a year. And many companies give every new account a **default password** built by a rule, which nobody ever changes. Write down **three recipes** EXPSEC staff might use, in the recipe rows at the top of the tab.

### C. Mangle

4. The Passwords tab turns each ingredient into variants with formulas: lowercase, plus your number and year, with `@` removed and dots turned into dashes, the classic `Capitalized + year + !`, and letter swaps (`a`→`@`, `o`→`0`). Change the year or the number and every column updates. Check the output.
5. Open the **Usernames** tab, columns L to N. They build a default-password candidate from every email address, using the same year and number. Keep this in mind for after Lab 05.
6. Pick your **top 20** candidates in column H. Order them by how likely you think they are.

### D. Compare (2 minutes)

7. Look at the SecLists project page (https://github.com/danielmiessler/SecLists) and its Passwords folder. How many of your top 20 would appear in a generic list? Which of yours never would?

## Done when

- At least 10 ingredients with sources.
- Three recipes written down.
- A ranked top 20.

## Hints

- Don't post real-looking passwords in chat. Other students get to do this lab too.
- One employee's interests often match the whole company's culture.
- People who work in a city often use its area code or ZIP code in passwords.
- Characters, events and conventions people love make long, memorable and very guessable passwords.
- A default password set on someone's first day often never changes. When did these people join?

## AI assist (optional)

Tools such as CUPP (Common User Passwords Profiler) and CeWL build wordlists from a profile or from a website's own words. An AI tool can do the same job: "Give me 15 common ways people turn the word 'falcon' into a password." Use a neutral word, not a real person's details. Log it in **AI-Log**.

## Real world

In a real test you would build this with tools (CeWL to scrape the site's words, CUPP or a mangling tool such as Mentalist to build variants) and run it with the client's lockout policy in mind. You still have to understand the recipe yourself, or the tool just makes a bigger generic list.

## Take this to the next lab

1. Your ranked top 20 in the **Passwords** tab (column H): Lab 06 tries them in that order, at most 20 per username.
2. The year and number cells at the top of **Passwords**, which feed the default-password candidates in **Usernames** columns L to N: if Lab 05 shows you the rule, you set them, and Lab 06 tries the result.
