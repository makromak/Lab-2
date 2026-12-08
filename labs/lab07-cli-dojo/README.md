# Lab 7 — CLI dojo

Pair: Arsen Yermakanov (solo, done at home, not in class) · Date: 8 December 2026 · Started: 23:05 · Finished: 23:13 (Almaty time, UTC+5)
Machine: Windows 11 Pro ARM64 (build 26300.9457) guest in UTM on my MacBook, computer name `WIN-L6LK3541FSQ`
Shell: Command Prompt (`C:\Users\arsen>` / `C:\dojo>`), not PowerShell. No graphical tool was used to find any answer.

Each command was pasted on one line with `& time /t` at the end, so the time printed under the output is the time that challenge worked. Some lines also start with `cls &` only to clear the screen. Below, the Command column shows the command itself, without the `cls &` and `& time /t` parts.

| # | Challenge | Command | Time |
|---|-----------|---------|------|
| 1 | Print the current folder | `cd` | 23:05 |
| 2 | Create `C:\dojo\a\b\c` with one command | `mkdir C:\dojo\a\b\c` (checked with `dir /s /b C:\dojo\a`) | 23:05 |
| 3 | Today's date into `info.txt` | `date /t > C:\dojo\info.txt` | 23:05 |
| 4 | Append computer name, print the file | `echo %COMPUTERNAME% >> C:\dojo\info.txt` then `type C:\dojo\info.txt` | 23:05 |
| 5 | Home folder and computer name from variables | `echo %USERPROFILE% %COMPUTERNAME%` | 23:05 |
| 6 | Every `net*.exe` in System32 | `dir C:\Windows\System32\net*.exe` | 23:05 |
| 7 | Count the .dll files in System32 | `dir /b C:\Windows\System32\*.dll \| find /c /v ""` → 3352 | 23:06 |
| 8 | Only IPv4 address and default gateway | `ipconfig \| findstr "IPv4 Gateway"` → 192.168.64.4 / 192.168.64.1 | 23:06 |
| 9 | MAC address | `getmac` → C2-75-0E-82-51-7F | 23:06 |
| 10 | Ping the gateway exactly twice | `ping -n 2 192.168.64.1` | 23:06 |
| 11 | IP of ubuntu.com and which DNS server answered | `nslookup ubuntu.com` → 185.125.190.20/.21/.29; answered by `fe80::740e:a4ff:fe9:bc64` (the UTM/Mac NAT router, name UnKnown) | 23:06 |
| 12 | Route to 8.8.8.8 without name lookups | `tracert -d 8.8.8.8` (15 hops) | 23:07 |
| 13 | Which PID listens on port 135 | `netstat -ano \| findstr :135` → PID 544 | 23:08 |
| 14 | PID → program name | `tasklist /svc /fi "PID eq 544"` → svchost.exe (RpcEptMapper, RpcSs) | 23:08 |
| 15 | Start Notepad, end it from the command line | `start notepad` then `taskkill /f /im notepad.exe` | 23:09 |
| 16 | Every svchost.exe with its services | `tasklist /svc /fi "imagename eq svchost.exe"` | 23:09 |
| 17 | Files in `C:\Windows\Logs` (and below) changed in the last 7 days | `forfiles /p C:\Windows\Logs /s /d +12/01/2026 /c "cmd /c echo @fdate @path"` | 23:09 |
| 18 | Last boot time, one line (Administrator) | `systeminfo \| find "System Boot Time"` → 12/8/2026, 10:32:15 PM | 23:09 |
| 19 | Mirror `C:\dojo` to `C:\dojo-copy`, skip *.txt, write a log | `robocopy C:\dojo C:\dojo-copy /MIR /XF *.txt /LOG:C:\dojo-robocopy.log` | 23:10 |
| 20 | Check protected system files without repairing (Administrator) | `sfc /verifyonly` | 23:13 |

20 of 20 solved.

## Read the help

- 17: `forfiles /?`. The `/D date` switch "selects files with a last modified date greater than or equal to (+) … the specified date using the MM/dd/yyyy format". On this English (US) Windows the format is month/day/year, so seven days before 12/08/2026 is `/d +12/01/2026`. `/p` gives the start folder and `/s` goes into subfolders. `/d -7` would be wrong: it selects files *older* than 7 days.
- 19: `robocopy /?` (searched with `robocopy /? | findstr /i /c:"/MIR" /c:"/XF" /c:"/LOG:"`). `/MIR` mirrors a directory tree (= `/E` + `/PURGE`), `/XF file [file]...` excludes files matching names or wildcards, `/LOG:file` writes the status to a log file. The copy has the folders `a\b\c` and `evidence` but no `info.txt`.

## 20 — what the result means

`Windows Resource Protection did not find any integrity violations.` — every protected system file matches the copy Windows expects, so nothing is corrupted. `/verifyonly` only checks and does not repair; with violations the next step would be `sfc /scannow`.

## Five hardest

[evidence/output-for-five-hardest.txt](evidence/output-for-five-hardest.txt) — output of challenges 13, 14, 16, 17 and 19, made with `>>` and one `echo === … ===` header line per challenge (text, not screenshots).

## What did not work the first time

- 15: `taskkill /im notepad.exe` (without `/f`) found **two** Notepad.exe processes. PID 8380 got the "termination signal", but PID 540 answered `ERROR: … could not be terminated. Reason: This process can only be terminated forcefully (with /F option).` On Windows 11 Notepad is a Store app, and one of its processes ignores the polite close request. I ran it again as `start notepad` → `taskkill /f /im notepad.exe` → `tasklist /fi "imagename eq notepad.exe"`, and this time it said `SUCCESS` and no Notepad was left.
- Setup, before the timer: the first Windows ISO I downloaded was corrupted (its SHA-256 did not match Microsoft's published hash, and booting it gave `0xc000000d` "Boot Configuration Data is missing"). A second download matched `8992F2D2…3E9C` and installed fine.
- Setup, before the timer: the clock in the new VM was on US time. I set it with `tzutil /s "West Asia Standard Time"` (UTC+5, same as Almaty) so that `time /t` shows real local time. `Central Asia Standard Time` showed one hour too late.
- The Command Prompt opened from the Run box (Win+R → `cmd`) was already "Administrator", so challenges 18 and 20 worked in the same window. The rest did not need it.

## AI use

Claude (Anthropic). I asked it to do this lab. It installed the Windows guest in UTM and typed/pasted every command above into the guest's Command Prompt by controlling my Mac. Then it read the output on screen, copied the evidence file out with `type … | clip`, and wrote this README. The commands and times are the ones that actually ran in the VM; nothing in the table was written from memory.
