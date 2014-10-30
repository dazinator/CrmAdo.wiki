The visual studio extension for CrmAdo has various features to make your life working with Dynamics CRM a little bit more productive.

# Features

## Server Explorer

You can add a connection to a CRM 2011 or 2013 instance via Server Explorer. 

1. Go to Server Explorer --> Add a new Data Connection.
2. Select the "CrmAdo" provider as the Data Source.
3. Enter in your CRM connection details. 

![](https://github.com/dazinator/CrmAdo/blob/master/src/Images/crmadoconnect.PNG)

_The quickest / easiest way to enter the connection details is to paste a valid Crm Connection string into the "connection string" field as this will populate everything else. For examples of CRM connection strings see: [Simplified connection to Microsoft Dynamics CRM](http://msdn.microsoft.com/en-gb/library/gg695810.aspx )_

4. The new connection will then appear under Server Explorer's "Data Connections" node. You can then Expand it to see entities and attributes:

![](https://github.com/dazinator/CrmAdo/blob/master/src/Images/ServerExplorerEntitiesAndAttributes.PNG)

5. You can also see the plugin assemblies:

![](https://github.com/dazinator/CrmAdo/blob/master/src/Images/ServerExplorerPlugins.PNG)
 
6. Clicking on an Entity / Attribute / Plugin node in server explorer will show you all of the related CRM metadata in the Properties window. Hit F4 to bring up the properties window if it isn't already open. For example selecting the "annotation" entity will show:

![](https://github.com/dazinator/CrmAdo/blob/master/src/Images/ServerExplorerProperties.PNG)

## Feature Requests
If there are additional features would like to see, feel free to raise an issue.

