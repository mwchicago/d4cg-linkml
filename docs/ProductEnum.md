# Enum: ProductEnum 



URI: [ProductEnum](ProductEnum.md)

## Permissible Values

| Value | Meaning | Description |
| --- | --- | --- |
| RBC | ncit:C133280 | Red blood cells remaining after separating plasma from human blood, or collec... |
| Platelets | ncit:C133278 | Platelets collected from a single donor and suspended in a specified volume o... |
| WBC | ncit:C133281 | White blood cells intended as source material for further manufacturing use |
| Other | ncit:C17649 | Different than the one(s) previously specified or mentioned |




## Slots

| Name | Description |
| ---  | --- |
| [product](product.md) |  |






## Identifier and Mapping Information







### Schema Source


* from schema: https://example.org/pcdc/schema






## LinkML Source

<details>
```yaml
name: ProductEnum
from_schema: https://example.org/pcdc/schema
rank: 1000
permissible_values:
  RBC:
    text: RBC
    description: Red blood cells remaining after separating plasma from human blood,
      or collected by apheresis.
    meaning: ncit:C133280
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.TransfusionMedicineProcedure.product.RBC
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '31005001'
    comments:
    - ''
  Platelets:
    text: Platelets
    description: Platelets collected from a single donor and suspended in a specified
      volume of original plasma.
    meaning: ncit:C133278
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.TransfusionMedicineProcedure.product.Platelets
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '31005002'
    comments:
    - ''
  WBC:
    text: WBC
    description: White blood cells intended as source material for further manufacturing
      use.
    meaning: ncit:C133281
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.TransfusionMedicineProcedure.product.WBC
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '31005003'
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
          entity: pcdc.TransfusionMedicineProcedure.product.Other
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '31005888'
    comments:
    - ''

```
</details>
