# Enum: BiologicalAnalyteEnum 



URI: [BiologicalAnalyteEnum](BiologicalAnalyteEnum.md)

## Permissible Values

| Value | Meaning | Description |
| --- | --- | --- |
| DNA | ncit:C449 | A long linear double-stranded polymer formed from nucleotides attached to a d... |
| RNA | ncit:C812 | Single-stranded long chain of nucleotides containing ribose |
| ctDNA | ncit:C113243 | The detection of cell-free, neoplasm-derived DNA in patient serum or plasma |
| cfDNA | ncit:C128274 | DNA that is found in blood plasma and is not associated with cells in the cir... |




## Slots

| Name | Description |
| ---  | --- |
| [biological_analyte](biological_analyte.md) |  |






## Identifier and Mapping Information







### Schema Source


* from schema: https://example.org/pcdc/schema






## LinkML Source

<details>
```yaml
name: BiologicalAnalyteEnum
from_schema: https://example.org/pcdc/schema
rank: 1000
permissible_values:
  DNA:
    text: DNA
    description: A long linear double-stranded polymer formed from nucleotides attached
      to a deoxyribose backbone and found in the nucleus of a cell; associated with
      the transmission of genetic information.
    meaning: ncit:C449
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.GeneticAnalysis.biological_analyte.DNA
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '18051001'
    comments:
    - ''
  RNA:
    text: RNA
    description: Single-stranded long chain of nucleotides containing ribose. It is
      the end product of DNA transcription by the enzyme RNA polymerase. It is essential
      in protein synthesis.
    meaning: ncit:C812
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.GeneticAnalysis.biological_analyte.RNA
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '18051002'
    comments:
    - ''
  ctDNA:
    text: ctDNA
    description: The detection of cell-free, neoplasm-derived DNA in patient serum
      or plasma.
    meaning: ncit:C113243
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.GeneticAnalysis.biological_analyte.ctDNA
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '18051003'
    comments:
    - ''
  cfDNA:
    text: cfDNA
    description: DNA that is found in blood plasma and is not associated with cells
      in the circulation.
    meaning: ncit:C128274
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.GeneticAnalysis.biological_analyte.cfDNA
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '18051004'
    comments:
    - ''

```
</details>
