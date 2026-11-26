# NETWORKWALKS-B084-Week-3-ProjectModule1-2-Password-Cracking
# Week 3: PDF Password Cracking & Hash Extraction Lab

---

## Project Overview

This repository documents the completion of the Week 3 project modules covering offline password cracking with **John the Ripper (Johnny GUI)** and browser-based hash extraction and dictionary attacks using **Networkwalks Tools**. The goal is to demonstrate how password-protected documents store credentials as cryptographic hashes, how hashes are extracted cleanly, and how weak passwords can be recovered in a controlled lab environment.

| Module | Topic | Tools Used | Target File(s) | Status |
| :--- | :--- | :--- | :--- | :--- |
| **W3-PM1** | Password Cracking with JTR | John the Ripper, Johnny GUI, Hash Extractor, Notepad | `My Locked PDF1.pdf` (267 KB) | Completed |
| **W3-PM2** | Password Cracking with NW Tools | Networkwalks Hash Calculator, Networkwalks Password Cracker | Lab Target PDF | Completed |

> **Legal & Ethical Disclaimer:** All hash extraction and password recovery activities in this repository were performed strictly in a controlled, authorized lab environment for educational purposes.

---

## Module 1 (W3-PM1): Password Cracking with John the Ripper & Johnny

 Step-by-Step Execution
1. **Tool Setup:** Configured Johnny GUI on Windows and linked it to the John the Ripper executable (`john.exe`).
2. **Hash Extraction & Saving:** Extracted the `$pdf$...` hash from the target PDF, verified no stray characters were included, and saved it as `pdf_hash.txt` inside the `Documents` folder (avoiding permission blocks on `C:\`).
3. **Attack Execution:** Loaded `pdf_hash.txt` into Johnny via **Open password file (PASSWD format)** and started the attack to recover the plaintext password (`good-luck`).
4. **Verification:** Used the recovered password to unlock the protected PDF and confirm access.

### Module 1 Screenshots
* `![Johnny GUI Setup](<Johnny.png>)`
* `![Cracked Password in Johnny](<Johnny1.png>)`

---

## Module 2 (W3-PM2): Password Cracking with Networkwalks Tools

### Step-by-Step Execution
1. **Hash Extraction:** Opened Networkwalks Hash Calculator (`https://networkwalks.com/hash-calculator/`), selected the **PDF** tab, loaded the locked lab PDF, and copied the complete `$pdf$...` hash string.
2. **Dictionary Attack:** Opened Networkwalks Password Cracker (`https://networkwalks.com/password-cracker/`), pasted the full `$pdf$...` hash into the input box, selected a wordlist, and clicked **START CRACKING**.
3. **Verification:** Checked the recovered password (`password1` when matching the built-in list) and opened the locked PDF to confirm decryption.

### Module 2 Screenshots
* `![NW Hash Calculator](Hash calculator.png>)`(<Hash calculator1.png>)
* `![NW Password Cracker Result](<Password cracker.png>)`(<Password cracker1.png>)

---

## Summary of Results

| Target File | Tool Used | Hash Prefix | Outcome |
| :--- | :--- | :--- | :--- |
| `My Locked PDF1.pdf` | Johnny (John the Ripper) | `$pdf$...` | Cracked (`good-luck`) |
| Lab PDF (NW Tools) | NW Hash Calculator & Password Cracker | `$pdf$...` | Verified workflow |

---

## Troubleshooting & Lessons Learned

* **Saving Output Files on Windows:** Saving directly to the root of `C:\` can trigger permission prompts; saving hash files to `Documents` avoids unnecessary friction.
* **Wordlist & File Matching:** A dictionary attack only succeeds if the candidate password exists in the active wordlist and matches the exact encrypted target file.
* **Clean Hash Input:** Always copy the full `$pdf$...` hash without missing characters or pasting extra text so tools parse the format accurately.

---

## Key Takeaways: Encryption vs. Hashing

* **Encryption:** A two-way process that protects sensitive data using an algorithm and key/password so authorized users with the right key can decrypt it back into plaintext.
* **Hashing:** A one-way cryptographic digest (such as `$pdf$...`) used to verify or compare credentials; cracking tools test candidate guesses against the hash until a match is found.
* **Password Defense:** Short or common passwords fall quickly to dictionary attacks, whereas long, high-entropy passphrases and strong security policies significantly raise resistance.
