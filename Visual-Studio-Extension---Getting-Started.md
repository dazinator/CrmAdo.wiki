The visual studio extension for CrmAdo has various features to make your life working with Dynamics CRM a little bit more productive.

# Features

## Server Explorer

You can add a connection to a CRM 2011 or 2013 instance via Server Explorer. 

1. Go to Server Explorer --> Add a new Database Connection.
2. Select the "CrmAdo" provider from the list of ADO.NET data providers. 
3. Enter in your CRM connection string details. (The easiest way is to put a valid Crm Connection string in the "connection string" field - and then everything else will populate from that.)

![](https://github.com/dazinator/CrmAdo/blob/master/src/Images/crmadoconnect.PNG)

4. Once connected, you can browse all the entities and attributes:

![](https://github.com/dazinator/CrmAdo/blob/master/src/Images/ServerExplorerEntitiesAndAttributes.PNG)

5. You can also see the plugin assemblies:

![](https://github.com/dazinator/CrmAdo/blob/master/src/Images/ServerExplorerPlugins.PNG)
 
6. Clicking on an Entity / Attribute / Plugin node in server explorer will show you all of the related CRM metadata in the Properties window. For example selecting the "annotation" entity will show:

![](https://github.com/dazinator/CrmAdo/blob/master/src/Images/ServerExplorerProperties.PNG)

