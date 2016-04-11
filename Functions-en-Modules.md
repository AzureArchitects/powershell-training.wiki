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

####
Onderstaande code is iets aangepast. Probeer alle AD users een bericht te sturen.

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
      Get-MDSessage  -Message “Haai”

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