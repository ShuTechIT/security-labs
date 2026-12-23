# Cisco CyberOps Investigation Lab

**Tools:** Sguil, Wireshark, Kibana, FTP analysis

## What I did
In my Cisco CyberOps lab, I started from Sguil alerts, pivoted into Wireshark for deep packet analysis, and used Kibana to trace FTP traffic.

## Why I did it
The goal was to practice a real investigation flow: alert first, then evidence, then a decision.

## How it went
I confirmed a file had been exfiltrated over FTP and isolated the compromised host using the 5-tuple — source IP, destination IP, source port, destination port, and protocol.

## How this helps in a SOC role
That 5-tuple isolation step is exactly what a SOC analyst does to contain a host without shutting down the whole network.

## Screenshots from my LinkedIn post

![Lab screenshot](https://media.licdn.com/dms/image/v2/D4E22AQGtCnFyz4J5lg/feedshare-shrink_800/B4EZOus2B4HwAg-/0/1733802812297?e=1799884800&v=beta&t=9ijg0uWRpZrmyhAS3Hi4B3qlsVie3S-9v0ETHZ_dFLI)
