# Enum: PurposeEnum 



URI: [PurposeEnum](PurposeEnum.md)

## Permissible Values

| Value | Meaning | Description |
| --- | --- | --- |
| Initial Diagnostic Procedure | ncit:C185527 | The first procedure to diagnose a condition |
| Second Look Surgery to Attempt Total Resection | ncit:C185528 | A second attempt to perform a total resection |
| Biopsy of Distant Site for Staging | ncit:C185530 | The biopsy of a site distant to the primary site to determine the stage of di... |
| Diagnostic Biopsy for Possible Recurrence | ncit:C185534 | A biopsy to check for possible recurrence of disease |
| Other | ncit:C17649 | Different than the one(s) previously specified or mentioned |




## Slots

| Name | Description |
| ---  | --- |
| [purpose](purpose.md) |  |






## Identifier and Mapping Information







### Schema Source


* from schema: https://example.org/pcdc/schema






## LinkML Source

<details>
```yaml
name: PurposeEnum
from_schema: https://example.org/pcdc/schema
rank: 1000
permissible_values:
  Initial Diagnostic Procedure:
    text: Initial Diagnostic Procedure
    description: The first procedure to diagnose a condition.
    meaning: ncit:C185527
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.BiopsyAndSurgicalProcedures.purpose.Initial Diagnostic Procedure
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '26015001'
    comments:
    - ''
  Second Look Surgery to Attempt Total Resection:
    text: Second Look Surgery to Attempt Total Resection
    description: A second attempt to perform a total resection.
    meaning: ncit:C185528
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.BiopsyAndSurgicalProcedures.purpose.Second Look Surgery to
            Attempt Total Resection
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '26015002'
    comments:
    - ''
  Biopsy of Distant Site for Staging:
    text: Biopsy of Distant Site for Staging
    description: The biopsy of a site distant to the primary site to determine the
      stage of disease.
    meaning: ncit:C185530
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.BiopsyAndSurgicalProcedures.purpose.Biopsy of Distant Site
            for Staging
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '26015003'
    comments:
    - ''
  Diagnostic Biopsy for Possible Recurrence:
    text: Diagnostic Biopsy for Possible Recurrence
    description: A biopsy to check for possible recurrence of disease.
    meaning: ncit:C185534
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.BiopsyAndSurgicalProcedures.purpose.Diagnostic Biopsy for Possible
            Recurrence
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '26015004'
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
          entity: pcdc.BiopsyAndSurgicalProcedures.purpose.Other
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '26015888'
    comments:
    - ''

```
</details>
