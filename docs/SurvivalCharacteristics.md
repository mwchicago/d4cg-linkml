

# Class: SurvivalCharacteristics 



URI: [pcdc:SurvivalCharacteristics](https://example.org/pcdc/SurvivalCharacteristics)






```mermaid
 classDiagram
    class SurvivalCharacteristics
    click SurvivalCharacteristics href "../SurvivalCharacteristics"
      SurvivalCharacteristics : age_at_lkss
        
      SurvivalCharacteristics : age_lost_to_follow_up
        
      SurvivalCharacteristics : cause_of_death
        
          
    
        
        
        SurvivalCharacteristics --> "*" CauseOfDeathEnum : cause_of_death
        click CauseOfDeathEnum href "../CauseOfDeathEnum"
    

        
      SurvivalCharacteristics : cause_of_death_detail
        
          
    
        
        
        SurvivalCharacteristics --> "*" CauseOfDeathDetailEnum : cause_of_death_detail
        click CauseOfDeathDetailEnum href "../CauseOfDeathDetailEnum"
    

        
      SurvivalCharacteristics : cause_of_death_other
        
      SurvivalCharacteristics : cause_of_death_ranking
        
          
    
        
        
        SurvivalCharacteristics --> "*" CauseOfDeathRankingEnum : cause_of_death_ranking
        click CauseOfDeathRankingEnum href "../CauseOfDeathRankingEnum"
    

        
      SurvivalCharacteristics : honest_broker_subject_id
        
      SurvivalCharacteristics : lkss
        
          
    
        
        
        SurvivalCharacteristics --> "*" LkssEnum : lkss
        click LkssEnum href "../LkssEnum"
    

        
      SurvivalCharacteristics : lkss_with_disease
        
          
    
        
        
        SurvivalCharacteristics --> "*" LkssWithDiseaseEnum : lkss_with_disease
        click LkssWithDiseaseEnum href "../LkssWithDiseaseEnum"
    

        
      SurvivalCharacteristics : time_period_submitter_id
        
      SurvivalCharacteristics : trm_type
        
          
    
        
        
        SurvivalCharacteristics --> "*" TrmTypeEnum : trm_type
        click TrmTypeEnum href "../TrmTypeEnum"
    

        
      
```




<!-- no inheritance hierarchy -->


## Slots

| Name | Cardinality and Range | Description | Inheritance |
| ---  | --- | --- | --- |
| [honest_broker_subject_id](honest_broker_subject_id.md) | * <br/> [String](String.md) |  | direct |
| [age_at_lkss](age_at_lkss.md) | * <br/> [Integer](Integer.md) |  | direct |
| [time_period_submitter_id](time_period_submitter_id.md) | * <br/> [String](String.md) |  | direct |
| [lkss](lkss.md) | * <br/> [LkssEnum](LkssEnum.md) |  | direct |
| [age_lost_to_follow_up](age_lost_to_follow_up.md) | * <br/> [Integer](Integer.md) |  | direct |
| [cause_of_death](cause_of_death.md) | * <br/> [CauseOfDeathEnum](CauseOfDeathEnum.md) |  | direct |
| [cause_of_death_other](cause_of_death_other.md) | * <br/> [String](String.md) |  | direct |
| [trm_type](trm_type.md) | * <br/> [TrmTypeEnum](TrmTypeEnum.md) |  | direct |
| [cause_of_death_detail](cause_of_death_detail.md) | * <br/> [CauseOfDeathDetailEnum](CauseOfDeathDetailEnum.md) |  | direct |
| [cause_of_death_ranking](cause_of_death_ranking.md) | * <br/> [CauseOfDeathRankingEnum](CauseOfDeathRankingEnum.md) |  | direct |
| [lkss_with_disease](lkss_with_disease.md) | * <br/> [LkssWithDiseaseEnum](LkssWithDiseaseEnum.md) |  | direct |









## Comments

* D4CGNote: One observation/row per LKSS when instantiated

## Identifier and Mapping Information





### Annotations

| property | value |
| --- | --- |
| domain | demographics |
| sequence_group | 14000000 |




### Schema Source


* from schema: https://example.org/pcdc/schema




## Mappings

| Mapping Type | Mapped Value |
| ---  | ---  |
| self | pcdc:SurvivalCharacteristics |
| native | pcdc:SurvivalCharacteristics |







## LinkML Source

<!-- TODO: investigate https://stackoverflow.com/questions/37606292/how-to-create-tabbed-code-blocks-in-mkdocs-or-sphinx -->

### Direct

<details>
```yaml
name: SurvivalCharacteristics
extensions:
  provenance:
    tag: provenance
    value:
    - agent: mwatkins
      entity: pcdc.SurvivalCharacteristics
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
    value: '14000000'
comments:
- 'D4CGNote: One observation/row per LKSS when instantiated'
from_schema: https://example.org/pcdc/schema
slots:
- honest_broker_subject_id
- age_at_lkss
- time_period_submitter_id
- lkss
- age_lost_to_follow_up
- cause_of_death
- cause_of_death_other
- trm_type
- cause_of_death_detail
- cause_of_death_ranking
- lkss_with_disease

```
</details>

### Induced

<details>
```yaml
name: SurvivalCharacteristics
extensions:
  provenance:
    tag: provenance
    value:
    - agent: mwatkins
      entity: pcdc.SurvivalCharacteristics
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
    value: '14000000'
comments:
- 'D4CGNote: One observation/row per LKSS when instantiated'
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
    owner: SurvivalCharacteristics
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
  age_at_lkss:
    name: age_at_lkss
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.SurvivalCharacteristics.age_at_lkss
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '14002000'
    comments:
    - ''
    from_schema: https://example.org/pcdc/schema
    rank: 1000
    slot_uri: ncit:C168844
    alias: age_at_lkss
    owner: SurvivalCharacteristics
    domain_of:
    - SurvivalCharacteristics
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
    owner: SurvivalCharacteristics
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
  lkss:
    name: lkss
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.SurvivalCharacteristics.lkss
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '14004000'
    comments:
    - ''
    from_schema: https://example.org/pcdc/schema
    rank: 1000
    slot_uri: ncit:C168931
    alias: lkss
    owner: SurvivalCharacteristics
    domain_of:
    - SurvivalCharacteristics
    range: LkssEnum
    required: false
    multivalued: true
  age_lost_to_follow_up:
    name: age_lost_to_follow_up
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.SurvivalCharacteristics.age_lost_to_follow_up
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '14005000'
    comments:
    - ''
    from_schema: https://example.org/pcdc/schema
    rank: 1000
    slot_uri: ncit:C172679
    alias: age_lost_to_follow_up
    owner: SurvivalCharacteristics
    domain_of:
    - SurvivalCharacteristics
    range: integer
    required: false
    multivalued: true
  cause_of_death:
    name: cause_of_death
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.SurvivalCharacteristics.cause_of_death
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '14006000'
    comments:
    - 'D4CGNote: If multiple causes of death, include one observation per cause of
      death. However, only one cause of death can have the varaiable CAUSE_OF_DEATH_RANKING=Primary.
      | D4CGNote: Only fill in this variable if LKSS is "Dead".'
    from_schema: https://example.org/pcdc/schema
    rank: 1000
    slot_uri: ncit:C81239
    alias: cause_of_death
    owner: SurvivalCharacteristics
    domain_of:
    - SurvivalCharacteristics
    range: CauseOfDeathEnum
    required: false
    multivalued: true
  cause_of_death_other:
    name: cause_of_death_other
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.SurvivalCharacteristics.cause_of_death_other
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '14007000'
    comments:
    - ''
    from_schema: https://example.org/pcdc/schema
    rank: 1000
    slot_uri: ''
    alias: cause_of_death_other
    owner: SurvivalCharacteristics
    domain_of:
    - SurvivalCharacteristics
    range: string
    required: false
    multivalued: true
  trm_type:
    name: trm_type
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.SurvivalCharacteristics.trm_type
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '14008000'
    comments:
    - ''
    from_schema: https://example.org/pcdc/schema
    rank: 1000
    slot_uri: ncit:C173260
    alias: trm_type
    owner: SurvivalCharacteristics
    domain_of:
    - SurvivalCharacteristics
    range: TrmTypeEnum
    required: false
    multivalued: true
  cause_of_death_detail:
    name: cause_of_death_detail
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.SurvivalCharacteristics.cause_of_death_detail
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '14009000'
    comments:
    - ''
    from_schema: https://example.org/pcdc/schema
    rank: 1000
    slot_uri: ncit:C168868
    alias: cause_of_death_detail
    owner: SurvivalCharacteristics
    domain_of:
    - SurvivalCharacteristics
    range: CauseOfDeathDetailEnum
    required: false
    multivalued: true
  cause_of_death_ranking:
    name: cause_of_death_ranking
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.SurvivalCharacteristics.cause_of_death_ranking
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '14010000'
    comments:
    - 'D4CGNote: There may be multiple contributory causes of death, but only one
      primary cause of death. | D4CGNote: Only fill in this variable if LKSS is "Dead"'
    from_schema: https://example.org/pcdc/schema
    rank: 1000
    slot_uri: ncit:C168932
    alias: cause_of_death_ranking
    owner: SurvivalCharacteristics
    domain_of:
    - SurvivalCharacteristics
    range: CauseOfDeathRankingEnum
    required: false
    multivalued: true
  lkss_with_disease:
    name: lkss_with_disease
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.SurvivalCharacteristics.lkss_with_disease
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '14011000'
    comments:
    - ''
    from_schema: https://example.org/pcdc/schema
    rank: 1000
    slot_uri: ncit:C178074
    alias: lkss_with_disease
    owner: SurvivalCharacteristics
    domain_of:
    - SurvivalCharacteristics
    range: LkssWithDiseaseEnum
    required: false
    multivalued: true

```
</details>