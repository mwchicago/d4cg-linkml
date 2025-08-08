# Enum: RiskGroupEnum 



URI: [RiskGroupEnum](RiskGroupEnum.md)

## Permissible Values

| Value | Meaning | Description |
| --- | --- | --- |
| IGCCC, Good |  | The good prognosis category refers to testes/retroperitoneal primary and no n... |
| IGCCC, Intermediate |  | The intermediate risk group refers to testes/retroperitoneal primary and no n... |
| IGCCC, Poor |  | The poor prognosis category refers to mediastinal primary or nonpulmonary vis... |
| MaGIC, Low |  | The low risk classification refers to age younger than 11 years and extragona... |
| MaGIC, Poor |  | The poor risk classification refers to age equal or older than 11 years, ovar... |
| MaGIC, Standard |  | The standard risk classification refers to four-years-event-free survival of ... |
| Unknown | ncit:C17998 | Reported as unknown by the data contributor |
| Not Reported | ncit:C43234 | Not provided or available |




## Slots

| Name | Description |
| ---  | --- |
| [risk_group](risk_group.md) |  |






## Identifier and Mapping Information







### Schema Source


* from schema: https://example.org/pcdc/schema






## LinkML Source

<details>
```yaml
name: RiskGroupEnum
from_schema: https://example.org/pcdc/schema
rank: 1000
permissible_values:
  IGCCC, Good:
    text: IGCCC, Good
    description: 'The good prognosis category refers to testes/retroperitoneal primary
      and no nonpulmonary visceral metastases and the following markers: AFP less
      than 1,000 ng/mL, hCG less than 5,000 IU/L and LDH less than 1.5 × ULN.'
    meaning: ''
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.DiseaseCharacteristics.risk_group.IGCCC, Good
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '25004777'
    comments:
    - ''
  IGCCC, Intermediate:
    text: IGCCC, Intermediate
    description: 'The intermediate risk group refers to testes/retroperitoneal primary
      and no nonpulmonary visceral metastases and the following markers: AFP greater
      than or equal to 1,000 ng/mL and less than or equal to 10,000 ng/mL, or hCG
      greater than or equal to 5,000 IU/L and less than or equal to 50,000 ng/mL or
      LDH greater than or equal to 1.5 × ULN and less than or equal to 10 × ULN.'
    meaning: ''
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.DiseaseCharacteristics.risk_group.IGCCC, Intermediate
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '25004777'
    comments:
    - ''
  IGCCC, Poor:
    text: IGCCC, Poor
    description: 'The poor prognosis category refers to mediastinal primary or nonpulmonary
      visceral metastases or markers with the following: AFP greater than 10,000 ng/mL
      or hCG greater than 50,000 IU/L or LDH greater than 10 × ULN.'
    meaning: ''
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.DiseaseCharacteristics.risk_group.IGCCC, Poor
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '25004777'
    comments:
    - ''
  MaGIC, Low:
    text: MaGIC, Low
    description: The low risk classification refers to age younger than 11 years and
      extragonadal stage III-IV disease.
    meaning: ''
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.DiseaseCharacteristics.risk_group.MaGIC, Low
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '25004777'
    comments:
    - ''
  MaGIC, Poor:
    text: MaGIC, Poor
    description: The poor risk classification refers to age equal or older than 11
      years, ovarian stage IV disease, and extragonadal stage III-IV disease.
    meaning: ''
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.DiseaseCharacteristics.risk_group.MaGIC, Poor
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '25004777'
    comments:
    - ''
  MaGIC, Standard:
    text: MaGIC, Standard
    description: The standard risk classification refers to four-years-event-free
      survival of more than 80%.
    meaning: ''
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.DiseaseCharacteristics.risk_group.MaGIC, Standard
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '25004777'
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
          entity: pcdc.DiseaseCharacteristics.risk_group.Unknown
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '25004888'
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
          entity: pcdc.DiseaseCharacteristics.risk_group.Not Reported
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '25004999'
    comments:
    - ''

```
</details>
