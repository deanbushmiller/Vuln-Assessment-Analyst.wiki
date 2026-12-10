# Lab 07 – What can I do now?

**Block 7 · 15 minutes · Sheet tab: Credentials (capability columns)**

## Mission

Every account is one step in a chain: Guest > User > Admin > SYSTEM or root. Find out how far each working account gets you, and leave proof without doing damage.

No working login? Pair up with someone who has one. They drive, and you both fill your sheets.

## Ground rules

- Look, don't touch. The only change you may make is **one proof post** (step 4).
- Don't change any password, profile, setting, plugin or theme. Don't delete or edit anyone else's content.
- Log out when you're done.

## Steps

1. Log in with a working account.
2. Look at the admin menu on the left. The menu items tell you the account's role. Fill one row in the **Credentials** tab's capability columns, Y or N for each:
   - Write a post · Publish a post · Create a page · Upload media · See the Users list · Change plugins or themes · Change site settings
3. Work out the WordPress role (Subscriber, Contributor, Author, Editor, Administrator) from what you can and can't do. Record it.
4. **Proof post.** If the account can create posts, create one with:
   - Title: `Proof – <your initials> – <today's date> – as <account initials>`
   - Body: `Authorized test, Vuln Assessment class. No other changes made.`
   - Publish it if the account can publish; otherwise save it as a draft.
   - Copy the post's link into the Credentials row.
5. Log out.
6. In chat: which role could do the most damage, and what is the next step in the chain? (Hint: what could an administrator install?)

## Done when

- A full capability row for at least one account.
- A proof post or draft, with its link recorded.

## Hints

- If you can see Plugins or Appearance, you are probably looking at an administrator, and on most real sites that means you can run code on the server. That is where a real tester stops and calls the client.
- The **Profile** page shows things about the account itself (name, email) that may help with other accounts.

## Real world

In a real test, proof is a screenshot with a timestamp and a harmless marker, agreed in advance. Testers also check password reuse: does this person use the same password elsewhere in scope (VPN, mail, cloud console)? That is often how one weak WordPress account becomes a domain compromise.

## Take this to the next lab

1. Your **Credentials** capability row and the role you worked out: Lab 10 uses it for the Impact part of a finding, what an attacker gets with that account.
2. Your proof post link in **Credentials**: Lab 10 cites it as Evidence. Labs 08 and 09 move to Dean's practice lab, so they don't use anything from this lab.
