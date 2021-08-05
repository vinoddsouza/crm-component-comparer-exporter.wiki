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

| Property | Data Type | Output |
| - | - | - |
| Description | Label | [Label](#label) |
| DisplayName | Label | [Label](#label) |
| ExternalTypeName | String | Original |
| IntroducedVersion | String | Excluded |
| IsCustomOptionSet | Boolean | Original |
| IsGlobal | Boolean | Original |
| IsManaged | Boolean | Excluded |
| IsCustomizable | BooleanManagedProperty | [BooleanManagedProperty](#booleanmanagedproperty) |
| Name | String | Original |
| OptionSetType | Enum | Original |
| Options | Option Collection | [Option](#option) |
| ParentOptionSetName | String | Original |

## Option

| Property | Data Type | Output |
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

## BooleanOptionSet

| Property | Data Type | Output |
| - | - | - |
| TrueOption | Option | [Option](#option) |
| FalseOption | Option | [Option](#option) |


## OneToManyRelationship

| Property | Data Type | Output |
| - | - | - |
| AssociatedMenuConfiguration | AssociatedMenuConfiguration | [AssociatedMenuConfiguration](#associatedmenuconfiguration) |
| CascadeConfiguration | CascadeConfiguration | [CascadeConfiguration](#cascadeconfiguration) |
| EntityKey | String | Original |
| HasChanged | Boolean | Original |
| IntroducedVersion |  | Excluded |
| IsCustomizable | BooleanManagedProperty | [BooleanManagedProperty](#booleanmanagedproperty) |
| IsCustomRelationship | Boolean | Original |
| IsHierarchical | Boolean | Original |
| IsManaged |  | Excluded |
| IsValidForAdvancedFind | Boolean | Original |
| MetadataId | Guid | Excluded |
| ReferencedAttribute | String | Original |
| ReferencedEntity | String | Original |
| ReferencedEntityNavigationPropertyName | String | Original |
| ReferencingEntityNavigationPropertyName | String | Original |
| ReferencingAttribute | String | Original |
| ReferencingEntity | String | Original |
| RelationshipAttributes | RelationshipAttribute Collection | Original |
| RelationshipBehavior | Integer | Original |
| RelationshipType | Enum | Original |
| SchemaName | String | Original |
| SecurityTypes | Enum | Original |

## OneToManyRelationship

| Property | Data Type | Output |
| - | - | - |
| Entity1AssociatedMenuConfiguration | AssociatedMenuConfiguration | [AssociatedMenuConfiguration](#associatedmenuconfiguration) |
| Entity1IntersectAttribute | String | Original |
| Entity1LogicalName | String | Original |
| Entity1NavigationPropertyName | String | Original |
| Entity2AssociatedMenuConfiguration | AssociatedMenuConfiguration | [AssociatedMenuConfiguration](#associatedmenuconfiguration) |
| Entity2IntersectAttribute | String | Original |
| Entity2LogicalName | String | Original |
| Entity2NavigationPropertyName | String | Original |
| HasChanged | Boolean | Original |
| IntersectEntityName | String | Original |
| IntroducedVersion | String | Excluded |
| IsCustomizable | BooleanManagedProperty | [BooleanManagedProperty](#booleanmanagedproperty) |
| IsCustomRelationship | Boolean | Original |
| IsManaged | Boolean | Excluded |
| IsValidForAdvancedFind | Boolean | Original |
| MetadataId | Guid | Excluded |
| RelationshipType | Enum | Original |
| SchemaName | String | Original |
| SecurityTypes | Enum | Original |

## Attribute

| Property | Data Type | Output |
| - | - | - |
| AttributeOf | String | Original |
| AttributeType | Enum | Original |
| AttributeTypeName | AttributeTypeDisplayName | Original |
| AutoNumberFormat | String | Empty string transform to `null` otherwise Original value |
| CanBeSecuredForCreate | Boolean | Original |
| CanBeSecuredForRead | Boolean | Original |
| CanBeSecuredForUpdate | Boolean | Original |
| CanModifyAdditionalSettings | BooleanManagedProperty | [BooleanManagedProperty](#booleanmanagedproperty) |
| ColumnNumber | Integer | Excluded |
| CreatedOn | DateTime | Excluded |
| DeprecatedVersion | String | Original |
| Description | Label | [Label](#label) |
| DisplayName | Label | [Label](#label) |
| EntityLogicalName | String | Original |
| ExternalName | String | Original |
| HasChanged | Boolean | Original |
| InheritsFrom | String | Original |
| IntroducedVersion | String | Excluded |
| IsAuditEnabled | BooleanManagedProperty | [BooleanManagedProperty](#booleanmanagedproperty) |
| IsCustomAttribute | Boolean | Original |
| IsCustomizable | BooleanManagedProperty | [BooleanManagedProperty](#booleanmanagedproperty) |
| IsDataSourceSecret | Boolean | Original |
| IsFilterable |  | Original |
| IsGlobalFilterEnabled | BooleanManagedProperty | [BooleanManagedProperty](#booleanmanagedproperty) |
| IsLogical | Boolean | Original |
| IsManaged | Boolean | Excluded |
| IsPrimaryId | Boolean | Original |
| IsPrimaryName | Boolean | Original |
| IsRenameable | BooleanManagedProperty | [BooleanManagedProperty](#booleanmanagedproperty) |
| IsRequiredForForm | Boolean | Original |
| IsRetrievable | Boolean | Excluded |
| IsSearchable | Boolean | Excluded |
| IsSecured | Boolean | Original |
| IsSortableEnabled | BooleanManagedProperty | [BooleanManagedProperty](#booleanmanagedproperty) |
| IsValidForAdvancedFind | BooleanManagedProperty | [BooleanManagedProperty](#booleanmanagedproperty) |
| IsValidForCreate | Boolean | Original |
| IsValidForForm | Boolean | Original |
| IsValidForGrid | Boolean | Original |
| IsValidForRead | Boolean | Original |
| IsValidForUpdate | Boolean | Original |
| IsValidODataAttribute | Boolean | Original |
| LinkedAttributeId | Guid | Original |
| LogicalName | String | Original |
| MetadataId | Guid | Excluded |
| ModifiedOn | DateTime | Excluded |
| RequiredLevel | AttributeRequiredLevelManagedProperty | Original |
| SchemaName | String | Original |
| SourceType | Integer | Original |

## BigIntAttribute

Extends from [Attribute](#attribute)

| Property | Data Type | Output |
| - | - | - |
| MaxValue | Integer | Original |
| MinValue | Integer | Original |

## BooleanAttribute

Extends from [Attribute](#attribute)

| Property | Data Type | Output |
| - | - | - |
| DefaultValue | Boolean | Original |
| FormulaDefinition | String | Original |
| SourceTypeMask | Integer | Original |
| OptionSet | BooleanOptionSet  | [BooleanOptionSet](#booleanoptionset) |

## DateTimeAttribute

Extends from [Attribute](#attribute)

| Property | Data Type | Output |
| - | - | - |
| Format | Enum | Original |
| ImeMode | Enum | Original |
| SourceTypeMask | Integer | Original |
| FormulaDefinition | String | Original |
| DateTimeBehavior | DateTimeBehavior | Original |
| CanChangeDateTimeBehavior | BooleanManagedProperty | [BooleanManagedProperty](#booleanmanagedproperty) |

## DecimalAttribute

Extends from [Attribute](#attribute)

| Property | Data Type | Output |
| - | - | - |
| MaxValue | Integer | Original |
| MinValue | Integer | Original |
| Precision | Integer | Original |
| ImeMode | Enum | Original |
| FormulaDefinition | String | Original |
| SourceTypeMask | Integer | Original |

## DoubleAttribute

Extends from [Attribute](#attribute)

| Property | Data Type | Output |
| - | - | - |
| ImeMode | Enum | Original |
| MaxValue | Integer | Original |
| MinValue | Integer | Original |
| Precision | Integer | Original |

# EntityNameAttribute

Extends from [EnumAttribute](#enumattribute)

| Property | Data Type | Output |
| - | - | - |
| IsEntityReferenceStored | Boolean | Original |

# EnumAttribute

Extends from [Attribute](#attribute)

| Property | Data Type | Output |
| - | - | - |
| DefaultFormValue | Integer | Orignal |
| OptionSet | OptionSet |  source.OptionSet?.GetMetadataObject(includeAllProperty);

> `Options`, `ParentOptionSetName`, `Description`, `DisplayName`, `IsCustomOptionSet`, `IsCustomizable`, `ExternalTypeName`, `OptionSetType`, `HasChanged` properties in OptionSet excluded if OptionSet is global.

## FileAttribute

Extends from [Attribute](#attribute)

| Property | Data Type | Output |
| - | - | - |
| MaxSizeInKB | Integer | Original |

## ImageAttribute

Extends from [Attribute](#attribute)

| Property | Data Type | Output |
| - | - | - |
| IsPrimaryImage | Boolean | Original |
| MaxHeight | Integer | Original |
| MaxWidth | Integer | Original |
| MaxSizeInKB | Integer | Original |
| CanStoreFullImage | Boolean | Original |

## LookupAttribute

Extends from [Attribute](#attribute)

| Property | Data Type | Output |
| - | - | - |
| Targets | String Collection | Original |
| Format | Enum | Original |

## ManagedPropertyAttribute

Extends from [Attribute](#attribute)

| Property | Data Type | Output |
| - | - | - |
| ManagedPropertyLogicalName | String | Original |
| ParentComponentType | Integer | Original |
| ParentAttributeName | String | Original |
| ValueAttributeTypeCode | Enum | Original |

## MoneyAttribute

Extends from [Attribute](#attribute)

| Property | Data Type | Output |
| - | - | - |
| ImeMode | Enum | Original |
| MaxValue | Decimal | Original |
| MinValue | Decimal | Original |
| Precision | Integer | Original |
| PrecisionSource | Integer | Original |
| CalculationOf | String | Original |
| FormulaDefinition | String | Original |
| SourceTypeMask | Integer | Original |
| IsBaseCurrency | Boolean | Original |

## MultiSelectPicklistAttribute

Extends from [EnumAttribute](#enumattribute)

| Property | Data Type | Output |
| - | - | - |
| FormulaDefinition | String | Original |
| SourceTypeMask | Integer | Original |
| ParentPicklistLogicalName | String | Original |
| ChildPicklistLogicalNames | String Collection | Original |

## StateAttribute

Extends from [EnumAttribute](#enumattribute)

## StatusAttribute

Extends from [EnumAttribute](#enumattribute)

## StringAttribute

| Property | Data Type | Output |
| - | - | - |
| DatabaseLength | Integer | Original |
| Format | Enum | Original |
| FormatName | StringFormatName | Original |
| FormulaDefinition | String | Original |
| ImeMode | Enum | Original |
| IsLocalizable | Boolean | Original |
| MaxLength | Integer | Original |
| SourceTypeMask | Integer | Original |
| YomiOf | String | Original |

## SystemForm

| Property | Data Type | Output |
| - | - | - |
| CanBeDeleted | BooleanManagedProperty | [BooleanManagedProperty](#booleanmanagedproperty) |
| ComponentState | OptionSetValue | Original |
| Description | String | Original |
| FormActivationState | OptionSetValue | Original |
| FormIdUnique | Guid | Excluded |
| FormPresentation | OptionSetValue | Original |
| Id | Guid | Original |
| IntroducedVersion | String | Excluded |
| IsDesktOpenabled | Boolean | Original |
| IsAirMerged | Boolean | Original |
| IsCustomizable | BooleanManagedProperty | [BooleanManagedProperty](#booleanmanagedproperty) |
| IsDefault | Boolean | Original |
| IsManaged | Boolean | Excluded |
| IsTabletEnabled | Boolean | Original |
| Name | String | Original |
| ObjectTypeCode | String | Original |
| Organizationid | EntityReference | Excluded |
| PublishedOn | DateTime | Excluded |
| SolutionId | Guid | Excluded |
| Type | OptionSetValue | Original |
| UniqueName | String | Original |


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

## AssociatedMenuConfiguration
| Property | Data Type | Output |
| - | - | - |
| AvailableOffline | Boolean | Original |
| Behavior | AssociatedMenuBehavior | Original |
| Group | AssociatedMenuGroup | Original |
| Icon | String | Original |
| IsCustomizable | Boolean | Original |
| Label | Label | [Label](#label) |
| MenuId | String | Original |
| Order | Integer | Original |
| QueryApi | String | Original |
| ViewId | Guid | Original |

## CascadeConfiguration
| Property | Data Type | Output |
| - | - | - |
| Assign | Enum | Original |
| Delete | Enum | Original |
| Merge | Enum | Original |
| Reparent | Enum | Original |
| Share | Enum | Original |
| Unshare | Enum | Original |
| RollupView | Enum | Original |


## General property excluded

- IntroducedVersion
- IsManaged
- ObjectTypeCode
- MetadataId
- CreatedOn
- CreatedBy
- ModifiedOn
- ModifiedBy
- Organizationid
- SolutionId
- PublishedOn

## Component specific property excluded

- ColumnNumber (Attribute)
- IsRetrievable
- IsSearchable
- FormIdUnique (SystemForm)
- AppModuleIdUnique (AppModule)
- Id
- PublisherId
- PrivilegeRowId (Privilege)
- IsCustom (SavedQuery)
- IsCustomizable
- SavedQueryIdUnique
- EventHandler (SdkMessageProcessingStep)
- PluginTypeId
- SdkMessageFilterId
- SdkMessageProcessingStepIdUnique
- BusinessUnitId (SecurityRole)
- ParentRoleId
- ParentRootRoleId
- RoleIdUnique
- Id (SiteMap)
- SiteMapIdUnique
- IsHidden (Webresource)
- WebResourceidUnique
- ActiveWorkflowId (Workflow)
- EntityImageId
- EntityImageTimestamp
- EntityImageUrl
- Id
- OwnerId
- OwningBusinessUnit
- OwningUser
- WorkflowIdUnique


**RibbonXML**

- Transformation for sorted element


**ModelDrivenAppDescriptor**

- Sorted element
- Id of entity replaced with name
- Id of sitemap replaced with name
- SolutionId excluded
- PublishedOn excluded
- AppId excluded

**ModelDrivenAppConfigXml**

- Transformation for sorted element

**SiteMapXml**

- Transformation for sorted element

**FormXml**

- Id excluded from section, row and cell
- Replace role id by role name in display condition

