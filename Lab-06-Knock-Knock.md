# Lab 06 – Knock knock

**Block 6 · 15 minutes · Sheet tab: Credentials**

## Mission

Find out whether any of your username and password candidates actually work. Stop at "yes, I can log in". What you do with the access is Lab 07.

## Wait for GO

Dean switches off the site's rate limiting during the break before this block. **Do not try a single login until Dean types GO in chat.** If you try early, the protection may block your IP address for the rest of class.

## Ground rules

- By hand, in the browser, at `https://expsec.us/wp-login.php`. No scripts, no tools, no browser extensions that automate logins.
- **Maximum 20 attempts per username.** Use your ranked top 20 from Lab 04.
- If an account logs you in: record it, then **log out straight away**. Don't change anything, and don't look around yet.
- If you see a CAPTCHA, a lockout message or a "too many attempts" page, stop and tell Dean in Q&A.

## Steps

1. Pick your top 3 usernames from the **Usernames** tab.
2. For each one, try your passwords in rank order. After each attempt, record a row in **Credentials**: Username · Password tried · Result (Y/N) · Exact error message.
3. **Read the error messages carefully.** Does the login page give a different message for "wrong username" and "wrong password"? If it does, you can tell which usernames exist without knowing any password. Record that as a finding.
4. Try the same password across several usernames before moving to the next password. This is called password spraying. Why would attackers rather do that than try 20 passwords on one account? (Answer in chat.)
5. When you get in: record it, log out, type `BADGE First Blood – <username's initials>` in chat. Don't post the password.

## The defender's view

At the end of the block Dean shares the site's failed-login log. Look for your own attempts in it. Then answer in chat: if you were the SOC analyst, what would you have done, and when?

## Done when

- At least 20 attempts recorded with their results and error messages.
- Your answer about the error messages is in the Notes row at the top of Credentials (cell B2).

## Badges

| Badge | Points | Proof in chat |
|---|---|---|
| First Blood | 25 | A working username (initials only, never the password) |
| Clean Hands | 5 | "Logged in, logged out, changed nothing" |
| Error Reader | 10 | Does the login page tell you which usernames exist? Yes or no, and the two messages you compared |

## Hints

- WordPress accepts either the username or the email address in the login box.
- If none of your passwords work, go back to the recipe. Ask yourself what the whole company has in common, not just one person.
- Earlier testing teams left proof posts on the site ("… as BP"). They tell you which accounts fell before. Were those passwords changed since? Checking whether an old finding was fixed is called a retest, and clients pay for it.
- An EXPSEC account another student got into is still an EXPSEC account, so you may try it too, but rebuild the guess yourself. Asking another student for a password is out of scope.

## AI assist

None. This one is you, a browser and your list.

## Real world

Real tests check the lockout policy first and agree how many attempts are allowed, because locking out the CEO's account during month-end close is how testers get fired. With multi-factor authentication turned on, most of this lab stops working, and that is the most important finding in it.
