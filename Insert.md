The following demonstrates Inserting a record into Dynamics CRM.

```csharp
            var sql = "INSERT INTO contact (contactid, firstname, lastname) Values('1558fd42-673e-4a5e-93fa-011032cdf268','Derren','Brown')"           
            var connectionString = ConfigurationManager.ConnectionStrings["CrmOrganisation"];
            using (var conn = new CrmDbConnection(connectionString.ConnectionString))
            {
                conn.Open();
                var command = conn.CreateCommand();

                Console.WriteLine("Executing command " + sql);
                command.CommandText = sql;
                //   command.CommandType = CommandType.Text;

                using (var reader = command.ExecuteReader())
                {
                    int resultCount = 0;
                    foreach (var result in reader)
                    {
                        resultCount++;
                        var contactId = (Guid)reader["contactid"];
                        Console.WriteLine(string.Format("{0}", contactId));
                    }
                    Console.WriteLine("There were " + resultCount + " results..");
                }
            }
```