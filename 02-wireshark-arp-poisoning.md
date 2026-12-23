# ARP Poisoning Analysis with Wireshark

**Tools:** Security Onion, ARPspoof, Wireshark, pfSense

## What I did
I set up Security Onion as a man-in-the-middle between a Windows machine and my pfSense gateway, then ran an ARPspoof attack against it.

## Why I did it
ARP poisoning is easy to read about and hard to picture. I wanted to actually see traffic get redirected through the attacker machine.

## How it went
I captured the traffic in Wireshark and analyzed how packets were redirected, and what that looks like on the wire compared to normal traffic.

## How this helps in a SOC role
In a SOC, this is how you confirm a man-in-the-middle attack instead of guessing from an alert.

## Screenshots from my LinkedIn post

![Lab screenshot](https://media.licdn.com/dms/image/v2/D4E22AQFgJR-C-JZh4w/feedshare-shrink_480/B4EZRXb6dIHsAY-/0/1736633723476?e=1799884800&v=beta&t=Miru3XdptvqbkZw5tUjfxAcMnqYlX3Mk7uiM6FGTGnU)

![Lab screenshot](https://media.licdn.com/dms/image/v2/D4E22AQETOkjuJv5jUw/feedshare-shrink_480/B4EZRXb6dVGYAc-/0/1736633723420?e=1799884800&v=beta&t=XPqEMFcQaw7uI2OXSZYb_peA30VZZwi1Pf6O5CrxvNU)

Original LinkedIn post with full screenshots: https://www.linkedin.com/feed/update/urn:li:activity:7283969781173518336/
