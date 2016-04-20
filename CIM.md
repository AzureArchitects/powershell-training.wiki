###CIM Explorer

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

```Powershell

Get-CimClass –ClassName *network*

Get-CimClass –ClassName` Win32_NetworkAdapterConfiguration`
 | Select -ExpandProperty CimClassProperties`
 | Select Name 

$nics = Get-CimInstance –ClassName Win32_NetworkAdapterConfiguration 


$nics[0].MacAddress
$nics[0].IpAddress
$nics[0].Caption
```
