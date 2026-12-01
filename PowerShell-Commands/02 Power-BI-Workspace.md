## Power BI Workspace related commands

> Get Power BI Workspace list <br/>
`Get-PowerBIWorkspace`

>Get Power BI Workspace list and save as CSV file <br/>
`Get-PowerBIWorkspace | ConvertTo-Csv | Out-File c:\girish\Workspace.csv`

> Get Power BI Workspace list formatted into table <br/>
`Get-PowerBIWorkspace | Format-Table`

> Show all Workspaces for Tenant Admin <br/>
`Get-PowerBIWorkspace -Scope Organization -All`

`Add-PowerBIWorkspaceUser` <br/>

`Get-PowerBIWorkspaceMigrationStatus` <br/>

`New-PowerBIWorkspace` <br/>

`Remove-PowerBIWorkspaceUser` <br/>

`Restore-PowerBIWorkspace` <br/>

`Set-PowerBIWorkspace` <br/>




