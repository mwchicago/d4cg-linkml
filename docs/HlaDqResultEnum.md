# Enum: HlaDqResultEnum 



URI: [HlaDqResultEnum](HlaDqResultEnum.md)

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
| [hla_dq_result](hla_dq_result.md) |  |






## Identifier and Mapping Information







### Schema Source


* from schema: https://example.org/pcdc/schema






## LinkML Source

<details>
```yaml
name: HlaDqResultEnum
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
          entity: pcdc.StemCellTransplant.hla_dq_result.Both Alleles Matched
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '30016001'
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
          entity: pcdc.StemCellTransplant.hla_dq_result.One Allele Mismatched
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '30016002'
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
          entity: pcdc.StemCellTransplant.hla_dq_result.Two Alleles Mismatched
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '30016003'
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
          entity: pcdc.StemCellTransplant.hla_dq_result.Unknown
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '30016888'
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
          entity: pcdc.StemCellTransplant.hla_dq_result.Not Reported
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '30016999'
    comments:
    - ''

```
</details>
