# Enum: AllelicStateEnum 



URI: [AllelicStateEnum](AllelicStateEnum.md)

## Permissible Values

| Value | Meaning | Description |
| --- | --- | --- |
| Heterozygous | ncit:C45825 | Having two different allelic forms of a gene, one inherited from each parent,... |
| Homozygous | ncit:C45826 | Having two identical allelic forms of a gene, one inherited from each parent,... |
| Compound Heterozygous | ncit:C198518 | Having two different allelic forms of a gene, one inherited from each parent,... |
| Hemizygous | ncit:C64346 | Having only one copy of a particular gene or genetic region |
| Mosaic | ncit:C88144 | An individual containing two or more populations of genetically different cel... |




## Slots

| Name | Description |
| ---  | --- |
| [allelic_state](allelic_state.md) |  |






## Identifier and Mapping Information







### Schema Source


* from schema: https://example.org/pcdc/schema






## LinkML Source

<details>
```yaml
name: AllelicStateEnum
from_schema: https://example.org/pcdc/schema
rank: 1000
permissible_values:
  Heterozygous:
    text: Heterozygous
    description: Having two different allelic forms of a gene, one inherited from
      each parent, on each of the two homologous chromosomes.
    meaning: ncit:C45825
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.GeneticAnalysis.allelic_state.Heterozygous
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '18031001'
    comments:
    - ''
  Homozygous:
    text: Homozygous
    description: Having two identical allelic forms of a gene, one inherited from
      each parent, on each of the two homologous chromosomes.
    meaning: ncit:C45826
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.GeneticAnalysis.allelic_state.Homozygous
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '18031002'
    comments:
    - ''
  Compound Heterozygous:
    text: Compound Heterozygous
    description: Having two different allelic forms of a gene, one inherited from
      each parent, where each allele harbors a different genetic variation or gene
      mutation.
    meaning: ncit:C198518
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.GeneticAnalysis.allelic_state.Compound Heterozygous
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '18031003'
    comments:
    - ''
  Hemizygous:
    text: Hemizygous
    description: Having only one copy of a particular gene or genetic region.
    meaning: ncit:C64346
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.GeneticAnalysis.allelic_state.Hemizygous
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '18031004'
    comments:
    - ''
  Mosaic:
    text: Mosaic
    description: An individual containing two or more populations of genetically different
      cells that arose from a single zygote.
    meaning: ncit:C88144
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.GeneticAnalysis.allelic_state.Mosaic
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '18031005'
    comments:
    - ''

```
</details>
