# Enum: HlaDrb1ResultEnum 



URI: [HlaDrb1ResultEnum](HlaDrb1ResultEnum.md)

## Permissible Values

| Value | Meaning | Description |
| --- | --- | --- |
| Both Alleles Matched | ncit:C168821 | Both alleles match for one HLA locus |
| One Allele Mismatched | ncit:C168819 | One allele matches for one HLA locus |
| Two Alleles Mismatched | ncit:C168820 | A mismatch exists at both alleles |
| Unknown | ncit:C17998 | Reported as unknown by the data contributor |
| Not Reported | ncit:C43234 | Not provided or available |




## Slots

| Name | Description |
| ---  | --- |
| [hla_drb1_result](hla_drb1_result.md) |  |






## Identifier and Mapping Information







### Schema Source


* from schema: https://example.org/pcdc/schema






## LinkML Source

<details>
```yaml
name: HlaDrb1ResultEnum
from_schema: https://example.org/pcdc/schema
rank: 1000
permissible_values:
  Both Alleles Matched:
    text: Both Alleles Matched
    description: Both alleles match for one HLA locus
    meaning: ncit:C168821
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.StemCellTransplant.hla_drb1_result.Both Alleles Matched
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '30015001'
    comments:
    - ''
  One Allele Mismatched:
    text: One Allele Mismatched
    description: One allele matches for one HLA locus.
    meaning: ncit:C168819
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.StemCellTransplant.hla_drb1_result.One Allele Mismatched
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '30015002'
    comments:
    - ''
  Two Alleles Mismatched:
    text: Two Alleles Mismatched
    description: A mismatch exists at both alleles.
    meaning: ncit:C168820
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.StemCellTransplant.hla_drb1_result.Two Alleles Mismatched
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '30015003'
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
          entity: pcdc.StemCellTransplant.hla_drb1_result.Unknown
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '30015888'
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
          entity: pcdc.StemCellTransplant.hla_drb1_result.Not Reported
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '30015999'
    comments:
    - ''

```
</details>
