# Enum: TypeEnum 



URI: [TypeEnum](TypeEnum.md)

## Permissible Values

| Value | Meaning | Description |
| --- | --- | --- |
| Simple Transfusion | ncit:C173285 | Transfusion of blood into the body without removing any of the patient's bloo... |
| Other | ncit:C17649 | Different than the one(s) previously specified or mentioned |
| Donor Lymphocyte Infusion | ncit:C16145 | The infusion of donor lymphocytes following hematopoietic stem cell transplan... |
| Chimeric Antigen Receptor T-cell Therapy | ncit:C126102 | Treatment that uses T-cells that have been engineered to contain a chimeric a... |
| Unknown | ncit:C17998 | Reported as unknown by the data contributor |
| Not Reported | ncit:C43234 | Not provided or available |




## Slots

| Name | Description |
| ---  | --- |
| [type](type.md) |  |






## Identifier and Mapping Information







### Schema Source


* from schema: https://example.org/pcdc/schema






## LinkML Source

<details>
```yaml
name: TypeEnum
from_schema: https://example.org/pcdc/schema
rank: 1000
permissible_values:
  Simple Transfusion:
    text: Simple Transfusion
    description: Transfusion of blood into the body without removing any of the patient's
      blood volume.
    meaning: ncit:C173285
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.TransfusionMedicineProcedure.type.Simple Transfusion
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '31004001'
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
          entity: pcdc.CellularImmunotherapy.type.Other
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '32004888'
    comments:
    - ''
  Donor Lymphocyte Infusion:
    text: Donor Lymphocyte Infusion
    description: The infusion of donor lymphocytes following hematopoietic stem cell
      transplantation for the purpose of augmenting the host immune response or preventing
      the rejection of the graft.
    meaning: ncit:C16145
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.CellularImmunotherapy.type.Donor Lymphocyte Infusion
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '32004001'
    comments:
    - ''
  Chimeric Antigen Receptor T-cell Therapy:
    text: Chimeric Antigen Receptor T-cell Therapy
    description: Treatment that uses T-cells that have been engineered to contain
      a chimeric antigen receptor (CAR) that specifically targets a particular antigen.
    meaning: ncit:C126102
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.CellularImmunotherapy.type.Chimeric Antigen Receptor T-cell
            Therapy
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '32004002'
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
          entity: pcdc.CellularImmunotherapy.type.Unknown
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '32004888'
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
          entity: pcdc.CellularImmunotherapy.type.Not Reported
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '32004999'
    comments:
    - ''

```
</details>
