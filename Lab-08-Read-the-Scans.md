# Lab 08 – Read the scans

**Block 8 · 12 minutes · Sheet tab: Services**

## Mission

**These servers are not EXPSEC.** Scanners pointed at expsec.us are out of scope, so Dean scans his own practice lab instead: a few Metasploitable3 servers in AWS. He swept the range 10.0.0.6-21 from Kali (10.0.0.4): 16 addresses, **3 hosts up**. Two of them, 10.0.0.10 and 10.0.0.21, are in the scan PDFs and are today's targets. The third, 10.0.0.6, is a web server we skip today. You watched the recording; you get the output. Turn it into a services inventory, and find where the tools disagree.

## Before the lab: recording assignment (3 minutes)

Right after Dean's recorded demo, look up what these commands do, in an AI tool of your choice or any search:

```
nmap -sS -A 10.0.0.6-21
db_nmap -sS -A 10.0.0.6-21
services
```

- What does each flag do (`-sS`, `-A`, the range `6-21`)?
- What does `db_nmap` add that plain nmap doesn't? What does `services` show?
- **Answer in chat: why scan the range 10.0.0.6-21, not one host?**

## The scans

Both are in the repo's [ARTIFACTS folder](https://github.com/deanbushmiller/Vuln-Assessment-Analyst/tree/master/ARTIFACTS):

- **Scan A:** `LAB-ART-scan-A-metasploit-services.pdf`, the `services` table from Metasploit after `db_nmap`.
- **Scan B:** `LAB-ART-scan-B-nmap-sS-A-full.pdf`, a full `nmap -sS -A 10.0.0.10-21` report with versions, scripts and OS guesses.
- **Scan C (optional, for the fast):** the two Greenbone/OpenVAS reports `LAB-ART-CVE-report-10.0.0.10.pdf` and `LAB-ART-CVE-report-10.0.0.21.pdf`. They are hundreds of pages long. Read only the table of contents.

## Steps

1. Open Scan B. For each host, record in **Services**: Host · Port · Protocol · Service · Version · Seen in (A, B or C).
2. For each host, what operating system does Scan B think it runs? Record it in the Host notes row.
3. Open Scan A. Compare it with your table. Find **at least one port where the two scans disagree**. Mark it in the Disagree column.
4. Why would two scans of the same host disagree? Write two possible reasons in the notes.
5. Mark every service that is an **administrative interface** (database ports, web admin consoles, remote desktop).
6. Head count: look at the last lines of Scan B. How many addresses did it scan, and how many hosts were up? Record it in the 10.0.0.10 Host notes row, next to the recording's last line (16 addresses, 3 hosts up). How do those numbers answer "why not one host?"
7. Fast finishers: the OpenVAS report for 10.0.0.21 lists ports that Scan B doesn't. Find two, and explain why nmap missed them.

## Done when

- At least 15 services in the Services tab.
- One disagreement marked, with two possible reasons.

## Hints

- Note the date and time of each scan.
- nmap scans the 1,000 most common ports unless you tell it otherwise.
- "Closed" and "filtered" mean different things. Look them up.

## AI assist (optional)

Paste **one line** of scan output (never a whole report, never real client data) into an AI tool and ask what the service is and what it is normally used for. Check its answer against the vendor's site. Log it in **AI-Log**.

## Real world

Scanners disagree all the time: services restart, firewalls change, a scan times out. Testers note when and how each result was collected, because "the scanner said so" doesn't hold up in front of a client who says "that port was never open".

## Take this to the next lab

1. Your **Services** inventory, with versions: Lab 09 picks three of its services, matches each version to a CVE and ranks them.
2. Your **Services** admin-interface marks: Lab 09's Business impact column asks what an admin console would control. Keep the whole tab, because [Your next 30 days](Your-Next-30-Days) Mission 2 has you scan your own lab and compare.
