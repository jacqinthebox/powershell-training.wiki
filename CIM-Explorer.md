###CIM Explorer

Voer de volgende functie uit en check CIM classes en properties op je machine.

```Powershell
Function Get-MDSCimClassProperties {

    param (
        [string]$classname,
        [string]$outfile
    )

    $cim = Get-CimClass
    $methods = $cim.where{ $_.CimclassName -like "*$classname*"}
    $groups = $methods | Select-Object CimclassName -ExpandProperty CimclassProperties | Group-Object CimclassName

    #$groups = Get-EventLog System | Group-Object EntryType
    $style = '<style> table,th,td { border-width: 1px; border-style: solid; border-color: grey; } </style>'

    $body = ''

    ForEach ($item in $groups) 
    {
        $body+= "<h1>$($item.name)</h1>"
        $body+=$item.Group | Select-Object CimclassName,Name | ConvertTo-HTML –Fragment –As Table
    }
    ConvertTo-HTML –Head $style –Body $body | Out-File $outfile 
}

Get-MDSCimClassProperties -classname '' -outfile 'dump3.html' 
```

### NIC info

Hoe kan ik informatie vergaren over network interfaces?

```Powershell

Get-CimClass –ClassName *network*

```
Er zit een nested object in de output. Deze kunnen extracten met -ExpandProperty:

```
Get-CimClass –ClassName Win32_NetworkAdapterConfiguration | Select -ExpandProperty CimClassProperties  | Select Name 
```

Info over de nics kun je dus verkrijgen door de Win32_NetworkAdapterConfiguration op te vragen:
```Powershell
$nics = Get-CimInstance –ClassName Win32_NetworkAdapterConfiguration 
$nics[0].MacAddress
$nics[0].IpAddress
$nics[0].Caption
#etc
```

Beter in een functie. Voer de volgende functie uit voor alle PC's in AD (of alleen voor je eigen machine):

```Powershell
# Enable-PSRemoting
# Set-WSManQuickConfig -SkipNetworkProfileCheck
Function Get-MDSInventory {

  param(

    [Parameter(ValueFromPipeLine=$true)]
    [string]$Computername = $env:computername
    )

    BEGIN{}
    PROCESS{
      
      $nics = Get-CimInstance -Classname Win32_NetworkAdapterConfiguration -ComputerName $Computername

      foreach ($n in $nics) {
        $object = [pscustomobject]@{
                  computername = $computerName;
                  MacAddress = $n.MACAddress;
                  IPAddress = $n.IPAddress;
                  Caption = $n.Caption; 

          }
          
            Write-Output $object
        }

        
      }


    END{}

}

Get-MDSInventory 

#
Get-MDSInventory | select-object ComputerName,MacAddress,Caption,@{n='IP';e={$_.IPAddress -join ","}} | Export-csv dump2.csv -NoTypeInformation

#
Get-MDSInventory | select-object ComputerName,MacAddress,Caption,@{n='IP';e={[string]::join(',', ($_.IPAddress))}} | Export-csv dump.csv -NoTypeInformation

```


###De 'join' method
Deze wordt gebruikt om een array te groeperen. Er zijn meer IP addressen per NIC (IPv6 en IPv4). De IPAdress property bestaat niet uit een enkele value, maar uit een array. Deze kunnen we 'concatenaten' met [string]::join(separator,value).
 
https://blogs.technet.microsoft.com/heyscriptingguy/2014/07/16/join-me-in-a-few-string-methods-using-powershell/


http://blog.millersystems.com/powershell-exporting-multi-valued-attributes-via-export-csv-cmdlet/




