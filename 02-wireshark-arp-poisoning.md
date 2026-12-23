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
