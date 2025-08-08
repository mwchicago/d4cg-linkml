# Enum: ResponseSystemEnum 



URI: [ResponseSystemEnum](ResponseSystemEnum.md)

## Permissible Values

| Value | Meaning | Description |
| --- | --- | --- |
| Choi | ncit:C122394 | A composite set of criteria developed by Choi et al |
| mRECIST | ncit:C126031 | Modified RECIST criteria for assessment of response in malignant pleural meso... |
| PERCIST | ncit:C126039 | From RECIST to PERCIST: Evolving considerations for PET response criteria in ... |
| RECIST | ncit:C49164 | Standard parameters to be used when documenting response of solid tumors to t... |
| WHO | ncit:C75419 | A United Nations agency established to coordinate international health activi... |
| Unknown | ncit:17998 | Reported as unknown by the data contributor |
| Not Reported | ncit:43234 | Not provided or available |




## Slots

| Name | Description |
| ---  | --- |
| [response_system](response_system.md) |  |






## Identifier and Mapping Information







### Schema Source


* from schema: https://example.org/pcdc/schema






## LinkML Source

<details>
```yaml
name: ResponseSystemEnum
from_schema: https://example.org/pcdc/schema
rank: 1000
permissible_values:
  Choi:
    text: Choi
    description: A composite set of criteria developed by Choi et al. using imaging
      techniques in the evaluation of gastrointestinal stromal tumors response to
      imatinib mesylate treatment. These criteria integrate changes in tumor size
      and tumor density.
    meaning: ncit:C122394
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.SubjectResponse.response_system.Choi
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '33013777'
    comments:
    - ''
  mRECIST:
    text: mRECIST
    description: Modified RECIST criteria for assessment of response in malignant
      pleural mesothelioma. (Byrne MJ, Nowak AK. Modified RECIST criteria for assessment
      of response in malignant pleural mesothelioma. Ann Oncol. 2004 Feb;15(2):257-60.)
    meaning: ncit:C126031
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.SubjectResponse.response_system.mRECIST
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '33013777'
    comments:
    - ''
  PERCIST:
    text: PERCIST
    description: 'From RECIST to PERCIST: Evolving considerations for PET response
      criteria in solid tumors. (Wahl RL, Jacene H, Kasamon Y, Lodge MA. From RECIST
      to PERCIST: Evolving considerations for PET response criteria in solid tumors.
      J Nucl Med. 2009 May;50 Suppl 1:122S-50S.)'
    meaning: ncit:C126039
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.SubjectResponse.response_system.PERCIST
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '33013777'
    comments:
    - ''
  RECIST:
    text: RECIST
    description: Standard parameters to be used when documenting response of solid
      tumors to treatment; a set of published rules that define when cancer patients
      improve ("respond"), stay the same ("stable"), or worsen ("progression") during
      treatments. (from www.recist.com)
    meaning: ncit:C49164
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.SubjectResponse.response_system.RECIST
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '33013777'
    comments:
    - ''
  WHO:
    text: WHO
    description: A United Nations agency established to coordinate international health
      activities and to help governments improve health services.
    meaning: ncit:C75419
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.SubjectResponse.response_system.WHO
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '33013777'
    comments:
    - ''
  Unknown:
    text: Unknown
    description: Reported as unknown by the data contributor.
    meaning: ncit:17998
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.SubjectResponse.response_system.Unknown
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '33013888'
    comments:
    - ''
  Not Reported:
    text: Not Reported
    description: Not provided or available.
    meaning: ncit:43234
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.SubjectResponse.response_system.Not Reported
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '33013999'
    comments:
    - ''

```
</details>
