

# Class: Biospecimen 



URI: [pcdc:Biospecimen](https://example.org/pcdc/Biospecimen)






```mermaid
 classDiagram
    class Biospecimen
    click Biospecimen href "../Biospecimen"
      Biospecimen : container_type
        
          
    
        
        
        Biospecimen --> "*" ContainerTypeEnum : container_type
        click ContainerTypeEnum href "../ContainerTypeEnum"
    

        
      Biospecimen : honest_broker_subject_id
        
      Biospecimen : media
        
          
    
        
        
        Biospecimen --> "*" MediaEnum : media
        click MediaEnum href "../MediaEnum"
    

        
      
```




<!-- no inheritance hierarchy -->


## Slots

| Name | Cardinality and Range | Description | Inheritance |
| ---  | --- | --- | --- |
| [honest_broker_subject_id](honest_broker_subject_id.md) | * <br/> [String](String.md) |  | direct |
| [container_type](container_type.md) | * <br/> [ContainerTypeEnum](ContainerTypeEnum.md) |  | direct |
| [media](media.md) | * <br/> [MediaEnum](MediaEnum.md) |  | direct |









## Comments

* D4CGNote: One observation/row per biospecimen when instantiated

## Identifier and Mapping Information





### Annotations

| property | value |
| --- | --- |
| domain | testing |
| sequence_group | 19000000 |




### Schema Source


* from schema: https://example.org/pcdc/schema




## Mappings

| Mapping Type | Mapped Value |
| ---  | ---  |
| self | pcdc:Biospecimen |
| native | pcdc:Biospecimen |







## LinkML Source

<!-- TODO: investigate https://stackoverflow.com/questions/37606292/how-to-create-tabbed-code-blocks-in-mkdocs-or-sphinx -->

### Direct

<details>
```yaml
name: Biospecimen
extensions:
  provenance:
    tag: provenance
    value:
    - agent: mwatkins
      entity: pcdc.Biospecimen
      type: authored
      method: script
      description: Initializing PCDC Data Model LinkML schema.
      date: '20250808'
annotations:
  domain:
    tag: domain
    value: testing
  sequence_group:
    tag: sequence_group
    value: '19000000'
comments:
- 'D4CGNote: One observation/row per biospecimen when instantiated'
from_schema: https://example.org/pcdc/schema
slots:
- honest_broker_subject_id
- container_type
- media

```
</details>

### Induced

<details>
```yaml
name: Biospecimen
extensions:
  provenance:
    tag: provenance
    value:
    - agent: mwatkins
      entity: pcdc.Biospecimen
      type: authored
      method: script
      description: Initializing PCDC Data Model LinkML schema.
      date: '20250808'
annotations:
  domain:
    tag: domain
    value: testing
  sequence_group:
    tag: sequence_group
    value: '19000000'
comments:
- 'D4CGNote: One observation/row per biospecimen when instantiated'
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
    owner: Biospecimen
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
  container_type:
    name: container_type
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.Biospecimen.container_type
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '19002000'
    comments:
    - ''
    from_schema: https://example.org/pcdc/schema
    rank: 1000
    slot_uri: ''
    alias: container_type
    owner: Biospecimen
    domain_of:
    - Biospecimen
    range: ContainerTypeEnum
    required: false
    multivalued: true
  media:
    name: media
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.Biospecimen.media
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '19003000'
    comments:
    - ''
    from_schema: https://example.org/pcdc/schema
    rank: 1000
    slot_uri: ''
    alias: media
    owner: Biospecimen
    domain_of:
    - Biospecimen
    range: MediaEnum
    required: false
    multivalued: true

```
</details>