# Enum: ResponseEnum 



URI: [ResponseEnum](ResponseEnum.md)

## Permissible Values

| Value | Meaning | Description |
| --- | --- | --- |
| Complete Remission | ncit:C4870 | The disappearance of all signs of cancer in response to treatment |
| Complete Response | ncit:C4870 | The disappearance of all signs of cancer in response to treatment |
| Non-Response | ncit:C173526 | A response defined as a non-response in the protocol |
| Not Evaluable |  |  |
| Partial Response | ncit:C18212 | A finding indicating that there is a decrease in the size and the extent of t... |
| Progressive Disease | ncit:C35571 |  |
| Stable Disease | ncit:C18213 | Cancer that is neither decreasing nor increasing in extent or severity |
| Very Good Partial Response | ncit:C123618 | Partial response with additional serum and urine M-protein reduction, but not... |
| Unknown | ncit:C17998 | Reported as unknown by the data contributor |
| Not Reported | ncit:C43234 | Not provided or available |




## Slots

| Name | Description |
| ---  | --- |
| [response](response.md) |  |






## Identifier and Mapping Information







### Schema Source


* from schema: https://example.org/pcdc/schema






## LinkML Source

<details>
```yaml
name: ResponseEnum
from_schema: https://example.org/pcdc/schema
rank: 1000
permissible_values:
  Complete Remission:
    text: Complete Remission
    description: The disappearance of all signs of cancer in response to treatment.
    meaning: ncit:C4870
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.SubjectResponse.response.Complete Remission
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '33005777'
    comments:
    - ''
  Complete Response:
    text: Complete Response
    description: The disappearance of all signs of cancer in response to treatment.
    meaning: ncit:C4870
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.SubjectResponse.response.Complete Response
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '33005777'
    comments:
    - ''
  Non-Response:
    text: Non-Response
    description: A response defined as a non-response in the protocol.
    meaning: ncit:C173526
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.SubjectResponse.response.Non-Response
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '33005777'
    comments:
    - ''
  Not Evaluable:
    text: Not Evaluable
    description: ''
    meaning: ''
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.SubjectResponse.response.Not Evaluable
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '33005777'
    comments:
    - ''
  Partial Response:
    text: Partial Response
    description: A finding indicating that there is a decrease in the size and the
      extent of tissue involvement by a malignant tumor in a patient.
    meaning: ncit:C18212
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.SubjectResponse.response.Partial Response
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '33005777'
    comments:
    - ''
  Progressive Disease:
    text: Progressive Disease
    description: ''
    meaning: ncit:C35571
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.SubjectResponse.response.Progressive Disease
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '33005777'
    comments:
    - ''
  Stable Disease:
    text: Stable Disease
    description: Cancer that is neither decreasing nor increasing in extent or severity.
    meaning: ncit:C18213
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.SubjectResponse.response.Stable Disease
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '33005777'
    comments:
    - ''
  Very Good Partial Response:
    text: Very Good Partial Response
    description: Partial response with additional serum and urine M-protein reduction,
      but not meeting complete response.
    meaning: ncit:C123618
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.SubjectResponse.response.Very Good Partial Response
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '33005777'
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
          entity: pcdc.SubjectResponse.response.Unknown
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '33005888'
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
          entity: pcdc.SubjectResponse.response.Not Reported
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '33005999'
    comments:
    - ''

```
</details>
