# Enum: KaryotypeStatusEnum 



URI: [KaryotypeStatusEnum](KaryotypeStatusEnum.md)

## Permissible Values

| Value | Meaning | Description |
| --- | --- | --- |
| Normal | ncit:C173277 | The assessment of the karyotype is that it is normal |
| Abnormal | ncit:C168875 | Any abnormality in the number, length, centromere position, banding pattern o... |
| Complex | ncit:C97138 | Karyotype with at least three chromosomal aberrations |




## Slots

| Name | Description |
| ---  | --- |
| [karyotype_status](karyotype_status.md) |  |






## Identifier and Mapping Information







### Schema Source


* from schema: https://example.org/pcdc/schema






## LinkML Source

<details>
```yaml
name: KaryotypeStatusEnum
from_schema: https://example.org/pcdc/schema
rank: 1000
permissible_values:
  Normal:
    text: Normal
    description: The assessment of the karyotype is that it is normal.
    meaning: ncit:C173277
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.GeneticAnalysis.karyotype_status.Normal
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '18041001'
    comments:
    - ''
  Abnormal:
    text: Abnormal
    description: Any abnormality in the number, length, centromere position, banding
      pattern or differences between the sex chromosomes that is not representative
      of a normal set of chromosomes.
    meaning: ncit:C168875
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.GeneticAnalysis.karyotype_status.Abnormal
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '18041002'
    comments:
    - ''
  Complex:
    text: Complex
    description: Karyotype with at least three chromosomal aberrations.
    meaning: ncit:C97138
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.GeneticAnalysis.karyotype_status.Complex
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '18041003'
    comments:
    - ''

```
</details>
