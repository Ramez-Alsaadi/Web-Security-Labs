## Reflected Cross-Site Scripting (XSS)

### Web Application Security Assessment Report

---

### 1. Vulnerability Details

| Field | Details |
|-------|---------|
| Vulnerability | Reflected Cross-Site Scripting (XSS) |
| Severity| Medium |
| CVSS Score| 6.1 / 10.0 |
| CVSS Version| 3.1 |
| CVSS Vector| "CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:N" |
| CWE| CWE-79 – Improper Neutralization of Input During Web Page Generation |
| Platform| PortSwigger Web Security Academy |
| Lab Name| Reflected XSS into HTML context with nothing encoded |
| Assessment Type| Authorized Web Application Security Testing |
| Testing Status| Successfully demonstrated in an authorized training lab |
| Real-World Validation| Not performed |


## 2. Executive Summary

A reflected Cross-Site Scripting (XSS) vulnerability was successfully demonstrated in an authorized training application.


User-controlled input was reflected into the HTML response without appropriate output encoding, allowing JavaScript execution in the browser.


The vulnerability was confirmed using a harmless JavaScript alert. Testing was limited to the PortSwigger Web Security Academy lab environment.


## 3. Vulnerability Description

Reflected Cross-Site Scripting (XSS) occurs when an application processes user-controlled input and includes it in a response without properly handling it for the output contex
If the reflected input is interpreted by the browser as executable JavaScript rather than ordinary text, an attacker may craft a malicious URL and persuade a victim to access it.

Successful exploitation may allow JavaScript to execute within the security context of the vulnerable application. The potential impact depends on the application's functionality, the victim's privileges, available data, and implemented security controls.

During this assessment, the supplied input was reflected into an HTML context without appropriate encoding, allowing the injected JavaScript to execute.

---

## 4. Severity Assessment

**Severity:** Medium
**CVSS v3.1 Base Score:** 6.1 / 10.0

**CVSS Vector:**

"CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:N"

The selected score represents a hypothetical real-world scenario and is not an official risk rating for PortSwigger Web Security Academy or any real organization.

| CVSS Metric| Value| Rationale |
|------------|------|-----------|
| Attack Vector (AV)| Network| The vulnerability is assumed to be exploitable through a network-accessible application. |
| Attack Complexity (AC)| Low| No special conditions are assumed beyond crafting the malicious input. |
| Privileges Required (PR)| None| The assumed vulnerable functionality is accessible without authentication. |
| User Interaction (UI)| Required| A victim must access the crafted URL or interact with the vulnerable functionality. |
| Scope (S)| Changed| The assumed impact may extend beyond the vulnerable component's direct security authority. |
| Confidentiality (C)| Low| Limited information exposure is assumed. |
| Integrity (I)| Low| Limited unauthorized actions or data modification are assumed. |
| Availability (A)| None| No direct availability impact is assumed. |

The final severity of a reflected XSS vulnerability must be determined based on the affected application's functionality, attack scenario, user privileges, and potential impact.

---

## 5. Affected Environment

| Item| Description |
|-----|-------------|
| Platform| PortSwigger Web Security Academy |
| Lab| Reflected XSS into HTML context with nothing encoded |
| Environment| Authorized and isolated training environment |
| Vulnerable Functionality| Search functionality |
| Input Vector| Search query parameter |
| Testing Tools| Web browser and HTTP inspection tools |
| Assessment Scope| Assigned PortSwigger lab instance |

Testing was performed only against the assigned training environment.

No real-world application or organization was assessed.

---

## 6. Proof of Concept (PoC)

### 6.1 Payload

The following payload was used to demonstrate JavaScript execution:
```html
<script>alert(1)</script>
```
The payload attempts to execute JavaScript in the browser and displays an alert dialog.

6.2 Example Request

The vulnerable input was supplied through the search functionality.

Example URL:

`https://YOUR-LAB-ID.web-security-academy.net/?search=<script>alert(1)</script>`

Note: "YOUR-LAB-ID" is a placeholder and must be replaced with the actual assigned lab hostname if a real lab URL is included.

### 6.3 Testing Procedure

1. Open the assigned PortSwigger Web Security Academy lab.
2. Locate the search functionality.
3. Supply the XSS payload through the search input.
4. Submit the input.
5. Observe the browser response.
6. Confirm whether the injected JavaScript executes.
7. Verify that the input is reflected within the returned HTML content.

### 6.4 Observed Result

The supplied payload was reflected into the HTML response without appropriate encoding.

The browser interpreted the injected script as executable JavaScript and displayed the alert dialog.

The successful execution confirmed the reflected XSS vulnerability within the authorized training environment.

### 6.5 Expected Secure Result

The application should handle untrusted input as data rather than executable markup or JavaScript.

The supplied payload should be encoded appropriately for its output context or rendered safely as plain text, preventing JavaScript execution.

---

## 7. Security Impact

If a similar vulnerability exists in a real-world application, potential security impacts may include the following.

### 7.1 Session-Related Data Exposure

An attacker may attempt to access sensitive information available to JavaScript within the victim's browser context.

Session cookie exposure may be possible when cookies are accessible to JavaScript and are not protected by the "HttpOnly" attribute.

Cookies protected by "HttpOnly" cannot be directly read through JavaScript. However, XSS may still allow malicious actions to be performed through the victim's authenticated browser, depending on the application's functionality and security controls.

### 7.2 Unauthorized Actions

JavaScript executing within the vulnerable application's origin may interact with functionality available to the victim.

Depending on the application's authorization controls, this may allow an attacker to initiate actions using the victim's active session.

### 7.3 Phishing and User Manipulation

