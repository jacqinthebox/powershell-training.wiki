### Install domain controller

```Powershell
Add-WindowsFeature RSAT-AD-Powershell,AD-Domain-Services
get-module -ListAvailable
Get-Command -Module ADDSDeployment 
Install-ADDSForest -DomainName mds.local #or whatever name
```

### Create OU
```Powershell
New-ADOrganizationalUnit NL
```

### Copy this csv:

```
SamAccountName,Name,Department,City,Company
User01,Piet,Boekhouding,Utrecht,Contoso
User02,Klaas,Facilitair,Utrecht,Contoso
User03,Jan,Boekhouding,Gouda,Contoso
```

### Create Users in OU

```Powershell
$users = Import-Csv .\users.csv 
$users | New-AdUser -Path "OU=NL,DC=mds,DC=local"
```

### Create new domain admin

```Powershell
new-aduser admin -Path "OU=NL,DC=mds,DC=local"
Add-ADGroupMember -Identity "Domain Admins" -Members admin
Get-ADUser admin | Set-ADAccountPassword
Enable-ADAccount admin
```
 
### Browse the AD with the AD provider

```Powershell
cd AD:
cd "OU=NL,DC=MDS,DC=LOCAL"
```

### Add Computer to domain
Make sure DNS is correctly configured

```Powershell

# rename-computer

$cred = Get-Credential
Add-Computer -DomainName mds.local -Credential $cred

# restart-computer

```
