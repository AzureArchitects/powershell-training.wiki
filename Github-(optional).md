### Powershell Package Management

**OneGet** is een package manager manager. Hiermee kun je package repositories toevoegen en beheren. 
Zie hier een lijst van OneGet Providers [https://github.com/OneGet/oneget/issues/77](https://github.com/OneGet/oneget/issues/77).

Chocolatey bevat Windows packages: [https://chocolatey.org/](https://chocolatey.org/).

**PsGet** is de Powershell Module gallery [http://psget.net/](http://psget.net/)

### Installeer Msysgit dmv Chocolatey en OneGet:

```Powershell
get-packageprovider -name chocolatey
Install-Package msysgit -Force
Install-Module posh-git
```