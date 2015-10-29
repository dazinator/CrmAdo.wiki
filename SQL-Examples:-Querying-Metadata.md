## Querying Entity Metadata

You can query metadata at the `Entity` level using SQL commands like the following:

```sql
SELECT e.MetadataId, e.HasChanged, e.ActivityTypeMask, e.Attributes, e.AutoRouteToOwnerQueue, e.CanBeInManyToMany, e.CanBePrimaryEntityInRelationship, 
e.CanBeRelatedEntityInRelationship, e.CanCreateAttributes, e.CanCreateCharts, e.CanCreateForms, e.CanCreateViews, e.CanModifyAdditionalSettings, e.CanTriggerWorkflow, 
e.Description, e.DisplayCollectionName, e.DisplayName, e.IconLargeName, e.IconMediumName, e.IconSmallName, e.IsActivity, e.IsActivityParty, e.IsAuditEnabled, 
e.IsAvailableOffline, e.IsChildEntity, e.IsConnectionsEnabled, e.IsCustomEntity, e.IsCustomizable, e.IsDocumentManagementEnabled, e.IsDuplicateDetectionEnabled, 
e.IsEnabledForCharts, e.IsImportable, e.IsIntersect, e.IsMailMergeEnabled, e.IsMailMergeEnabled, e.IsManaged, e.IsMappable, e.IsReadingPaneEnabled, e.IsRenameable, 
e.IsValidForAdvancedFind, e.IsValidForQueue, e.IsVisibleInMobile, e.LogicalName, e.IsCustomEntity, e.ManyToManyRelationships, e.ManyToOneRelationships, 
e.ObjectTypeCode, e.OneToManyRelationships, e.OwnershipType, e.PrimaryIdAttribute, e.PrimaryNameAttribute, e.Privileges, e.RecurrenceBaseEntityLogicalName, 
e.ReportViewName, e.SchemaName, e.RecurrenceBaseEntityLogicalName 
FROM EntityMetadata AS e
```

Obviously you can add a WHERE clause to this refine the query for particular entities only etc.

## Querying Attribute Metadata

To query metadata at the attribute level, you need to do an INNER JOIN to `AttributeMetadata`. The following query demonstrates selecting the logical attribute name for all attributes of the `contact` entity:

```sql
SELECT a.LogicalName FROM EntityMetadata AS e INNER JOIN AttributeMetadata a ON e.MetadataId = a.MetadataId WHERE e.LogicalName = 'contact'
```


## Querying Relationship Metadata

To query metadata about `One To Many`, or `Many to Many` relationships, you need to INNER JOIN to `onetomanyrelationshipmetadata` or `manytomanyrelationshipmetadata` respectively.

For example to select metadata for all one to many relationships for the `account` entity:

```sql

SELECT o.* FROM entitymetadata e INNER JOIN onetomanyrelationshipmetadata o ON e.MetadataId = o.MetadataId WHERE e.LogicalName = 'account'

```
