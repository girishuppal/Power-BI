# PowerShell Commands
---

> Install or Update <br/>
`Install-Module -Name MicrosoftPowerBIMgmt` <br/>
`Update-Module -Name MicrosoftPowerBIMgmt`

> Install separately<br/>
`Install-Module -Name MicrosoftPowerBIMgmt.Workspaces`<br/>
`Install-Module -Name MicrosoftPowerBIMgmt.Admin`<br/>
`Install-Module -Name MicrosoftPowerBIMgmt.Capacities`<br/>
`Install-Module -Name MicrosoftPowerBIMgmt.Data Module`<br/>
`Install-Module -Name MicrosoftPowerBIMgmt.Profile`<br/>
`Install-Module -Name MicrosoftPowerBIMgmt.Reports`<br/>

> Get List of modules<br/>
`Get-Module MicrosoftPowerBIMgmt* -ListAvailable`

> Uninstall module<br/>
`Get-Module MicrosoftPowerBIMgmt* -ListAvailable | Uninstall-Module -Force`

> Authenticate to Power BI Service<br/>
`Connect-PowerBIServiceAccount`  <br/> 
`Login-PowerBIServiceAccount`<br/>
`Login-PowerBI`<br/>

> Disconnect Power BI Service<br/>
`Disconnect-PowerBIServiceAccount`

> Get Workspace for user<br/>
`Get-PowerBIWorkspace`

> Show all Workspaces for Tenant Admin<br/>
`Get-PowerBIWorkspace -Scope Organization -All`


> Update Workspace<br/>
`Set-PowerBIWorkspace -Scope Organization -Id "4b4896c1-b155-4f5c-bb8b-c406f39c3279" -Name "New Name" -Description "New Description"`


> Add user to workspace<br/>
`Add-PowerBIWorkspaceUser -Scope Organization -Id 4b4896c1-b155-4f5c-bb8b-c406f39c3279 -UserEmailAddress alexw@girishmvp.onmicrosoft.com -AccessRight Contributor`

> View Deleted Workspace<br/>
`Get-PowerBIWorkspace -Scope Organization -Deleted -All`


> Restore Deleted Workspace<br/>
`Restore-PowerBIWorkspace -Id "7b27d839-e34c-4645-8880-b82f380d66cf" -RestoredName "Girish UAT Workspace" -AdminEmailAddress "girishuppal@girishmvp.onmicrosoft.com"`


> Recover Orphaned Workspace<br/>
`Get-PowerBIWorkspace -Scope Organization -Orphaned -All`


> Get Reports<br/>
`Get-PowerBIReport`

>  Get Dashboard<br/>
`Get-PowerBIDashboard`

> Power BI Import<br/>
`Get-PowerBIImport`

> Create new Report<br/>
`New-PowerBIReport -Path 'C:\girish\code\power-bi\pbi-demo-001\Alpha.pbix' -Name 'Giri Report'`<br/>
`New-PowerBIReport -Path 'C:\girish\code\power-bi\pbi-demo-001\Alpha.pbix' -Name 'New Report' -WorkspaceId 7b27d839-e34c-4645-8880-b82f380d66cf`<br/>

> Export Power BI Report<br/>
`Export-PowerBIReport -Id 7af36d1d-6c80-4a1c-b67f-721cc45c5b16 -OutFile 'c:\car.pbix'`
