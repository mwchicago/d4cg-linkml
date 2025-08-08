# Enum: MorphCodeSystemEnum 



URI: [MorphCodeSystemEnum](MorphCodeSystemEnum.md)

## Permissible Values

| Value | Meaning | Description |
| --- | --- | --- |
| ICD-O | ncit:C160903 | A code for the primary site of a tumor being reported using either ICD-O-2 or... |




## Slots

| Name | Description |
| ---  | --- |
| [morph_code_system](morph_code_system.md) |  |






## Identifier and Mapping Information







### Schema Source


* from schema: https://example.org/pcdc/schema






## LinkML Source

<details>
```yaml
name: MorphCodeSystemEnum
from_schema: https://example.org/pcdc/schema
rank: 1000
permissible_values:
  ICD-O:
    text: ICD-O
    description: A code for the primary site of a tumor being reported using either
      ICD-O-2 or ICD-O-3.
    meaning: ncit:C160903
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.Diagnosis.morph_code_system.ICD-O
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '22015001'
    comments:
    - ''

```
</details>
