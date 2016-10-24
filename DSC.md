## 1. Easy DSC

#### Een MOF file genereren
* Log in met op een domain joined Windows 10 client
* Maak een folder c:\dsc
* Voer onderstaand script uit (verander de naam van de server)


```Powershell
Configuration WebServerConfig 
{
    Import-DscResource –ModuleName 'PSDesiredStateConfiguration'

    Node Web01
    {
         File CreateScriptsFolder
            {
                Ensure = "Present"
                Type= "Directory"
                DestinationPath = "c:\Scripts"
            }


         WindowsFeature InstallIIS
            {        
                Name = "Web-Server"
                Ensure = "Present" 
    
            }


    }

}

WebServerConfig -OutPutPath C:\dsc
```

#### MOF toepassen
```Powershell
Start-DscConfiguration -Path C:\DSC -Wait -Verbose -Credential 
```

#### Controle
Controleer of de web server is geinstalleerd.


## 2. DSC Custom Resource

* Maak folder: c:\program files\WindowsPowershell\Modules\cHostfileEntryResource
* CD
* Sla [cHostfileEntryResource.ps1](https://github.com/jacqinthebox/powershell-training/blob/master/dsc-class/cHostfileEntryResource.ps1) op als cHostFileEntryResource.psm1
* Maak een module manifest: ``` New-ModuleManifest -Path cHostfileEntryResource.psd1 ```

In het manifest pas je deze waarden aan:
* RootModule = 'cHostfileEntryResource.psm1'
* DscResourcesToExport = 'HostfileEntry'

Test de custom resource als bijvoorbeeld als volgt:

```Powershell
Configuration HostfileConfig
{
    Import-DscResource –ModuleName 'PSDesiredStateConfiguration'
    Import-DSCResource -ModuleName 'cHostfileEntryResource'
    
    
      HostFileEntry file
      {
        Ip = "192.168.56.3"
        Hostname = "sql.dev.local"
        Ensure = "Present"
      } 
    
}

HostfileConfig -Outputpath C:\dsc
Start-DscConfiguration -Path c:\dsc -Wait -Verbose -Force
```

### Maak de custom resource compleet
We hebben nu alleen het ```ensure present``` scenario geimplementeerd.
Wat als iemand nu ```ensure absent``` opgeeft in de config?

Schrijf deze code af (regel 35 en 36). Deze code moet dus een entry uit de hostfile verwijderen.

Hint: Maak een nieuwe method in de class

Bijvoorbeeld:

```Powershell

  [void] RemoveHostFileEntry()
    {
       $ipaddress = $this.Ip
       $hostn = $this.Hostname

      Get-Content $hostfile | Where { $_ -notmatch "^$hostn" } | Set-Content c:\temp\hosts
      Copy-Item C:\temp\hosts $hostfile -Force

    }

```