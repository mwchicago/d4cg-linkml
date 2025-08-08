

# Class: OffProtocolTherapyOrStudy 



URI: [pcdc:OffProtocolTherapyOrStudy](https://example.org/pcdc/OffProtocolTherapyOrStudy)






```mermaid
 classDiagram
    class OffProtocolTherapyOrStudy
    click OffProtocolTherapyOrStudy href "../OffProtocolTherapyOrStudy"
      OffProtocolTherapyOrStudy : age_off
        
      OffProtocolTherapyOrStudy : another_study
        
          
    
        
        
        OffProtocolTherapyOrStudy --> "*" AnotherStudyEnum : another_study
        click AnotherStudyEnum href "../AnotherStudyEnum"
    

        
      OffProtocolTherapyOrStudy : honest_broker_subject_id
        
      OffProtocolTherapyOrStudy : off_type
        
          
    
        
        
        OffProtocolTherapyOrStudy --> "*" OffTypeEnum : off_type
        click OffTypeEnum href "../OffTypeEnum"
    

        
      OffProtocolTherapyOrStudy : reason_off
        
          
    
        
        
        OffProtocolTherapyOrStudy --> "*" ReasonOffEnum : reason_off
        click ReasonOffEnum href "../ReasonOffEnum"
    

        
      OffProtocolTherapyOrStudy : time_period_submitter_id
        
      
```




<!-- no inheritance hierarchy -->


## Slots

| Name | Cardinality and Range | Description | Inheritance |
| ---  | --- | --- | --- |
| [honest_broker_subject_id](honest_broker_subject_id.md) | * <br/> [String](String.md) |  | direct |
| [age_off](age_off.md) | * <br/> [Integer](Integer.md) |  | direct |
| [time_period_submitter_id](time_period_submitter_id.md) | * <br/> [String](String.md) |  | direct |
| [off_type](off_type.md) | * <br/> [OffTypeEnum](OffTypeEnum.md) |  | direct |
| [reason_off](reason_off.md) | * <br/> [ReasonOffEnum](ReasonOffEnum.md) |  | direct |
| [another_study](another_study.md) | * <br/> [AnotherStudyEnum](AnotherStudyEnum.md) |  | direct |









## Comments

* D4CGNote: If patient went off protocol therapy or study then include an observation.

## Identifier and Mapping Information





### Annotations

| property | value |
| --- | --- |
| domain | demographics |
| sequence_group | 13000000 |




### Schema Source


* from schema: https://example.org/pcdc/schema




## Mappings

| Mapping Type | Mapped Value |
| ---  | ---  |
| self | pcdc:OffProtocolTherapyOrStudy |
| native | pcdc:OffProtocolTherapyOrStudy |







## LinkML Source

<!-- TODO: investigate https://stackoverflow.com/questions/37606292/how-to-create-tabbed-code-blocks-in-mkdocs-or-sphinx -->

### Direct

<details>
```yaml
name: OffProtocolTherapyOrStudy
extensions:
  provenance:
    tag: provenance
    value:
    - agent: mwatkins
      entity: pcdc.OffProtocolTherapyOrStudy
      type: authored
      method: script
      description: Initializing PCDC Data Model LinkML schema.
      date: '20250808'
annotations:
  domain:
    tag: domain
    value: demographics
  sequence_group:
    tag: sequence_group
    value: '13000000'
comments:
- 'D4CGNote: If patient went off protocol therapy or study then include an observation.'
from_schema: https://example.org/pcdc/schema
slots:
- honest_broker_subject_id
- age_off
- time_period_submitter_id
- off_type
- reason_off
- another_study

```
</details>

### Induced

<details>
```yaml
name: OffProtocolTherapyOrStudy
extensions:
  provenance:
    tag: provenance
    value:
    - agent: mwatkins
      entity: pcdc.OffProtocolTherapyOrStudy
      type: authored
      method: script
      description: Initializing PCDC Data Model LinkML schema.
      date: '20250808'
annotations:
  domain:
    tag: domain
    value: demographics
  sequence_group:
    tag: sequence_group
    value: '13000000'
comments:
- 'D4CGNote: If patient went off protocol therapy or study then include an observation.'
from_schema: https://example.org/pcdc/schema
attributes:
  honest_broker_subject_id:
    name: honest_broker_subject_id
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.DataContributorSubject.honest_broker_subject_id
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '10001000'
    comments:
    - ''
    from_schema: https://example.org/pcdc/schema
    rank: 1000
    slot_uri: ncit:C168949
    alias: honest_broker_subject_id
    owner: OffProtocolTherapyOrStudy
    domain_of:
    - DataContributorSubject
    - StudySubject
    - Timing
    - OffProtocolTherapyOrStudy
    - SurvivalCharacteristics
    - FamilyMedicalHistory
    - VitalsAndAnthropometrics
    - LaboratoryTest
    - GeneticAnalysis
    - Biospecimen
    - FunctionTest
    - Immunohistochemistry
    - Diagnosis
    - Staging
    - DiseaseSiteAssessment
    - DiseaseCharacteristics
    - BiopsyAndSurgicalProcedures
    - Medication
    - ProtocolTreatmentModifications
    - RadiationTherapy
    - StemCellTransplant
    - TransfusionMedicineProcedure
    - CellularImmunotherapy
    - SubjectResponse
    - MinimalResidualDisease
    range: string
    required: false
    multivalued: true
  age_off:
    name: age_off
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.OffProtocolTherapyOrStudy.age_off
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '13002000'
    comments:
    - ''
    from_schema: https://example.org/pcdc/schema
    rank: 1000
    slot_uri: ncit:C172678
    alias: age_off
    owner: OffProtocolTherapyOrStudy
    domain_of:
    - OffProtocolTherapyOrStudy
    range: integer
    required: false
    multivalued: true
  time_period_submitter_id:
    name: time_period_submitter_id
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.OffProtocolTherapyOrStudy.time_period_submitter_id
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '13003000'
    comments:
    - ''
    from_schema: https://example.org/pcdc/schema
    rank: 1000
    slot_uri: ''
    alias: time_period_submitter_id
    owner: OffProtocolTherapyOrStudy
    domain_of:
    - OffProtocolTherapyOrStudy
    - SurvivalCharacteristics
    - VitalsAndAnthropometrics
    - LaboratoryTest
    - GeneticAnalysis
    - FunctionTest
    - Immunohistochemistry
    - Diagnosis
    - Staging
    - DiseaseSiteAssessment
    - DiseaseCharacteristics
    - BiopsyAndSurgicalProcedures
    - Medication
    - ProtocolTreatmentModifications
    - RadiationTherapy
    - StemCellTransplant
    - TransfusionMedicineProcedure
    - CellularImmunotherapy
    - SubjectResponse
    - MinimalResidualDisease
    range: string
    required: false
    multivalued: true
  off_type:
    name: off_type
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.OffProtocolTherapyOrStudy.off_type
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '13004000'
    comments:
    - ''
    from_schema: https://example.org/pcdc/schema
    rank: 1000
    slot_uri: ncit:C173256
    alias: off_type
    owner: OffProtocolTherapyOrStudy
    domain_of:
    - OffProtocolTherapyOrStudy
    range: OffTypeEnum
    required: false
    multivalued: true
  reason_off:
    name: reason_off
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.OffProtocolTherapyOrStudy.reason_off
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '13005000'
    comments:
    - ''
    from_schema: https://example.org/pcdc/schema
    rank: 1000
    slot_uri: ncit:C169005
    alias: reason_off
    owner: OffProtocolTherapyOrStudy
    domain_of:
    - OffProtocolTherapyOrStudy
    range: ReasonOffEnum
    required: false
    multivalued: true
  another_study:
    name: another_study
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.OffProtocolTherapyOrStudy.another_study
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '13006000'
    comments:
    - ''
    from_schema: https://example.org/pcdc/schema
    rank: 1000
    slot_uri: ncit:C178073
    alias: another_study
    owner: OffProtocolTherapyOrStudy
    domain_of:
    - OffProtocolTherapyOrStudy
    range: AnotherStudyEnum
    required: false
    multivalued: true

```
</details>