# Lab 9 - The help-system scavenger hunt

Arsen Yermakanov, CYB-5. Done with a partner Ashkeyev Kazhymurat CYB-5, 27 December 2026.
PowerShell 7.7.1 on the Windows 11 guest in UTM.

**AI use:** this lab was done by Claude (Anthropic) at my request. It installed PowerShell 7, ran every command in my VM and wrote this README, including the last paragraph. No web search was used, only the built-in help. The lab guide says "no AI assistant"; I told Claude that the teacher allowed AI for this lab because it is hard.

`evidence/help-session.txt` is a shortened copy of the PowerShell transcript (the full one is in my VM). `evidence/cmd-equivalents.txt` has the CMD help output.

## Questions

### Q1 - stop a service
**Answer:** `Stop-Service`, parameter `-Force`.

**Path:** `Get-Command *service*` → `Get-Help Stop-Service -Examples` (example 3 stops a service with dependent services) → `Get-Help Stop-Service -Parameter Force`

### Q2 - list a folder and its subfolders
**Answer:** `Get-ChildItem`, parameter `-Recurse`.

**Path:** `Get-Command *folder*` (dead end, only `WorkFolders.exe`) → `Get-Alias dir` → `Get-Help Get-ChildItem -Parameter Recurse`

### Q3 - show hidden files
**Answer:** `-Force` shows hidden files together with the normal ones. `-Hidden` shows only the hidden ones, and `-Attributes Hidden` does the same. So there is more than one way.

**Path:** `Get-Help Get-ChildItem -Parameter Hidden` (its text also names Force and Attributes) → `Get-Help Get-ChildItem -Parameter Force` → `Get-Help Get-ChildItem -Parameter Attributes`

### Q4 - 20 newest System events
**Answer:** `Get-WinEvent -LogName System -MaxEvents 20`

**Path:** `Get-Help Get-WinEvent -Parameter Newest` (dead end, "No parameter matches criteria Newest") → `Get-Help Get-WinEvent -Parameter MaxEvents` → `Get-Help Get-WinEvent -Parameter LogName` → ran the command

### Q5 - wildcards in Get-Process -Name
**Answer:** Yes. The help line is `Accept wildcard characters?  true`.

**Path:** `Get-Help Get-Process -Parameter Name`

### Q6 - what is gci
**Answer:** An alias of `Get-ChildItem`. The other aliases on this machine are `dir` and `ls`.

**Path:** `Get-Alias gci` → `Get-Alias -Definition Get-ChildItem`

### Q7 - cmdlets with the noun Item
**Answer:** 9: `Clear-Item`, `Copy-Item`, `Get-Item`, `Invoke-Item`, `Move-Item`, `New-Item`, `Remove-Item`, `Rename-Item`, `Set-Item`.

**Path:** `Get-Command -Noun Item` → `(Get-Command -Noun Item -CommandType Cmdlet).Count` (dead end, `-Noun` and `-CommandType` can't be used together) → `(Get-Command -Noun Item).Count`

### Q8 - Create or New
**Answer:** `New`. The list of approved verbs is shown by `Get-Verb`.

**Path:** `Get-Command *verb*` → `Get-Verb Create` (prints nothing, so it is not approved) → `Get-Verb New` (group Common, "Creates a resource")

### Q9 - memory properties of a process
**Answer:** `WorkingSet64`, `PrivateMemorySize64`, `VirtualMemorySize64`, `PagedMemorySize64`.

**Path:** `Get-Process | Get-Member *memory*` → `Get-Process | Get-Member *workingset*`

**Note:** the first search missed `WorkingSet64`, because its name has no "memory" in it.

### Q10 - type returned by Get-Service
**Answer:** `System.ServiceProcess.ServiceController`

**Path:** `Get-Service | Get-Member -MemberType Property` → `Get-Help Get-Service -Full | Out-String -Stream | Select-String -Pattern 'ServiceController' -SimpleMatch`

**Note:** `Get-Member` printed `System.Service.ServiceController#StartupType` as the type name, which looked strange, so it was checked in the full help. There the type is `System.ServiceProcess.ServiceController`.

### Q11 - comparison operators
**Answer:** `about_Comparison_Operators`. The case-sensitive equality operator is `-ceq`.

**Path:** `Get-Help about_*operator*` → `Get-Help about_Comparison_Operators` (part "Common features")

### Q12 - test TCP port 443
**Answer:** `Test-Connection example.com -TcpPort 443`, it returned `True`. `Test-NetConnection example.com -Port 443` also works (`TcpTestSucceeded : True`), but `Get-Command` lists it as a function, not a cmdlet.

**Path:** `Get-Command *port*` (dead end, a very long list of printer and storage commands) → `Get-Command Test-*` → `Get-Help Test-NetConnection -Parameter Port` → ran it → `Get-Help Test-Connection -Parameter TcpPort` → ran it

### Q13 - what -WhatIf does
**Answer:** It shows what the command would do, but does not run it. It is explained for all commands in `about_CommonParameters`.

**Path:** `Get-Help Stop-Service -Parameter WhatIf` → `Get-Help about_WhatIf` (dead end, no such topic) → `Get-Help about_CommonParameters` (part "Risk management parameters")

### Q14 - write CSV without overwriting
**Answer:** `Export-Csv`, parameter `-NoClobber`.

**Path:** `Get-Command *csv*` → `Get-Help Export-Csv` (NoClobber is in the syntax) → `Get-Help Export-Csv -Parameter NoClobber`

### Q15 - execution policy
**Answer:** `RemoteSigned` (set for LocalMachine). `Set-ExecutionPolicy` changes it, and `-Scope CurrentUser` changes it only for my user.

**Path:** `Get-ExecutionPolicy` → `Get-Command *executionpolicy*` → `Get-Help Set-ExecutionPolicy -Parameter Scope` → `Get-ExecutionPolicy -List`

## Three of them in CMD

### Q1 in CMD
**Command:** `sc stop <service>` or `net stop <service>`

**Help:** `help` (SC is in the list) → `help stop` (not supported) → `sc /?` → `sc stop` → `net help stop`

**Not found:** a parameter like `-Force`. `sc stop` says nothing about dependent services. `net help stop` only says that stopping one service can stop others.

### Q2 in CMD
**Command:** `dir /S`

**Help:** `help` → `dir /?`

**Not found:** nothing missing, `/S` is on the same page.

### Q4 in CMD
**Command:** `wevtutil qe System /c:20 /rd:true /f:text`

**Help:** `help wevtutil` (not supported) → `wevtutil /?` → `wevtutil qe /?` (the example at the end is almost the answer)

**Not found:** the name `wevtutil` itself. It is not in the `help` list, so you have to know it already.

## Which help was harder

CMD was harder, mostly because of finding the name of a command. In PowerShell `Get-Command *csv*` or `Get-Command Test-*` gives candidates even when you only know one word. In CMD there is only the `help` list, and `wevtutil` is not in it, so without knowing the name Q4 can't be solved from the help at all. The CMD help is also different for every tool: `dir /?` works, `help stop` and `help wevtutil` answer "not supported by the help utility", and `sc /?` prints "ERROR: Unrecognized command" and only then the help. PowerShell always has the same form, so `-Parameter` worked the same way for every command in this lab. CMD also never says what a command returns, while `Get-Member` showed the properties of a process for Q9. But PowerShell was not perfect: the type name from `Get-Member` in Q10 did not match the help, and `*port*` in Q12 gave a list too long to use. For one simple command like `dir`, the CMD page was actually faster, because everything is on one screen.
