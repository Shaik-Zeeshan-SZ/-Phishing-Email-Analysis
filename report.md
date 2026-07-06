# Task 2 - Phishing Email Analysis

## Objective
Analyze a suspicious email sample and identify phishing characteristics.

## Email Overview
The email claims to be from Microsoft Security and informs the user about an unusual sign-in attempt. It asks the recipient to verify their account using a provided link.

## Phishing Indicators

### 1. Fake Sender Address
The sender uses **security@microsoft-accountverify.com**, which is not an official Microsoft domain.

### 2. Suspicious Link
The email contains the following link:

http://microsoft-accountverify.com/login

This domain is not owned by Microsoft and could redirect users to a fake login page.

### 3. Urgent Language
The email asks the user to verify the account within **12 hours**, creating pressure to act quickly.

### 4. Generic Greeting
The message begins with **"Dear User"** instead of using the recipient's actual name.

### 5. Email Spoofing
The attacker impersonates Microsoft Security to gain the victim's trust.

### 6. Social Engineering
The email uses fear of account suspension to encourage the user to click the malicious link.

### 7. Insecure URL
The verification link uses **HTTP** instead of **HTTPS**, making it another warning sign.

## Conclusion
The email contains several phishing indicators, including a fake sender address, suspicious URL, urgency, social engineering, and email spoofing. It should be treated as a phishing attempt.
