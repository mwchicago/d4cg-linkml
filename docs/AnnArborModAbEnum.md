# Enum: AnnArborModAbEnum 



URI: [AnnArborModAbEnum](AnnArborModAbEnum.md)

## Permissible Values

| Value | Meaning | Description |
| --- | --- | --- |
| Ann Arbor A Symptoms Indicator | ncit:C185483 | An indication of whether a record includes A-symptom data based on the Ann Ar... |
| Ann Arbor B Symptoms Indicator | ncit:C177585 | A indication of whether a record includes B-symptom data based on the Ann Arb... |
| Unknown | ncit:C17998 | Reported as unknown by the data contributor |
| Not Reported | ncit:C43234 | Not provided or available |




## Slots

| Name | Description |
| ---  | --- |
| [ann_arbor_mod_ab](ann_arbor_mod_ab.md) |  |






## Identifier and Mapping Information







### Schema Source


* from schema: https://example.org/pcdc/schema






## LinkML Source

<details>
```yaml
name: AnnArborModAbEnum
from_schema: https://example.org/pcdc/schema
rank: 1000
permissible_values:
  Ann Arbor A Symptoms Indicator:
    text: Ann Arbor A Symptoms Indicator
    description: An indication of whether a record includes A-symptom data based on
      the Ann Arbor lymphoma classification system guidelines.
    meaning: ncit:C185483
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.Staging.ann_arbor_mod_ab.Ann Arbor A Symptoms Indicator
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '23005001'
    comments:
    - ''
  Ann Arbor B Symptoms Indicator:
    text: Ann Arbor B Symptoms Indicator
    description: A indication of whether a record includes B-symptom data based on
      the Ann Arbor lymphoma classification system guidelines.
    meaning: ncit:C177585
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.Staging.ann_arbor_mod_ab.Ann Arbor B Symptoms Indicator
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '23005002'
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
          entity: pcdc.Staging.ann_arbor_mod_ab.Unknown
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '23005888'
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
          entity: pcdc.Staging.ann_arbor_mod_ab.Not Reported
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '23005999'
    comments:
    - ''

```
</details>
