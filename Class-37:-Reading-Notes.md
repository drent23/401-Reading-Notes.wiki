# Automated AppSec with ZAP [Getting Started with Zed Attack Proxy] (https://www.zaproxy.org/getting-started/)

- Application security is an important part of a cybersecurity professionals' responsibilities, and it's important that they understand the available tools that enable risk mitigation.

## What are the three common stages of the Penetration Testing process and what tasks are performed at each one?
1. Explore – The tester attempts to learn about the system being tested. This includes trying to determine what software is in use, what endpoints exist, what patches are installed, etc. It also includes searching the site for hidden content, known vulnerabilities, and other indications of weakness.
2. Attack – The tester attempts to exploit the known or suspected vulnerabilities to prove they exist.
3. Report – The tester reports back the results of their testing, including the vulnerabilities, how they exploited them and how difficult the exploits were, and the severity of the exploitation.

## Explain a “main-in-the-middle proxy” in non-technical terms.
- "It stands between the tester’s browser and the web application so that it can intercept and inspect messages sent between browser and web application, modify the contents if needed, and then forward those packets on to the destination." (Source: https://www.zaproxy.org/getting-started/)

## What are the 2 spiders available for use in ZAP?
1. "The traditional ZAP spider which discovers links by examining the HTML in responses from the web application. This spider is fast, but it is not always effective when exploring an AJAX web application that generates links using JavaScript.

2. For AJAX applications, ZAP’s AJAX spider is likely to be more effective. This spider explores the web application by invoking browsers which then follow the links that have been generated. The AJAX spider is slower than the traditional spider and requires additional configuration for use in a “headless” environment." (Source: https://www.zaproxy.org/getting-started/)

## What situations are they best suited for?
- The traditional spider's best suited for HTML links, and the AJAX spider's best suited for AJAX applications. 

## Things I want to know more about
- I'd like to get some more knowledge on the intricacies of JS and AJAX scripting as it pertains to Web App Security. 