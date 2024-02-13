# Persistence [PowerShell Empire No Longer Maintained] (https://www.bleepingcomputer.com/news/security/powershell-empire-framework-is-no-longer-maintained/)
- Persistence is an important step in the cyber kill chain as it concerns maintaining a presence in an exploited network.  Once attackers have gained access to digital resources, they oftentimes try to maintain control using various methods.

## What is one of the major advantages of PowerShell Empire?
- "One of its major advantages is that it uses encrypted communication with the command-and-control server and made it difficult to detect its traffic, especially in large networks." (Source: https://www.bleepingcomputer.com/news/security/powershell-empire-framework-is-no-longer-maintained/)

## What are some of the APT groups that have been known to use PS Empire and into which step of the Cyber Kill Chain does the use of PS Empire fall?
- "APT group Hades used Empire in its Olympic Destroyer campaign during the 2018 edition of the Winter Olympics in South Korea, and, at the end of 2018, the FIN7 cybercrime group also used the Empire framework, not just on the Cobalt Strike threat emulation software." (Source: https://www.bleepingcomputer.com/news/security/powershell-empire-framework-is-no-longer-maintained/). I believe PS Empire falls into the Command-and-Control step of the cyber kill chain. 

## What are the four main components needed to pull off an attack using PS Empire?
1. Listener: the listener is a process which listens for a connection from the machine we are attacking. This helps Empire send the loot back to the attacker’s computer.
2. Stager: A stager is a snippet of code that allows our malicious code to be run via the agent on the compromised host.
3. Agent: An agent is a program that maintains a connection between your computer and the compromised host.
4. Module: These are what execute our malicious commands, which can harvest credentials and escalate our privileges as mentioned above.
(Source: https://www.hackingarticles.in/hacking-with-empire-powershell-post-exploitation-agent/)

## Things I want to know more about
- I would like to get more hands-on practice with PowerShell and PS Empire. 