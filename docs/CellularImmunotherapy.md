

# Class: CellularImmunotherapy 



URI: [pcdc:CellularImmunotherapy](https://example.org/pcdc/CellularImmunotherapy)






```mermaid
 classDiagram
    class CellularImmunotherapy
    click CellularImmunotherapy href "../CellularImmunotherapy"
      CellularImmunotherapy : age_at_cimt_start
        
      CellularImmunotherapy : honest_broker_subject_id
        
      CellularImmunotherapy : time_period_submitter_id
        
      CellularImmunotherapy : type
        
          
    
        
        
        CellularImmunotherapy --> "*" TypeEnum : type
        click TypeEnum href "../TypeEnum"
    

        
      
```




<!-- no inheritance hierarchy -->


## Slots

| Name | Cardinality and Range | Description | Inheritance |
| ---  | --- | --- | --- |
| [honest_broker_subject_id](honest_broker_subject_id.md) | * <br/> [String](String.md) |  | direct |
| [age_at_cimt_start](age_at_cimt_start.md) | * <br/> [Integer](Integer.md) |  | direct |
| [time_period_submitter_id](time_period_submitter_id.md) | * <br/> [String](String.md) |  | direct |
| [type](type.md) | * <br/> [TypeEnum](TypeEnum.md) |  | direct |









## Comments

* D4CGNote: One observation/row per infusion when instantiated.

## Identifier and Mapping Information





### Annotations

| property | value |
| --- | --- |
| domain | intervention |
| sequence_group | 32000000 |




### Schema Source


* from schema: https://example.org/pcdc/schema




## Mappings

| Mapping Type | Mapped Value |
| ---  | ---  |
| self | pcdc:CellularImmunotherapy |
| native | pcdc:CellularImmunotherapy |







## LinkML Source

<!-- TODO: investigate https://stackoverflow.com/questions/37606292/how-to-create-tabbed-code-blocks-in-mkdocs-or-sphinx -->

### Direct

<details>
```yaml
name: CellularImmunotherapy
extensions:
  provenance:
    tag: provenance
    value:
    - agent: mwatkins
      entity: pcdc.CellularImmunotherapy
      type: authored
      method: script
      description: Initializing PCDC Data Model LinkML schema.
      date: '20250808'
annotations:
  domain:
    tag: domain
    value: intervention
  sequence_group:
    tag: sequence_group
    value: '32000000'
comments:
- 'D4CGNote: One observation/row per infusion when instantiated.'
from_schema: https://example.org/pcdc/schema
slots:
- honest_broker_subject_id
- age_at_cimt_start
- time_period_submitter_id
- type

```
</details>

### Induced

<details>
```yaml
name: CellularImmunotherapy
extensions:
  provenance:
    tag: provenance
    value:
    - agent: mwatkins
      entity: pcdc.CellularImmunotherapy
      type: authored
      method: script
      description: Initializing PCDC Data Model LinkML schema.
      date: '20250808'
annotations:
  domain:
    tag: domain
    value: intervention
  sequence_group:
    tag: sequence_group
    value: '32000000'
comments:
- 'D4CGNote: One observation/row per infusion when instantiated.'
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
    owner: CellularImmunotherapy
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
  age_at_cimt_start:
    name: age_at_cimt_start
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.CellularImmunotherapy.age_at_cimt_start
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '32002000'
    comments:
    - ''
    from_schema: https://example.org/pcdc/schema
    rank: 1000
    slot_uri: ncit:C173195
    alias: age_at_cimt_start
    owner: CellularImmunotherapy
    domain_of:
    - CellularImmunotherapy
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
    owner: CellularImmunotherapy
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
  type:
    name: type
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.TransfusionMedicineProcedure.type
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '31004000'
    comments:
    - ''
    from_schema: https://example.org/pcdc/schema
    rank: 1000
    slot_uri: ncit:C173057
    alias: type
    owner: CellularImmunotherapy
    domain_of:
    - TransfusionMedicineProcedure
    - CellularImmunotherapy
    range: TypeEnum
    required: false
    multivalued: true

```
</details>