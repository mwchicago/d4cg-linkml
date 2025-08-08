# Enum: AnnArborModEEnum 



URI: [AnnArborModEEnum](AnnArborModEEnum.md)

## Permissible Values

| Value | Meaning | Description |
| --- | --- | --- |
| Yes | ncit:C49488 | The affirmative response to a question |
| No | ncit:C49487 | The non-affirmative response to a question |
| Unknown | ncit:C17998 | Reported as unknown by the data contributor |
| Not Reported | ncit:C43234 | Not provided or available |




## Slots

| Name | Description |
| ---  | --- |
| [ann_arbor_mod_e](ann_arbor_mod_e.md) |  |






## Identifier and Mapping Information







### Schema Source


* from schema: https://example.org/pcdc/schema






## LinkML Source

<details>
```yaml
name: AnnArborModEEnum
from_schema: https://example.org/pcdc/schema
rank: 1000
permissible_values:
  'Yes':
    text: 'Yes'
    description: The affirmative response to a question.
    meaning: ncit:C49488
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.Staging.ann_arbor_mod_e.Yes
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '23006001'
    comments:
    - ''
  'No':
    text: 'No'
    description: The non-affirmative response to a question.
    meaning: ncit:C49487
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.Staging.ann_arbor_mod_e.No
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '23006002'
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
          entity: pcdc.Staging.ann_arbor_mod_e.Unknown
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '23006888'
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
          entity: pcdc.Staging.ann_arbor_mod_e.Not Reported
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '23006999'
    comments:
    - ''

```
</details>
