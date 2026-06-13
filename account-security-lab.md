# Account Security and MFA Lab

**Date:** 2026-06-13
**Project:** 18 – Account Security and MFA
**Certification Objective:** CompTIA A+ 220-1202 2.1 / Security+ SY0-701 2.4

---

## Project Overview

This project focused on account security, authentication factors, multi-factor authentication, and Linux password complexity using PAM.

Account security is important because weak passwords, reused passwords, and missing MFA are common reasons accounts get compromised.

---

## What is Authentication?

Authentication is the process of proving that a user is who they claim to be.

Common authentication examples:

* Password login
* PIN login
* Fingerprint login
* Security key login
* MFA code from authenticator app

---

## Authentication Factors

| Factor             | Meaning                                 | Example                                |
| ------------------ | --------------------------------------- | -------------------------------------- |
| Something you know | Information only the user knows         | Password, PIN                          |
| Something you have | A physical or digital item the user has | Phone, smart card, security key        |
| Something you are  | Biometric identity                      | Fingerprint, face scan                 |
| Somewhere you are  | Location-based authentication           | Login allowed from specific country/IP |
| Something you do   | Behavior pattern                        | Typing pattern, gesture                |

---

## What is MFA?

MFA means Multi-Factor Authentication. It requires more than one proof of identity before login.

Example:

```text
Password + Authenticator App Code
```

This is stronger than only using a password.

---

## Why MFA Matters

If an attacker steals a password, MFA can still block the login because the attacker also needs the second factor.

MFA helps protect against:

* Password theft
* Phishing
* Credential stuffing
* Brute-force attacks
* Account takeover

---

# MFA Documentation for Three Accounts

## Account 1: GitHub

**MFA Method:** Authenticator app or security key
**Purpose:** Protect GitHub repositories and portfolio projects

### Setup Process

1. Open GitHub account settings.
2. Go to Password and Authentication.
3. Choose two-factor authentication.
4. Scan QR code with authenticator app.
5. Enter verification code.
6. Save recovery codes securely.

### Security Benefit

GitHub MFA protects repositories from unauthorized access, even if the password is stolen.

---

## Account 2: Google Account

**MFA Method:** Authenticator app, phone prompt, or security key
**Purpose:** Protect Gmail, Drive, YouTube, and account recovery access

### Setup Process

1. Open Google Account settings.
2. Go to Security.
3. Select 2-Step Verification.
4. Add authenticator app or phone prompt.
5. Confirm login code.
6. Save backup codes securely.

### Security Benefit

Google MFA protects email access. This is very important because email is often used to reset passwords for other accounts.

---

## Account 3: Microsoft Account

**MFA Method:** Microsoft Authenticator or security key
**Purpose:** Protect Windows, OneDrive, Outlook, and Microsoft services

### Setup Process

1. Open Microsoft account security settings.
2. Go to Advanced security options.
3. Add a new sign-in or verification method.
4. Choose Microsoft Authenticator or another MFA method.
5. Confirm the setup.
6. Save recovery options securely.

### Security Benefit

Microsoft MFA protects access to Windows-related services and cloud files.

---

## MFA Safety Notes

Do not store MFA backup codes in public places.

Never share:

* MFA codes
* Backup codes
* Passwords
* Recovery keys
* Authenticator QR codes

Backup codes should be stored offline or inside a trusted password manager.

---

# Linux PAM Password Complexity Lab

## What is PAM?

PAM stands for Pluggable Authentication Modules. It controls authentication rules on Linux systems.

PAM can be used to enforce:

* Password complexity
* Password length
* Login rules
* Authentication modules
* Account security policies

---

## PAM Package Installed

The password quality module was installed using:

```bash
sudo apt install libpam-pwquality -y
```

This package allows Linux to enforce password strength rules.

---

## PAM Configuration Backup

Before changing PAM configuration, a backup was created:

```bash
sudo cp /etc/pam.d/common-password /etc/pam.d/common-password.bak-project18
```

This is important because PAM mistakes can break login authentication.

---

## Password Complexity Policy

A project policy file was created:

```text
/etc/security/pwquality.conf.d/99-project18.conf
```

Policy used:

```text
minlen = 12
ucredit = -1
lcredit = -1
dcredit = -1
ocredit = -1
retry = 3
```

---

## Policy Explanation

| Setting        | Meaning                                 |
| -------------- | --------------------------------------- |
| `minlen = 12`  | Password must be at least 12 characters |
| `ucredit = -1` | Requires at least one uppercase letter  |
| `lcredit = -1` | Requires at least one lowercase letter  |
| `dcredit = -1` | Requires at least one digit             |
| `ocredit = -1` | Requires at least one symbol            |
| `retry = 3`    | User gets 3 attempts                    |

---

## PAM Verification

PAM password quality was verified using:

```bash
grep pam_pwquality /etc/pam.d/common-password
```

The system showed:

```text
password requisite pam_pwquality.so retry=3
```

This confirms that PAM password quality checking is active.

---

## Test User Created

A test user was created for password policy testing:

```bash
sudo useradd -m mfa-labuser
sudo passwd mfa-labuser
```

A weak password was tested first. The weak password was rejected because it did not meet the complexity requirements.

A stronger password was then accepted after meeting the configured rules.

---

## Good Password Rules

A strong password should be:

* At least 12 characters
* Not reused
* Not based on personal information
* Mixed with uppercase and lowercase letters
* Mixed with numbers and symbols
* Stored in a password manager

Example pattern:

```text
LongWord + Number + Symbol + ExtraWords
```

Do not use real personal information in passwords.

---

## Account Security Best Practices

| Practice                     | Why It Matters                                  |
| ---------------------------- | ----------------------------------------------- |
| Use MFA                      | Stops many account takeover attempts            |
| Use unique passwords         | Prevents one breach from affecting all accounts |
| Use password manager         | Helps create and store strong passwords         |
| Disable unused accounts      | Reduces attack surface                          |
| Review login alerts          | Helps detect suspicious access                  |
| Save recovery codes securely | Prevents lockout                                |
| Avoid SMS MFA when possible  | App/security key MFA is stronger                |

---

## What I Learned

In this project, I learned how account security works and why MFA is important. I learned the different authentication factors and how MFA improves protection against stolen passwords.

I also practiced Linux PAM password policy configuration. I installed `libpam-pwquality`, created a password complexity policy, verified the PAM configuration, and tested the rule with a lab user.

This project showed me that account security is a combination of strong passwords, MFA, secure recovery methods, and proper system policy.
