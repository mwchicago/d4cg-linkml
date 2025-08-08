

# Class: FamilyMedicalHistory 



URI: [pcdc:FamilyMedicalHistory](https://example.org/pcdc/FamilyMedicalHistory)






```mermaid
 classDiagram
    class FamilyMedicalHistory
    click FamilyMedicalHistory href "../FamilyMedicalHistory"
      FamilyMedicalHistory : condition
        
      FamilyMedicalHistory : condition_status
        
          
    
        
        
        FamilyMedicalHistory --> "*" ConditionStatusEnum : condition_status
        click ConditionStatusEnum href "../ConditionStatusEnum"
    

        
      FamilyMedicalHistory : honest_broker_subject_id
        
      FamilyMedicalHistory : relation
        
          
    
        
        
        FamilyMedicalHistory --> "*" RelationEnum : relation
        click RelationEnum href "../RelationEnum"
    

        
      
```




<!-- no inheritance hierarchy -->


## Slots

| Name | Cardinality and Range | Description | Inheritance |
| ---  | --- | --- | --- |
| [honest_broker_subject_id](honest_broker_subject_id.md) | * <br/> [String](String.md) |  | direct |
| [condition_status](condition_status.md) | * <br/> [ConditionStatusEnum](ConditionStatusEnum.md) |  | direct |
| [condition](condition.md) | * <br/> [String](String.md) |  | direct |
| [relation](relation.md) | * <br/> [RelationEnum](RelationEnum.md) |  | direct |









## Comments

* D4CGNote: One observation/row per CONDITION when instantiated

## Identifier and Mapping Information





### Annotations

| property | value |
| --- | --- |
| domain | demographics |
| sequence_group | 15000000 |




### Schema Source


* from schema: https://example.org/pcdc/schema




## Mappings

| Mapping Type | Mapped Value |
| ---  | ---  |
| self | pcdc:FamilyMedicalHistory |
| native | pcdc:FamilyMedicalHistory |







## LinkML Source

<!-- TODO: investigate https://stackoverflow.com/questions/37606292/how-to-create-tabbed-code-blocks-in-mkdocs-or-sphinx -->

### Direct

<details>
```yaml
name: FamilyMedicalHistory
extensions:
  provenance:
    tag: provenance
    value:
    - agent: mwatkins
      entity: pcdc.FamilyMedicalHistory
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
    value: '15000000'
comments:
- 'D4CGNote: One observation/row per CONDITION when instantiated'
from_schema: https://example.org/pcdc/schema
slots:
- honest_broker_subject_id
- condition_status
- condition
- relation

```
</details>

### Induced

<details>
```yaml
name: FamilyMedicalHistory
extensions:
  provenance:
    tag: provenance
    value:
    - agent: mwatkins
      entity: pcdc.FamilyMedicalHistory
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
    value: '15000000'
comments:
- 'D4CGNote: One observation/row per CONDITION when instantiated'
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
    owner: FamilyMedicalHistory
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
  condition_status:
    name: condition_status
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.FamilyMedicalHistory.condition_status
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '15002000'
    comments:
    - ''
    from_schema: https://example.org/pcdc/schema
    rank: 1000
    slot_uri: ncit:C17726
    alias: condition_status
    owner: FamilyMedicalHistory
    domain_of:
    - FamilyMedicalHistory
    range: ConditionStatusEnum
    required: false
    multivalued: true
  condition:
    name: condition
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.FamilyMedicalHistory.condition
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '15003000'
    comments:
    - ''
    from_schema: https://example.org/pcdc/schema
    rank: 1000
    slot_uri: ncit:C185318
    alias: condition
    owner: FamilyMedicalHistory
    domain_of:
    - FamilyMedicalHistory
    range: string
    required: false
    multivalued: true
  relation:
    name: relation
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.FamilyMedicalHistory.relation
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '15004000'
    comments:
    - ''
    from_schema: https://example.org/pcdc/schema
    rank: 1000
    slot_uri: ncit:C21480
    alias: relation
    owner: FamilyMedicalHistory
    domain_of:
    - FamilyMedicalHistory
    range: RelationEnum
    required: false
    multivalued: true

```
</details>