# Enum: LateralityEnum 



URI: [LateralityEnum](LateralityEnum.md)

## Permissible Values

| Value | Meaning | Description |
| --- | --- | --- |
| Bilateral | ncit:C13332 | Affecting both sides of the body or a matched pair of organs |
| Left | ncit:C25229 | Being or located on or directed toward the side of the body to the west when ... |
| Midline | ncit:C81170 | A medial line, especially the medial line or medial plane of the body (or som... |
| Right | ncit:C25228 | Being or located on or directed toward the side of the body to the east when ... |
| Unknown | ncit:C17998 | Not known, observed, recorded; or reported as unknown by the data contributor |
| Not Reported | ncit:C43234 | Not provided or available |




## Slots

| Name | Description |
| ---  | --- |
| [laterality](laterality.md) |  |






## Identifier and Mapping Information







### Schema Source


* from schema: https://example.org/pcdc/schema






## LinkML Source

<details>
```yaml
name: LateralityEnum
from_schema: https://example.org/pcdc/schema
rank: 1000
permissible_values:
  Bilateral:
    text: Bilateral
    description: Affecting both sides of the body or a matched pair of organs.
    meaning: ncit:C13332
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.RadiationTherapy.laterality.Bilateral
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '29009777'
    comments:
    - ''
  Left:
    text: Left
    description: Being or located on or directed toward the side of the body to the
      west when facing north.
    meaning: ncit:C25229
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.RadiationTherapy.laterality.Left
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '29009777'
    comments:
    - ''
  Midline:
    text: Midline
    description: A medial line, especially the medial line or medial plane of the
      body (or some part of the body).
    meaning: ncit:C81170
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.RadiationTherapy.laterality.Midline
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '29009777'
    comments:
    - ''
  Right:
    text: Right
    description: Being or located on or directed toward the side of the body to the
      east when facing north.
    meaning: ncit:C25228
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.RadiationTherapy.laterality.Right
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '29009777'
    comments:
    - ''
  Unknown:
    text: Unknown
    description: Not known, observed, recorded; or reported as unknown by the data
      contributor.
    meaning: ncit:C17998
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.RadiationTherapy.laterality.Unknown
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '29009888'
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
          entity: pcdc.RadiationTherapy.laterality.Not Reported
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '29009999'
    comments:
    - ''

```
</details>
