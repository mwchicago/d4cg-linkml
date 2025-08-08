# Enum: RouteEnum 



URI: [RouteEnum](RouteEnum.md)

## Permissible Values

| Value | Meaning | Description |
| --- | --- | --- |
| Systemic | ncit:C173291 | Immunotherapy that is disseminated throughout the body via the bloodstream |
| Intrathecal | ncit:C173292 | Immunotherapy that is administered into the cerebrospinal fluid |
| Unknown | ncit:C17998 | Reported as unknown by the data contributor |
| Not Reported | ncit:C43234 | Not provided or available |




## Slots

| Name | Description |
| ---  | --- |
| [route](route.md) |  |






## Identifier and Mapping Information







### Schema Source


* from schema: https://example.org/pcdc/schema






## LinkML Source

<details>
```yaml
name: RouteEnum
from_schema: https://example.org/pcdc/schema
rank: 1000
permissible_values:
  Systemic:
    text: Systemic
    description: Immunotherapy that is disseminated throughout the body via the bloodstream.
    meaning: ncit:C173291
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.Medication.route.Systemic
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '27009001'
    comments:
    - ''
  Intrathecal:
    text: Intrathecal
    description: Immunotherapy that is administered into the cerebrospinal fluid.
    meaning: ncit:C173292
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.Medication.route.Intrathecal
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '27009002'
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
          entity: pcdc.Medication.route.Unknown
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '27009888'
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
          entity: pcdc.Medication.route.Not Reported
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '27009999'
    comments:
    - ''

```
</details>
