# XSS with w3af, DVWA [Cross-site scripting] (https://portswigger.net/web-security/cross-site-scripting)
- Web application security is an important field in the cybersecurity industry, and W3AF and DVWA are tools that enable security practitioners to improve their skills of identifying threats and understanding techniques. 

## Explain how a cross-site scripting attack works in non-technical terms.
- Cross-site scripting attacks manipulate vulnerable web sites by sending unsuspecting users malicious code, usually in Javascript. After executing the code, the attacker can gain further access to the application.

## What are the three types of XSS attacks?
1. [Reflected XSS](https://portswigger.net/web-security/cross-site-scripting#reflected-cross-site-scripting), where the malicious script comes from the current HTTP request.
2. [Stored XSS](https://portswigger.net/web-security/cross-site-scripting#stored-cross-site-scripting), where the malicious script comes from the website's database.
3. [DOM-based XSS](https://portswigger.net/web-security/cross-site-scripting#dom-based-cross-site-scripting), where the vulnerability exists in client-side code rather than server-side code.

## If an attacker successfully exploits a XSS vulnerability, what malicious actions would they be able to perform?
1. Impersonate or masquerade as the victim user.
2. Carry out any action that the user is able to perform.
3. Read any data that the user is able to access.
4. Capture the user's login credentials.
5. Perform virtual defacement of the web site.
6. Inject trojan functionality into the web site.

## What are some security controls that can be implemented to prevent XSS attacks?
1. Filter input on arrival. At the point where user input is received, filter as strictly as possible based on what is expected or valid input.
2. Encode data on output. At the point where user-controllable data is output in HTTP responses, encode the output to prevent it from being interpreted as active content. Depending on the output context, this might require applying combinations of HTML, URL, JavaScript, and CSS encoding.
3. Use appropriate response headers. To prevent XSS in HTTP responses that aren't intended to contain any HTML or JavaScript, you can use the Content-Type and X-Content-Type-Options headers to ensure that browsers interpret the responses in the way you intend.
4. Content Security Policy. As a last line of defense, you can use Content Security Policy (CSP) to reduce the severity of any XSS vulnerabilities that still occur.

## Things I want to know more about
- I'd like to get more detailed information on TTPs of XSS. 
