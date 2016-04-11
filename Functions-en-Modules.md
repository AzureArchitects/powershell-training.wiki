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