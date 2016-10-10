# 1. Legacy Remoting

Find out which cmdlets have a computer parameter

```Powershell
Get-Command | where { $_.parameters.keys -contains "ComputerName" }

Get-Command | where { $_.parameters.keys -contains "ComputerName" `
 -and $_.parameters.keys -notcontains "Session"}
```

Execute these commands (don't forget to declare $cred):
```Powershell
Get-WMIObject Win32_NTLogEvent -computer 192.168.56.110 -credential $cred  
Get-WMIObject Win32_Service -computer 192.168.56.110 -credential $cred  
Get-WMIObject Win32_Process -computer 192.168.56.110 -credential $cred  
```


# 2. Powershell Remoting

## Infrastructure 
  - 1 W10 client
  - 1 x Domain Controller (Server 2016 Core)
  - 1 x Member server (Server 2016 Gui or Core)

## Op de Win10 client:

```Powershell
Enable-PSRemoting -SkipNetworkProfileCheck -Force
Set-Item "wsman:\localhost\client\trustedhosts" -Value "*" 
```


## One 1 One

```Powershell
Invoke-command -ComputerName lab01 -Credential  $cred -Scriptblock { get-childitem "c:\program files"}  
Invoke-command -ComputerName lab01 -Credential  $cred -Scriptblock { get-service -first 4 }  
Invoke-command -ComputerName lab01 -Credential  $cred -Scriptblock { get-service | select * -First 10 | ft } 
Invoke-Command -ComputerName lab01 -FilePath -FilePath getinfo.ps1
```

### Run these commands on your domain controller (Server core)
Create a shared folder

```Powershell
Invoke-Command -ComputerName "192.168.56.110" -Credential $cred -ScriptBlock { New-Item c:\share -ItemType Directory }
Invoke-Command -ComputerName "192.168.56.110" -Credential $cred -ScriptBlock { New-SmbShare -Path C:\share -Name Share -FullAccess "vagrant","admin" }
```

### Run these commands on your member server:
```Powershell
Invoke-Command -ComputerName "192.168.56.20" -Credential $cred -ScriptBlock { New-Item -ItemType Directory -Path "c:\temp" }
Invoke-Command -ComputerName "192.168.56.20" -Credential $cred -ScriptBlock { New-Item -ItemType File -Path "c:\temp\keys.txt" }
Invoke-Command -ComputerName "192.168.56.20" -Credential $cred -ScriptBlock { "q6346426346478rjhuerdhjsg" | Out-file "c:\temp\keys.txt" } 
```


## One 2 Many + Persistent Sessions:
Replace AD01 and MEMBER01 with your hostnames/IP addresses

```Powershell
$session = New-PSSession -Computername AD01
Invoke-Command -ScriptBlock { Get-Service wuauserv } -Session $session 
Invoke-Command -ScriptBlock { Get-CimInstance Win32_OperatingSystem } -Session $session | select PSComputername, Caption,InstallDate | format-list 
Invoke-Command -computerName AD01,MEMBER01 -command { Get-EventLog Security -newest 200 | Where { $_.EventID -eq 1212 }} 
Invoke-Command -Session $session { get-wmiObject -Class Win32_operatingsystem | select caption }  
```

# Implicit Remoting
- Logon to the W10 client (or to the member server if you don't have one)
- Import the AD modules with Export-PSSession
- Try to create a new ADuser

```Powershell
$session = New-PSSession –ComputerName AD01
Invoke-Command –session $session {Import-Module ActiveDirectory}
Export-PSSession -session $session -CommandName *-AD* -outputmodule RemoteAD
Import-Module RemoteAD -prefix Remote
```

# 3. The As-Job switch
From the W10 client, start a new PSSession with multiple computers

```Powershell
New-PSSession -ComputerName "AD01","MEMBER01"
Get-PSSession (to check)I
$all = Get-PSSession
Invoke-Command -Session $all { get-eventlog System -EntryType error } -asjob | Tee-Object -Variable events
#check the var:
$events
$events
$events.childjobs
$data = Receive-Job $events -Keep
```

The same, but now the script runs actually on the remote servers:

```Powershell
$script = { start-job { Get-EventLog System -EntryType Error } -Name events }
icm $script -Session $all
icm { get-job events } -session $all
$allerrors = icm { receive-job events -keep } -session $all
#NoElement hides the elements
$allerrors | Group-Object Source -NoElement 
```

# 4. The Second Hop problem
Prerequisites:
- From your W10 client
- Create shares on the domain controller and on the member server (see part 1) 

![](https://dl.dropboxusercontent.com/u/25670673/powershell-training/secondhop.jpeg)


* MEMBER01 = Server 2016 member server met GUI
* AD01 = Domain Controller



```Powershell
Invoke-Command MEMBER01 { copy-item c:\temp\keys.txt \\AD01\share }
```

Werkt niet.
Oplossing: Enable-WSMANCredSSP

Op de client (Windows 10):
```Powershell
Enable-WSManCredSSP -Role Client -DelegateComputer *
```

Op de server die je gebruikt als 'middleman', ie de memberserver:

```Powershell
Enable-WSManCredSSP -Role Server
```

En dan:

```Powershell
Invoke-Command MEMBER01 { copy-item c:\temp\keys.txt \\AD01\share } -Authentication CredSSP -Credential $cred
```
 
Werkt nog niet. GPO aanpassen. 
Op W10 workstation: 
- Local Computer Policy -> Computer Configuration -> Administrative Templates -> System -> Credentials Delegation.
- Enable **Allow Delegating Fresh credentials with NTLM-only server authentication**
- Voeg WSMAN/* toe aan de lijst.

