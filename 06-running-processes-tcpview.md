# Running Processes & Network Activity

**Tools:** TCPView, Sysinternals, Firefox

## What I did
I used TCPView from Sysinternals to watch Firefox network activity — process IDs, protocols, and the ports it opened.

## Why I did it
I wanted to connect a process on the host to the connections it makes, the same view an analyst needs on a possibly infected machine.

## How it went
I matched PIDs to live connections and checked which ports and protocols were normal for browsing.

## How this helps in a SOC role
On an endpoint alert, knowing which process owns a suspicious connection is the first question.

## Screenshots from my LinkedIn post

![Lab screenshot](https://media.licdn.com/dms/image/v2/D4E22AQGPFfuGdKmp7Q/feedshare-shrink_800/feedshare-shrink_800/0/1731782856363?e=1799884800&v=beta&t=fSGZ6lmTf2ooHbFCJDg47cyazEg4Ivcg7-aKOpalb68)
