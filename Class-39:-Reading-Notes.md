# SQLi with Burp Suite, WebGoat [Understanding SQL Injection, Identification and Prevention] (https://www.varonis.com/blog/sql-injection-identification-and-prevention-part-1/)

- WebGoat is another great tool that can be used to mitigate the risk of SQL injection threats. 

## What is SQL injection?
- "SQL injection (SQLi) is a web security vulnerability that allows an attacker to interfere with the queries that an application makes to its database. This can allow an attacker to view data that they are not normally able to retrieve. This might include data that belongs to other users, or any other data that the application can access. In many cases, an attacker can modify or delete this data, causing persistent changes to the application's content or behavior." (Source: https://portswigger.net/web-security/sql-injection)

## Can you give an example of how a hacker could use SQL injection to gain unauthorized access?
- "In 2016, Epic Games issued a security alert to 800,000 users whose accounts are connected to the firm’s internet forums. Several of the game designer’s forums were temporarily locked down. Consumers were encouraged to reset passwords on any sites with duplicate keys for any of their forums. Epic Games stated the theft was linked to the Unreal Engine and Unreal Tournament forums, with email addresses plus forum-related information among the stolen data. Epic Games also announced a more severe hack affecting Infinity Blade, UDK, earlier Unreal League games, and Gears of War game communities. Attackers acquired access to email accounts, salted hashed credentials, and other information associated with the forums." (Source: https://www.spiceworks.com/it-security/application-security/articles/what-is-sql-injection/)

## What are some ways to prevent SQL injection attacks on a web server?
1. Sufficient and appropriate database user permissions set
2. Extraneous or unused database features disabled
3. Database logging enabled
4. Using filtering options
5. Using parameterization options
6. Application logging
7. Use WAF SQL Injection pre-filters
8. Rate limit to prevent mass SQL Injection attempts
9. Alert on SQL Injection pattern attempts

## Things I want to know more about
- It'd be nice to get some more practice with SQL and various DBs. 