

# Class: StudySubject 



URI: [pcdc:StudySubject](https://example.org/pcdc/StudySubject)






```mermaid
 classDiagram
    class StudySubject
    click StudySubject href "../StudySubject"
      StudySubject : age_at_censor_status
        
      StudySubject : age_at_enrollment
        
      StudySubject : consortium
        
          
    
        
        
        StudySubject --> "*" ConsortiumEnum : consortium
        click ConsortiumEnum href "../ConsortiumEnum"
    

        
      StudySubject : disease_group
        
          
    
        
        
        StudySubject --> "*" DiseaseGroupEnum : disease_group
        click DiseaseGroupEnum href "../DiseaseGroupEnum"
    

        
      StudySubject : efs_censor_status
        
          
    
        
        
        StudySubject --> "*" EfsCensorStatusEnum : efs_censor_status
        click EfsCensorStatusEnum href "../EfsCensorStatusEnum"
    

        
      StudySubject : enrolled_status
        
          
    
        
        
        StudySubject --> "*" EnrolledStatusEnum : enrolled_status
        click EnrolledStatusEnum href "../EnrolledStatusEnum"
    

        
      StudySubject : ethnicity
        
          
    
        
        
        StudySubject --> "*" EthnicityEnum : ethnicity
        click EthnicityEnum href "../EthnicityEnum"
    

        
      StudySubject : honest_broker_subject_id
        
      StudySubject : race
        
          
    
        
        
        StudySubject --> "*" RaceEnum : race
        click RaceEnum href "../RaceEnum"
    

        
      StudySubject : sex
        
          
    
        
        
        StudySubject --> "*" SexEnum : sex
        click SexEnum href "../SexEnum"
    

        
      StudySubject : study_id
        
          
    
        
        
        StudySubject --> "*" StudyIdEnum : study_id
        click StudyIdEnum href "../StudyIdEnum"
    

        
      StudySubject : treatment_arm
        
          
    
        
        
        StudySubject --> "*" TreatmentArmEnum : treatment_arm
        click TreatmentArmEnum href "../TreatmentArmEnum"
    

        
      StudySubject : year_at_enrollment
        
      
```




<!-- no inheritance hierarchy -->


## Slots

| Name | Cardinality and Range | Description | Inheritance |
| ---  | --- | --- | --- |
| [honest_broker_subject_id](honest_broker_subject_id.md) | * <br/> [String](String.md) |  | direct |
| [consortium](consortium.md) | * <br/> [ConsortiumEnum](ConsortiumEnum.md) |  | direct |
| [disease_group](disease_group.md) | * <br/> [DiseaseGroupEnum](DiseaseGroupEnum.md) |  | direct |
| [age_at_enrollment](age_at_enrollment.md) | * <br/> [Integer](Integer.md) |  | direct |
| [enrolled_status](enrolled_status.md) | * <br/> [EnrolledStatusEnum](EnrolledStatusEnum.md) |  | direct |
| [study_id](study_id.md) | * <br/> [StudyIdEnum](StudyIdEnum.md) |  | direct |
| [treatment_arm](treatment_arm.md) | * <br/> [TreatmentArmEnum](TreatmentArmEnum.md) |  | direct |
| [year_at_enrollment](year_at_enrollment.md) | * <br/> [Integer](Integer.md) |  | direct |
| [age_at_censor_status](age_at_censor_status.md) | * <br/> [Integer](Integer.md) |  | direct |
| [efs_censor_status](efs_censor_status.md) | * <br/> [EfsCensorStatusEnum](EfsCensorStatusEnum.md) |  | direct |
| [sex](sex.md) | * <br/> [SexEnum](SexEnum.md) |  | direct |
| [race](race.md) | * <br/> [RaceEnum](RaceEnum.md) |  | direct |
| [ethnicity](ethnicity.md) | * <br/> [EthnicityEnum](EthnicityEnum.md) |  | direct |









## Comments

* D4CGNote: One observation/row per STUDY_ID

## Identifier and Mapping Information





### Annotations

| property | value |
| --- | --- |
| domain | demographics |
| sequence_group | 11000000 |




### Schema Source


* from schema: https://example.org/pcdc/schema




## Mappings

| Mapping Type | Mapped Value |
| ---  | ---  |
| self | pcdc:StudySubject |
| native | pcdc:StudySubject |







## LinkML Source

<!-- TODO: investigate https://stackoverflow.com/questions/37606292/how-to-create-tabbed-code-blocks-in-mkdocs-or-sphinx -->

### Direct

<details>
```yaml
name: StudySubject
extensions:
  provenance:
    tag: provenance
    value:
    - agent: mwatkins
      entity: pcdc.StudySubject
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
    value: '11000000'
comments:
- 'D4CGNote: One observation/row per STUDY_ID'
from_schema: https://example.org/pcdc/schema
slots:
- honest_broker_subject_id
- consortium
- disease_group
- age_at_enrollment
- enrolled_status
- study_id
- treatment_arm
- year_at_enrollment
- age_at_censor_status
- efs_censor_status
- sex
- race
- ethnicity

```
</details>

### Induced

<details>
```yaml
name: StudySubject
extensions:
  provenance:
    tag: provenance
    value:
    - agent: mwatkins
      entity: pcdc.StudySubject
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
    value: '11000000'
comments:
- 'D4CGNote: One observation/row per STUDY_ID'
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
    owner: StudySubject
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
  consortium:
    name: consortium
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.StudySubject.consortium
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '11002000'
    comments:
    - ''
    from_schema: https://example.org/pcdc/schema
    rank: 1000
    slot_uri: ncit:C61538
    alias: consortium
    owner: StudySubject
    domain_of:
    - StudySubject
    range: ConsortiumEnum
    required: false
    multivalued: true
  disease_group:
    name: disease_group
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.StudySubject.disease_group
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '11003000'
    comments:
    - ''
    from_schema: https://example.org/pcdc/schema
    rank: 1000
    slot_uri: ''
    alias: disease_group
    owner: StudySubject
    domain_of:
    - StudySubject
    range: DiseaseGroupEnum
    required: false
    multivalued: true
  age_at_enrollment:
    name: age_at_enrollment
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.StudySubject.age_at_enrollment
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '11004000'
    comments:
    - ''
    from_schema: https://example.org/pcdc/schema
    rank: 1000
    slot_uri: ncit:C168843
    alias: age_at_enrollment
    owner: StudySubject
    domain_of:
    - StudySubject
    range: integer
    required: false
    multivalued: true
  enrolled_status:
    name: enrolled_status
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.StudySubject.enrolled_status
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '11005000'
    comments:
    - ''
    from_schema: https://example.org/pcdc/schema
    rank: 1000
    slot_uri: ncit:C168928
    alias: enrolled_status
    owner: StudySubject
    domain_of:
    - StudySubject
    range: EnrolledStatusEnum
    required: false
    multivalued: true
  study_id:
    name: study_id
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.StudySubject.study_id
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '11006000'
    comments:
    - ''
    from_schema: https://example.org/pcdc/schema
    rank: 1000
    slot_uri: ncit:C83082
    alias: study_id
    owner: StudySubject
    domain_of:
    - StudySubject
    range: StudyIdEnum
    required: false
    multivalued: true
  treatment_arm:
    name: treatment_arm
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.StudySubject.treatment_arm
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '11007000'
    comments:
    - ''
    from_schema: https://example.org/pcdc/schema
    rank: 1000
    slot_uri: ncit:C15538
    alias: treatment_arm
    owner: StudySubject
    domain_of:
    - StudySubject
    range: TreatmentArmEnum
    required: false
    multivalued: true
  year_at_enrollment:
    name: year_at_enrollment
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.StudySubject.year_at_enrollment
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '11008000'
    comments:
    - ''
    from_schema: https://example.org/pcdc/schema
    rank: 1000
    slot_uri: ncit:C177353
    alias: year_at_enrollment
    owner: StudySubject
    domain_of:
    - StudySubject
    range: integer
    required: false
    multivalued: true
  age_at_censor_status:
    name: age_at_censor_status
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.StudySubject.age_at_censor_status
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '11009000'
    comments:
    - ''
    from_schema: https://example.org/pcdc/schema
    rank: 1000
    slot_uri: ''
    alias: age_at_censor_status
    owner: StudySubject
    domain_of:
    - StudySubject
    range: integer
    required: false
    multivalued: true
  efs_censor_status:
    name: efs_censor_status
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.StudySubject.efs_censor_status
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '11010000'
    comments:
    - ''
    from_schema: https://example.org/pcdc/schema
    rank: 1000
    slot_uri: ''
    alias: efs_censor_status
    owner: StudySubject
    domain_of:
    - StudySubject
    range: EfsCensorStatusEnum
    required: false
    multivalued: true
  sex:
    name: sex
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.StudySubject.sex
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '11011000'
    comments:
    - ''
    from_schema: https://example.org/pcdc/schema
    rank: 1000
    slot_uri: ncit:C28421
    alias: sex
    owner: StudySubject
    domain_of:
    - StudySubject
    range: SexEnum
    required: false
    multivalued: true
  race:
    name: race
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.StudySubject.race
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '11012000'
    comments:
    - ''
    from_schema: https://example.org/pcdc/schema
    rank: 1000
    slot_uri: ncit:C17049
    alias: race
    owner: StudySubject
    domain_of:
    - StudySubject
    range: RaceEnum
    required: false
    multivalued: true
  ethnicity:
    name: ethnicity
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.StudySubject.ethnicity
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '11013000'
    comments:
    - ''
    from_schema: https://example.org/pcdc/schema
    rank: 1000
    slot_uri: ncit:C16564
    alias: ethnicity
    owner: StudySubject
    domain_of:
    - StudySubject
    range: EthnicityEnum
    required: false
    multivalued: true

```
</details>