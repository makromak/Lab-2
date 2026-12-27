# Operating System Architecture — build log

**Student:** Arsen Yermakanov
**Group:** CYB-5
**Host machine:** MacBook (pair labs done on Kazhymurat's Windows laptop)
**Hypervisor:** VirtualBox
**Guest operating systems:** Ubuntu Server 26.04 LTS, Windows 11 Enterprise (evaluation)

## Labs

| # | Topic | Folder | Status |
|---|-------|--------|--------|
| 0 | Inventory your own machine | [labs/lab00-inventory](labs/lab00-inventory) | |
| 1 | Your first virtual machine | [labs/lab01-first-vm](labs/lab01-first-vm) | |
| 2 | A Windows guest, and a network | [labs/lab02-windows-vm](labs/lab02-windows-vm) | Done (pair with Kazhymurat) |
| 3 | Teardown | [labs/lab03-teardown](labs/lab03-teardown) | |
| 4 | Partition, mirror, fail, recover | [labs/lab04-storage](labs/lab04-storage) | Linux part done (UTM on my Mac); Windows part not done yet |
| 5 | Encoding forensics | [labs/lab05-encoding](labs/lab05-encoding) | Done (KZ-1048 → UTF-8 with BOM); Google Sheets and Numbers instead of Excel and LibreOffice |
| 6 | Live processes and memory pressure | [labs/lab06-processes](labs/lab06-processes) | |
| 7 | CLI dojo | [labs/lab07-cli-dojo](labs/lab07-cli-dojo) | Done 2026-12-08 (two days late), 20/20, solo, Windows 11 ARM guest in UTM |
| 8 | Bandit and your first bash script | [labs/lab08-bandit](labs/lab08-bandit) | |
| 9 | Help-system scavenger hunt | [labs/lab09-powershell-help](labs/lab09-powershell-help) | Done 2026-12-27, solo, by Claude (see the README) |
| 10 | The fleet report | [labs/lab10-pipeline](labs/lab10-pipeline) | |
| 11 | One tool, two shells | [labs/lab11-two-shells](labs/lab11-two-shells) | |
| 12 | Onboarding, twice | [labs/lab12-identity](labs/lab12-identity) | |

## Tickets

| # | Title | Folder | Submitted |
|---|-------|--------|-----------|
| 1 | VM build document | [tickets/ticket1-vm-build-doc](tickets/ticket1-vm-build-doc) | |
| 2 | Office hardware specification | [tickets/ticket2-office-spec](tickets/ticket2-office-spec) | 2026-11-23 (one day late) |
| 3 | Network fault diagnosis | [tickets/ticket3-network-fault](tickets/ticket3-network-fault) | |
| 4 | HR staff report script | [tickets/ticket4-hr-csv](tickets/ticket4-hr-csv) | |
| 5 | Onboarding and offboarding | [tickets/ticket5-onboarding](tickets/ticket5-onboarding) | |

## Tool of the Week

Week __ — `____` : [tools/____.md](tools/)

## Use of AI assistants

| Assignment | Tool | What for |
|------------|------|----------|
| Ticket 1 | Claude (Anthropic) | Drafting the structure of README.md and BUILD.md from my Lab 1/Lab 2 notes |
| Lab 3 | Claude (Anthropic) | Reading the makers' pages, taking the screenshots, checking specs and drafting the README; command output is from my own Mac and VM |
| Lab 4 | Claude (Anthropic) | Explaining each command step by step, drafting the README and uploading the files; I ran every command myself on my own Ubuntu VM and the evidence files are the unedited output |
| Lab 5 | Claude (Anthropic) | Explaining how to read the hex dump and each command, opening the file in Google Sheets and Numbers for the screenshots, drafting the README and uploading the files; I ran the diagnosis and the fix myself in my Ubuntu VM |
| Ticket 2 | Claude (Anthropic) | I asked it to do the ticket: it collected the prices on shop.kz and took the price screenshots, checked compatibility, chose the parts and wrote builds.md, budget.csv, prebuilt.csv and README.md |
| Lab 7 | Claude (Anthropic) | I asked it to do the lab: it installed the Windows 11 guest in UTM, ran all 20 commands in its Command Prompt by controlling my Mac, made the evidence file and wrote the README |
| Lab 9 | Claude (Anthropic) | I asked it to do the lab: it installed PowerShell 7 in the Windows guest, ran all help commands in PowerShell and CMD and wrote the README |

> Declaring this costs nothing. Not declaring it, when it comes up at the
> defence, costs the assignment.
