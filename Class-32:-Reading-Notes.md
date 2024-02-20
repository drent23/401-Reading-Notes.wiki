# Malware Traffic Analysis with Wireshark [What is Malware Analysis?] (https://www.toolbox.com/security/data-security/articles/what-is-malware-analysis-definition-types-stages-best-practices/)

- Malware traffic analysis is an important task that cybersecurity professionals perform to prevent data loss and minimize threats

## You just started a new job as a Malware Analyst. Explain your job responsibilities to a family member.
- Well, if it were MY family, I'd tell them to mind their business and don't worry about how I make my money, but, if someone other than them were asking with genuine interest and not just concerned with my bank account, I'd describe it as a tedious but financially rewarding career that entails "dissecting malware to understand its core components and source code, investigating its characteristics, functionality, origin, and impact to mitigate the threat and prevent future occurrences.” 

## What are the six steps of the Malware Analysis process? What’s a good mnemonic you can use to remember it?
1. Capture the malware:  Before the actual analysis, you need access to a malicious piece of code in an uncompressed format. You can use a tool like HoneyDB to [attract malware and capture it](https://www.spiceworks.com/security/endpoint-security/articles/best-malware-software-features-recommendations-2020/) in an investigation-friendly environment.  
2. Build a malware lab:  A malware analysis lab is a safe environment where you can test different malware functionalities without any risk to nearby files. Typically, malware labs rely on [virtual machines (VMs)](https://www.spiceworks.com/tech/virtualization/articles/lower-cost-of-virtual-machines-to-boost-uptake/) to sandbox the entire exercise.  
3. Install your tools:  You can use several tools to analyze malware, including open-source and paid options. There is plenty of support to be found on GitHub. You could also use Cuckoo Sandbox and other equivalent analysis enablers. These tools must be installed in your VMs.  
4. Record the baseline:  Before running the malware, assess the operating environment and document it as your baseline. The tools installed in the VMs will help here — running these same tools later (after the malware is activated) indicates malware behavior and impact.  
5. Commence your investigation:  There are several phases involved in the investigation step. Some require intense manual involvement, while others can gain from [automation tools](https://www.spiceworks.com/tech/devops/articles/top-open-source-automation-testing-tools/). Take the malware apart before initiating these phases to reveal its properties at every layer.  
6. Document the results:  Depending on the tools you’re using, you will have detailed information on malware behavior, tendencies, and interaction patterns with its surrounding digital environment. Consolidate these results into an [exhaustive document](https://www.spiceworks.com/collaboration/content-collaboration/articles/enterprise-document-management-system/) that forms the deliverable for your malware analysis exercise.
- If I had to create a mnemonic for them, I'd say "Catching Bad Intentions Requires Constant Diligence." 

## You are tasked with analyzing a new malware sample. Which type of malware analysis would you conduct first and why?
- I believe I'd first conduct a dynamic analysis in order to get a better understanding of how it'd play out in a sandbox environment, and that should convey its "end goal" on a production environment. 

## Things I want to know more about
- I'd like to get some more practice with malware analysis, and I'm going to search for videos that show DMAs in action.  