# Lab 8 — Bandit 0–12, and my first bash script: 
Pair: Jazylbekova Inzhu 6th group 

## Levels

| Level | Command | Reasoning (one sentence) |
| :--- | :--- | :--- |
| 0 → 1 | `cat readme` | The level goal states the password is stored in a file called `readme` in the home directory, and `cat` prints its contents. |
| 1 → 2 | `cat ./-` | Because `-` is interpreted as standard input by `cat`, prefixing it with `./` specifies a file path in the current directory. |
| 2 → 3 | `cat "./--spaces in this filename--"` | Quoting the filename prevents the shell from splitting on spaces, and `./` avoids interpreting leading dashes as command flags. |
| 3 → 4 | `cat inhere/...Hiding-From-You` | The level goal mentions a hidden file inside `inhere`, which `ls -la` revealed as `...Hiding-From-You`. |
| 4 → 5 | `file inhere/*` and `cat inhere/-file07` | The goal states only one file in `inhere` is human-readable, so `file` identified `-file07` as ASCII text before reading it with `cat`. |
| 5 → 6 | `find inhere -type f -size 1033c ! -executable` | The goal specifies a non-executable regular file of exactly 1033 bytes, which `find` locates using `-type f`, `-size 1033c`, and `! -executable`. |
| 6 → 7 | `find / -user bandit7 -group bandit6 -size 33c 2>/dev/null` | The password file is located somewhere on the server with specific owner, group, and 33-byte size constraints, so `find` searches from `/` while redirecting permission errors to `/dev/null`. |
| 7 → 8 | `grep "millionth" data.txt` | The goal states the password is next to the word `millionth` in `data.txt`, so `grep` filters the file to display only that matching line. |
| 8 → 9 | `sort data.txt \| uniq -u` | Because the password is the only unique line in `data.txt`, `sort` groups identical lines together so `uniq -u` can isolate the single non-repeated line. |
| 9 → 10 | `strings data.txt \| grep "=="` | The password is one of the few human-readable strings preceded by several `=` signs in a binary file, so `strings` extracts readable text and `grep` filters for `==`. |
| 10 → 11 | `base64 -d data.txt` | The level goal states `data.txt` contains base64-encoded data, so `base64 -d` decodes it back into readable plain text. |
| 11 → 12 | `tr 'A-Za-z' 'N-ZA-Mn-za-m' < data.txt` | The text in `data.txt` is encoded with ROT13, so `tr` shifts all uppercase and lowercase letters by 13 positions to restore the original text. |
| 12 → 13 | `xxd -r data.txt > data` (with `file`, `gunzip`, `bunzip2`, `tar -xf` in `/tmp`) | Because `data.txt` is a hexdump of a multi-layered compressed archive, I converted it back to binary with `xxd -r` in a temporary directory and repeatedly checked and unpacked each layer until reaching ASCII text. |

## The script
## Commands by level

| Level | Command | Explanation |
|---|---|---|
| 0 | `cat readme` | Displays the file's contents. |
| 1 | `cat ./-` | Reads a file named `-`. The `./` stops `cat` from treating the dash as keyboard input. |
| 2 | `cat ./*spaces*` | Reads a file with spaces in its name; `*` stands for the rest of the name. |
| 3 | `ls -a` | Shows hidden files, then `cat` reads the one you found. |
| 4 | `file inhere/*` | Identifies each file's type; you need the one containing text. |
| 5 | `find inhere -type f -size 1033c ! -executable` | Looks for a regular file of 1033 bytes that isn't executable. |
| 6 | `find / -user bandit7 -group bandit6 -size 33c 2>/dev/null` | Searches the whole system by owner, group and a size of 33 bytes; `2>/dev/null` hides error messages. |
| 7 | `grep "millionth" data.txt` | Prints the line containing `millionth`. |
| 8 | `sort data.txt \| uniq -u` | Sorts the lines and keeps only the one that isn't repeated. |
| 9 | `strings data.txt \| grep "=="` | Extracts readable text and keeps the lines with `==`. |
| 10 | `base64 -d data.txt` | Decodes Base64. |
| 11 | `tr 'A-Za-z' 'N-ZA-Mn-za-m' < data.txt` | Shifts each letter by 13 positions (ROT13). |
| 12 | `xxd -r data.txt > data` | Turns a hex dump back into a file. Then use `file` to check the compression type and unpack it (`gunzip`, `bunzip2`, `tar -xf`) until you get plain text. |
1. **Argument count (`$# -ne 1`):** Ensures exactly one argument is passed, printing a usage message to `stderr` and exiting with status `1` if missing or extra arguments are given.
2. **Numeric format (`^[0-9]+$`):** Verifies the input consists strictly of digits so invalid text like `abc` is rejected cleanly before building the username.
3. This script replaces repeatedly typing the manual connection command `ssh banditN@bandit.labs.overthewire.org -p 2220` after completing every level in the table above.

## What did not work the first time
First time when i started to do this lab i did it in Virtual Machine (ubuntu) that was my biggest mistake, because i can't see the codes and i can't use Chtrl C + Cntrl V, that was very difficult. Then I opened AI, he told me that i can use PowerShell (I did first 6 bandit's in VM, last 6 in PowerShell)
I struggled with Bandit6, because I wrote the wrong password 6 times it was like this: ``
Permission denied, please try again.
``

## Evidence
- [evidence/script-run-level-5.txt](evidence/script-run-level-5.txt) — the script connecting as bandit5
- [evidence/script-run-no-argument.txt](evidence/script-run-no-argument.txt) — the refusal and its exit code
- [evidence/shellcheck-clean.txt](evidence/shellcheck-clean.txt) — ShellCheck with no findings
