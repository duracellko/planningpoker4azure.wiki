# How to install to Windows Azure

The Planning Poker is deployable as a cloud service on Microsoft Azure platform. The only requirement is that you have active subscription to Microsoft Azure services. Planning Poker uses 2 services of Microsoft Azure platform:

* At minimum 1 instance of [Cloud Service](http://azure.microsoft.com/en-us/documentation/services/cloud-services/) (web role)
* [Service Bus](http://azure.microsoft.com/en-us/documentation/services/service-bus/) for communication between web role instances

## How to create Service Bus

1. Open Microsoft Azure management portal at https://manage.windowsazure.com/.
2. Select **Service Bus** from list of services in left bar.
3. Click **Create** at bottom toolbar.
4. Enter unique name of the service and select region, where it will be created. The region should be same as region of the Planning Poker service. It is recommended to select region closest to the target audience.
5. Make sure that **Type** is set to **Messaging** and **Message Tier** is set to **Standard**.
6. Click OK.
7. When the Service Bus namespace is created, select it from the list and in the **Connection Information**
8. Make a note of **Connection String**. This will be needed when configuring cloud service.

![Create Service Bus](images/Azure-CreateServiceBus.png)

![Service Bus connection string](images/Azure-ServiceBusConnectionString.png)

## How to create cloud service

1. Open Microsoft Azure management portal at https://manage.windowsazure.com/.
2. Select **Cloud Services** from list of services in left bar.
3. Click **NEW** at bottom toolbar.
4. Select **Compute**, then **Cloud Service** and then Quick Create.
5. Enter name of the service. This will be also URL of the web site.
6. Select region, where the service will be hosted. It is recommended to select region closest to the target audience.
7. Click **Create Cloud Service**.

![Create Cloud Service](images/Azure-CreateCloudService.png)

## How to deploy Planning Poker to cloud service

When cloud service and service bus are created in Microsoft Azure, then deployment is done in following steps:

1. Download **PlanningPoker_Azure.zip** from the latest release.
2. Unzip the file.
3. Open file **ServiceConfiguration.Cloud.cscfg** in any text editor (Notepad or Visual Studio).
4. In **Instances** element specify count of instances of Planning Poker web role. Check price of instances in [Microsoft Azure price calculator](http://azure.microsoft.com/en-us/pricing/calculator/?scenario=cloud).
5. Change **Microsoft.ServiceBus.ConnectionString** to point to service bus you created. Connection string can be found as described in section How to create Service Bus.
6. If you use both production and staging deployments, then make sure that **Microsoft.ServiceBus.TopicPath** setting is unique for each deployment.
7. Save the file.
8. Open Microsoft Azure management portal at https://manage.windowsazure.com/.
9. Select **Cloud Services** from list of services in left bar.
10. Open Planning Poker service you created.
11. Click **New production deployment**.
12. Enter deployment name. For example: Planning Poker - _current date_
13. In **Package** field browse for **Duracellko.PlanningPoker.AzureService.cspkg** file.
14. In **Configuration** field browse for **ServiceConfiguration.Cloud.cscfg**.
15. Make sure **Start deployment** is checked.
16. Click OK and wait for uploading the package and creating the service.

![Deploy Cloud Service](images/Azure-DeployCloudService.png)

Now Planning Poker application is accessible at URL you specified, when creating the hosted service.