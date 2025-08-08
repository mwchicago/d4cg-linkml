# Enum: RelationEnum 



URI: [RelationEnum](RelationEnum.md)

## Permissible Values

| Value | Meaning | Description |
| --- | --- | --- |
| Brother | ncit:C96570 | A male who shares with his sibling the genetic makeup inherited from one or b... |
| Daughter | ncit:C150887 | A female progeny with genetic makeup inherited from the parent |
| Father | ncit:C96572 | A male who contributes to the genetic makeup of his offspring through the fer... |
| Mother | ncit:C96580 | A female who contributes to the genetic makeup of her offspring from the fert... |
| Sister | ncit:C96586 | A female who shares with her sibling the genetic makeup inherited from one or... |
| Son | ncit:C150888 | A male progeny with genetic makeup inherited from the parent |
| Other | ncit:C17649 | Different than the one(s) previously specified or mentioned |
| Unknown | ncit:C17998 | Reported as unknown by the data contributor |




## Slots

| Name | Description |
| ---  | --- |
| [relation](relation.md) |  |






## Identifier and Mapping Information







### Schema Source


* from schema: https://example.org/pcdc/schema






## LinkML Source

<details>
```yaml
name: RelationEnum
from_schema: https://example.org/pcdc/schema
rank: 1000
permissible_values:
  Brother:
    text: Brother
    description: A male who shares with his sibling the genetic makeup inherited from
      one or both of their shared biological parents.
    meaning: ncit:C96570
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.FamilyMedicalHistory.relation.Brother
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '15004777'
    comments:
    - ''
  Daughter:
    text: Daughter
    description: A female progeny with genetic makeup inherited from the parent.
    meaning: ncit:C150887
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.FamilyMedicalHistory.relation.Daughter
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '15004777'
    comments:
    - ''
  Father:
    text: Father
    description: A male who contributes to the genetic makeup of his offspring through
      the fertilization of an ovum by his sperm.
    meaning: ncit:C96572
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.FamilyMedicalHistory.relation.Father
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '15004777'
    comments:
    - ''
  Mother:
    text: Mother
    description: A female who contributes to the genetic makeup of her offspring from
      the fertilization of her ovum.
    meaning: ncit:C96580
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.FamilyMedicalHistory.relation.Mother
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '15004777'
    comments:
    - ''
  Sister:
    text: Sister
    description: A female who shares with her sibling the genetic makeup inherited
      from one or both of their shared biological parents.
    meaning: ncit:C96586
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.FamilyMedicalHistory.relation.Sister
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '15004777'
    comments:
    - ''
  Son:
    text: Son
    description: A male progeny with genetic makeup inherited from the parent.
    meaning: ncit:C150888
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.FamilyMedicalHistory.relation.Son
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '15004777'
    comments:
    - ''
  Other:
    text: Other
    description: Different than the one(s) previously specified or mentioned.
    meaning: ncit:C17649
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.FamilyMedicalHistory.relation.Other
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '15004888'
    comments:
    - ''
  Unknown:
    text: Unknown
    description: Reported as unknown by the data contributor.
    meaning: ncit:C17998
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.FamilyMedicalHistory.relation.Unknown
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '15004888'
    comments:
    - ''

```
</details>
