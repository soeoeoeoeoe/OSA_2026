# Lab 9: The help-system scavenger hunt

### Q1 - stop a service
**Answer:** Stop-Service, parameter -Force

**Path:** Get-Command -Verb Stop → Get-Help Stop-Service -Full → Get-Help Stop-Service -Parameter Force

### Q2 - list a folder with all subfolders
**Answer:** Get-ChildItem -Recurse

**Path:** Get-Command -Noun ChildItem → Get-Help Get-ChildItem -Parameter *

### Q3 - show hidden files
**Answer:** -Force shows hidden files with the others. -Hidden or -Attributes Hidden shows only hidden items.

**Path:** Get-Help Get-ChildItem -Parameter *

### Q4 - 20 newest System events
**Answer:** Get-WinEvent -LogName System -MaxEvents 20

**Path:** Get-Help Get-WinEvent -Examples → Get-Help Get-WinEvent -Parameter MaxEvents

### Q5 - wildcards in Get-Process -Name
**Answer:** Yes. "Accept wildcard characters?  true"

**Path:** Get-Help Get-Process -Parameter Name

### Q6 - what is gci
**Answer:** An alias of Get-ChildItem. Other aliases: dir, ls.

**Path:** Get-Alias gci → Get-Alias -Definition Get-ChildItem

### Q7 - cmdlets with the noun Item
**Answer:** 9: Clear-Item, Copy-Item, Get-Item, Invoke-Item, Move-Item, New-Item, Remove-Item, Rename-Item, Set-Item

**Path:** Get-Command -Noun Item

### Q8 - verb for creating a user
**Answer:** New. Get-Verb shows the approved verbs.

**Path:** Get-Command -Noun Verb → Get-Verb New, Create

### Q9 - memory properties of a process
**Answer:** PrivateMemorySize64, PagedMemorySize64, VirtualMemorySize64

**Path:** Get-Process | Get-Member *Memory*

### Q10 - type returned by Get-Service
**Answer:** System.ServiceProcess.ServiceController

**Path:** Get-Service | Get-Member → (Get-Service)[0].GetType().FullName

### Q11 - comparison operators
**Answer:** about_Comparison_Operators; -ceq

**Path:** Get-Help about_Comparison_Operators

### Q12 - test TCP port 443
**Answer:** Test-Connection example.com -TcpPort 443

**Path:** Get-Command -Verb Test → Get-Help Test-Connection -Parameter TcpPort

### Q13 - WhatIf
**Answer:** Shows what the command would do without doing it. Explained in about_CommonParameters.

**Path:** Get-Help Stop-Service -Parameter WhatIf → Get-Help about_CommonParameters

### Q14 - CSV without overwriting
**Answer:** Export-Csv, parameter -NoClobber

**Path:** Get-Help Export-Csv -Parameter *

### Q15 - execution policy
**Answer:** RemoteSigned. Set-ExecutionPolicy changes it; -Scope CurrentUser affects only my user.

**Path:** Get-ExecutionPolicy → Get-Command -Noun ExecutionPolicy → Get-Help Set-ExecutionPolicy -Parameter Scope

## CMD comparison

### Q1 - stop a service
**CMD command:** net stop <service>

**Help read:** sc stop /? → net help stop

**Not found:** sc stop /? returned "OpenService FAILED 123" instead of help. net help stop says that some services depend on others, but shows no parameter for stopping a service with dependents.

### Q2 - list a folder with all subfolders
**CMD command:** dir /S

**Help read:** dir /?

**Not found:** nothing, the answer was there.

### Q3 - show hidden files
**CMD command:** dir /AH (only hidden files)

**Help read:** dir /?

**Not found:** the help lists /A and H, but has no example of how to combine them.

## Which help was harder

PowerShell help was harder for me, mainly because it is very long. When I used Get-Help with | more or -Parameter *, there were so many lines that it was difficult to find the one parameter I needed. For example, I could not find the Stop-Service parameter for dependent services at first. It became easier when I asked for one parameter only, with Get-Help Stop-Service -Parameter Force. CMD help for dir was shorter, but sc stop /? gave me an error instead of help. PowerShell also let me check what a command returns with Get-Member.

## AI usage
I used an AI assistant (Claude) to guide me to the help commands and to write up this README.
