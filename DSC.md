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

