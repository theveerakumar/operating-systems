# Security — Study Guide

**Chapters:** 52-57 | **Book Sections:** Intro Security, Authentication, Access Control, Cryptography, Distributed Security

---

## Overview

Security covers how operating systems protect systems and data from unauthorized access, ensuring confidentiality, integrity, and availability.

---

## Key Chapters & Study Areas

### Chapter 52: Intro to Security
**Key Concepts:**
- CIA Triad: Confidentiality, Integrity, Availability
- Threat Model — what are you protecting against?
- Attack Surface — entry points for attackers
- Principle of Least Privilege
- Defense in Depth — multiple layers of security

### Chapter 53: Authentication
**Key Concepts:**
- Authentication = Verifying identity
- Password Security:
  - Hashing (not encryption!)
  - Salting — prevent rainbow table attacks
  - Key Derivation Functions (KDF): PBKDF2, bcrypt, scrypt
- Multi-Factor Authentication (MFA):
  - Something you know (password)
  - Something you have (token)
  - Something you are (biometrics)
- Biometric Authentication
- Certificate-based Authentication

**Exam Questions:**
- Why hash passwords instead of encrypting?
- What is a salt and why is it important?
- Compare PBKDF2 vs bcrypt vs scrypt
- What are the three factors of authentication?

### Chapter 54: Access Control
**Key Concepts:**
- Access Control = Deciding who can access what
- Access Control Matrix — subjects × objects × permissions
- Access Control List (ACL) — per-object list of subjects + permissions
- Capability Lists — per-subject list of objects + permissions
- Role-Based Access Control (RBAC) — permissions by role
- Discretionary Access Control (DAC) — owner decides
- Mandatory Access Control (MAC) — system policy decides
- Unix File Permissions: rwx for owner, group, others

**Exam Questions:**
- ACL vs Capability — differences and tradeoffs
- DAC vs MAC — which is more restrictive?
- Unix permission calculation (e.g., chmod 755)
- What is the access control matrix?

### Chapter 55: Cryptography
**Key Concepts:**
- Symmetric Encryption (AES, DES) — same key for encrypt/decrypt
- Asymmetric Encryption (RSA, ECC) — public key encrypts, private key decrypts
- Hash Functions (SHA-256, MD5) — one-way, fixed output
- Digital Signatures — prove authenticity
- Key Exchange (Diffie-Hellman)
- TLS/SSL — secure communication
- Man-in-the-Middle Attacks

**Exam Questions:**
- Symmetric vs asymmetric encryption — when to use each?
- How does Diffie-Hellman key exchange work?
- What properties must a hash function have?
- How do digital signatures work?

### Chapter 56: Distributed Security
**Key Concepts:**
- Security in distributed systems
- Kerberos — ticket-based authentication
- Public Key Infrastructure (PKI)
- Certificate Authorities (CAs)
- Trust Chains

### Chapter 57: Summary — Security
- Review of security concepts

---

## 📝 Exam Preparation Checklist

### Must-Know Concepts
- [ ] CIA Triad
- [ ] Password hashing + salting
- [ ] Symmetric vs asymmetric encryption
- [ ] Digital signatures
- [ ] ACL vs Capabilities vs RBAC
- [ ] Unix file permissions
- [ ] Diffie-Hellman key exchange

### Must-Know Calculations
- [ ] Unix permission bits (octal to rwx)
- [ ] Password entropy
- [ ] Hash collision probability

---

## 🎯 Common Exam Traps

1. **Hashing ≠ Encryption** — Hashing is one-way, encryption is reversible
2. **Salt ≠ Key** — Salt prevents rainbow tables, doesn't encrypt
3. **DAC vs MAC** — DAC is owner-controlled; MAC is system-controlled
4. **Symmetric is faster** — Asymmetric is slower but solves key distribution
