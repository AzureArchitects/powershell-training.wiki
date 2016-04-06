###ConvertTo-HTML -Fragment -As Table

```Powershell
$groups = Get-EventLog System | Group-Object EntryType
$style = "<style> table,th,td { border-width: 1px; border-style: solid; border-color: grey; } </style>"
$body = ""
ForEach ($item in $groups) 
{
$body+= "<h1>$($item.name)</h1>"
$body+=$item.Group | Select-Object EventId,EntryType,Message
 | ConvertTo-HTML –Fragment –As Table
}
ConvertTo-HTML –Head $style –Body $body | Out-File Dump.html 
```

###Styling met Twitter Bootstrap

Zie css file en 
