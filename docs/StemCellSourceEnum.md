# Enum: StemCellSourceEnum 



URI: [StemCellSourceEnum](StemCellSourceEnum.md)

## Permissible Values

| Value | Meaning | Description |
| --- | --- | --- |
| Bone Marrow | ncit:C12431 | The tissue occupying the spaces of bone |
| Cord Blood | ncit:C13300 | Blood present in the umbilical vessels at the time of delivery |
| Mixture of Stem Cells | ncit:C168886 | A mixture of different sources of stem cells |
| Peripheral Blood | ncit:C173496 | Blood drawn from a limb |
| Stem Cell Mixture | ncit:C168886 | A mixture of different sources of stem cells |
| Other | ncit:C17649 | Different than the one(s) previously specified or mentioned |
| Unknown | ncit:C17998 | Reported as unknown by the data contributor |
| Not Reported | ncit:C43234 | Not provided or available |




## Slots

| Name | Description |
| ---  | --- |
| [stem_cell_source](stem_cell_source.md) |  |






## Identifier and Mapping Information







### Schema Source


* from schema: https://example.org/pcdc/schema






## LinkML Source

<details>
```yaml
name: StemCellSourceEnum
from_schema: https://example.org/pcdc/schema
rank: 1000
permissible_values:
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
          entity: pcdc.StemCellTransplant.stem_cell_source.Bone Marrow
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '30007777'
    comments:
    - ''
  Cord Blood:
    text: Cord Blood
    description: Blood present in the umbilical vessels at the time of delivery. If
      cryopreserved at birth, cord blood can serve as a source of hematopoietic progenitor
      cells for transplantation to a patient later diagnosed and treated for a hematopoietic
      disorder.
    meaning: ncit:C13300
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.StemCellTransplant.stem_cell_source.Cord Blood
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '30007777'
    comments:
    - ''
  Mixture of Stem Cells:
    text: Mixture of Stem Cells
    description: A mixture of different sources of stem cells.
    meaning: ncit:C168886
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.StemCellTransplant.stem_cell_source.Mixture of Stem Cells
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '30007777'
    comments:
    - ''
  Peripheral Blood:
    text: Peripheral Blood
    description: Blood drawn from a limb.
    meaning: ncit:C173496
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.StemCellTransplant.stem_cell_source.Peripheral Blood
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '30007777'
    comments:
    - ''
  Stem Cell Mixture:
    text: Stem Cell Mixture
    description: A mixture of different sources of stem cells.
    meaning: ncit:C168886
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.StemCellTransplant.stem_cell_source.Stem Cell Mixture
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '30007777'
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
          entity: pcdc.StemCellTransplant.stem_cell_source.Other
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '30007888'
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
          entity: pcdc.StemCellTransplant.stem_cell_source.Unknown
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '30007888'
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
          entity: pcdc.StemCellTransplant.stem_cell_source.Not Reported
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '30007999'
    comments:
    - ''

```
</details>
