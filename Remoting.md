## Legacy Remoting

Find out which cmdlets have a computer parameter

```
Get-Command | where { $_.parameters.keys -contains "ComputerName" }

Get-Command | where { $_.parameters.keys -contains "ComputerName" -and $_.parameters.keys -notcontains "Session"}
```

Execute these commands (don't forget to declare $cred):
```
Get-WMIObject Win32_NTLogEvent -computer 192.168.56.101 -credential $cred  
Get-WMIObject Win32_Service -computer 192.168.56.101 -credential $cred  
Get-WMIObject Win32_Process -computer 192.168.56.101 -credential $cred  
```


## Powershell Remoting
### Infra: 
  - 1 W10 client, 1 x Server Core DC, 1 x Server Core Member
  - DC is DNS server

### 1. Prepare
Join the W10 client and the Memberserver to the domain: 
  - Open Powershell
```Powershell
$domain = 'YourDomainName'
$cred = Get-Credential
Add-Computer -Domainname $domain  -DomainCredential $cred
```  
### 2. Enable Remoting on the W10 client and run some code
- Logon to the W10 client (or to the member server if you don't have one)
- run Enable-PSSRemoting (only on the W10 client)
- Check with Invoke-Command which services are stopped on the Domain Controller Server
- Optional: try these commands as well to get the hang of it

```Powershell
Enable-PSRemoting
$session = New-PSSession -Computername AD01
Invoke-Command -ScriptBlock { Get-Service wuauserv } -Session $session 
Invoke-Command -ScriptBlock { Get-CimInstance Win32_OperatingSystem } -Session $session | select PSComputername, Caption,InstallDate | format-list 
Invoke-Command -computerName AD01,MEMBER01 -command { Get-EventLog Security -newest 200 | Where { $_.EventID -eq 1212 }} 
Invoke-Command -Session $session { get-wmiObject -Class Win32_operatingsystem | select caption }  
```

### 3. Implicit Remoting
- Logon to the W10 client (or to the member server if you don't have one)
- Import the AD modules with Export-PSSession
- Try to create a new ADuser

```Powershell
$session = New-PSSession –ComputerName AD01
Invoke-Command –session $session {Import-Module ActiveDirectory}
Export-PSSession -session $session -CommandName *-AD* -outputmodule RemoteAD
Import-Module RemoteAD -prefix Remote
```

### 4. The As-Job switch
From the W10 client, start a new PSSessuib with multiple computers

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

### 5.The Second Hop problem
- Logon to the W10 client
- Create shares on the domain controller and on the member server

```Powershell
icm AD01 { new-item c:\share -ItemType 'Directory' } -Credential $cred
icm AD01 { New-SmbShare -Name share -Path c:\share -FullAccess everyone } -Credential $cred
icm MEMBER01 { new-item c:\temp -ItemType 'directory' } -Credential $cred
icm MEMBER01 -Credential $cred { "herfhjghf345689345793406" | Out-File "c:\temp\keys.txt" }
```

Run

```Powershell
Invoke-Command MEMBER01 { copy-item c:\temp\keys.txt \\AD01\share }
```

Werkt niet.

Op de client:
```Powershell
Enable-WSManCredSSP -Role Client -DelegateComputer *
```

Op MEMBER01

```Powershell
Enable-WSManCredSSP -Role Server
```

En dan:

```Powershell
Invoke-Command MEMBER01 { copy-item c:\temp\keys.txt \\AD01\share } -Authentication CredSSP -Credential $cred
```


 

