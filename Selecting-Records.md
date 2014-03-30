The following demonstrates selecting some records from Dynamics Crm.

It assumes you have added the [NuGet package](https://www.nuget.org/packages/CrmAdo/) to your project, and set the "CrmOrganisation" connection string in your app / web config file.

```csharp
            var dbprovider = DbProviderFactories.GetFactory(CrmDbProviderFactory.Invariant);
            var connectionString = ConfigurationManager.ConnectionStrings["CrmOrganisation"];
            using (var conn = dbprovider.CreateConnection())
            {
                conn.ConnectionString = connectionString.ConnectionString;
                conn.Open();
                var command = conn.CreateCommand();
                command.CommandText = "Select C.contactid, C.firstname, C.lastname, A.line1 From contact C LEFT JOIN customeraddress A on C.contactid = A.parentid";
              
                using (var reader = command.ExecuteReader())
                {
                    int resultCount = 0;
                    foreach (var result in reader)
                    {
                        resultCount++;
                        var contactId = (Guid)reader["contactid"];
                        var firstName = (string)reader["firstname"];
                        var lastName = reader.GetString(2);
                        Console.WriteLine("{0} {1} {2}", contactId, firstName, lastName);
                    }
                    Console.WriteLine("There were " + resultCount + " results..");
                }
            }
```

Supported SQL

