* Navigate to the Azure portal by opening https://portal.azure.com.
* In the left-hand menu, select Subscriptions.
* Select the right subscription. In the Subscriptions overview blade, under Settings, select Usage + quotas. There, you can select a provider:
* Select Microsoft.Compute.
* You will see the amount of available availability sets for this subscription. If you want to increase this, select the Request Increase button on the right-hand side of the screen
* A new blade will open, where you can create a new support request for increasing the quota of an Azure resource.

__Quotas__  or __Microsoft Azure limits__ are limitations imposed on the amount of a single Azure resource such as vCPUs or the number of virtual machines.

__Quotas__ are generally defined per-subscription unless managed by Azure Resource Groups, in which case they are managed per-region.

__Quota__ increases beyond the default can easily be requested via a support request lodged through Azure so long as they are not already at the defined Maximum Limit, so long as the subscription is not a ‘Free Trial subscription’.

[Quotas and Quota Limits ](https://docs.microsoft.com/en-us/azure/azure-subscription-service-limits)

# Tagging 
Use tags to group billing data for supported services. For example, if you run several VMs for different teams, then you can use tags to categorize costs by cost center (HR, marketing, finance) or environment (production, pre-production, test).

[Everything you need to know about resource tagging in Azure](https://sharegate.com/blog/everything-you-need-to-know-about-resource-tagging-in-azure)