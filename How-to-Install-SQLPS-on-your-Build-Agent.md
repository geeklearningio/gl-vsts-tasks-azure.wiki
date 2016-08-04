The [SQL Server PowerShell module (sqlps)](https://msdn.microsoft.com/en-us/library/hh245198.aspx) are installed by default with SQL Server, but you shouldn't have an instance of SQL Server installed on your Build Agent, so you need to install SQLPS manually to use some of our tasks.

1. Search for the latest version of "Microsoft SQL Server Feature Pack" (at the moment: [SQL Server 2016](https://www.microsoft.com/en-us/download/details.aspx?id=52676))
2. Download these installers for your architecture:
  * Microsoft System CLR Types for Microsoft SQL Server (`ENU\x64\SQLSysClrTypes.msi` or `ENU\x86\SQLSysClrTypes.msi`)
  * Microsoft SQL Server Shared Management Objects (`ENU\x64\SharedManagementObjects.msi` or `ENU\x86\SharedManagementObjects.msi`)
  * Microsoft Windows PowerShell Extensions for Microsoft SQL Server (`ENU\x64\PowerShellTools.msi` or `ENU\x86\PowerShellTools.msi`)
3. Install it on your build agent
4. Restart your build agents and update capability
 1. Open the Control Panel from the main Team Services or Team Foundation Server Home page (outside of any projects)

  ![configure-agents-01](https://i3-vso.sec.s-msft.com/en-us/docs/release/getting-started/_img/configure-agents/configure-agents-01.png)

 2. Go to the "Agent pools" tab, open the shortcut menu for the pool of your build agent and select "Update All Agents"

  ![configure-agents-04a](https://i3-vso.sec.s-msft.com/en-us/docs/release/getting-started/_img/configure-agents/configure-agents-04a.png) 

 3. Open the Capabilities tab for your build agent, and add the capability "sqlps" with value "sqlps"

  ![Configure-AgentCapability](https://github.com/geeklearningio/gl-vsts-tasks-azure/blob/master/Extension/Screenshots/Configure-AgentCapability.png)
