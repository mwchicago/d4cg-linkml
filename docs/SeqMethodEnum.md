# Enum: SeqMethodEnum 



URI: [SeqMethodEnum](SeqMethodEnum.md)

## Permissible Values

| Value | Meaning | Description |
| --- | --- | --- |
| Relative | ncit:C45830 | Considered in comparison with something else; dependent on or interconnected ... |
| Absolute | ncit:C45829 | Complete and without restriction or qualification; something that does not de... |
| Unknown | ncit:C17998 | Reported as unknown by the data contributor |
| Not Reported | ncit:C43234 | Not provided or available |




## Slots

| Name | Description |
| ---  | --- |
| [seq_method](seq_method.md) |  |






## Identifier and Mapping Information







### Schema Source


* from schema: https://example.org/pcdc/schema






## LinkML Source

<details>
```yaml
name: SeqMethodEnum
from_schema: https://example.org/pcdc/schema
rank: 1000
permissible_values:
  Relative:
    text: Relative
    description: Considered in comparison with something else; dependent on or interconnected
      with something else; not absolute.
    meaning: ncit:C45830
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.LaboratoryTest.seq_method.Relative
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '17013001'
    comments:
    - ''
  Absolute:
    text: Absolute
    description: Complete and without restriction or qualification; something that
      does not depend on anything else; not relative.
    meaning: ncit:C45829
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.LaboratoryTest.seq_method.Absolute
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '17013002'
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
          entity: pcdc.LaboratoryTest.seq_method.Unknown
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '17013888'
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
          entity: pcdc.LaboratoryTest.seq_method.Not Reported
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '17013999'
    comments:
    - ''

```
</details>
