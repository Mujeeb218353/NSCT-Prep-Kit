# Information Security

[← Home](../README.md) · Part A weight: **7.5%**

## Checklist

- [ ] Design principles
- [ ] Symmetric and asymmetric cryptography
- [ ] Hashes and signatures
- [ ] Authentication
- [ ] Malware
- [ ] Firewalls and IDS
- [ ] Risk, law, ethics

## Quick notes

- CIA: confidentiality, integrity, availability.
- Symmetric (AES): one shared key. Asymmetric (RSA): public and private pair.
- Sign with your private key; encrypt to someone with their public key.
- Store passwords salted and hashed with a slow function (bcrypt, Argon2).

## Common traps

- Hashing is not encryption
- Base64 is encoding, not security
- A worm spreads by itself; a virus needs a host

## Practice

**Q1. To send Ali a confidential message with RSA, encrypt with:**

- A) Your private key
- B) Your public key
- C) Ali's public key
- D) Ali's private key

<details><summary>Answer</summary>

**C.** Only Ali's private key can open it.

</details>

**Q2. Best defence against SQL injection?**

- A) Longer passwords
- B) Parameterised queries
- C) HTTPS
- D) A bigger server

<details><summary>Answer</summary>

**B.** Input is never parsed as SQL.

</details>

**Q3. A salt mainly defeats:**

- A) Precomputed hash tables
- B) DDoS
- C) Phishing
- D) Tailgating

<details><summary>Answer</summary>

**A.** Each hash becomes unique.

</details>

**Q4. A DDoS attack mainly targets:**

- A) Confidentiality
- B) Integrity
- C) Availability
- D) Non-repudiation

<details><summary>Answer</summary>

**C.** The service becomes unreachable.

</details>

## Resources

- [OWASP Top Ten](https://owasp.org/www-project-top-ten/)
- [TryHackMe](https://tryhackme.com/)
- [Practice MCQs](https://nsctexam.com/nsct-mcqs/cyber-security/)
