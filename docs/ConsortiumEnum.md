# Enum: ConsortiumEnum 



URI: [ConsortiumEnum](ConsortiumEnum.md)

## Permissible Values

| Value | Meaning | Description |
| --- | --- | --- |
| INTERACT | ncit:C192762 | International Pediatric Acute Myeloid Leukemia Consortium (INTERACT) |
| MaGIC | ncit:C192759 | Malignant Germ Cell International Consortium (MaGIC) |
| NODAL | ncit:C192759 | Malignant Germ Cell International Consortium (MaGIC) |
| INRG | ncit:C192762 | International Pediatric Acute Myeloid Leukemia Consortium (INTERACT) |
| INSTRuCT | ncit:C192762 | International Pediatric Acute Myeloid Leukemia Consortium (INTERACT) |




## Slots

| Name | Description |
| ---  | --- |
| [consortium](consortium.md) |  |






## Identifier and Mapping Information







### Schema Source


* from schema: https://example.org/pcdc/schema






## LinkML Source

<details>
```yaml
name: ConsortiumEnum
from_schema: https://example.org/pcdc/schema
rank: 1000
permissible_values:
  INTERACT:
    text: INTERACT
    description: International Pediatric Acute Myeloid Leukemia Consortium (INTERACT).
      A consortium launched in 2021 as a collaboration between acute myeloid leukemia
      researchers from Children's Oncology Group, European Pediatric Acute Leukemia,
      Japan Children's Cancer Group, and St. Jude Children's Research Hospital. To
      date, INTERACT has identified 18 studies from 10 clinical trials research groups
      that can be contributed to the data commons, and its statisticians are actively
      working to harmonize clinical data from more than 6,000 individuals who have
      had pediatric cancer.
    meaning: ncit:C192762
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.StudySubject.consortium.INTERACT
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '11002001'
    comments:
    - ''
  MaGIC:
    text: MaGIC
    description: Malignant Germ Cell International Consortium (MaGIC)
    meaning: ncit:C192759
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.StudySubject.consortium.MaGIC
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '11002002'
    comments:
    - ''
  NODAL:
    text: NODAL
    description: Malignant Germ Cell International Consortium (MaGIC)
    meaning: ncit:C192759
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.StudySubject.consortium.NODAL
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '11002003'
    comments:
    - ''
  INRG:
    text: INRG
    description: International Pediatric Acute Myeloid Leukemia Consortium (INTERACT).
      A consortium launched in 2021 as a collaboration between acute myeloid leukemia
      researchers from Children's Oncology Group, European Pediatric Acute Leukemia,
      Japan Children's Cancer Group, and St. Jude Children's Research Hospital. To
      date, INTERACT has identified 18 studies from 10 clinical trials research groups
      that can be contributed to the data commons, and its statisticians are actively
      working to harmonize clinical data from more than 6,000 individuals who have
      had pediatric cancer.
    meaning: ncit:C192762
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.StudySubject.consortium.INRG
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '11002004'
    comments:
    - ''
  INSTRuCT:
    text: INSTRuCT
    description: International Pediatric Acute Myeloid Leukemia Consortium (INTERACT).
      A consortium launched in 2021 as a collaboration between acute myeloid leukemia
      researchers from Children's Oncology Group, European Pediatric Acute Leukemia,
      Japan Children's Cancer Group, and St. Jude Children's Research Hospital. To
      date, INTERACT has identified 18 studies from 10 clinical trials research groups
      that can be contributed to the data commons, and its statisticians are actively
      working to harmonize clinical data from more than 6,000 individuals who have
      had pediatric cancer.
    meaning: ncit:C192762
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.StudySubject.consortium.INSTRuCT
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '11002005'
    comments:
    - ''

```
</details>
