# Lab 02 – Footprint with a browser

**Block 2 · 15 minutes · Sheet tab: Recon-Tech**

## Mission

Find out where EXPSEC lives on the internet and what software it runs, without sending anything a normal visitor wouldn't send. This is passive reconnaissance, the Intelligence Gathering phase of PTES.

## Where to record

One row per fact in **Recon-Tech**: Question · Answer · How I found it (tool or URL) · Evidence (URL or screenshot link) · Passive or active.

## Steps

Work through as many questions as you can in 15 minutes. They get harder as you go.

### A. Who hosts it? (DNS)

1. Look up the domain's records with a web DNS tool. Either works:
   - Google Public DNS: `https://dns.google/query?name=expsec.us&rr_type=A`
   - MXToolbox: https://mxtoolbox.com/SuperTool.aspx
2. Record the **A** record (the IP address).
3. Look up the **NS** records. Which company runs EXPSEC's DNS?
4. Do a reverse lookup on the IP address (MXToolbox "Reverse Lookup", or the PTR record of the IP). The name that comes back tells you the hosting provider and region. Hint: `compute-1` is a region name in disguise.

### B. Who handles their mail?

5. Look up the **MX** records. Which provider receives EXPSEC's email?
6. Look up the **TXT** record for `expsec.us`. Find the SPF line. What does `~all` at the end mean?
7. Look up the TXT record for `_dmarc.expsec.us`. What do you get, and why would an attacker care?

### C. What software runs the site?

8. Open https://sitereport.netcraft.com/?url=https://expsec.us and note hosting, technology and anything about the site's history.
9. On the home page, view the page source (Ctrl+U or Cmd+Option+U). Search the source for `generator`. Which CMS and which version?
10. Open `https://expsec.us/readme.html`. Is it there? What does it tell a visitor?
11. Open your browser's developer tools (F12), Network tab, reload the page, click the first request and read the **response headers**. Which web server is named? Is a programming language version shown?

### D. What doors are open?

12. Open `https://expsec.us/robots.txt`. What does the site ask search engines not to index?
13. Try these in your browser and write down the result (page, error, or "forbidden"):
    - `https://expsec.us/wp-login.php`
    - `https://expsec.us/xmlrpc.php`
    - `https://expsec.us/wp-json/`
    - `https://expsec.us/wp-json/wp/v2/users`
14. The `wp-json` API lists the site's content. Open `https://expsec.us/wp-json/wp/v2/pages` and look at the `slug` and `link` of every page. Which pages exist that you can't reach from the site's menu?

## Done when

You have at least 10 rows in Recon-Tech, each with how you found it.

## Hints

- Every lookup in this lab goes to a public service or to the site itself, exactly as a visitor's browser would. Nothing here is a scan.
- A 401 or 403 response is also an answer. It means a defender closed that door, which is worth recording too.

## AI assist (optional)

Ask an AI tool: "Explain what an SPF record ending in ~all means and what a missing DMARC record allows." Then check its answer against a second source. Log it in **AI-Log**.

## Real world

Testers fill pages of notes from public sources before sending a single packet. The version number you just found is what a scanner would have found too, but you got it without anyone's logs noticing.

## Take this to the next lab

1. Your **Recon-Tech** mail rows (MX, SPF and DMARC): Lab 05 explains why you still don't fake the sender, and Lab 10 can turn them into a finding for Brock.
2. Your **Recon-Tech** rows about the site's doors (the login page, the API results, and the pages wp-json lists that the menu doesn't): Lab 03 opens those hidden pages, and Lab 06 logs in at the login page you checked.
