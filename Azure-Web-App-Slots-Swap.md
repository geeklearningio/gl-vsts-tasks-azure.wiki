![Icon](https://github.com/geeklearningio/gl-vsts-tasks-azure/blob/master/Tasks/SwapSlots/icon.png)

With this task, you can swap two deployment slots of an Azure Web App using an Azure Resource Manager Service Endpoint.

## Requirements

You should have [Setup an Azure Resource Manager Endpoint](https://github.com/geeklearningio/gl-vsts-tasks-azure/wiki/How-to-Setup-an-Azure-Resource-Manager-Endpoint) to use this task.

## Add the task to your Build or Release Definition

![Add-Tasks](https://github.com/geeklearningio/gl-vsts-tasks-azure/blob/master/Extension/Screenshots/Add-Tasks.png)

You will find the task in the "Deploy" category.

## Configuration

![Configure-SwapSlots](https://github.com/geeklearningio/gl-vsts-tasks-azure/blob/master/Extension/Screenshots/Configure-SwapSlots.png)

### General

* **Azure RM Subscription** - Specifies the Azure Resource Manager Service Endpoint to use.
* **Web App Name** - The Azure Web App name to target; you could pick up a value from your existing Web Apps, or enter a name (usefull when working with variables).
* **Source Slot** - The source slot to swap
* **Destination Slot** - The destination slot

### Output

* **Destination Slot Url** - (Optionnal) If provided, set a variable with this name and the destination slot url as value. The variable can be used as `$(variableName)` to refer to the hosted url of Web App in subsequent tasks like in the PowerShell on Target Machines task.
