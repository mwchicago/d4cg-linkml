# Enum: GenomicSourceClassEnum 



URI: [GenomicSourceClassEnum](GenomicSourceClassEnum.md)

## Permissible Values

| Value | Meaning | Description |
| --- | --- | --- |
| Germline | ncit:C17666 | Any mutation that appears in the gametes and which will therefore be transmit... |
| Somatic | ncit:C18060 | Any mutation with an origin in cells that are not destined to become gametes |
| Unknown Genomic Origin |  | The unknown origins of the genes in a cell or organism |




## Slots

| Name | Description |
| ---  | --- |
| [genomic_source_class](genomic_source_class.md) |  |






## Identifier and Mapping Information







### Schema Source


* from schema: https://example.org/pcdc/schema






## LinkML Source

<details>
```yaml
name: GenomicSourceClassEnum
from_schema: https://example.org/pcdc/schema
rank: 1000
permissible_values:
  Germline:
    text: Germline
    description: Any mutation that appears in the gametes and which will therefore
      be transmitted to the progeny with some frequency.
    meaning: ncit:C17666
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.GeneticAnalysis.genomic_source_class.Germline
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '18011001'
    comments:
    - ''
  Somatic:
    text: Somatic
    description: Any mutation with an origin in cells that are not destined to become
      gametes. As a consequence, such mutations are not transmitted to progeny, though
      they will be transmitted during any mitosis within the individual. Somatic mutations
      may contribute to a broad variety of pathologies including cancer.
    meaning: ncit:C18060
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.GeneticAnalysis.genomic_source_class.Somatic
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '18011002'
    comments:
    - ''
  Unknown Genomic Origin:
    text: Unknown Genomic Origin
    description: The unknown origins of the genes in a cell or organism.
    meaning: ''
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.GeneticAnalysis.genomic_source_class.Unknown Genomic Origin
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '18011003'
    comments:
    - ''

```
</details>
