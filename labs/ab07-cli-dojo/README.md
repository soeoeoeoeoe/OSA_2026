## Lab 7 — CLI dojo

Pair: Diana O + Inzhu · Started: 09:39 AM · Finished: 10:28 AM


| * | Challenge |	Command |	Time |
|---|---|---|---|
| 1 |	Print the full path of the folder you are in | cd | 09:40 AM |
| 2 |	Create C:\dojo\a\b\c with one command |	mkdir C:\dojo\a\b\c |	09:40 AM |
| 3 |	Write today’s date into C:\dojo\info.txt | date /t > C:\dojo\info.txt |	09:41 AM |
| 4 |	Add the computer name to the end of that file, then print the file |	echo %COMPUTERNAME% >> C:\dojo\info.txt & type C:\dojo\info.txt |	09:41 AM |
| 5 |	Print your home folder and computer name from environment variables |	echo %USERPROFILE% %COMPUTERNAME% |	09:43 AM |
| 6 |	List every .exe in C:\Windows\System32 whose name starts with “net” |	dir C:\Windows\System32\net*.exe |	09:47 AM |
| 7 |	Count the .dll files in System32 — one number on the screen |	dir /b C:\Windows\System32*.dll | find /c /v "" |	09:53 AM |
| 8 |	Show only your IPv4 address and default gateway lines |	ipconfig | findstr /c:"IPv4 Address" /c:"Default Gateway" |	09:55 AM |
| 9 |	Show the MAC address of your network adapter | getmac |	09:56 AM |
| 10 | Ping your default gateway exactly two times |	ping -n 2 10.0.2.1 | 09:56 AM |
| 11 | Find the IP address of ubuntu.com and which DNS server answered | nslookup ubuntu.com | 09:57 AM |
| 12 |	Show the route to 8.8.8.8 without name lookups |	tracert -d 8.8.8.8 |	09:57 AM |
| 13 |	Show which PID is listening on port 135 |	netstat -ano | findstr :135 |	10:01 AM |
| 14 |	Turn that PID into a program name — one command |	tasklist /fi "PID eq 1040" |	10:03 AM |
| 15 |	Start Notepad, then end it from the command line |	start notepad , taskkill /im notepad.exe |	10:04 AM |
| 16 |	List every svchost.exe with the services running inside it |	tasklist /svc /fi "imagename eq svchost.exe" |	10:10 AM | 
| 17 |	List the files in C:\Windows\Logs (and below) changed in the last 7 days |	forfiles /p C:\Windows\Logs /s /d -7 |	10:13 AM |
| 18 |	Show when this machine last booted — one line only (Administrator) |	systeminfo | findstr /c:"System Boot Time" |	10:19 AM |
| 19 |	Mirror C:\dojo to C:\dojo-copy, skip *.txt files, and write a log file |	robocopy C:\dojo C:\dojo-copy /mir /xf *.txt /log:C:\dojo\robocopy.log |	10:21 AM |
| 20 |	Check the protected system files without repairing them, and write what the result means (Administrator) |	sfc /verifyonly |	10:28 AM |

## Challenge 20 Result

sfc /verifyonly reported: "Windows Resource Protection did not find any integrity violations." This means all protected Windows system files match their expected cryptographic hashes and no corrupted or modified OS files were found.

## Read the help

    17: forfiles /? — /p sets the starting path (C:\Windows\Logs), /s searches subdirectories recursively, and /d -7 selects files last modified within the past 7 days.
    19: robocopy /? — /mir mirrors the directory tree (including empty subdirectories and purging deleted files), /xf *.txt excludes files matching *.txt, and /log:C:\dojo\robocopy.log writes status output to the specified log file.

## Five hardest
[evidence/five-hardest.txt](evidence/five-hardest.txt)-output of challenges 7, 13, 16, 17, and 18.

## What did not work the first time

Started in PowerShell (PS C:\Users\Inzhu Diana>) instead of Command Prompt, so cd /d C:\dojo failed with a positional error and time /t was not recognized. Switched to a standard Command Prompt tab (cmd) and opened a separate Administrator Command Prompt window for Challenges 18 and 20.
Ran time without /t once, which prompted to enter a new system time instead of only displaying the current time.

## AI use 
We used AI to understand what powershell prompt we need to write nothing more. 
