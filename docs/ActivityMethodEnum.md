# Enum: ActivityMethodEnum 



URI: [ActivityMethodEnum](ActivityMethodEnum.md)

## Permissible Values

| Value | Meaning | Description |
| --- | --- | --- |
| manual | None | Performed manually by a person |
| script | None | Performed by a script or automated process |
| software_tool | None | Performed using a software tool (e |




## Slots

| Name | Description |
| ---  | --- |
| [activity_method](activity_method.md) | How the provenance activity was carried out |






## Identifier and Mapping Information







### Schema Source


* from schema: https://example.org/pcdc/schema






## LinkML Source

<details>
```yaml
name: ActivityMethodEnum
from_schema: https://example.org/pcdc/schema
rank: 1000
permissible_values:
  manual:
    text: manual
    description: Performed manually by a person.
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: ProvenanceEvent.ActivityMethodEnum.manual
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
  script:
    text: script
    description: Performed by a script or automated process.
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: ProvenanceEvent.ActivityMethodEnum.script
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
  software_tool:
    text: software_tool
    description: Performed using a software tool (e.g. GUI application).
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: ProvenanceEvent.ActivityMethodEnum.software_tool
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'

```
</details>
