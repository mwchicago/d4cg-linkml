# Enum: ExternalRefIdSystemEnum 



URI: [ExternalRefIdSystemEnum](ExternalRefIdSystemEnum.md)

## Permissible Values

| Value | Meaning | Description |
| --- | --- | --- |
| ClinGen |  | ClinGen is a National Institutes of Health (NIH)-funded resource dedicated to... |
| COSMIC |  | Catalogue Of Somatic Mutations In Cancer |
| gnomAD |  |  |




## Slots

| Name | Description |
| ---  | --- |
| [external_ref_id_system](external_ref_id_system.md) |  |






## Identifier and Mapping Information







### Schema Source


* from schema: https://example.org/pcdc/schema






## LinkML Source

<details>
```yaml
name: ExternalRefIdSystemEnum
from_schema: https://example.org/pcdc/schema
rank: 1000
permissible_values:
  ClinGen:
    text: ClinGen
    description: ClinGen is a National Institutes of Health (NIH)-funded resource
      dedicated to building a central resource that defines the clinical relevance
      of genes and variants for use in precision medicine and research.
    meaning: ''
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.GeneticAnalysis.external_ref_id_system.ClinGen
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '18034001'
    comments:
    - ''
  COSMIC:
    text: COSMIC
    description: Catalogue Of Somatic Mutations In Cancer. One of the largest source
      of expert manually curated somatic mutation information related to human cancers.
    meaning: ''
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.GeneticAnalysis.external_ref_id_system.COSMIC
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '18034002'
    comments:
    - ''
  gnomAD:
    text: gnomAD
    description: ''
    meaning: ''
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.GeneticAnalysis.external_ref_id_system.gnomAD
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '18034003'
    comments:
    - ''

```
</details>
