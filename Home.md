##Prerequisites:
Microsoft .NET Framework 4.0
Microsoft PowerShell 3.0

##How to Install:
Copy the bindings files into a directory on you system, for example C:\bindings\modules\hpicsp.  Add the directory the module is in to the PSModulePath environment variable to make it available to PowerShell.  Using the previous example the PSModulePath environment variable is modifed to include the new path:  PSModulePath=C:\Windows\system32\WindowsPowerShell\v1.0\Modules\;c:\bindings\modules\

##How to Use:
In a PowerShell command line shell enter the command "Import-Module hpicsp".  This will load the Insight Control server provisioning module and make the functions available to perform REST commands to the appliance in a CLI manner.  The bindings can also be used in scripts and three examples are included:

**Add_Server.ps1** - logs in to the Insight Control server provisioning appliance, adds a new server, deploys an OS build plan to the server,  and then configures the network on the deployed server.  The new-HPICServer command will need to be customized with the appropriate server information to point to an actual server.

**Backup_Content.ps1** - does a scripted backup of the content of the appliance.

**MasterSlave_Synchronization.ps1** - synchronizes two Insight Control server provisioning appliances with a "master" Insight Control server provisioning appliance.

In all cases these scripts will need to be customized with the ip addresses and credentials for your environment to operate correctly.

##Help:
To get a list of the available CMDLETs in this library, type:  Get-Help HPIC
To get help for a specific command, type:  Get-Help [verb]-HPIC[noun]
To get extended help for a specific command, type:  Get-Help [verb]-HPIC[noun] -full

The Insight Control server provisioning REST API specification, available at [url:http://h17007.www1.hp.com/docs/enterprise/servers/icsp/7.4/api_reference/index.html], documents the REST APIs behind these bindings and contains the detailed information about the data returned by them.

| Name | Category |Module | Synopsis |
|---------------|------------|-------------|------------|
|Connect-HPICMgmt                  |Function  |hpicsp                    |Initiate a connection to an HP Insight Control server provisioning appliance|
|Disconnect-HPICMgmt               |Function  |hpicsp                    |Disconnect from the appliance.                   |
|Export-HPICContent                |Function  |hpicsp                    |Download appliance zipped content.               |
|Get-HPICBuildPlan                 |Function  |hpicsp                    |List OS Build Plan resources.                    |
|Get-HPICCfg                       |Function  |hpicsp                    |List Configuration File resources.               |
|Get-HPICDeviceGroup               |Function  |hpicsp                    |List Device Group resources.                     |
|Get-HPICFacility                  |Function  |hpicsp                    |List Facility resources                          |
|Get-HPICJob                       |Function  |hpicsp                    |List Job resources.                              |
|Get-HPICOgfsScript                |Function  |hpicsp                    |List OGFS Script resources.                      |
|Get-HPICPackage                   |Function  |hpicsp                    |List Package resources.                          |
|Get-HPICServer                    |Function  |hpicsp                    |List Server resources.                           |
|Get-HPICServerScript              |Function  |hpicsp                    |List Server Script resources.                    |
|Get-HPICSetting                   |Function  |hpicsp                    |List Settings resources.                         |
|Get-HPICTool                      |Function  |hpicsp                    |Download an appliance tool.                      |
|Import-HPICContent                |Function  |hpicsp                    |Import content to the appliance.                 |
|Import-HPICSslCertificate         |Function  |hpicsp                    |Import an appliance SSL Certificate.             |
|Import-HPICWinPE                  |Function  |hpicsp                    |Upload a WinPE file to the appliance.            |
|New-HPICBuildPlan                 |Function  |hpicsp                    |Create a new build plan.                         |
|New-HPICCfg                       |Function  |hpicsp                    |Create a new Configuration File.                 |
|New-HPICDeviceGroup               |Function  |hpicsp                    |Create a new Device Group.                       |
|New-HPICJob                       |Function  |hpicsp                    |Start a job to run one or more build plans and./or run post install network configuration|
|New-HPICOgfsScript                |Function  |hpicsp                    |Create a new OGFS Script.                        |
|New-HPICResource                 |Function  |hpicsp                    |Create a new resource.                           |
|New-HPICServer                   |Function  |hpicsp                    |Create a new server.                             |
|New-HPICServerScript             | Function  |hpicsp                    |Create a new Server Script.               |       
|Remove-HPICBuildPlan              |Function  |hpicsp                    |Delete build plan from appliance.    |            
|Remove-HPICCfg                    |Function  |hpicsp                    |Delete Configuration File from appliance.        |
|Remove-HPICDeviceGroup            |Function  |hpicsp                    |Delete Device Group from appliance.              |
|Remove-HPICOgfsScript             |Function  |hpicsp                    |Delete OGFS Script from appliance.               |
|Remove-HPICResource               |Function  |hpicsp                    |Remove a resource from the appliance.            |
|Remove-HPICServer                 |Function  |hpicsp                    |Delete server from appliance.                    |
|Remove-HPICServerScript           |Function  |hpicsp                    |Delete Server Script from appliance.             |
|Send-HPICRequest                  |Function  |hpicsp                    |Sends a request to the appliance                 |
|Set-HPICBuildPlan                 |Function  |hpicsp                    |Modify an existing build plan.                   |
|Set-HPICCfg                       |Function  |hpicsp                    |Modify an existing Configuration File.           |
|Set-HPICConnection                |Function  |hpicsp                    |...                                              |
|Set-HPICDeviceGroup               |Function  |hpicsp                    |Modify an existing Device Group.                 |
|Set-HPICDHCPSetting               |Function  |hpicsp                    |Updates the DHCP Settings for the appliance.    | 
|Set-HPICFacility                  |Function  |hpicsp                    |Modify an existing Facility.                     |
|Set-HPICOgfsScript                |Function  |hpicsp                    |Modify an existing OGFS Script.                  |
|Set-HPICServer                    |Function  |hpicsp                    |Modify an existing server.                       |
|Set-HPICServerScript              |Function  |hpicsp                    |Modify an existing Server Script.                |
|Show-HPICAppliance                |Function  |hpicsp                    |Display the HP Insight Control server provisio...|
|Show-HPICSSLCertificate           |Function  |hpicsp                    |Display appliance SSL Certificate if untrusted.  |
|Stop-HPICJob                      |Function  |hpicsp                    |Stop a running or scheduled job.                 |


