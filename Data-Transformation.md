# Components

## Table Metadata

| Property | Data Type | Output |
| - | - | - |
| ActivityTypeMask | Integer | Original |
| AutoCreateAccessTeams | Boolean | Original |
| AutoRouteToOwnerQueue | Boolean | Original |
| CanBeInCustomEntityAssociation | BooleanManagedProperty | [BooleanManagedProperty](#booleanmanagedproperty) |
| CanBeInManyToMany | BooleanManagedProperty | [BooleanManagedProperty](#booleanmanagedproperty) |
| CanBePrimaryEntityInRelationship | BooleanManagedProperty | [BooleanManagedProperty](#booleanmanagedproperty) |
| CanBeRelatedEntityInRelationship | BooleanManagedProperty | [BooleanManagedProperty](#booleanmanagedproperty) |
| CanChangeHierarchicalRelationship | BooleanManagedProperty | [BooleanManagedProperty](#booleanmanagedproperty) |
| CanChangeTrackingBeEnabled | BooleanManagedProperty | [BooleanManagedProperty](#booleanmanagedproperty) |
| CanCreateAttributes | BooleanManagedProperty | [BooleanManagedProperty](#booleanmanagedproperty) |
| CanCreateCharts | BooleanManagedProperty | [BooleanManagedProperty](#booleanmanagedproperty) |
| CanCreateForms | BooleanManagedProperty | [BooleanManagedProperty](#booleanmanagedproperty) |
| CanCreateViews | BooleanManagedProperty | [BooleanManagedProperty](#booleanmanagedproperty) |
| CanEnableSyncToExternalSearchIndex | BooleanManagedProperty | [BooleanManagedProperty](#booleanmanagedproperty) |
| CanModifyAdditionalSettings | BooleanManagedProperty | [BooleanManagedProperty](#booleanmanagedproperty) |
| CanTriggerWorkflow | Boolean | Original |
| ChangeTrackingEnabled | Boolean | Original |
| CollectionSchemaName | String | Original |
| DataProviderId | Guid | Original |
| DataSourceId | Guid | Original |
| DaysSinceRecordLastModified | Integer | Original |
| Description | Label | [Label](#label) |
| DisplayCollectionName | Label | [Label](#label) |
| DisplayName | Label | [Label](#label) |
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
| IsAuditEnabled | BooleanManagedProperty | [BooleanManagedProperty](#booleanmanagedproperty) |
| IsAvailableOffline | Boolean | Original |
| IsBPFEntity | Boolean | Original |
| IsBusinessProcessEnabled | Boolean | Original |
| IsChildEntity | Boolean | Original |
| IsConnectionsEnabled | BooleanManagedProperty | [BooleanManagedProperty](#booleanmanagedproperty) |
| IsCustomEntity | Boolean | Original |
| IsCustomizable | BooleanManagedProperty | [BooleanManagedProperty](#booleanmanagedproperty) |
| IsDocumentManagementEnabled | Boolean | Original |
| IsDocumentRecommendationsEnabled | Boolean | Original |
| IsDuplicateDetectionEnabled | BooleanManagedProperty | [BooleanManagedProperty](#booleanmanagedproperty) |
| IsEnabledForCharts | Boolean | Original |
| IsEnabledForExternalChannels | Boolean | Original |
| IsEnabledForTrace | Boolean | Original |
| IsImportable | Boolean | Original |
| IsInteractionCentricEnabled | Boolean | Original |
| IsIntersect | Boolean | Original |
| IsKnowledgeManagementEnabled | Boolean | Original |
| IsLogicalEntity | Boolean | Original |
| IsMSTeamsIntegrationEnabled | Boolean | Original |
| IsMailMergeEnabled | BooleanManagedProperty | [BooleanManagedProperty](#booleanmanagedproperty) |
| IsManaged | Boolean | Excluded |
| IsMappable | BooleanManagedProperty | [BooleanManagedProperty](#booleanmanagedproperty) |
| IsOfflineInMobileClient | BooleanManagedProperty | [BooleanManagedProperty](#booleanmanagedproperty) |
| IsOneNoteIntegrationEnabled | Boolean | Original |
| IsOptimisticConcurrencyEnabled | Boolean | Original |
| IsPrivate | Boolean | Original |
| IsQuickCreateEnabled | Boolean | Original |
| IsReadOnlyInMobileClient | BooleanManagedProperty | [BooleanManagedProperty](#booleanmanagedproperty) |
| IsReadingPaneEnabled | Boolean | Original |
| IsRenameable | BooleanManagedProperty | [BooleanManagedProperty](#booleanmanagedproperty) |
| IsSLAEnabled | Boolean | Original |
| IsSolutionAware | Boolean | Original |
| IsStateModelAware | Boolean | Original |
| IsValidForAdvancedFind | Boolean | Original |
| IsValidForQueue | BooleanManagedProperty | Original |
| IsVisibleInMobile | BooleanManagedProperty | [BooleanManagedProperty](#booleanmanagedproperty) |
| IsVisibleInMobileClient | BooleanManagedProperty | [BooleanManagedProperty](#booleanmanagedproperty) |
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

## OptionSet

| Property | Data Type | Transformation Mode |
| - | - | - |
| Description | Label | [Label](#label) |
| DisplayName | Label | [Label](#label) |
| ExternalTypeName | String | Original |
| IntroducedVersion | String | Original |
| IsCustomOptionSet | Boolean | Original |
| IsGlobal | Boolean | Original |
| IsManaged | Boolean | Original |
| IsCustomizable | BooleanManagedProperty | [BooleanManagedProperty](#booleanmanagedproperty) |
| Name | String | Original |
| OptionSetType | Enum | Original |
| IntroducedVersionSpecified | Boolean | Excluded |
| IsManagedSpecified | Boolean | Excluded |
| Options | Option Collection | [Option](#option) |
| ParentOptionSetName | String | Original |

## Option

| Property | Data Type | Transformation Mode |
| - | - | - |
| Color | String | Original |
| Description | Label | [Label](#label) |
| ExternalValue | String | Original |
| HasChanged | Boolean | Original |
| IsManaged | Boolean | Original |
| Label | Label | [Label](#label) |
| MetadataId | Guid | Original |
| ParentValues | Integer Array | Original |
| Value | Integer | Original |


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
