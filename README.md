# Secure-Software-Report
Secure software report for Artemis Financial, a CS 305 project. Covers adding HTTPS with a self signed certificate, a SHA-256 checksum route, and dependency vulnerability testing for a Spring Boot web application.
# CS 305 Portfolio: Artemis Financial Practices for Secure Software Report

**Artifact:** `CS_305_Project_Two_Secure_Software_Report.docx` (the Artemis Financial Practices for Secure Software Report from Project Two)

## Summarize your client and its software requirements

My client was Artemis Financial, a consulting company that builds individual financial plans for savings, retirement, investments, and insurance. The company wanted to modernize its software and protect its clients' data and financial information. Specifically, it wanted a file verification step in the form of a checksum, plus secure communication, added to its existing web application.

## What did you do well, why does secure coding matter, and what value does it add?

I did well at finding problems by reading the code carefully and recording them with the exact file and location. In Project One, I documented 11 findings, including hardcoded database credentials, traffic with no encryption, and endpoints with no authentication, and I wrote a prioritized plan to fix each one. Coding securely matters because small mistakes in code become the way attackers get in. Software security protects a company's clients, helps it meet rules like the FTC Safeguards Rule, and protects its reputation. One breach can cost a company far more than the secure coding would have.

## What part of the vulnerability assessment was challenging or helpful?

Getting the dependency check to run was the most challenging part. The old plugin version couldn't reach the National Vulnerability Database anymore, so I had to upgrade it and add an API key. The most helpful part was the vulnerability assessment process flow diagram, because it gave me a clear list of areas to check instead of reading the code at random.

## How did you increase layers of security, and what would you use in the future?

I added layers in order. First, I turned on HTTPS with a self signed certificate and current TLS versions. Next, I added a SHA-256 checksum route so clients can confirm data arrived unchanged. Then I hardened the settings by limiting TLS versions and hiding error details. In the future, I'd use the OWASP Top 10 and threat modeling methods like STRIDE to decide which risks matter most, and I'd run dependency checks and static analysis tools on every build.

## How did you make sure the code was functional and secure?

I ran the refactored application, opened `https://localhost:8443/hash` in a browser, and confirmed it showed my name, the algorithm, and the checksum. I also checked that the checksum matched an independent SHA-256 calculation. For security, I reviewed the code by hand and then ran the dependency check again. I added no new libraries, so any findings came from the starting code base, mainly old Spring Boot and Tomcat versions, and none came from my changes.

## What resources, tools, or coding practices might help in the future?

Java's `MessageDigest` and `keytool`, Maven, Eclipse, and the OWASP dependency-check plugin were the main tools. The Java Security Standard Algorithm Names list and NIST standards helped me choose a hash algorithm. As coding practices, I'd keep reusing three habits: use standard library cryptography instead of writing my own, keep user input out of sensitive code paths, and handle errors without exposing details.

## What could you show future employers from this assignment?

I could show the report itself, which documents a complete process from reviewing code to testing the fix. I could also show the refactored Spring Boot project with the HTTPS setup and checksum route, along with the dependency check results. Together they show I can assess a real application for security problems, fix them, and explain the work clearly.
