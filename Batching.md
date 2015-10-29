You can execute a batch of CRM operations in a single roundtrip with CRM.
Just seperate your SQL statements with a semicolon.

The following code demonstrates this (pulled from a unit test):

```csharp

            Guid id = Guid.Parse("9bf20a16-6034-48e2-80b4-8349bb80c3e2");

            string insertSql = string.Format("INSERT INTO contact (contactid, firstname, lastname) VALUES ('{0}','billy','bob');", id);
            string insertSqlWithOutputClause = "INSERT INTO contact (firstname, lastname) OUTPUT INSERTED.contactid VALUES ('bat','man');";
            string updateSql = string.Format("UPDATE contact SET firstname = 'john', lastname = 'doe' WHERE contactid = '{0}';", id);
            string updateSqlWithOutputClause = string.Format("UPDATE contact SET firstname = 'johny', lastname = 'doe' OUTPUT INSERTED.modifiedon WHERE contactid = '{0}';", id);
            string deleteSql = string.Format("DELETE FROM contact WHERE contactid = '{0}';", id);
            string selectSql = "SELECT TOP 10 firstname, lastname FROM contact ORDER BY lastname ASC;";

            var sql = insertSql + insertSqlWithOutputClause + updateSql + updateSqlWithOutputClause + deleteSql + selectSql;

            var connectionString = ConfigurationManager.ConnectionStrings["CrmOrganisation"];
            using (var conn = new CrmDbConnection(connectionString.ConnectionString))
            {
                var cmd = conn.CreateCommand();
                cmd.CommandText = sql;

                conn.Open();

                // Act
                var reader = cmd.ExecuteReader();

                // Should have one row containing inserted record id.             
                Assert.That(reader.HasRows);
                Assert.That(reader.FieldCount == 1);

                while (reader.Read())
                {
                    // Assert.That(reader.GetDateTime(0), NUnit.Framework.Is.EqualTo(createdOnDate));
                    Assert.That(reader.GetGuid(0), NUnit.Framework.Is.EqualTo(id));
                }

                // Move to second result for insert plus output.
                reader.NextResult();

                // Should have one row containing inserted record id.               
                Assert.That(reader.HasRows);
                Assert.That(reader.FieldCount == 1);

                while (reader.Read())
                {
                    // Assert.That(reader.GetDateTime(0), NUnit.Framework.Is.EqualTo(createdOnDate));
                    // we didn't specify the id, so one should be generated for us.
                    Assert.That(reader.GetGuid(0), NUnit.Framework.Is.Not.Null);
                }

                // Move to third result for update.
                reader.NextResult();

                // Move to fourth result for update plus output.
                reader.NextResult();

                // Should have one row containing output clause values.               
                Assert.That(reader.HasRows);
                Assert.That(reader.FieldCount == 1);

                DateTime expectedOutputModifiedOnDate = DateTime.UtcNow;

                while (reader.Read())
                {
                    Assert.That(reader.GetDateTime(0), NUnit.Framework.Is.Not.Null);
                    //Assert.That(reader.GetGuid(0), NUnit.Framework.Is.EqualTo(id));
                }

                // Move to fifth result for delete.
                reader.NextResult();

                // no result set..

                // Move to sixth result for retrieve multiple.
                reader.NextResult();

                Assert.That(reader.HasRows);
                Assert.That(reader.FieldCount == 2);
                int recordCount = 0;
                while (reader.Read())
                {
                    recordCount++;
                    Console.WriteLine("{0} - {1}", reader.GetString(0), reader.GetString(1));
                    // Assert.That(reader.GetString(0), NUnit.Framework.Is.Not.Null);
                    //  Assert.That(reader.GetGuid(0), NUnit.Framework.Is.EqualTo(id));
                }

                Assert.That(recordCount == 10);

```
