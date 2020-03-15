
* Select Azure monitor 
* Under Settings, select Diagnostic settings


**Diagnostic settings** are used to configure streaming export of platform logs and metrics for a resource to the destination of your choice. You may create up to five different diagnostic settings to send different logs and metrics to independent destinations. 

Each Azure resource requires its own diagnostic setting, which defines the following:
* Categories of logs and metric data sent to the destinations defined in the setting. The available categories will vary for different resource types.
* One or more destinations to send the logs. Current destinations include **Log Analytics workspace**, **Event Hubs**, and **Azure Storage**.

[Create diagnostic setting to collect platform logs and metrics in Azure](https://docs.microsoft.com/en-us/azure/azure-monitor/platform/diagnostic-settings)
