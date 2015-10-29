# Publisher Prefix.

Dynamics CRM has the concept of a "publisher prefix". This is a prefix that must be used when you name any new  entities or new attributes. 

If you try to create a new entity or add a new attribute in Crm then you need to name that entity or attribute using a valid publisher prefix, otherwise, crm won't let you!

The default publisher prefix is "new_", however you may wish to create your own publisher prefix. To do this you can use CrmAdo to Insert a new Publisher record.

```cs

var sql = @"INSERT INTO Publisher (UniqueName,FriendlyName,SupportingWebsiteUrl,CustomizationPrefix,EMailAddress,Description) VALUES ('crmado','crmado','http://dazinator.github.io/CrmAdo/','crmado','someemail@somedomain.com','crmado publisher');";           

 var connectionString = ConfigurationManager.ConnectionStrings["CrmOrganisation"];
            using (var conn = new CrmDbConnection(connectionString.ConnectionString))
            {
                conn.Open();

 // Create publiseher.
                var command = conn.CreateCommand();             
                command.CommandText = sql;     

                using (var reader = command.ExecuteReader())
                {
                    int resultCount = 0;
                    foreach (var result in reader)
                    {
                        resultCount++;
                        PublisherId = (Guid)reader["publisherid"];
                        Console.WriteLine(string.Format("Publisher created, id: {0}", PublisherId));
                    }
                }
}
```

# Create Entity.

The Sql to create a new custom Entity in CRM is:

```sql
CREATE TABLE new_MyEntity(new_MyEntityId UNIQUEIDENTIFIER PRIMARY KEY, new_MyEntityName VARCHAR
```

Note: 'new_' in the above example is the CRM publisher prefix. You can create your own publisher prefix in CRM by Inserting  a new Publisher record with your own prefix.

You must issue a CREATE TABLE statment with an ID column, and a NAME column - as all entities in CRM must be created with these 2 fields initially. Only after the entity has been created, can you alter it by adding in more columns. This can be done by using the ALTER statement.