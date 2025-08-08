# Enum: SctTypeEnum 



URI: [SctTypeEnum](SctTypeEnum.md)

## Permissible Values

| Value | Meaning | Description |
| --- | --- | --- |
| Allogeneic | ncit:C46089 | A clinical treatment in which hematopoietic stem cells (HSCs) are transferred... |
| Autologous | ncit:C16039 | Stem cell transfer or transplantation in which the patient is his own donor |
| Autologous, NOS | ncit:C201465 | Stem cell transfer or transplantation in which the patient is their own donor |
| Autologous, Single |  | An autologous stem cell transplant performed once |
| Autologous, Tandem | ncit:C116466 | Therapy that combines cytoreductive-therapy from high-dose therapy and autolo... |
| Unknown | ncit:C17998 | Reported as unknown by the data contributor |
| Not Reported | ncit:C43234 | Not provided or available |




## Slots

| Name | Description |
| ---  | --- |
| [sct_type](sct_type.md) |  |






## Identifier and Mapping Information







### Schema Source


* from schema: https://example.org/pcdc/schema






## LinkML Source

<details>
```yaml
name: SctTypeEnum
from_schema: https://example.org/pcdc/schema
rank: 1000
permissible_values:
  Allogeneic:
    text: Allogeneic
    description: A clinical treatment in which hematopoietic stem cells (HSCs) are
      transferred from one genetically dissimilar individual to another.
    meaning: ncit:C46089
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.StemCellTransplant.sct_type.Allogeneic
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '30006777'
    comments:
    - ''
  Autologous:
    text: Autologous
    description: Stem cell transfer or transplantation in which the patient is his
      own donor.
    meaning: ncit:C16039
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.StemCellTransplant.sct_type.Autologous
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '30006777'
    comments:
    - ''
  Autologous, NOS:
    text: Autologous, NOS
    description: Stem cell transfer or transplantation in which the patient is their
      own donor.
    meaning: ncit:C201465
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.StemCellTransplant.sct_type.Autologous, NOS
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '30006777'
    comments:
    - ''
  Autologous, Single:
    text: Autologous, Single
    description: An autologous stem cell transplant performed once. In this procedure,
      a patient's own stem cells are collected, stored, and then reinfused after intensive
      chemotherapy or radiation therapy. The purpose is to restore the bone marrow
      and blood cell production that the aggressive treatment has destroyed.
    meaning: ''
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.StemCellTransplant.sct_type.Autologous, Single
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '30006777'
    comments:
    - ''
  Autologous, Tandem:
    text: Autologous, Tandem
    description: Therapy that combines cytoreductive-therapy from high-dose therapy
      and autologous hematopoietic cell transplantation with adoptive immunotherapy
      (from autologous hematopoietic cell transplantation) as a treatment strategy
      for multiple myeloma.
    meaning: ncit:C116466
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.StemCellTransplant.sct_type.Autologous, Tandem
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '30006777'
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
          entity: pcdc.StemCellTransplant.sct_type.Unknown
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '30006888'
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
          entity: pcdc.StemCellTransplant.sct_type.Not Reported
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '30006999'
    comments:
    - ''

```
</details>
