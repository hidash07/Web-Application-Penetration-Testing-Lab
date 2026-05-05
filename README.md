# 🔐 Web Application Penetration Testing Report

## 📌 Overview

This project documents a black-box penetration test conducted on PortSwigger Web Security Academy labs. The assessment focused on identifying real-world web vulnerabilities such as SQL Injection, Cross-Site Scripting (XSS), and authentication weaknesses.

---

## 🧪 Testing Details

* **Platform:** PortSwigger Web Security Academy
* **Testing Type:** Black-Box Penetration Testing
* **Tool Used:** Burp Suite
* **Methodology:** OWASP Testing Guide

---

## 🚨 Vulnerabilities Identified

### 1. SQL Injection (Critical)

* Authentication bypass using:

```
administrator'--
```

* Full admin access gained without password

---

### 2. Reflected XSS (High)

* Payload:

```
<script>alert(1)</script>
```

* JavaScript executed in browser

---

### 3. Username Enumeration (Medium)

* Response difference revealed valid usernames
* Enabled brute-force attack

---

## ⚠️ Impact

* Account takeover
* Session hijacking
* Data exposure
* Privilege escalation

---

## 🛠️ Remediation

* Use parameterized queries
* Implement input validation
* Add rate limiting & account lockout
* Use Content Security Policy (CSP)

---

## 📊 Conclusion

This project demonstrates real-world web vulnerabilities and highlights the importance of secure coding practices in modern applications.

---

## 📁 Files

* Full report included in repository

---

## 🚀 Skills Demonstrated

* Web Application Penetration Testing
* Burp Suite Usage
* Vulnerability Analysis
* Security Reporting

---
