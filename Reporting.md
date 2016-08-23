###ConvertTo-HTML -Fragment -As Table

```Powershell
$groups = Get-EventLog System | Group-Object EntryType
$style = "<style> table,th,td { border-width: 1px; border-style: solid; border-color: grey; } </style>"
$body = ""
ForEach ($item in $groups) 
{
$body+= "<h1>$($item.name)</h1>"
$body+=$item.Group | Select-Object EventId,EntryType,Message | ConvertTo-HTML –Fragment –As Table
}
ConvertTo-HTML –Head $style –Body $body | Out-File Dump.html 
```

* Verander de achtergrondkleur in rood
* Maak een rapport van alle services op je systeem en groepeer op $_.Status


###Styling met Twitter Bootstrap 
Twitter Bootstrap is een frontend framework waarmee je snel en consistent HTML kunt stylen.

Voer [https://github.com/AzureArchitects/powershell-training/blob/master/AD_CSV_methode_1.ps1](https://github.com/AzureArchitects/powershell-training/blob/master/AD_CSV_methode_1.ps1) dit script uit.

Maak vervolgens een rapport met report.ps1 en bootstrap.css. 
