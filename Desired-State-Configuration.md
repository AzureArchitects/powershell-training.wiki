```Powershell
Configuration WebServerConfig 
{
    Import-DscResource –ModuleName 'PSDesiredStateConfiguration'

    Node Web01
    {
         File CreateScriptsFolder
            {
                Ensure = "Present"
                Type= "Directory"
                DestinationPath = "c:\Scripts"
            }


         WindowsFeature InstallIIS
            {        
                Name = "Web-Server"
                Ensure = "Present" 
    
            }


    }

}

WebServerConfig -OutPutPath C:\dsc
```