# Enum: TxPriorResponseEnum 



URI: [TxPriorResponseEnum](TxPriorResponseEnum.md)

## Permissible Values

| Value | Meaning | Description |
| --- | --- | --- |
| Chemotherapy |  |  |
| Chemoradiotherapy |  |  |




## Slots

| Name | Description |
| ---  | --- |
| [tx_prior_response](tx_prior_response.md) |  |






## Identifier and Mapping Information







### Schema Source


* from schema: https://example.org/pcdc/schema






## LinkML Source

<details>
```yaml
name: TxPriorResponseEnum
from_schema: https://example.org/pcdc/schema
rank: 1000
permissible_values:
  Chemotherapy:
    text: Chemotherapy
    description: ''
    meaning: ''
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.SubjectResponse.tx_prior_response.Chemotherapy
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '33020001'
    comments:
    - ''
  Chemoradiotherapy:
    text: Chemoradiotherapy
    description: ''
    meaning: ''
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.SubjectResponse.tx_prior_response.Chemoradiotherapy
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '33020002'
    comments:
    - ''

```
</details>
