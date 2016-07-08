[IN PROGRESS]
# Required Services
In order to get the demo up and running, you will need to register for the following Azure services and copy the appropriate keys in the ShopAnalyticsPCL\Resources\Keys.resx file. You will also need to publish the ASP.NET application to the Azure App Service.
* Azure App Service
* DocumentDB
* Azure Notification Hub

# Step-by-step Instructions
If you follow the below guide, you should be able to get all of the necessary cloud services up and running for this demo in an hour or less. 

1. Register for an Azure account (if you do not have one already)
2. Create a new resource group for your Azure resources
3. Create an Azure App Service
4. Publish the ASP.NET application to your app service
5. Create a DocumentDB account and database
6. Create an Azure Notification Hub

## 1. Register for an Azure Account
If you do not already have an Azure account, head over to the [Azure page](https://azure.microsoft.com/en-us/) to get started. At the time of writing, you get $200 of free credits to use when you register (more than enough to have this sample run for several months). 

## 2. Create a new resource group
Once you have registered for you Azure account, head over to your [Azure portal](https://portal.azure.com/) and sign in to begin. For now, just click "Resource groups" on the left side, and then select "Add". You'll be able to give your resource group a name and a location. Pick a location that is geographically near you for best latency. For name, choose whatever you like (I used "ShopAnalyticDocs"). 

## 3. Create an Azure App Service
Before you create an Azure App Service, first head to the [Azure SDK downloads page](https://azure.microsoft.com/en-us/downloads/) and install the SDK for your version of Visual Studio (either 2015 of VS "15"). You will need this to easily publish the ASP.NET application to your App Service.

While that is installing, return to the Azure Portal. In your resource group, select "Add" and find "Web App" (Web App is another name for App Service). Click "Create" and give your "Web App" a name. Make sure you add it to your existing Resource Group that you just created. Finally, you will also need to create an App Service plan to host your App Service. Choose Create New and choose the option best suited for you (probably the cheapest one). 

It will take a minute or two to deploy the newly created web app to your app service. When it is done, return to your resource group and navigate to the fresh app service. You should see something like the below:
 ![Azure App Service URL](https://github.com/Microsoft/uwp-shop-analytics-sample/blob/master/Images/AppServiceURL.PNG)

Click to Copy the URL for the App Service, and in Visual Studio in the Keys.resx file, paste it as the value for the Resource with name "AzureWebAppUri". 

## 4. Publish the ASP.NET Application to your App Service
Back in Visual Studio, right click on the "EventApi" project and select "Publish". For "Select a publish target", choose "Microsoft Azure App Service". Sign in with the same credentials used for your Azure subscription. Navigate to your newly create App Service and select Publish. You can leave everything else as the defaults. 

A browse should launch with your new ASP.NET web application running!

You are going to have to publish once more (using these same steps) once you have all of the keys for the rest of the services added to the Keys.resx file, but the steps are the same and it should be fast now that the service is running.

## 5. Create a DocumentDB Account
[TODO]
## 6. Create an Azure NotificationHub   
[TODO]