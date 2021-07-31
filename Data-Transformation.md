# Components

## Table Metadata

| Property | Data Type | Output |
| - | - | - |
| ActivityTypeMask | Integer | Original |
| AutoCreateAccessTeams | Boolean | Original |
| AutoRouteToOwnerQueue | Boolean | Original |
| CanBeInCustomEntityAssociation | BooleanManagedProperty | [BooleanManagedProperty Transformation](#booleanmanagedproperty) |
| CanBeInManyToMany | BooleanManagedProperty | [BooleanManagedProperty Transformation](#booleanmanagedproperty) |
| CanBePrimaryEntityInRelationship | BooleanManagedProperty | [BooleanManagedProperty Transformation](#booleanmanagedproperty) |
| CanBeRelatedEntityInRelationship | BooleanManagedProperty | [BooleanManagedProperty Transformation](#booleanmanagedproperty) |
| CanChangeHierarchicalRelationship | BooleanManagedProperty | [BooleanManagedProperty Transformation](#booleanmanagedproperty) |
| CanChangeTrackingBeEnabled | BooleanManagedProperty | [BooleanManagedProperty Transformation](#booleanmanagedproperty) |
| CanCreateAttributes | BooleanManagedProperty | [BooleanManagedProperty Transformation](#booleanmanagedproperty) |
| CanCreateCharts | BooleanManagedProperty | [BooleanManagedProperty Transformation](#booleanmanagedproperty) |
| CanCreateForms | BooleanManagedProperty | [BooleanManagedProperty Transformation](#booleanmanagedproperty) |
| CanCreateViews | BooleanManagedProperty | [BooleanManagedProperty Transformation](#booleanmanagedproperty) |
| CanEnableSyncToExternalSearchIndex | BooleanManagedProperty | [BooleanManagedProperty Transformation](#booleanmanagedproperty) |
| CanModifyAdditionalSettings | BooleanManagedProperty | [BooleanManagedProperty Transformation](#booleanmanagedproperty) |
| CanTriggerWorkflow | Boolean | Original |
| ChangeTrackingEnabled | Boolean | Original |
| CollectionSchemaName | String | Original |
| DataProviderId | Guid | Original |
| DataSourceId | Guid | Original |
| DaysSinceRecordLastModified | Integer | Original |
| Description | Label | [Label Transformation](#label) |
| DisplayCollectionName | Label | [Label Transformation](#label) |
| DisplayName | Label | [Label Transformation](#label) |
| EnforceStateTransitions | Boolean | Original |
| EntityColor | String | Original |
| EntityHelpUrl | String | Original |
| EntityHelpUrlEnabled | Boolean | Original |
| EntitySetName | String | Original |
| ExternalCollectionName | String | Original |
| ExternalName | String | Original |
| HasActivities | Boolean | Original |
| HasFeedback | Boolean | Original |
| HasNotes | Boolean | Original |
| IconLargeName | String | Original |
| IconMediumName | String | Original |
| IconSmallName | String | Original |
| IconVectorName | String | Original |
| IntroducedVersion |  | Excluded |
| IsAIRUpdated | Boolean | Original |
| IsActivity | Boolean | Original |
| IsActivityParty | Boolean | Original |
| IsAuditEnabled | BooleanManagedProperty | [BooleanManagedProperty Transformation](#booleanmanagedproperty) |
| IsAvailableOffline | Boolean | Original |
| IsBPFEntity | Boolean | Original |
| IsBusinessProcessEnabled | Boolean | Original |
| IsChildEntity | Boolean | Original |
| IsConnectionsEnabled | BooleanManagedProperty | [BooleanManagedProperty Transformation](#booleanmanagedproperty) |
| IsCustomEntity | Boolean | Original |
| IsCustomizable | BooleanManagedProperty | [BooleanManagedProperty Transformation](#booleanmanagedproperty) |
| IsDocumentManagementEnabled | Boolean | Original |
| IsDocumentRecommendationsEnabled | Boolean | Original |
| IsDuplicateDetectionEnabled | BooleanManagedProperty | [BooleanManagedProperty Transformation](#booleanmanagedproperty) |
| IsEnabledForCharts | Boolean | Original |
| IsEnabledForExternalChannels | Boolean | Original |
| IsEnabledForTrace | Boolean | Original |
| IsImportable | Boolean | Original |
| IsInteractionCentricEnabled | Boolean | Original |
| IsIntersect | Boolean | Original |
| IsKnowledgeManagementEnabled | Boolean | Original |
| IsLogicalEntity | Boolean | Original |
| IsMSTeamsIntegrationEnabled | Boolean | Original |
| IsMailMergeEnabled | BooleanManagedProperty | [BooleanManagedProperty Transformation](#booleanmanagedproperty) |
| IsManaged | Boolean | Excluded |
| IsMappable | BooleanManagedProperty | [BooleanManagedProperty Transformation](#booleanmanagedproperty) |
| IsOfflineInMobileClient | BooleanManagedProperty | [BooleanManagedProperty Transformation](#booleanmanagedproperty) |
| IsOneNoteIntegrationEnabled | Boolean | Original |
| IsOptimisticConcurrencyEnabled | Boolean | Original |
| IsPrivate | Boolean | Original |
| IsQuickCreateEnabled | Boolean | Original |
| IsReadOnlyInMobileClient | BooleanManagedProperty | [BooleanManagedProperty Transformation](#booleanmanagedproperty) |
| IsReadingPaneEnabled | Boolean | Original |
| IsRenameable | BooleanManagedProperty | [BooleanManagedProperty Transformation](#booleanmanagedproperty) |
| IsSLAEnabled | Boolean | Original |
| IsSolutionAware | Boolean | Original |
| IsStateModelAware | Boolean | Original |
| IsValidForAdvancedFind | Boolean | Original |
| IsValidForQueue | BooleanManagedProperty | Original |
| IsVisibleInMobile | BooleanManagedProperty | [BooleanManagedProperty Transformation](#booleanmanagedproperty) |
| IsVisibleInMobileClient | BooleanManagedProperty | [BooleanManagedProperty Transformation](#booleanmanagedproperty) |
| LogicalCollectionName | String | Original |
| LogicalName | String | Original |
| MobileOfflineFilters | String | Original |
| ObjectTypeCode | Integer | Excluded |
| OwnershipType | Enum | Original |
| PrimaryIdAttribute | String | Original |
| PrimaryImageAttribute | String | Original |
| PrimaryNameAttribute | String | Original |
| RecurrenceBaseEntityLogicalName | String | Original |
| ReportViewName | String | Original |
| SchemaName | String | Original |
| SettingOf | String | Original |
| SyncToExternalSearchIndex | Boolean | Original |
| UsesBusinessDataLabelTable | Boolean | Original |

# Data Types

## BooleanManagedProperty

| Property | Data Type | Output |
| - | - | - |
| CanBeChanged | Boolean | Excluded |
| ManagedPropertyLogicalName | String | Original |
| Value | Boolean | Original |

## Label

| Property | Data Type | Output |
| - | - | - |
| LocalizedLabels | LocalizedLabel Collection | [LocalizedLabel](#localizedlabel) |
| UserLocalizedLabel | LocalizedLabel | [LocalizedLabel](#localizedlabel) |

## LocalizedLabel

| Property | Data Type | Output |
| - | - | - |
| HasChanged | Boolean | Original |
| Label | String | Original |
| LanguageCode | Integer | Original |
| MetadataId | Guid | Excluded |
