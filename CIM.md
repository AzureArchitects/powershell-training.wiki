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