# Phishing Email Analysis Report

## Objective

The objective of this task is to identify phishing characteristics in a suspicious email sample and understand how attackers use phishing techniques to steal sensitive information.

---

## Sample Email Overview

**Sender:** [support@paypa1.com](mailto:support@paypa1.com)

**Subject:** Urgent! Your Account Will Be Suspended

The email claims that unusual activity has been detected on the recipient's account and requests immediate verification through a provided link.

---

## Phishing Indicators Identified

### 1. Spoofed Email Address

The sender's email address is `support@paypa1.com`.

The domain attempts to imitate PayPal by replacing the letter **"l"** with the number **"1"**, making it appear legitimate at first glance.

### 2. Urgent and Threatening Language

The email states that the account will be suspended within 24 hours if no action is taken.

This creates fear and pressure, encouraging the recipient to act without verifying the email's authenticity.

### 3. Suspicious URL

The email contains the following link:

`http://paypal-secure-login.verify-user.com`

This is not an official PayPal domain. Legitimate PayPal links would use the official PayPal website domain.

### 4. Generic Greeting

The email begins with "Dear Customer" instead of addressing the recipient by name.

Legitimate organizations often personalize communications with customer information.

### 5. Social Engineering Techniques

The attacker uses fear, urgency, and authority to manipulate the user into clicking the malicious link.

This is a common social engineering tactic used in phishing attacks.

### 6. Lack of HTTPS Security

The provided link uses **HTTP** instead of **HTTPS**, indicating that the connection is not secure.

Legitimate financial institutions typically use HTTPS to protect user data.

---

## Risk Assessment

If a user clicks the malicious link and enters their credentials, attackers may gain unauthorized access to the victim's account and steal sensitive information such as usernames, passwords, and financial details.

---

## Conclusion

Based on the analysis, the email exhibits several clear phishing characteristics, including email spoofing, suspicious links, urgent language, generic greetings, and social engineering tactics. Therefore, this email should be classified as a phishing attempt and should not be trusted.

---

## Outcome

Successfully analyzed a phishing email sample and identified multiple phishing indicators. This task improved understanding of phishing attacks, email spoofing, social engineering, and threat detection techniques.
