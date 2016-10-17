(Voor deze oefening is nodig: member server plus GUI en RSAT-AD-Tools).

Installeer Chocolatey, SQL Server Express 2016 en de AdventureWorks database:

```Powershell
Invoke-Webrequest https://raw.githubusercontent.com/jacqinthebox/powershell-training/master/tools/AdventureWorks.ps1 -UseBasicParsing | Invoke-WebRequest
```

Installeer eventueel ook SQL Server Managament Studio:
```Powershell
choco install sql-server-management-studio -y
```

###Connect
Importeer de SQLPS module

```Powershell
$env:PSModulePath = $env:PSModulePath + ";C:\Program Files (x86)\Microsoft SQL Server\130\Tools\PowerShell\Modules" 
Import-Module SQLPS 
```

Maak nieuwe OU
```
New-ADOrganizationalUnit AW
```


