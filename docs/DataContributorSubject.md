

# Class: DataContributorSubject 



URI: [pcdc:DataContributorSubject](https://example.org/pcdc/DataContributorSubject)






```mermaid
 classDiagram
    class DataContributorSubject
    click DataContributorSubject href "../DataContributorSubject"
      DataContributorSubject : data_contributor_id
        
          
    
        
        
        DataContributorSubject --> "*" DataContributorIdEnum : data_contributor_id
        click DataContributorIdEnum href "../DataContributorIdEnum"
    

        
      DataContributorSubject : honest_broker_subject_id
        
      
```




<!-- no inheritance hierarchy -->


## Slots

| Name | Cardinality and Range | Description | Inheritance |
| ---  | --- | --- | --- |
| [honest_broker_subject_id](honest_broker_subject_id.md) | * <br/> [String](String.md) |  | direct |
| [data_contributor_id](data_contributor_id.md) | * <br/> [DataContributorIdEnum](DataContributorIdEnum.md) |  | direct |









## Comments

* D4CGNote: One observation/row per patient

## Identifier and Mapping Information





### Annotations

| property | value |
| --- | --- |
| domain | demographics |
| sequence_group | 10000000 |




### Schema Source


* from schema: https://example.org/pcdc/schema




## Mappings

| Mapping Type | Mapped Value |
| ---  | ---  |
| self | pcdc:DataContributorSubject |
| native | pcdc:DataContributorSubject |







## LinkML Source

<!-- TODO: investigate https://stackoverflow.com/questions/37606292/how-to-create-tabbed-code-blocks-in-mkdocs-or-sphinx -->

### Direct

<details>
```yaml
name: DataContributorSubject
extensions:
  provenance:
    tag: provenance
    value:
    - agent: mwatkins
      entity: pcdc.DataContributorSubject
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
    value: '10000000'
comments:
- 'D4CGNote: One observation/row per patient'
from_schema: https://example.org/pcdc/schema
slots:
- honest_broker_subject_id
- data_contributor_id

```
</details>

### Induced

<details>
```yaml
name: DataContributorSubject
extensions:
  provenance:
    tag: provenance
    value:
    - agent: mwatkins
      entity: pcdc.DataContributorSubject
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
    value: '10000000'
comments:
- 'D4CGNote: One observation/row per patient'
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
    owner: DataContributorSubject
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
  data_contributor_id:
    name: data_contributor_id
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.DataContributorSubject.data_contributor_id
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '10002000'
    comments:
    - ''
    from_schema: https://example.org/pcdc/schema
    rank: 1000
    slot_uri: ncit:C168950
    alias: data_contributor_id
    owner: DataContributorSubject
    domain_of:
    - DataContributorSubject
    range: DataContributorIdEnum
    required: false
    multivalued: true

```
</details>