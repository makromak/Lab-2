# Lab 8 — Bandit 0–12, and my first bash script
Arsen Yermakanov (CYB-5), solo · Date: 13 December 2026

Played from my Ubuntu guest in UTM. Passwords are kept in a private folder outside the repo (`~/bp/`), not here.

## Levels

I ran each command as `ssh banditN@bandit.labs.overthewire.org -p 2220 '<command>'` from the guest, so the output came back to my terminal and I piped the password straight into my private file.

| Level | Command | Reasoning (one sentence) |
|---|---|---|
| 0 → 1 | `cat readme` | The level page says the password is in `readme` in the home folder, and `ls -la` showed it there. |
| 1 → 2 | `cat ./-` | The file is called `-`, and `cat -` would read standard input, so I gave a path starting with `./` to make it a file name. |
| 2 → 3 | `cat ./*` | `ls -la` showed one file, `--spaces in this filename--`; the `./` stops the leading `--` being read as an option and the glob keeps the spaces as one argument. |
| 3 → 4 | `ls -la inhere` then `cat inhere/.* 2>/dev/null` | The goal says the file is hidden, `ls -la` showed `...Hiding-From-You` (starts with a dot), and `.*` matches it while `2>/dev/null` hides the errors for `.` and `..`. |
| 4 → 5 | `file inhere/*` then `cat` of the one that says ASCII text | The goal says the password is the only human-readable file, and `file` showed only `-file07` as "ASCII text", the rest were "data". |
| 5 → 6 | `find inhere -type f -size 1033c ! -executable` | The goal gives three properties (human-readable, 1033 bytes, not executable) and `find` can test size and executable at once; it found only `inhere/maybehere07/.file2`. |
| 6 → 7 | `find / -user bandit7 -group bandit6 -size 33c 2>/dev/null` | The file can be anywhere on the server, so I searched from `/` by owner, group and size, and `2>/dev/null` removed all the "Permission denied" lines; it found `/var/lib/dpkg/info/bandit7.password`. |
| 7 → 8 | `grep millionth data.txt` | The password is next to the word "millionth" in a 98567-line file, so `grep` for that word prints just the one line. |
| 8 → 9 | `sort data.txt \| uniq -u` | The password is the only line that appears once; `uniq` only compares neighbouring lines, so I had to `sort` first, and `-u` keeps only the unique one. |
| 9 → 10 | `strings data.txt \| grep ===` | `file` said the file is "data" (binary), so `strings` pulls out the readable parts and the goal says the password comes after several `=` signs. |
| 10 → 11 | `base64 -d data.txt` | The goal says the file is base64 encoded, so `base64 -d` decodes it. |
| 11 → 12 | `tr 'A-Za-z' 'N-ZA-Mn-za-m' < data.txt` | All letters are rotated by 13 (ROT13), so `tr` maps every letter back 13 places in both cases. |
| 12 → 13 | `cd "$(mktemp -d)"`, `cp ~/data.txt .`, `xxd -r data.txt > f`, then `file f` and gunzip / bunzip2 / `tar xf` again and again | The file is a hexdump of a file compressed many times, and the home folder is read-only, so I worked in a temp folder, reversed the hexdump and used `file` after each step to see what to unpack next (gzip → bzip2 → gzip → tar → tar → bzip2 → tar → gzip → ASCII text, 9 steps). |

## The script

`scripts/bandit.sh` connects me to a level: `./scripts/bandit.sh 5` runs `ssh bandit5@bandit.labs.overthewire.org -p 2220`. It replaces the one command I typed at every level in the table above, where only the user name changed.

Three checks before it connects:
1. Exactly one argument (`$# -ne 1`), otherwise it prints the usage to stderr and exits 1, because without a level it doesn't know who to log in as.
2. The argument is only digits (`[[ "$level" =~ ^[0-9]+$ ]]`), otherwise exit 2, so something like `abc` never becomes a user name.
3. The level is not above 12, otherwise exit 3, because I only played 0–12.

All messages go to stderr with `>&2` and the exit code is not 0, because a refusal is an error. Variables are quoted. There is no password in the script, SSH asks for it.

## What did not work the first time

- For levels 1 and 2 I first ran `ls -la | tail -n +4` to skip the `total`, `.` and `..` lines, but `ls` sorts `-` and `--spaces...` before the dot files, so the cut also removed exactly the file I was looking for. I changed it to `grep -v '^total'` and then the file showed up.
- Installing ShellCheck in the guest failed: `curl` said `SSL certificate ... certificate is not yet valid`. The guest clock is wrong (it thinks it is 18 November), so GitHub's certificate looked like it was from the future, and I don't have the sudo password to fix the time or use apt. That is also why the dates in `script-run-level-5.txt` say November.

## Evidence

- `evidence/script-run-level-5.txt` — the script connecting as bandit5 (`whoami` → `bandit5`, then `exit`). Recorded with `script` in the guest and copied from the screen; the two ASCII-art logos of the banner are left out.
- `evidence/script-run-no-argument.txt` — the refusal with no argument (exit 1) and with `abc` (exit 2).
- `evidence/shellcheck-clean.txt` — ShellCheck with no findings. Because ShellCheck could not be installed in the guest (see above), it was run on another Linux machine on the same file (sha256 `1df70387…1148c5` in both places).

Before committing I checked all files against my private password files with `grep -rlFf` — no matches.

## AI use

This lab was done by Claude (AI assistant) on my request: it ran the levels in my Ubuntu guest, wrote the script and this README. I need to go through the table myself before the next class.
