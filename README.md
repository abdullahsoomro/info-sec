# Password Hashing & Dictionary Lookup Lab

**Historical source snapshot:** [2026-12-12 (1ed69e5)](https://github.com/abdullahsoomro/info-sec/commit/1ed69e5a1f7133602a3469c4e913ce7b95fc12f1). This README is a retrospective description of that revision, not a claim that documentation or deployment existed on that date.

## Learning workflow and scope
This is an information-security teaching lab, not an ML experiment. Students examine the provided synthetic classroom CSV files, compare the difference between unsalted deterministic hashes and salted records, then explain defensive password-storage design. The goal is to understand why modern adaptive salted password hashing is necessary, not to test real credentials. Use exclusively instructor-provided lab data and authorized environments. No notebook, model training, or production authentication service is included.

An educational cybersecurity lab resource demonstrating **precomputed hash lookup tables**, **dictionary attacks**, and why unsalted fast cryptographic hashes (`MD5` and `SHA-256`) are unsafe for storing user passwords.

## Overview

In web application security, storing passwords using raw, unsalted fast hash functions exposes accounts to rapid offline cracking. Because deterministic hashes produce the exact same output for the same input every time, attackers can precompute hashes for millions of common passwords and look them up instantaneously.

This repository provides a compact, classroom-friendly lookup dataset (`common_password_hashes_100.csv`) so students can practice reversing unsalted hashes through a dictionary search and understand how **unique per-user salts** and **memory-hard Key Derivation Functions (`Argon2id`, `bcrypt`, `scrypt`)** defeat this attack.

---

## Repository Contents

| File | Description |
| :--- | :--- |
| `common_password_hashes_100.csv` | A CSV lookup table containing 100 common passwords paired with their corresponding lowercase hexadecimal **MD5** and **SHA-256** digests. |
| `README.md` | Lab instructions, search examples, and defensive takeaways for students. |

### CSV Schema

```csv
password,md5,sha256
123456,e10adc3949ba59abbe56e057f20f883e,8d969eef6ecad3c29a3a629280e686cf0c3f5d5a86aff3ca12020c923adc6c92
```

---

## Student Lab Exercise

Your instructor will provide one or more target `MD5` or `SHA-256` hashes. Use any of the methods below to locate the matching hash in `common_password_hashes_100.csv` and recover the original plaintext password.

### Method 1: Spreadsheet or Text Search
1. Open `common_password_hashes_100.csv` in Excel, LibreOffice Calc, VS Code, or GitHub's web viewer.
2. Press `Ctrl + F` (or `Cmd + F` on macOS) and paste the target hash.
3. Read the corresponding value in the `password` column.

### Method 2: Command Line (`grep` / PowerShell)

**Linux / macOS:**
```bash
grep -i "<TARGET_HASH>" common_password_hashes_100.csv
```

**Windows PowerShell:**
```powershell
Select-String -Path .\common_password_hashes_100.csv -Pattern "<TARGET_HASH>"
```

### Method 3: Python Lookup Script

```python
import csv

target_hash = "<TARGET_HASH>".strip().lower()

with open("common_password_hashes_100.csv", newline="", encoding="utf-8") as f:
    reader = csv.DictReader(f)
    for row in reader:
        if target_hash in (row["md5"], row["sha256"]):
            print(f"Match found! Plaintext password: {row['password']}")
            break
    else:
        print("Hash not found in dictionary.")
```

---

## Discussion Questions

1. **Why did the lookup succeed so quickly?**  
   Because `MD5` and `SHA-256` are deterministic and unsalted—anyone hashing `"123456"` gets the exact same digest.
2. **How does a unique per-user salt break this CSV table?**  
   Adding a random cryptographic salt (e.g., 128 bits) to each user's password before hashing means two users with the exact same password produce completely different hashes, rendering a static lookup table useless.
3. **Why are `Argon2id` and `bcrypt` preferred over `SHA-256` even when salted?**  
   `SHA-256` is designed for speed (billions of hashes per second on modern GPUs), whereas `Argon2id` and `bcrypt` are intentionally slow and memory-hard to throttle brute-force and dictionary guessing.

---

## Ethical Use Notice

This material is created strictly for **authorized educational and defensive training purposes**. Never perform password guessing, credential stuffing, or unauthorized access testing against systems or accounts you do not own or lack explicit written permission to test.
