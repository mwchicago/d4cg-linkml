# Enum: DonorRelationshipEnum 



URI: [DonorRelationshipEnum](DonorRelationshipEnum.md)

## Permissible Values

| Value | Meaning | Description |
| --- | --- | --- |
| Biological Parent | ncit:C166114 | The male who supplied the sperm or the female who supplied the egg which resu... |
| Biological Relative | ncit:C71384 | A person related by descent rather than by marriage or law |
| Biological Sibling | ncit:C100809 | A person's brother or sister with whom they share a genetic makeup inherited ... |
| Biologically Unrelated | ncit:C130053 | A person who is biologically unrelated to another individual |
| Unknown | ncit:C17998 | Reported as unknown by the data contributor |
| Not Reported | ncit:C43234 | Not provided or available |




## Slots

| Name | Description |
| ---  | --- |
| [donor_relationship](donor_relationship.md) |  |






## Identifier and Mapping Information







### Schema Source


* from schema: https://example.org/pcdc/schema






## LinkML Source

<details>
```yaml
name: DonorRelationshipEnum
from_schema: https://example.org/pcdc/schema
rank: 1000
permissible_values:
  Biological Parent:
    text: Biological Parent
    description: The male who supplied the sperm or the female who supplied the egg
      which resulted in one's conception.
    meaning: ncit:C166114
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.StemCellTransplant.donor_relationship.Biological Parent
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '30008777'
    comments:
    - ''
  Biological Relative:
    text: Biological Relative
    description: A person related by descent rather than by marriage or law.
    meaning: ncit:C71384
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.StemCellTransplant.donor_relationship.Biological Relative
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '30008777'
    comments:
    - ''
  Biological Sibling:
    text: Biological Sibling
    description: A person's brother or sister with whom they share a genetic makeup
      inherited from one or both of their shared biological parents.
    meaning: ncit:C100809
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.StemCellTransplant.donor_relationship.Biological Sibling
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '30008777'
    comments:
    - ''
  Biologically Unrelated:
    text: Biologically Unrelated
    description: A person who is biologically unrelated to another individual.
    meaning: ncit:C130053
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.StemCellTransplant.donor_relationship.Biologically Unrelated
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '30008777'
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
          entity: pcdc.StemCellTransplant.donor_relationship.Unknown
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '30008888'
    comments:
    - ''
  Not Reported:
    text: Not Reported
    description: Not provided or available.
    meaning: ncit:C43234
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.StemCellTransplant.donor_relationship.Not Reported
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '30008999'
    comments:
    - ''

```
</details>
