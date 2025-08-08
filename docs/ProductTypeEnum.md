# Enum: ProductTypeEnum 



URI: [ProductTypeEnum](ProductTypeEnum.md)

## Permissible Values

| Value | Meaning | Description |
| --- | --- | --- |
| Apheresis | ncit:C15191 | A procedure that collects a component of the peripheral blood while returning... |
| Random | ncit:C60702 | Governed by or depending on chance; lacking any definite plan or order or pur... |
| Other | ncit:C17649 | Different than the one(s) previously specified or mentioned |




## Slots

| Name | Description |
| ---  | --- |
| [product_type](product_type.md) |  |






## Identifier and Mapping Information







### Schema Source


* from schema: https://example.org/pcdc/schema






## LinkML Source

<details>
```yaml
name: ProductTypeEnum
from_schema: https://example.org/pcdc/schema
rank: 1000
permissible_values:
  Apheresis:
    text: Apheresis
    description: A procedure that collects a component of the peripheral blood while
      returning the rest to the donor.
    meaning: ncit:C15191
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.TransfusionMedicineProcedure.product_type.Apheresis
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '31006001'
    comments:
    - ''
  Random:
    text: Random
    description: Governed by or depending on chance; lacking any definite plan or
      order or purpose.
    meaning: ncit:C60702
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.TransfusionMedicineProcedure.product_type.Random
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '31006002'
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
          entity: pcdc.TransfusionMedicineProcedure.product_type.Other
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '31006888'
    comments:
    - ''

```
</details>
