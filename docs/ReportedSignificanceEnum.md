# Enum: ReportedSignificanceEnum 



URI: [ReportedSignificanceEnum](ReportedSignificanceEnum.md)

## Permissible Values

| Value | Meaning | Description |
| --- | --- | --- |
| Benign | ncit:C168802 | A genetic variant that is known to not contribute to the development of a dis... |
| Likely Benign | ncit:C168801 | A genetic variant that is not expected to contribute to the development of a ... |
| Likely Pathogenic | ncit:C168800 | A genetic variant that is known to have a high likelihood (greater than 90% c... |
| Pathogenic | ncit:C168799 | A genetic variant that is known to directly contribute to the development of ... |
| Uncertain Significance | ncit:C94187 | A variation in a genetic sequence whose association with disease risk is unkn... |




## Slots

| Name | Description |
| ---  | --- |
| [reported_significance](reported_significance.md) |  |






## Identifier and Mapping Information







### Schema Source


* from schema: https://example.org/pcdc/schema






## LinkML Source

<details>
```yaml
name: ReportedSignificanceEnum
from_schema: https://example.org/pcdc/schema
rank: 1000
permissible_values:
  Benign:
    text: Benign
    description: A genetic variant that is known to not contribute to the development
      of a disease.
    meaning: ncit:C168802
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.GeneticAnalysis.reported_significance.Benign
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '18033001'
    comments:
    - ''
  Likely Benign:
    text: Likely Benign
    description: A genetic variant that is not expected to contribute to the development
      of a disease, but the scientific evidence may be insufficient to prove this
      conclusively.
    meaning: ncit:C168801
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.GeneticAnalysis.reported_significance.Likely Benign
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '18033002'
    comments:
    - ''
  Likely Pathogenic:
    text: Likely Pathogenic
    description: A genetic variant that is known to have a high likelihood (greater
      than 90% certainty) to contribute to the development of a disease.
    meaning: ncit:C168800
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.GeneticAnalysis.reported_significance.Likely Pathogenic
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '18033003'
    comments:
    - ''
  Pathogenic:
    text: Pathogenic
    description: A genetic variant that is known to directly contribute to the development
      of disease.
    meaning: ncit:C168799
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.GeneticAnalysis.reported_significance.Pathogenic
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '18033004'
    comments:
    - ''
  Uncertain Significance:
    text: Uncertain Significance
    description: A variation in a genetic sequence whose association with disease
      risk is unknown.
    meaning: ncit:C94187
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.GeneticAnalysis.reported_significance.Uncertain Significance
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '18033005'
    comments:
    - ''

```
</details>
