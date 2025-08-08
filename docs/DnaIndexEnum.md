# Enum: DnaIndexEnum 



URI: [DnaIndexEnum](DnaIndexEnum.md)

## Permissible Values

| Value | Meaning | Description |
| --- | --- | --- |
| Dna Index </= 1 (Hypodiploid, Diploid) |  |  |
| Dna Index >1 (Hyperdiploid) |  |  |
| Unknown | ncit:C17998 | Reported as unknown by the data contributor |
| Not Reported | ncit:C43234 | Not provided or available |




## Slots

| Name | Description |
| ---  | --- |
| [dna_index](dna_index.md) |  |






## Identifier and Mapping Information







### Schema Source


* from schema: https://example.org/pcdc/schema






## LinkML Source

<details>
```yaml
name: DnaIndexEnum
from_schema: https://example.org/pcdc/schema
rank: 1000
permissible_values:
  Dna Index </= 1 (Hypodiploid, Diploid):
    text: Dna Index </= 1 (Hypodiploid, Diploid)
    description: ''
    meaning: ''
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.GeneticAnalysis.dna_index.Dna Index </= 1 (Hypodiploid, Diploid)
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '18039001'
    comments:
    - ''
  Dna Index >1 (Hyperdiploid):
    text: Dna Index >1 (Hyperdiploid)
    description: ''
    meaning: ''
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.GeneticAnalysis.dna_index.Dna Index >1 (Hyperdiploid)
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '18039002'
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
          entity: pcdc.GeneticAnalysis.dna_index.Unknown
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '18039888'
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
          entity: pcdc.GeneticAnalysis.dna_index.Not Reported
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '18039999'
    comments:
    - ''

```
</details>
