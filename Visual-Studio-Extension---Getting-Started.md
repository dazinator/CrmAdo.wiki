The visual studio extension for CrmAdo has various features to make your life working with Dynamics CRM a little bit more productive.

# Features

## Server Explorer

You can add a connection to a CRM 2011 or 2013 instance via Server Explorer. 

1. Go to Server Explorer --> Add a new Database Connection.
2. For the "Data Source", select the "CrmAdo" provider from the list of ADO.NET data providers. 
3. Enter in your CRM connection details. (The quickest / easiest way to do this is to paste a valid Crm Connection string into the "connection string" field as this will populate everything else)

![](https://github.com/dazinator/CrmAdo/blob/master/src/Images/crmadoconnect.PNG)

_For examples of CRM connection strings see: [Simplified connection to Microsoft Dynamics CRM](http://msdn.microsoft.com/en-gb/library/gg695810.aspx )_

4. Once connected, you can browse all the entities and attributes:

![](https://github.com/dazinator/CrmAdo/blob/master/src/Images/ServerExplorerEntitiesAndAttributes.PNG)

5. You can also see the plugin assemblies:

![](https://github.com/dazinator/CrmAdo/blob/master/src/Images/ServerExplorerPlugins.PNG)
 
6. Clicking on an Entity / Attribute / Plugin node in server explorer will show you all of the related CRM metadata in the Properties window. For example selecting the "annotation" entity will show:

![](https://github.com/dazinator/CrmAdo/blob/master/src/Images/ServerExplorerProperties.PNG)

