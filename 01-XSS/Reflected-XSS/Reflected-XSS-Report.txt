Reflected Cross-Site Scripting (XSS)

Security Assessment Report

---

1. Vulnerability Details

Field| Details
Vulnerability| Reflected Cross-Site Scripting (XSS)
Severity| Medium
CVSS Score| 6.1 / 10.0
CVSS Version| 3.1
CVSS Vector| "CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:N"
CWE| CWE-79 – Improper Neutralization of Input During Web Page Generation
Affected Environment| PortSwigger Web Security Academy
Lab Name| Reflected XSS into HTML context with nothing encoded
Assessment Type| Authorized Web Application Security Testing
Status| Successfully demonstrated in a training lab
Real-World Validation| Not performed

---

2. Executive Summary

A reflected Cross-Site Scripting (XSS) vulnerability was identified in the assigned training application.
User-controlled input was reflected into the HTML response without appropriate output encoding, allowing JavaScript execution in the browser.
Successful exploitation was demonstrated using a harmless JavaScript alert, confirming the vulnerability within the authorized lab environment.

---

3. Vulnerability Description

Reflected Cross-Site Scripting (XSS) occurs when an application processes user-controlled input and includes it in an HTTP response without correctly encoding it for the output context.

When the browser interprets the reflected input as executable JavaScript rather than ordinary text, an attacker may craft a malicious URL and persuade a victim to open it.

Successful exploitation may allow JavaScript to execute within the security context of the vulnerable application. The potential impact depends on the application's functionality, the victim's privileges, browser security controls, and the accessibility of sensitive data.

This assessment demonstrates a reflected XSS vulnerability in an HTML context where the supplied input was not encoded.

---

4. Severity Assessment

Severity: Medium

CVSS v3.1 Base Score: 6.1

Vector:

"CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:N"

The selected score represents a hypothetical real-world scenario with the following characteristics:

Metric| Value| Rationale
Attack Vector (AV)| Network| The attack can be delivered through a network-accessible web application.
Attack Complexity (AC)| Low| No special conditions or advanced techniques are assumed beyond crafting the malicious input.
Privileges Required (PR)| None| The assumed vulnerable functionality is accessible without authentication.
User Interaction (UI)| Required| A victim must access the crafted URL or trigger the vulnerable functionality.
Scope (S)| Changed| Script execution in the victim's browser may affect resources beyond the vulnerable page's direct control.
Confidentiality (C)| Low| Limited information exposure is assumed.
Integrity (I)| Low| Limited unauthorized actions or content manipulation are assumed.
Availability (A)| None| No direct availability impact is assumed.

The score is based on a hypothetical application scenario and is not an official risk rating for PortSwigger Web Security Academy or a real organization.

---

5. Affected Environment

Item| Description
Platform| PortSwigger Web Security Academy
Lab| Reflected XSS into HTML context with nothing encoded
Testing Environment| Authorized, isolated training lab
Input Vector| URL search parameter
Browser| Web browser
Testing Tool| Browser and HTTP inspection
Target| Assigned PortSwigger lab instance

---

6. Proof of Concept (PoC)

6.1 Payload

The following payload was used to demonstrate JavaScript execution:

<script>alert(1)</script>

6.2 Example Request URL

https://YOUR-LAB-ID.web-security-academy.net/?search=<script>alert(1)</script>

Replace "YOUR-LAB-ID" with the actual assigned lab hostname.

The payload is supplied through the "search" query parameter.

6.3 PoC Execution

1. Open the assigned PortSwigger lab instance.
2. Locate the search functionality.
3. Insert the payload into the search parameter.
4. Submit the request.
5. Observe the resulting browser behavior.
6. Confirm that the JavaScript alert is executed.
7. Review the returned HTML and verify that the supplied input is reflected in the response.

6.4 Observed Result

The injected input was reflected into the HTML response without appropriate encoding.

The browser interpreted the injected script as executable JavaScript and displayed the alert dialog.

6.5 Expected Secure Result

The application should treat untrusted input as data rather than executable HTML or JavaScript.

The supplied payload should be safely encoded for the output context or rendered as plain text, preventing execution.

---

7. Security Impact

If a similar vulnerability exists in a real application, the potential impact may include:

7.1 Session-Related Data Exposure

An attacker may attempt to access sensitive data available to JavaScript within the victim's browser context.

Session cookie exposure is possible when the relevant cookies are accessible to JavaScript and are not protected by the "HttpOnly" attribute.

Cookies protected by "HttpOnly" cannot be directly read through JavaScript, although XSS may still allow malicious actions through the victim's authenticated browser.

7.2 Unauthorized Actions

JavaScript executing within the vulnerable application's origin may interact with application functionality available to the victim.

Depending on the application and its authorization controls, this may allow an attacker to initiate actions using the victim's active session.

7.3 Phishing and User Manipulation

The attacker may manipulate page content, display deceptive forms, or present fraudulent messages within the trusted application's context.

