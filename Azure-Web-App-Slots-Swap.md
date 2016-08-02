With this task, you can swap two deployment slots of an Azure Web App using an Azure Resource Manager Service Endpoint.

Refer to [this link](https://blogs.msdn.microsoft.com/visualstudioalm/2015/10/04/automating-azure-resource-group-deployment-using-a-service-principal-in-visual-studio-online-buildrelease-management/) on how to add an Azure Resource Manager Service Endpoint to your VSTS project.

### Add the task to your Build or Release Definition

![Add-SwapSlots](https://github.com/geeklearningio/gl-vsts-tasks-azure/blob/master/Extension/Screenshots/Add-SwapSlots.png)

You will find the task in the "Deploy" category.

### Configuration

![Configure-SwapSlots](https://github.com/geeklearningio/gl-vsts-tasks-azure/blob/master/Extension/Screenshots/Configure-SwapSlots.png)

## General

* **Azure RM Subscription** - Specifies the Azure Resource Manager Service Endpoint to use.
* **Web App Name** - The Azure Web App name to target; you could pick up a value from your existing Web Apps, or enter a name (usefull when working with variables).
* **Source Slot** - The source slot to swap
* **Destination Slot** - The destination slot

## Output

* **Destination Slot Url** - (Optionnal) If provided, set a variable with this name and the destination slot url as value. The variable can be used as `$(variableName)` to refer to the hosted url of Web App in subsequent tasks like in the PowerShell on Target Machines task.
