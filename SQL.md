Voor deze oefening is nodig: member server plus GUI en RSAT-AD-Tools.

## Installeer Chocolatey, SQL Server Express 2016 en de AdventureWorks database:

```Powershell
Invoke-Webrequest https://raw.githubusercontent.com/jacqinthebox/powershell-training/master/tools/AdventureWorks.ps1 -UseBasicParsing | Invoke-WebRequest
```

Installeer eventueel ook SQL Server Managament Studio:
```Powershell
choco install sql-server-management-studio -y
```

## Query de AdventureWorks Database
Importeer de SQLPS module

```Powershell
$env:PSModulePath = $env:PSModulePath + ";C:\Program Files (x86)\Microsoft SQL Server\130\Tools\PowerShell\Modules" 
Import-Module SQLPS 
```

### Declareer de variabelen
```
$instance = '.\sqlexpress' 
$db = 'AdventureWorks2014'
$query = 'Select top 10 * from HumanResources.vEmployee'
```

### Voer de query uit tegen de AdventureWorks2014 database
```
$mensen = (Invoke-Sqlcmd -Query $query -Database $db -ServerInstance $instance)
```

### Importeer naar Active Directory

```Powershell

New-ADOrganizationalUnit AW

$pass = ConvertTo-SecureString -String "Help2016!" -AsPlainText -Force

foreach ($m in $mensen) {

new-aduser -Name $m.LastName -GivenName $m.FirstName -Surname $m.LastName -EmailAddress $m.EmailAddress -StreetAddress $m.AddressLine1 -City $m.City -Path "OU=AW,DC=MDS,DC=local" -AccountPassword $pass -Enabled $true

}

```


