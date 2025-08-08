

# Class: Timing 



URI: [pcdc:Timing](https://example.org/pcdc/Timing)






```mermaid
 classDiagram
    class Timing
    click Timing href "../Timing"
      Timing : age_at_course_anc_500
        
      Timing : age_at_end
        
      Timing : age_at_start
        
      Timing : course
        
          
    
        
        
        Timing --> "*" CourseEnum : course
        click CourseEnum href "../CourseEnum"
    

        
      Timing : disease_phase
        
          
    
        
        
        Timing --> "*" DiseasePhaseEnum : disease_phase
        click DiseasePhaseEnum href "../DiseasePhaseEnum"
    

        
      Timing : honest_broker_subject_id
        
      Timing : parent_submitter_id
        
      Timing : submitter_id
        
      Timing : time_period_number
        
      Timing : time_period_type
        
          
    
        
        
        Timing --> "*" TimePeriodTypeEnum : time_period_type
        click TimePeriodTypeEnum href "../TimePeriodTypeEnum"
    

        
      Timing : year_at_start
        
      
```




<!-- no inheritance hierarchy -->


## Slots

| Name | Cardinality and Range | Description | Inheritance |
| ---  | --- | --- | --- |
| [honest_broker_subject_id](honest_broker_subject_id.md) | * <br/> [String](String.md) |  | direct |
| [submitter_id](submitter_id.md) | * <br/> [String](String.md) |  | direct |
| [parent_submitter_id](parent_submitter_id.md) | * <br/> [String](String.md) |  | direct |
| [time_period_type](time_period_type.md) | * <br/> [TimePeriodTypeEnum](TimePeriodTypeEnum.md) |  | direct |
| [disease_phase](disease_phase.md) | * <br/> [DiseasePhaseEnum](DiseasePhaseEnum.md) |  | direct |
| [course](course.md) | * <br/> [CourseEnum](CourseEnum.md) |  | direct |
| [time_period_number](time_period_number.md) | * <br/> [Integer](Integer.md) |  | direct |
| [year_at_start](year_at_start.md) | * <br/> [Integer](Integer.md) |  | direct |
| [age_at_start](age_at_start.md) | * <br/> [Integer](Integer.md) |  | direct |
| [age_at_end](age_at_end.md) | * <br/> [Integer](Integer.md) |  | direct |
| [age_at_course_anc_500](age_at_course_anc_500.md) | * <br/> [Integer](Integer.md) |  | direct |









## Comments

* D4CGNote: One observation/row per time period when instantiated

## Identifier and Mapping Information





### Annotations

| property | value |
| --- | --- |
| domain | demographics |
| sequence_group | 12000000 |




### Schema Source


* from schema: https://example.org/pcdc/schema




## Mappings

| Mapping Type | Mapped Value |
| ---  | ---  |
| self | pcdc:Timing |
| native | pcdc:Timing |







## LinkML Source

<!-- TODO: investigate https://stackoverflow.com/questions/37606292/how-to-create-tabbed-code-blocks-in-mkdocs-or-sphinx -->

### Direct

<details>
```yaml
name: Timing
extensions:
  provenance:
    tag: provenance
    value:
    - agent: mwatkins
      entity: pcdc.Timing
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
    value: '12000000'
comments:
- 'D4CGNote: One observation/row per time period when instantiated'
from_schema: https://example.org/pcdc/schema
slots:
- honest_broker_subject_id
- submitter_id
- parent_submitter_id
- time_period_type
- disease_phase
- course
- time_period_number
- year_at_start
- age_at_start
- age_at_end
- age_at_course_anc_500

```
</details>

### Induced

<details>
```yaml
name: Timing
extensions:
  provenance:
    tag: provenance
    value:
    - agent: mwatkins
      entity: pcdc.Timing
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
    value: '12000000'
comments:
- 'D4CGNote: One observation/row per time period when instantiated'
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
    owner: Timing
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
  submitter_id:
    name: submitter_id
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.Timing.submitter_id
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '12002000'
    comments:
    - ''
    from_schema: https://example.org/pcdc/schema
    rank: 1000
    slot_uri: ''
    alias: submitter_id
    owner: Timing
    domain_of:
    - Timing
    range: string
    required: false
    multivalued: true
  parent_submitter_id:
    name: parent_submitter_id
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.Timing.parent_submitter_id
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '12003000'
    comments:
    - 'D4CGNote: Mandatory field for time periods that fall within the context of
      a ''parent'' time period. For example, a time period observation that represents
      the induction therapy (COURSE = ''Induction'') of a frontline trial should reference
      a time period observation that represents the frontline trial (DISEASE_PHASE
      = ''Initial Diagnosis''). This ensures that multiple time period observations
      of the same type (e.g., the induction, consolidation, and maintenance courses
      of frontline therapy and the induction, consolidation, and maintenance courses
      of relapse therapy) can be easily grouped.'
    from_schema: https://example.org/pcdc/schema
    rank: 1000
    slot_uri: ''
    alias: parent_submitter_id
    owner: Timing
    domain_of:
    - Timing
    range: string
    required: false
    multivalued: true
  time_period_type:
    name: time_period_type
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.Timing.time_period_type
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '12004000'
    comments:
    - ''
    from_schema: https://example.org/pcdc/schema
    rank: 1000
    slot_uri: ''
    alias: time_period_type
    owner: Timing
    domain_of:
    - Timing
    range: TimePeriodTypeEnum
    required: false
    multivalued: true
  disease_phase:
    name: disease_phase
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.Timing.disease_phase
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '12005000'
    comments:
    - 'D4CGNote: <mandatory_if>''TIME_PERIOD_TYPE'' == ''Disease Phase''</mandatory_if>'
    from_schema: https://example.org/pcdc/schema
    rank: 1000
    slot_uri: ncit:C168878
    alias: disease_phase
    owner: Timing
    domain_of:
    - Timing
    range: DiseasePhaseEnum
    required: false
    multivalued: true
  course:
    name: course
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.Timing.course
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '12006000'
    comments:
    - 'D4CGNote: <mandatory_if>''TIME_PERIOD_TYPE'' == ''Course''</mandatory_if>'
    from_schema: https://example.org/pcdc/schema
    rank: 1000
    slot_uri: ncit:C168807
    alias: course
    owner: Timing
    domain_of:
    - Timing
    range: CourseEnum
    required: false
    multivalued: true
  time_period_number:
    name: time_period_number
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.Timing.time_period_number
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '12007000'
    comments:
    - ''
    from_schema: https://example.org/pcdc/schema
    rank: 1000
    slot_uri: ''
    alias: time_period_number
    owner: Timing
    domain_of:
    - Timing
    range: integer
    required: false
    multivalued: true
  year_at_start:
    name: year_at_start
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.Timing.year_at_start
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '12008000'
    comments:
    - ''
    from_schema: https://example.org/pcdc/schema
    rank: 1000
    slot_uri: ''
    alias: year_at_start
    owner: Timing
    domain_of:
    - Timing
    range: integer
    required: false
    multivalued: true
  age_at_start:
    name: age_at_start
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.Timing.age_at_start
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '12009000'
    comments:
    - ''
    from_schema: https://example.org/pcdc/schema
    rank: 1000
    slot_uri: ''
    alias: age_at_start
    owner: Timing
    domain_of:
    - Timing
    range: integer
    required: false
    multivalued: true
  age_at_end:
    name: age_at_end
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.Timing.age_at_end
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '12010000'
    comments:
    - ''
    from_schema: https://example.org/pcdc/schema
    rank: 1000
    slot_uri: ''
    alias: age_at_end
    owner: Timing
    domain_of:
    - Timing
    range: integer
    required: false
    multivalued: true
  age_at_course_anc_500:
    name: age_at_course_anc_500
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.Timing.age_at_course_anc_500
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '12011000'
    comments:
    - ''
    from_schema: https://example.org/pcdc/schema
    rank: 1000
    slot_uri: ncit:C168852
    alias: age_at_course_anc_500
    owner: Timing
    domain_of:
    - Timing
    range: integer
    required: false
    multivalued: true

```
</details>