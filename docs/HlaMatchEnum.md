# Enum: HlaMatchEnum 



URI: [HlaMatchEnum](HlaMatchEnum.md)

## Permissible Values

| Value | Meaning | Description |
| --- | --- | --- |
| Match | ncit:C129972 | The state when a recipient and their donor have the same alleles for tissue m... |
| Non-Match | ncit:C126298 | The state when a recipient of a hematopoietic stem cell transplant is not ful... |
| Unknown | ncit:C17998 | Reported as unknown by the data contributor |
| Not Reported | ncit:C43234 | Not provided or available |




## Slots

| Name | Description |
| ---  | --- |
| [hla_match](hla_match.md) |  |






## Identifier and Mapping Information







### Schema Source


* from schema: https://example.org/pcdc/schema






## LinkML Source

<details>
```yaml
name: HlaMatchEnum
from_schema: https://example.org/pcdc/schema
rank: 1000
permissible_values:
  Match:
    text: Match
    description: The state when a recipient and their donor have the same alleles
      for tissue markers. A full match includes HLA-A, HLA-B, HLA-C, and HLA-DRB1.
      HLA match typing may also include alleles in the HLA-DQ serogroup.
    meaning: ncit:C129972
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.StemCellTransplant.hla_match.Match
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '30009001'
    comments:
    - ''
  Non-Match:
    text: Non-Match
    description: The state when a recipient of a hematopoietic stem cell transplant
      is not fully matched with their donor for HLA-A, HLA-B, HLA-C, and HLA-DRB1.
    meaning: ncit:C126298
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.StemCellTransplant.hla_match.Non-Match
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '30009002'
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
          entity: pcdc.StemCellTransplant.hla_match.Unknown
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '30009888'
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
          entity: pcdc.StemCellTransplant.hla_match.Not Reported
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '30009999'
    comments:
    - ''

```
</details>
