# Enum: CopyNumberStatusEnum 



URI: [CopyNumberStatusEnum](CopyNumberStatusEnum.md)

## Permissible Values

| Value | Meaning | Description |
| --- | --- | --- |
| Amplification | ncit:C16605 | An increase in the number of copies of a gene |
| Copy Neutral Loss of Heterozygosity | ncit:C18016 | A genetic variation where gain, loss, or exchange of DNA results in monoallel... |
| Gain | ncit:C189957 | A finding indicating the detection of more than the normal number of copies o... |
| Loss | ncit:C189958 | A finding indicating the detection of less than the normal number of copies o... |
| No Gain/Loss/Amplification |  |  |
| Unknown | ncit:C17998 | Reported as unknown by the data contributor |




## Slots

| Name | Description |
| ---  | --- |
| [copy_number_status](copy_number_status.md) |  |






## Identifier and Mapping Information







### Schema Source


* from schema: https://example.org/pcdc/schema






## LinkML Source

<details>
```yaml
name: CopyNumberStatusEnum
from_schema: https://example.org/pcdc/schema
rank: 1000
permissible_values:
  Amplification:
    text: Amplification
    description: An increase in the number of copies of a gene. There may also be
      an increase in the RNA and protein made from that gene. Gene amplification is
      common in cancer cells, and some amplified genes may cause cancer cells to grow
      or become resistant to anticancer drugs. Genes may also be amplified in the
      laboratory for research purposes.
    meaning: ncit:C16605
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.GeneticAnalysis.copy_number_status.Amplification
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '18026777'
    comments:
    - ''
  Copy Neutral Loss of Heterozygosity:
    text: Copy Neutral Loss of Heterozygosity
    description: A genetic variation where gain, loss, or exchange of DNA results
      in monoallelic loss of function mutations in a diploid cell. In the context
      of tumor suppressor genes, where a single copy is sufficient for functionality,
      loss of function for the second allele is associated with tumorigenesis.
    meaning: ncit:C18016
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.GeneticAnalysis.copy_number_status.Copy Neutral Loss of Heterozygosity
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '18026777'
    comments:
    - ''
  Gain:
    text: Gain
    description: A finding indicating the detection of more than the normal number
      of copies of a gene or genetic/genomic segment in a sample.
    meaning: ncit:C189957
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.GeneticAnalysis.copy_number_status.Gain
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '18026777'
    comments:
    - ''
  Loss:
    text: Loss
    description: A finding indicating the detection of less than the normal number
      of copies of a gene or genetic/genomic segment in a sample.
    meaning: ncit:C189958
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.GeneticAnalysis.copy_number_status.Loss
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '18026777'
    comments:
    - ''
  No Gain/Loss/Amplification:
    text: No Gain/Loss/Amplification
    description: ''
    meaning: ''
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.GeneticAnalysis.copy_number_status.No Gain/Loss/Amplification
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '18026777'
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
          entity: pcdc.GeneticAnalysis.copy_number_status.Unknown
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '18026888'
    comments:
    - ''

```
</details>
