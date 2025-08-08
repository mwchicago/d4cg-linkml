# Enum: ActivityTypeEnum 



URI: [ActivityTypeEnum](ActivityTypeEnum.md)

## Permissible Values

| Value | Meaning | Description |
| --- | --- | --- |
| authored | prov:Create | An activity that results in the generation of a new entity such as creating a... |
| updated | prov:Modify | An activity that changes an existing entity like editing or updating a data f... |
| transformed | prov:Transform | An activity that converts an entity into a new form or representation such as... |
| reviewed | prov:Review | An activity involving the evaluation or assessment of an entity like peer rev... |




## Slots

| Name | Description |
| ---  | --- |
| [activity_type](activity_type.md) | The kind of provenance activity being reported for this entity |






## Identifier and Mapping Information







### Schema Source


* from schema: https://example.org/pcdc/schema






## LinkML Source

<details>
```yaml
name: ActivityTypeEnum
from_schema: https://example.org/pcdc/schema
rank: 1000
permissible_values:
  authored:
    text: authored
    description: An activity that results in the generation of a new entity such as
      creating a new data element or schema component.
    meaning: prov:Create
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: ProvenanceEvent.ActivityTypeEnum.authored
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
  updated:
    text: updated
    description: An activity that changes an existing entity like editing or updating
      a data field or slot definition.
    meaning: prov:Modify
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: ProvenanceEvent.ActivityTypeEnum.updated
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
  transformed:
    text: transformed
    description: An activity that converts an entity into a new form or representation
      such as transforming data formats or restructuring schema elements.
    meaning: prov:Transform
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: ProvenanceEvent.ActivityTypeEnum.transformed
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
  reviewed:
    text: reviewed
    description: An activity involving the evaluation or assessment of an entity like
      peer review of schema design or validation of data content.
    meaning: prov:Review
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: ProvenanceEvent.ActivityTypeEnum.reviewed
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'

```
</details>
