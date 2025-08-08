

# Class: Staging 



URI: [pcdc:Staging](https://example.org/pcdc/Staging)






```mermaid
 classDiagram
    class Staging
    click Staging href "../Staging"
      Staging : age_at_staging
        
      Staging : ann_arbor_mod_ab
        
          
    
        
        
        Staging --> "*" AnnArborModAbEnum : ann_arbor_mod_ab
        click AnnArborModAbEnum href "../AnnArborModAbEnum"
    

        
      Staging : ann_arbor_mod_e
        
          
    
        
        
        Staging --> "*" AnnArborModEEnum : ann_arbor_mod_e
        click AnnArborModEEnum href "../AnnArborModEEnum"
    

        
      Staging : ann_arbor_mod_s
        
          
    
        
        
        Staging --> "*" AnnArborModSEnum : ann_arbor_mod_s
        click AnnArborModSEnum href "../AnnArborModSEnum"
    

        
      Staging : group
        
          
    
        
        
        Staging --> "*" GroupEnum : group
        click GroupEnum href "../GroupEnum"
    

        
      Staging : honest_broker_subject_id
        
      Staging : stage
        
          
    
        
        
        Staging --> "*" StageEnum : stage
        click StageEnum href "../StageEnum"
    

        
      Staging : time_period_submitter_id
        
      Staging : tnm_finding
        
          
    
        
        
        Staging --> "*" TnmFindingEnum : tnm_finding
        click TnmFindingEnum href "../TnmFindingEnum"
    

        
      
```




<!-- no inheritance hierarchy -->


## Slots

| Name | Cardinality and Range | Description | Inheritance |
| ---  | --- | --- | --- |
| [honest_broker_subject_id](honest_broker_subject_id.md) | * <br/> [String](String.md) |  | direct |
| [age_at_staging](age_at_staging.md) | * <br/> [Integer](Integer.md) |  | direct |
| [time_period_submitter_id](time_period_submitter_id.md) | * <br/> [String](String.md) |  | direct |
| [stage](stage.md) | * <br/> [StageEnum](StageEnum.md) |  | direct |
| [ann_arbor_mod_ab](ann_arbor_mod_ab.md) | * <br/> [AnnArborModAbEnum](AnnArborModAbEnum.md) |  | direct |
| [ann_arbor_mod_e](ann_arbor_mod_e.md) | * <br/> [AnnArborModEEnum](AnnArborModEEnum.md) |  | direct |
| [ann_arbor_mod_s](ann_arbor_mod_s.md) | * <br/> [AnnArborModSEnum](AnnArborModSEnum.md) |  | direct |
| [tnm_finding](tnm_finding.md) | * <br/> [TnmFindingEnum](TnmFindingEnum.md) |  | direct |
| [group](group.md) | * <br/> [GroupEnum](GroupEnum.md) |  | direct |









## Comments

* D4CGNote: One observation/row per STAGE when instantiated.

## Identifier and Mapping Information





### Annotations

| property | value |
| --- | --- |
| domain | disease_attributes |
| sequence_group | 23000000 |




### Schema Source


* from schema: https://example.org/pcdc/schema




## Mappings

| Mapping Type | Mapped Value |
| ---  | ---  |
| self | pcdc:Staging |
| native | pcdc:Staging |







## LinkML Source

<!-- TODO: investigate https://stackoverflow.com/questions/37606292/how-to-create-tabbed-code-blocks-in-mkdocs-or-sphinx -->

### Direct

<details>
```yaml
name: Staging
extensions:
  provenance:
    tag: provenance
    value:
    - agent: mwatkins
      entity: pcdc.Staging
      type: authored
      method: script
      description: Initializing PCDC Data Model LinkML schema.
      date: '20250808'
annotations:
  domain:
    tag: domain
    value: disease_attributes
  sequence_group:
    tag: sequence_group
    value: '23000000'
comments:
- 'D4CGNote: One observation/row per STAGE when instantiated.'
from_schema: https://example.org/pcdc/schema
slots:
- honest_broker_subject_id
- age_at_staging
- time_period_submitter_id
- stage
- ann_arbor_mod_ab
- ann_arbor_mod_e
- ann_arbor_mod_s
- tnm_finding
- group

```
</details>

### Induced

<details>
```yaml
name: Staging
extensions:
  provenance:
    tag: provenance
    value:
    - agent: mwatkins
      entity: pcdc.Staging
      type: authored
      method: script
      description: Initializing PCDC Data Model LinkML schema.
      date: '20250808'
annotations:
  domain:
    tag: domain
    value: disease_attributes
  sequence_group:
    tag: sequence_group
    value: '23000000'
comments:
- 'D4CGNote: One observation/row per STAGE when instantiated.'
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
    owner: Staging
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
  age_at_staging:
    name: age_at_staging
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.Staging.age_at_staging
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '23002000'
    comments:
    - ''
    from_schema: https://example.org/pcdc/schema
    rank: 1000
    slot_uri: ncit:C177359
    alias: age_at_staging
    owner: Staging
    domain_of:
    - Staging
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
    owner: Staging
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
  stage:
    name: stage
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.Staging.stage
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '23004000'
    comments:
    - ''
    from_schema: https://example.org/pcdc/schema
    rank: 1000
    slot_uri: ncit:C16899
    alias: stage
    owner: Staging
    domain_of:
    - Staging
    range: StageEnum
    required: false
    multivalued: true
  ann_arbor_mod_ab:
    name: ann_arbor_mod_ab
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.Staging.ann_arbor_mod_ab
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '23005000'
    comments:
    - ''
    from_schema: https://example.org/pcdc/schema
    rank: 1000
    slot_uri: ncit:C181839
    alias: ann_arbor_mod_ab
    owner: Staging
    domain_of:
    - Staging
    range: AnnArborModAbEnum
    required: false
    multivalued: true
  ann_arbor_mod_e:
    name: ann_arbor_mod_e
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.Staging.ann_arbor_mod_e
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '23006000'
    comments:
    - ''
    from_schema: https://example.org/pcdc/schema
    rank: 1000
    slot_uri: ncit:C177586
    alias: ann_arbor_mod_e
    owner: Staging
    domain_of:
    - Staging
    range: AnnArborModEEnum
    required: false
    multivalued: true
  ann_arbor_mod_s:
    name: ann_arbor_mod_s
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.Staging.ann_arbor_mod_s
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '23007000'
    comments:
    - ''
    from_schema: https://example.org/pcdc/schema
    rank: 1000
    slot_uri: ncit:C185484
    alias: ann_arbor_mod_s
    owner: Staging
    domain_of:
    - Staging
    range: AnnArborModSEnum
    required: false
    multivalued: true
  tnm_finding:
    name: tnm_finding
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.Staging.tnm_finding
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '23008000'
    comments:
    - ''
    from_schema: https://example.org/pcdc/schema
    rank: 1000
    slot_uri: ''
    alias: tnm_finding
    owner: Staging
    domain_of:
    - Staging
    range: TnmFindingEnum
    required: false
    multivalued: true
  group:
    name: group
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.Staging.group
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '23009000'
    comments:
    - ''
    from_schema: https://example.org/pcdc/schema
    rank: 1000
    slot_uri: ''
    alias: group
    owner: Staging
    domain_of:
    - Staging
    range: GroupEnum
    required: false
    multivalued: true

```
</details>