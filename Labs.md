# Day 1
* Choose a lab setup (for after class setup)
## Reconnaissance 
* Capture user information to build user list
* As we go populate artifact sheet https://docs.google.com/spreadsheets/d/1YprfmzROSUkqpAfGRdNfcSO8mM0FarOXRJ6gg8rVGdg/edit?usp=sharing
## Recon of website expsec.us
* Collect social media or public data
## Load Kali 
* Load user list into Kali with wget https://ceh-v11-20220609.s3.amazonaws.com/expsecusers.txt
* cat expsecusers.txt 
## Load password list into Kali
* https://www.kali.org/tools/seclists/
# Homework: test lab setup & shutdown machine after testing
# Day 2
## Scan host
* msfconsole
* color true
* db_nmap -sS -A 10.0.0.10-21
* db_services
## Vulnerability analysis and data collection
## Exploit
* Identify one service to brute force
* Run hydra against one service
## Depending on day one progress
* Use metasploit some, more, alot