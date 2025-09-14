# REPORT — Password Cracking Lab (Hashcat)

## Objective
Crack a set of MD5 hashes using dictionary and brute-force techniques to learn about password security and attack strategies.

## Environment
- Kali Linux (or Ubuntu)
- Hashcat (version: user to report)
- CPU/GPU: report your machine specs (e.g., Intel i5, NVIDIA GTX ...)
- Wordlist: rockyou.txt (do not include in repo; link instead)

## Hash list
- `hashes.txt` contains 6 MD5 hashes generated from `passwords.txt`.

## Commands executed
See `commands.txt` for exact commands used.

## Results summary
- Total hashes: 6
- Cracked (dictionary + rules): 6 (for this controlled lab)
- Cracked output saved in `cracked.txt`.

## Attack strategy
1. Dictionary attack with `rockyou.txt` and `best64.rule`.
2. Hybrid/mask attacks for common suffixes (e.g., digits appended).
3. Brute-force limited to small lengths as a last resort.

## Observations & Lessons
- Real-world hashed password databases contain many weak passwords that show up in common wordlists.
- Using salts and slow, memory-hard algorithms (Argon2, bcrypt) greatly increases security.
- Enforce long passphrases and multi-factor authentication.

## Mitigations (recommendations)
- Use unique salts per password and store using Argon2id or bcrypt with a high cost parameter.
- Enforce minimum length (≥12 characters) and discourage common passwords.
- Rate-limit login attempts and monitor for credential stuffing.

## Reproducibility
Reproduce this lab by following steps in `README.md`. Record `hashcat --benchmark` and runtime for each command when you run it on your machine.

