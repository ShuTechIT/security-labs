# Network Monitoring & Logging Lab

**Tools:** pfSense, Snort, Kiwi Syslog, Splunk, Kali Linux, Infection Monkey

## What I did
I built a small monitoring chain at home. pfSense was my firewall, Snort watched for intrusion attempts, Kiwi Syslog collected the logs, and Splunk is where I searched and monitored them.

## Why I did it
I wanted to see the full path in one place — traffic comes in, the firewall filters it, Snort alerts on bad behavior, logs get collected, and then I investigate in Splunk. Reading about a SIEM is one thing. Watching your own logs land in it is different.

## How it went
I tested it by running simulated attacks with Kali Linux and Infection Monkey, then checked what Snort caught and what showed up in Splunk.

## How this helps in a SOC role
This is the same alert-to-investigation flow a SOC analyst uses every day. I already know how the pieces connect.

## Screenshots from my LinkedIn post

![Lab screenshot](https://media.licdn.com/dms/image/v2/D4E22AQGtUNvAGrZsnw/feedshare-shrink_480/B4EZmOrFXoGoAY-/0/1759035284413?e=1799884800&v=beta&t=jShmOGBdc1ARHybeXdiJVr-Gtx3BX6WSQZDOInw7Tks)

![Lab screenshot](https://media.licdn.com/dms/image/v2/D4E22AQFiAlrXyZ2Pvg/feedshare-shrink_480/B4EZmOrFX2KUAY-/0/1759035284360?e=1799884800&v=beta&t=XpK3Yhkm3bbLicGj29AA3WDAJMhXhKdq11lnQT12rss)

Original LinkedIn post with full screenshots: https://www.linkedin.com/feed/update/urn:li:activity:7377928736387538944/
