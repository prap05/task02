# Password Cracking Lab — Hashcat (Lab Submission)

**Author:** (Your Name)  
**Task:** Password Cracking with Hashcat — MD5 lab  
**Environment:** Kali Linux (recommended), Hashcat (GPU or CPU), rockyou.txt wordlist

## Contents
- `passwords.txt` — plaintext passwords used to create lab hashes (authorized lab only).
- `hashes.txt` — MD5 hashes (one per line) derived from `passwords.txt`.
- `cracked.txt` — cracked results in `hash:plain` format (expected output).
- `commands.txt` — exact commands used during the lab.
- `REPORT.md` — methodology, results and recommendations.
- `NOTES.md` — ethics statement, tips and troubleshooting.
- `.gitignore` — recommended entries.

## How to reproduce (locally, authorized lab only)
1. Place this repo on a Kali/Ubuntu machine.
2. Ensure `hashcat` is installed and `/usr/share/wordlists/rockyou.txt` is available (or update path).
3. Optionally recreate `hashes.txt` from `passwords.txt`:
   ```bash
   awk '{printf "%s\n", $0}' passwords.txt | while read p; do echo -n "$p" | md5sum | awk '{print $1}'; done > hashes.txt
   ```
4. Run the dictionary attack:
   ```bash
   hashcat -m 0 -a 0 hashes.txt /usr/share/wordlists/rockyou.txt -r /usr/share/hashcat/rules/best64.rule -o cracked.txt
   ```
5. Inspect cracked results:
   ```bash
   hashcat --show -m 0 hashes.txt
   ```

## Notes
- Do **not** use these techniques on systems you don't own or don't have written authorization to test.
- Do not upload large wordlists (e.g., rockyou.txt) to public GitHub repos; instead link to them.

