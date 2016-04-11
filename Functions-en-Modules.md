1.
Sla deze functie op als MessageModule.psm1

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

2. Importeer de Module en controleer de Cmdlets en de help.
```
.\Import-Module .\MessageModule.psm1
Get-Command -Module MessageModule
Get-Help Get-MDSMessage -Full
```


