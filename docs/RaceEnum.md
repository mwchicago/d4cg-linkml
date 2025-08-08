# Enum: RaceEnum 



URI: [RaceEnum](RaceEnum.md)

## Permissible Values

| Value | Meaning | Description |
| --- | --- | --- |
| American Indian or Alaska Native | ncit:C41259 | A person having origins in any of the original peoples of North and South Ame... |
| Asian | ncit:C41260 | A person having origins in any of the original peoples of the Far East, South... |
| Black or African American | ncit:C16352 | A person having origins in any of the Black racial groups of Africa |
| Multiracial | ncit:C67109 | Having ancestors of several or various races |
| Native Hawaiian or Other Pacific Islander | ncit:C41219 | A person having origins in any of the original peoples of Hawaii, Guam, Samoa... |
| White | ncit:C41261 | A person having origins in any of the original peoples of Europe, the Middle ... |
| Other | ncit:C17649 | Different than the one(s) previously specified or mentioned |
| Unknown | ncit:C17998 | Reported as unknown by the data contributor |
| Not Reported | ncit:C43234 | Not provided or available |




## Slots

| Name | Description |
| ---  | --- |
| [race](race.md) |  |






## Identifier and Mapping Information







### Schema Source


* from schema: https://example.org/pcdc/schema






## LinkML Source

<details>
```yaml
name: RaceEnum
from_schema: https://example.org/pcdc/schema
rank: 1000
permissible_values:
  American Indian or Alaska Native:
    text: American Indian or Alaska Native
    description: A person having origins in any of the original peoples of North and
      South America (including Central America) and who maintains tribal affiliation
      or community attachment. (OMB)
    meaning: ncit:C41259
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.StudySubject.race.American Indian or Alaska Native
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '11012777'
    comments:
    - ''
  Asian:
    text: Asian
    description: A person having origins in any of the original peoples of the Far
      East, Southeast Asia, or the Indian subcontinent, including for example, Cambodia,
      China, India, Japan, Korea, Malaysia, Pakistan, the Philippine Islands, Thailand,
      and Vietnam. (OMB)
    meaning: ncit:C41260
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.StudySubject.race.Asian
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '11012777'
    comments:
    - ''
  Black or African American:
    text: Black or African American
    description: A person having origins in any of the Black racial groups of Africa.
      Terms such as "Haitian" or "Negro" can be used in addition to "Black or African
      American". (OMB)
    meaning: ncit:C16352
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.StudySubject.race.Black or African American
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '11012777'
    comments:
    - ''
  Multiracial:
    text: Multiracial
    description: Having ancestors of several or various races.
    meaning: ncit:C67109
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.StudySubject.race.Multiracial
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '11012777'
    comments:
    - ''
  Native Hawaiian or Other Pacific Islander:
    text: Native Hawaiian or Other Pacific Islander
    description: A person having origins in any of the original peoples of Hawaii,
      Guam, Samoa, or other Pacific Islands. (OMB)
    meaning: ncit:C41219
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.StudySubject.race.Native Hawaiian or Other Pacific Islander
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '11012777'
    comments:
    - ''
  White:
    text: White
    description: A person having origins in any of the original peoples of Europe,
      the Middle East, or North Africa. (OMB)
    meaning: ncit:C41261
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.StudySubject.race.White
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '11012777'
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
          entity: pcdc.StudySubject.race.Other
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '11012888'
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
          entity: pcdc.StudySubject.race.Unknown
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '11012888'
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
          entity: pcdc.StudySubject.race.Not Reported
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '11012999'
    comments:
    - ''

```
</details>
