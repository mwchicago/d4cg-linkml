

# Class: TransfusionMedicineProcedure 



URI: [pcdc:TransfusionMedicineProcedure](https://example.org/pcdc/TransfusionMedicineProcedure)






```mermaid
 classDiagram
    class TransfusionMedicineProcedure
    click TransfusionMedicineProcedure href "../TransfusionMedicineProcedure"
      TransfusionMedicineProcedure : age_at_tmp_start
        
      TransfusionMedicineProcedure : honest_broker_subject_id
        
      TransfusionMedicineProcedure : number_units
        
      TransfusionMedicineProcedure : product
        
          
    
        
        
        TransfusionMedicineProcedure --> "*" ProductEnum : product
        click ProductEnum href "../ProductEnum"
    

        
      TransfusionMedicineProcedure : product_type
        
          
    
        
        
        TransfusionMedicineProcedure --> "*" ProductTypeEnum : product_type
        click ProductTypeEnum href "../ProductTypeEnum"
    

        
      TransfusionMedicineProcedure : time_period_submitter_id
        
      TransfusionMedicineProcedure : type
        
          
    
        
        
        TransfusionMedicineProcedure --> "*" TypeEnum : type
        click TypeEnum href "../TypeEnum"
    

        
      
```




<!-- no inheritance hierarchy -->


## Slots

| Name | Cardinality and Range | Description | Inheritance |
| ---  | --- | --- | --- |
| [honest_broker_subject_id](honest_broker_subject_id.md) | * <br/> [String](String.md) |  | direct |
| [age_at_tmp_start](age_at_tmp_start.md) | * <br/> [Integer](Integer.md) |  | direct |
| [time_period_submitter_id](time_period_submitter_id.md) | * <br/> [String](String.md) |  | direct |
| [type](type.md) | * <br/> [TypeEnum](TypeEnum.md) |  | direct |
| [product](product.md) | * <br/> [ProductEnum](ProductEnum.md) |  | direct |
| [product_type](product_type.md) | * <br/> [ProductTypeEnum](ProductTypeEnum.md) |  | direct |
| [number_units](number_units.md) | * <br/> [Decimal](Decimal.md) |  | direct |









## Comments

* D4CGNote: One observation/row per transfusion when instantiated.

## Identifier and Mapping Information





### Annotations

| property | value |
| --- | --- |
| domain | intervention |
| sequence_group | 31000000 |




### Schema Source


* from schema: https://example.org/pcdc/schema




## Mappings

| Mapping Type | Mapped Value |
| ---  | ---  |
| self | pcdc:TransfusionMedicineProcedure |
| native | pcdc:TransfusionMedicineProcedure |







## LinkML Source

<!-- TODO: investigate https://stackoverflow.com/questions/37606292/how-to-create-tabbed-code-blocks-in-mkdocs-or-sphinx -->

### Direct

<details>
```yaml
name: TransfusionMedicineProcedure
extensions:
  provenance:
    tag: provenance
    value:
    - agent: mwatkins
      entity: pcdc.TransfusionMedicineProcedure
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
    value: '31000000'
comments:
- 'D4CGNote: One observation/row per transfusion when instantiated.'
from_schema: https://example.org/pcdc/schema
slots:
- honest_broker_subject_id
- age_at_tmp_start
- time_period_submitter_id
- type
- product
- product_type
- number_units

```
</details>

### Induced

<details>
```yaml
name: TransfusionMedicineProcedure
extensions:
  provenance:
    tag: provenance
    value:
    - agent: mwatkins
      entity: pcdc.TransfusionMedicineProcedure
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
    value: '31000000'
comments:
- 'D4CGNote: One observation/row per transfusion when instantiated.'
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
    owner: TransfusionMedicineProcedure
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
  age_at_tmp_start:
    name: age_at_tmp_start
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.TransfusionMedicineProcedure.age_at_tmp_start
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '31002000'
    comments:
    - ''
    from_schema: https://example.org/pcdc/schema
    rank: 1000
    slot_uri: ncit:C172697
    alias: age_at_tmp_start
    owner: TransfusionMedicineProcedure
    domain_of:
    - TransfusionMedicineProcedure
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
    owner: TransfusionMedicineProcedure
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
    owner: TransfusionMedicineProcedure
    domain_of:
    - TransfusionMedicineProcedure
    - CellularImmunotherapy
    range: TypeEnum
    required: false
    multivalued: true
  product:
    name: product
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.TransfusionMedicineProcedure.product
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '31005000'
    comments:
    - ''
    from_schema: https://example.org/pcdc/schema
    rank: 1000
    slot_uri: ncit:C173287
    alias: product
    owner: TransfusionMedicineProcedure
    domain_of:
    - TransfusionMedicineProcedure
    range: ProductEnum
    required: false
    multivalued: true
  product_type:
    name: product_type
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.TransfusionMedicineProcedure.product_type
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '31006000'
    comments:
    - ''
    from_schema: https://example.org/pcdc/schema
    rank: 1000
    slot_uri: ncit:C185655
    alias: product_type
    owner: TransfusionMedicineProcedure
    domain_of:
    - TransfusionMedicineProcedure
    range: ProductTypeEnum
    required: false
    multivalued: true
  number_units:
    name: number_units
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.TransfusionMedicineProcedure.number_units
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '31007000'
    comments:
    - ''
    from_schema: https://example.org/pcdc/schema
    rank: 1000
    slot_uri: ncit:C185656
    alias: number_units
    owner: TransfusionMedicineProcedure
    domain_of:
    - TransfusionMedicineProcedure
    range: decimal
    required: false
    multivalued: true

```
</details>