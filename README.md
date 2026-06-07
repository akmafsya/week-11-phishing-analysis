# ParrotPost: Phishing Analysis Walkthrough
**TryHackMe Write-Up**

---

## Overview

This room walks through the process of identifying and dissecting a malicious phishing email. The analysis covers visual inspection, email header examination using standard tools, and manual deobfuscation of the attached payload. Mastering these techniques makes it significantly easier to detect and respond to phishing attacks in real-world environments.

---

## Learning Objectives

- Understand what email headers are and get familiar with the most commonly referenced ones.
- Use dedicated tools to inspect and analyse suspicious emails and their attachments.
- Identify and understand various obfuscation methods found in malicious HTML, CSS, and JavaScript code.

---

## Task 3 — Email Header Analysis

### Getting Started

Download the task files and open the `.eml` file in any text editor to begin examining the raw email headers.

![email_header_raw_text_editor](images/email_header_raw_text_editor.png)

### Analysing the Headers

Once the file is open, look through the header fields carefully. Several key pieces of information can be extracted here.

![email_header_analysis_tool_output](images/email_header_analysis_tool_output.png)

**Findings:**

- **IP Address found:** `109.205.120.0`

To get more context on this IP, look it up on [VirusTotal](https://www.virustotal.com).

![virustotal_ip_lookup_result](images/virustotal_ip_lookup_result.png)

The lookup reveals the IP belongs to a network in **Latvia** (country code: LV), registered under the autonomous system *SIA BITE Latvija* via RIPE NCC.

---

### Questions & Answers

**Q1. According to the IP address, what country is the sending email server associated with?**

Looking further into the header reveals the `Reply-To` field is set to a different address than the `From` field — a classic phishing red flag. Attackers do this so that any replies from the victim land in a mailbox they control rather than the spoofed sender.

Also of note: a `Content-Disposition` header reveals an attachment named `ParrotPostACTIONREQUIRED.htm` — an HTML file that could be used to serve a fake login page.

![email_header_reply_to_and_custom_header](images/email_header_reply_to_and_custom_header.png)

> **Q1 Answer:** `Latvia`

---

**Q2. If Paul replies to this email, which email address will his reply be sent to?**

> **Q2 Answer:** `no-reply@postparr0t.thm`

---

**Q3. What is the value of the custom header in the email?**

The `X-Custom-Header` field visible in the raw headers contains a flag value.

> **Q3 Answer:** `THM{y0u_f0und_7h3_h34d3r}`

---

## Task 4 — Email Attachment Analysis

### Opening the Attachment

The attachment `ParrotPostACTIONREQUIRED.htm` is an HTML file designed to render in a web browser. Open it in a text editor (Sublime Text, VS Code, Notepad++ — anything works).

**Q4. What encoding scheme is used to obfuscate the web page contents?**

Inside the file, a JavaScript variable named `b64` is assigned a very long string of seemingly random characters. The variable name itself is a hint. Base64-encoded data uses the characters `A–Z`, `a–z`, `0–9`, `+`, `/`, and `=` for padding — all of which are present here.

> **Q4 Answer:** `base64`

---

**Q5. What is the built-in JavaScript function used to decode the web page before writing it to the page?**

Reviewing the source code further:

![html_attachment_source_code](images/html_attachment_source_code.png)

The relevant line is:

```javascript
document.write(unescape(atob(b64)));
```

Breaking it down:
- `atob(b64)` — decodes the Base64 string into binary data.
- `unescape()` — converts any percent-encoded characters back to their original form.
- `document.write()` — renders the decoded content directly into the page.

> **Q5 Answer:** `atob()`

---

**Q6. After the initial base64 decoding, what is the value of the leftover base64 encoded comment?**

Copy the entire value of `b64` and paste it into [CyberChef](https://gchq.github.io/CyberChef/) using the **From Base64** recipe. After decoding, scan the output — there is a Base64-encoded comment buried within it.

![cyberchef_base64_decode_output](images/cyberchef_base64_decode_output.png)

Decode that comment through CyberChef again to reveal the hidden flag.

> **Q6 Answer:** `THM{d0ubl3_3nc0d3d}`

---

## Task 5 — HTML Obfuscation

Inside the decoded HTML content, **HTML entity encoding** has been applied. This technique replaces characters with their HTML entity equivalents (e.g., `&lt;` for `<`), which reduces readability and complicates analysis.

Use CyberChef's **From HTML Entity** filter to decode it.

![html_entity_decode_cyberchef](images/html_entity_decode_cyberchef.png)

**Q7. After decoding the HTML entity characters, what is the text inside the `<h1>` tag?**

> **Q7 Answer:** `ParrotPost Secure Webmail Login`

---

## Task 6 — CSS Obfuscation

The CSS within the file has been **minified** — all unnecessary whitespace, newlines, and comments have been stripped out to make it harder to read and reverse-engineer.

**Q8. What is the reverse of CSS Minify?**

> **Q8 Answer:** `CSS Beautify`

---

## Task 7 — JavaScript Obfuscation

Similarly, the JavaScript has been minified. To make it readable again, copy everything between the `<script>` and `</script>` tags and paste it into [Beautifier.io](https://beautifier.io) or use CyberChef's **JavaScript Beautify** operation.

![js_beautified_output](images/js_beautified_output.png)

**Q9. What is the URL that receives the login request when the login form is submitted?**

After beautifying the code, the form's submission handler becomes readable and reveals the credential capture endpoint.

> **Q9 Answer:** `http://evilparrot.thm:8080/cred-capture.php`

---

**Q10. What is the JavaScript property that can redirect the browser to a new URL?**

> **Q10 Answer:** `window.location.href`

---

## Task 8 — Putting It All Together

### Step-by-Step

**Step 1:** Open `ParrotPostACTIONREQUIRED.htm` in a browser.

![open_htm_file_in_browser](images/open_htm_file_in_browser.png)

**Step 2:** Open DevTools and switch to the **Network** tab before submitting anything.

**Step 3:** Enter fake credentials and submit the form, then observe the network traffic captured in DevTools.

![network_tab_credential_capture_traffic](images/network_tab_credential_capture_traffic.png)

The credentials are passed as parameters in a GET request to `/cred-capture.php` — meaning they are visible in plain text in the URL, making this trivial to intercept.

**Step 4:** Check the **Response** tab of that request.

---

**Q11. What is the flag you receive after sending fake credentials to the `/cred-capture.php` endpoint?**

> **Q11 Answer:** `THM{c4p7ur3d_y0ur_cr3d5}`

---

**Q12. What is the path on the web server hosting the log of captured credentials?**

The response reveals that stolen credentials are being written to a text file on the attacker's server.

> **Q12 Answer:** `/creds.txt`

---

**Q13. Based on the log, what is Chris Smith's password?**

Visit `http://evilparrot.thm:8080/creds.txt` to view the stored credential log.

![creds_txt_log_file](images/creds_txt_log_file.png)

> **Q13 Answer:** `FlyL1ke!A~Bird`

---

## Conclusion

This room demonstrated a full phishing analysis pipeline — from identifying suspicious header fields and tracing the origin IP, to deobfuscating a multi-layered payload using Base64, HTML entities, CSS beautification, and JavaScript analysis. Each layer of obfuscation serves to slow down analysts and evade detection tools. Understanding these techniques is essential for anyone working in blue team or SOC roles.

---