This may increase the likelihood of users submitting sensitive information to attacker-controlled destinations.

7.4 Business Impact

Potential consequences for an organization may include:

- Exposure of sensitive customer or business information.
- Unauthorized actions performed through affected user sessions.
- Loss of customer trust.
- Reputational damage.
- Incident response and remediation costs.

These impacts are potential scenarios. They were not demonstrated against a real organization during this assessment.

---

8. Evidence

Evidence collected from the authorized training environment will be included below.

Evidence 1 — Lab Completion

Description: Screenshot showing successful completion of the PortSwigger lab.

"Evidence 1 - Lab Completion" (Evidence/01-Lab-Success.png)

---

Evidence 2 — JavaScript Execution

Description: Screenshot demonstrating successful execution of the injected JavaScript payload and the resulting alert dialog.

"Evidence 2 - XSS Execution" (Evidence/02-XSS-Execution.png)

---

Evidence 3 — Reflected Input

Description: Screenshot showing the supplied payload reflected within the HTML response.

"Evidence 3 - Reflected Input" (Evidence/03-Reflected-Input.png)

---

9. Root Cause Analysis

The vulnerability was caused by unsafe handling of user-controlled input when it was included in the HTML response.

The application failed to properly encode the supplied input for the HTML output context. As a result, browser interpretation of the response allowed the injected script to execute.

The underlying security weakness is the improper neutralization of user-controlled input during web page generation.

CWE Classification:

CWE-79 — Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting')

---

10. Remediation

Recommended remediation measures are prioritized below.

Priority 1 — Contextual Output Encoding

Encode untrusted data according to the context in which it is rendered.

For HTML text content, special characters such as "<", ">", "&", and quotes must be encoded appropriately so that user input is interpreted as data rather than markup.

In Java applications, OWASP Java Encoder provides context-specific encoding methods.

Example using OWASP Java Encoder:

import org.owasp.encoder.Encode;

String safeOutput = Encode.forHtmlContent(userInput);

When inserting the encoded value into HTML text content:

out.write("<p>");
out.write(Encode.forHtmlContent(userInput));
out.write("</p>");

This example demonstrates encoding for HTML text content. The correct encoding method must be selected according to the actual output context.

Reference:

https://owasp.org/projects/java-encoder/

Priority 2 — Use Secure Template Rendering

Use template engines and their safe default escaping mechanisms.

Avoid disabling automatic escaping or rendering untrusted data as raw HTML.

Priority 3 — Avoid Unsafe DOM Manipulation

Avoid inserting untrusted input into the DOM using unsafe APIs such as:

element.innerHTML = userInput;

When the intended behavior is to display plain text, prefer:

element.textContent = userInput;

Priority 4 — Input Validation

Validate user input against the expected format and business requirements.

Input validation is a supporting security control and should not replace contextual output encoding.

Priority 5 — Content Security Policy (CSP)

Implement an appropriate Content Security Policy to reduce the impact of script injection.

CSP should be treated as an additional defense-in-depth measure, not as a replacement for fixing unsafe output handling.

---

11. Retest Plan

After remediation, the following checks should be performed:

Test| Expected Result
Submit the original XSS payload| JavaScript must not execute.
Inspect the rendered output| Input must be handled safely.
Verify normal search functionality| Legitimate functionality must remain operational.
Repeat the original test| The vulnerability must no longer be reproducible.

Retest Status

Not performed against a remediated PortSwigger application.

The secure coding examples above are remediation guidance and were not applied to the PortSwigger lab source code.

---

12. Conclusion

This lab demonstrated how reflected user input can result in JavaScript execution when an application fails to properly encode data before rendering it into an HTML response.

The exercise provided practical experience with reflected XSS identification, payload testing, response analysis, proof-of-concept documentation, impact assessment, and remediation strategies.

It also reinforced the importance of contextual output encoding and safe rendering practices in web application development.

Testing was limited to an authorized training environment. No real-world application or organization was assessed.

---

13. References

- PortSwigger Web Security Academy — Reflected XSS
  https://portswigger.net/web-security/cross-site-scripting/reflected

- PortSwigger — Preventing XSS
  https://portswigger.net/web-security/cross-site-scripting/preventing

- OWASP Cross Site Scripting Prevention Cheat Sheet
  https://cheatsheetseries.owasp.org/cheatsheets/Cross_Site_Scripting_Prevention_Cheat_Sheet.html

- OWASP Java Encoder
  https://owasp.org/projects/java-encoder

- CWE-79 — Improper Neutralization of Input During Web Page Generation
  https://cwe.mitre.org/data/definitions/79.html

- National Vulnerability Database — CVSS v3.1 Calculator
  https://nvd.nist.gov/vuln-metrics/cvss/v3-calculator

---

Author: Ramez Alsaadi
Role: Cybersecurity Student | Web Application Security
Assessment Environment: PortSwigger Web Security Academy
Report Type: Educational Security Assessment
