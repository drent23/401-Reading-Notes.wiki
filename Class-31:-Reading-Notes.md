# Malware Detection with YARA Rules [What Are YARA Rules?] (https://archerint.com/what-are-yara-rules/)
 [Threat Hunting using YARA] (https://www.geeksforgeeks.org/threat-hunting-using-yara/)

-

## What is the main goal of Threat Hunting and how is it different from traditional threat monitoring?
- "Threat hunting is a proactive approach to identifying and mitigating cyber threats that have already entered an organization’s network. It involves actively searching for indicators of compromise (IOC) and signs of malicious activity that may not have been detected by traditional security measures such as antivirus software or firewalls. Threat hunters use a variety of techniques to detect and analyze potential threats, including analyzing log files, network traffic, and system configurations. They may also use tools such as[ threat intelligence](https://www.geeksforgeeks.org/threats-and-vulnerabilities-in-federated-learning/) feeds, [security incident and event management (SIEM) systems](https://www.geeksforgeeks.org/understanding-security-event-management/), and malware analysis tools to help identify potential threats. The goal of threat hunting is to detect and mitigate threats as early as possible in the attack life cycle before they can do significant damage. It is an important part of an organization’s overall cybersecurity strategy and can help reduce the risk of successful attacks and data breaches." Threat analysis is more reactive to understand various threats and risks. (Source: https://www.geeksforgeeks.org/threat-hunting-using-yara/)

## What are the four types of YARA rules and what does each one of them use to identify and classify malicious software?
1. String-based rules: These rules use strings of text, either as literal values or as regular expressions, to identify malware. For example, you might use a string-based rule to detect malware that contains a specific string of characters in its code.
2. File metadata-based rules: These rules use metadata about the files being analyzed to identify malware. For example, you might use a file metadata-based rule to detect a particular file type or to identify files that have been created or modified within a specific time period.
3. Hash-based rules: These rules use cryptographic hashes to identify malware. A cryptographic hash is a unique representation of the contents of a file, and if any part of the file changes, the hash will also change. Hash-based rules can be used to detect malware that has been modified or disguised in an attempt to evade detection.
4. Network-based rules: These rules use network traffic data, such as IP addresses or ports, to identify malware. For example, you might use a network-based rule to detect malware that is communicating with a specific IP address or port. (Source: https://www.geeksforgeeks.org/threat-hunting-using-yara/)

## How are YARA rules similar to how Anti-Virus programs detect malicious software?
- YARA rules must be updated as threat actors and malware change and advance their techniques.  It's not a one trick pony. 

## Things I want to know more about
- I'm looking forward to the lab to gain more familiarity. 