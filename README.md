# CS 305 Portfolio – Artemis Financial

## Portfolio Artifact

[CS-305-Artemis-Financial-Practices-for-Secure-Software-Report.docx](https://github.com/user-attachments/files/31359366/CS-305-Artemis-Financial-Practices-for-Secure-Software-Report.docx)

## Artemis Financial and Software Requirements

Artemis Financial is a financial consulting company that creates individualized financial plans for its customers, including savings, retirement, investments, and insurance. The company wanted to modernize its web application while also improving its software security. My work focused on identifying security concerns and improving the application so that information could be verified and transmitted securely.

## What I Did Well

One thing I did well was looking at security from more than one angle instead of relying on a single test or security feature. I recommended AES-256-GCM for protecting sensitive data, implemented SHA-256 for data integrity, configured HTTPS/TLS for secure communication, and used OWASP Dependency-Check to examine known vulnerabilities in the application's third-party dependencies.

Secure coding is important because an application can function correctly and still contain security weaknesses. For a company such as Artemis Financial, software security helps protect sensitive financial information and customer trust. It can also reduce the risk of exposed data, downtime, financial costs, and damage to the company's reputation.

## Vulnerability Assessment

One of the most helpful parts of the vulnerability assessment was using OWASP Dependency-Check. The application could compile and run correctly while still containing known vulnerabilities in older third-party dependencies. The scan reviewed 49 dependencies, including 28 unique dependencies, and identified 13 vulnerable dependencies with 213 vulnerability findings.

Interpreting these results was more challenging than simply checking whether the program worked because I had to understand where the findings came from and whether they were related to my own changes. This showed me why functional testing alone is not enough to determine whether software is secure.

## Increasing Layers of Security

I increased the application's security by using several controls together. I implemented a SHA-256 checksum that could be used to verify whether data had changed. I also configured the Spring Boot application to use HTTPS on port 8443 with a PKCS12 keystore and self-signed certificate. This protected communication between the client and server instead of using an unsecured HTTP connection.

The main security areas addressed by my refactoring were cryptography, client/server communication, APIs, code error handling, and code quality. I also used manual code review and dependency scanning as additional security layers.

In the future, I would continue using manual review and tools such as OWASP Dependency-Check to assess vulnerabilities. Depending on the application, I would also use static and dynamic security testing. I would review the risk of each vulnerability and the available fixes before deciding whether a dependency should be updated, replaced, removed, or addressed with another mitigation technique.

## Functional and Security Testing

After refactoring the application, I made sure it was still functional by compiling and running it successfully in Eclipse. I tested the `/hash` endpoint through HTTPS and confirmed that it displayed the expected data, SHA-256 algorithm, and checksum. I also manually reviewed `SslServerApplication.java` and `application.properties` for syntax, logic, and security problems.

After the refactoring was complete, I ran OWASP Dependency-Check to examine the application's dependencies. The scan found vulnerabilities associated with older third-party dependencies already included in the supplied Spring Boot project. My changes did not add any new third-party libraries, so the refactoring did not introduce new dependency-based vulnerabilities.

I also identified areas that would need to be improved before a real production deployment. The self-signed certificate was appropriate for local testing, but a production application should use a certificate issued by a trusted certificate authority. The keystore password should also be stored using a protected secret-management method instead of directly in the configuration file.

## Resources, Tools, and Coding Practices

Some of the most useful resources and tools from this course were OWASP Dependency-Check, Maven, Java Keytool, Java's `MessageDigest` class, PKCS12 keystores, and Spring Boot's HTTPS configuration. I also used the vulnerability assessment process, manual code review, and functional testing to examine the application from different security areas.

One coding practice I would continue using is relying on established Java security features instead of creating custom cryptographic methods. I would also continue reviewing third-party dependencies and performing security testing after making changes to an application. This project showed me that security should be considered throughout development instead of only being checked after the software is finished.

## What I Would Show an Employer

I would show a future employer my Practices for Secure Software Report because it demonstrates both security analysis and hands-on software development. The project shows that I can research appropriate cryptographic techniques, implement SHA-256 checksum verification, configure HTTPS/TLS using a certificate and keystore, review code after refactoring, and use OWASP Dependency-Check to identify known vulnerabilities.

I would especially highlight the testing process because I did not stop once the application compiled successfully. I tested the functionality, manually reviewed my changes, and completed additional security testing to determine whether my refactoring introduced new vulnerabilities. These are practices I can apply to future software development and testing projects.
