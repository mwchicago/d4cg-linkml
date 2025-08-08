# Enum: SpecimenEnum 



URI: [SpecimenEnum](SpecimenEnum.md)

## Permissible Values

| Value | Meaning | Description |
| --- | --- | --- |
| Blood | ncit:C17610 | A small volume of blood removed for testing or storage |
| Bone Marrow | ncit:C12431 | The tissue occupying the spaces of bone |
| Cerebrospinal Fluid | ncit:C12692 | The fluid that is contained within the brain ventricles, the subarachnoid spa... |
| Peritoneal Fluid | ncit:C185197 | A specimen of fluid from the peritoneum |
| Plasma | ncit:C185204 | A specimen of plasma |
| Pleural Fluid | ncit:C77613 | The fluid that is ordinarily present in the pleural space |
| Serum | ncit:C178987 | A sample of serum collected for analysis |
| Other | ncit:C17649 | Different than the one(s) previously specified or mentioned |
| Unknown | ncit:C17998 | Reported as unknown by the data contributor |
| Not Reported | ncit:C43234 | Not provided or available |
| Aqueous | ncit:C28273 | A small volume of water removed for testing or storage |
| Buccal Swab | ncit:C113747 | The collection of cells from the inside of a person's cheek using a swab coll... |
| Lymph Node | ncit:C12745 | A bean-shaped organ surrounded by a connective tissue capsule |
| Saliva | ncit:C174119 | A small volume of saliva removed for testing or storage |
| Tissue (Non-Neoplastic) |  | Tissue sample, other than abnormal tissue, removed from an organism for exami... |
| Tumor | ncit:C18009 | A tumor sample, or entire tumor that is removed for microscopic examination |
| Tissue | ncit:C12801 | An anatomical structure consisting of similarly specialized cells and interce... |




## Slots

| Name | Description |
| ---  | --- |
| [specimen](specimen.md) |  |






## Identifier and Mapping Information







### Schema Source


* from schema: https://example.org/pcdc/schema






## LinkML Source

<details>
```yaml
name: SpecimenEnum
from_schema: https://example.org/pcdc/schema
rank: 1000
permissible_values:
  Blood:
    text: Blood
    description: A small volume of blood removed for testing or storage.
    meaning: ncit:C17610
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.MinimalResidualDisease.specimen.Blood
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '34009002'
    comments:
    - ''
  Bone Marrow:
    text: Bone Marrow
    description: The tissue occupying the spaces of bone. It consists of blood vessel
      sinuses and a network of hematopoietic cells which give rise to the red cells,
      white cells, and megakaryocytes.
    meaning: ncit:C12431
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.MinimalResidualDisease.specimen.Bone Marrow
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '34009001'
    comments:
    - ''
  Cerebrospinal Fluid:
    text: Cerebrospinal Fluid
    description: The fluid that is contained within the brain ventricles, the subarachnoid
      space and the central canal of the spinal cord.
    meaning: ncit:C12692
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.GeneticAnalysis.specimen.Cerebrospinal Fluid
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '18004777'
    comments:
    - ''
  Peritoneal Fluid:
    text: Peritoneal Fluid
    description: A specimen of fluid from the peritoneum.
    meaning: ncit:C185197
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.LaboratoryTest.specimen.Peritoneal Fluid
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '17006777'
    comments:
    - ''
  Plasma:
    text: Plasma
    description: A specimen of plasma.
    meaning: ncit:C185204
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.LaboratoryTest.specimen.Plasma
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '17006777'
    comments:
    - ''
  Pleural Fluid:
    text: Pleural Fluid
    description: The fluid that is ordinarily present in the pleural space. It allows
      for normal movement of the lungs during respiration.
    meaning: ncit:C77613
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.LaboratoryTest.specimen.Pleural Fluid
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '17006777'
    comments:
    - ''
  Serum:
    text: Serum
    description: A sample of serum collected for analysis.
    meaning: ncit:C178987
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.LaboratoryTest.specimen.Serum
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '17006777'
    comments:
    - ''
  Other:
    text: Other
    description: Different than the one(s) previously specified or mentioned.
    meaning: ncit:C17649
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.LaboratoryTest.specimen.Other
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '17006888'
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
          entity: pcdc.MinimalResidualDisease.specimen.Unknown
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '34009888'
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
          entity: pcdc.MinimalResidualDisease.specimen.Not Reported
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '34009999'
    comments:
    - ''
  Aqueous:
    text: Aqueous
    description: A small volume of water removed for testing or storage.
    meaning: ncit:C28273
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.GeneticAnalysis.specimen.Aqueous
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '18004777'
    comments:
    - ''
  Buccal Swab:
    text: Buccal Swab
    description: The collection of cells from the inside of a person's cheek using
      a swab collection device.
    meaning: ncit:C113747
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.GeneticAnalysis.specimen.Buccal Swab
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '18004777'
    comments:
    - ''
  Lymph Node:
    text: Lymph Node
    description: A bean-shaped organ surrounded by a connective tissue capsule. It
      is part of the lymphatic system and is found throughout the body. It is composed
      predominantly of lymphocytes and its main function is immune protection.
    meaning: ncit:C12745
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.GeneticAnalysis.specimen.Lymph Node
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '18004777'
    comments:
    - ''
  Saliva:
    text: Saliva
    description: A small volume of saliva removed for testing or storage.
    meaning: ncit:C174119
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.GeneticAnalysis.specimen.Saliva
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '18004777'
    comments:
    - ''
  Tissue (Non-Neoplastic):
    text: Tissue (Non-Neoplastic)
    description: Tissue sample, other than abnormal tissue, removed from an organism
      for examination, analysis, or propagation.
    meaning: ''
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.GeneticAnalysis.specimen.Tissue (Non-Neoplastic)
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '18004777'
    comments:
    - ''
  Tumor:
    text: Tumor
    description: A tumor sample, or entire tumor that is removed for microscopic examination.
    meaning: ncit:C18009
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.GeneticAnalysis.specimen.Tumor
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '18004777'
    comments:
    - ''
  Tissue:
    text: Tissue
    description: An anatomical structure consisting of similarly specialized cells
      and intercellular matrix, aggregated according to genetically determined spatial
      relationships, performing a specific function.
    meaning: ncit:C12801
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.Immunohistochemistry.specimen.Tissue
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '21005001'
    comments:
    - ''

```
</details>