An attacker may manipulate page content, display deceptive forms, or present fraudulent messages within the trusted application's context.

This could increase the likelihood of users submitting sensitive information or interacting with attacker-controlled content.

### 7.4 Business Impact

Potential business consequences may include:

- Exposure of sensitive customer or business information.
- Unauthorized actions performed through affected user sessions.
- Loss of customer trust.
- Reputational damage.
- Incident response and remediation costs.

These impacts represent potential scenarios and were not demonstrated against a real organization during this assessment.

---

## 8. Evidence

The following evidence is intended to document the successful reproduction of the vulnerability in the authorized training environment.

Evidence 1 — Lab Completion

Description: Screenshot showing the successful completion message for the assigned PortSwigger lab.

"Lab Completion Evidence" ![01-Lab-Success.png](Evidence/01-Lab-Success.png)

---

Evidence 2 — JavaScript Execution

Description: Screenshot demonstrating the execution of the injected JavaScript payload and the resulting alert dialog.

"JavaScript Execution Evidence" ![02-XSS-Execution.png](Evidence/02-XSS-Execution.png)

---

Evidence 3 — Reflected Input

Description: Screenshot showing the supplied input reflected within the application's HTML response.

"Reflected Input Evidence" ![03-Reflected-Input.png](Evidence/03-Reflected-Input.png)

---

## 9. Root Cause Analysis

The vulnerability resulted from unsafe handling of user-controlled input when it was included in the HTML response.

The application failed to properly encode the supplied input for the HTML output context. Consequently, the browser interpreted the injected content as executable JavaScript rather than ordinary text.

The underlying weakness is improper neutralization of user-controlled input during web page generation.

**CWE Classification:**

- **CWE-79:** Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting')

---

## 10. Remediation Recommendations

The following remediation measures are recommended to prevent reflected XSS vulnerabilities.

### Priority 1 — Contextual Output Encoding

Encode untrusted data according to the context in which it is rendered.

For HTML text content, special characters such as "<", ">", "&", and quotes must be handled appropriately so that user input is interpreted as data rather than markup.

For Java applications, OWASP Java Encoder provides context-specific encoding methods.

Example:

import org.owasp.encoder.Encode;

```java
String safeOutput = Encode.forHtmlContent(userInput);
```

```javascript
element.textContent = userInput;
```

```html
<script>alert(1)</script>
```

When inserting the encoded value into HTML text content:

out.write("<p>");
out.write(Encode.forHtmlContent(userInput));
out.write("</p>");

The encoding method must match the output context. HTML text, HTML attributes, JavaScript, and URL contexts require different handling.

Reference:

https://owasp.org/projects/java-encoder/

**Priority 2 — Secure Template Rendering**

Use template engines with secure default escaping mechanisms.

Avoid disabling automatic escaping or rendering untrusted input as raw HTML.

**Priority 3 — Avoid Unsafe DOM Manipulation**

Avoid inserting untrusted data into the DOM through unsafe APIs such as:

element.innerHTML = userInput;

When the intended behavior is to display plain text, prefer:

element.textContent = userInput;

This reduces the risk of interpreting user-controlled input as HTML.

**Priority 4 — Input Validation**

Validate user input according to expected formats and business requirements.

Input validation is a supporting security control and must not replace contextual output encoding.

**Priority 5 — Content Security Policy (CSP)**

Implement an appropriate Content Security Policy to reduce the potential impact of script injection.

CSP should be treated as an additional defense-in-depth measure, not as a replacement for fixing unsafe output handling.

---

## 11. Retest Plan

After remediation, the following tests should be performed to verify that the vulnerability has been addressed.

| Test Case| Expected Result |
|----------|-----------------|
| Submit the original XSS payload| JavaScript must not execute. |
| Inspect the rendered output| Untrusted input must be handled safely. |
| Test normal search functionality| Legitimate search behavior must remain operational. |
| Repeat the original test| The vulnerability must no longer be reproducible. |

Retest Status

Not performed.

The remediation recommendations were not applied to the PortSwigger lab source code. Therefore, a post-remediation security retest was not conducted.

---

## 12. Conclusion

This assessment demonstrated how reflected user input can result in JavaScript execution when an application fails to properly encode data before rendering it into an HTML response.

The exercise provided practical experience in reflected XSS identification, input testing, response analysis, proof-of-concept documentation, impact assessment, and remediation recommendations.

It reinforced the importance of contextual output encoding and safe rendering practices in web application development.

Testing was limited to an authorized training environment. No real-world application or organization was assessed.

---

## 13. References

1. PortSwigger Web Security Academy — Reflected XSS
   https://portswigger.net/web-security/cross-site-scripting/reflected

2. PortSwigger — Preventing XSS
   https://portswigger.net/web-security/cross-site-scripting/preventing

3. OWASP — Cross Site Scripting Prevention Cheat Sheet
   https://cheatsheetseries.owasp.org/cheatsheets/Cross_Site_Scripting_Prevention_Cheat_Sheet.html

4. OWASP Java Encoder
   https://owasp.org/projects/java-encoder

5. CWE-79 — Improper Neutralization of Input During Web Page Generation
   https://cwe.mitre.org/data/definitions/79.html

6. NVD — CVSS v3.1 Calculator
   https://nvd.nist.gov/vuln-metrics/cvss/v3-calculator

---

**Author:** Ramez Alsaadi

**Role:** Cybersecurity Student | Web Application Security

**Assessment Environment:** PortSwigger Web Security Academy

**Report Type:** Educational Security Assessment

**Disclaimer:** This assessment was conducted exclusively within an authorized educational environment. No real-world systems were targeted or tested.
