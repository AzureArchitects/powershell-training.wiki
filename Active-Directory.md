### Install domain controller

```Powershell
Add-WindowsFeature RSAT-AD-Powershell,AD-Domain-Services
get-module -ListAvailable
Get-Command -Module ADDSDeployment 
Install-ADDSForest
```

### Copy this csv:

```
SamAccountName,Name,Department,City,Company
User01,Piet,Boekhouding,Utrecht,Contoso
User02,Klaas,Facilitair,Utrecht,Contoso
User03,Jan,Boekhouding,Gouda,Contoso
```

### Create Users in OU

```Powershell
$users = Import-Csv .\users.csv 
$users | New-AdUser -Path "OU=NL,DC=mds,DC=local"
```
