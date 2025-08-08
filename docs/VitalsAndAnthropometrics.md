

# Class: VitalsAndAnthropometrics 



URI: [pcdc:VitalsAndAnthropometrics](https://example.org/pcdc/VitalsAndAnthropometrics)






```mermaid
 classDiagram
    class VitalsAndAnthropometrics
    click VitalsAndAnthropometrics href "../VitalsAndAnthropometrics"
      VitalsAndAnthropometrics : age_at_measurement
        
      VitalsAndAnthropometrics : honest_broker_subject_id
        
      VitalsAndAnthropometrics : measurement_type
        
          
    
        
        
        VitalsAndAnthropometrics --> "*" MeasurementTypeEnum : measurement_type
        click MeasurementTypeEnum href "../MeasurementTypeEnum"
    

        
      VitalsAndAnthropometrics : result_numeric
        
      VitalsAndAnthropometrics : result_text
        
      VitalsAndAnthropometrics : result_unit
        
          
    
        
        
        VitalsAndAnthropometrics --> "*" ResultUnitEnum : result_unit
        click ResultUnitEnum href "../ResultUnitEnum"
    

        
      VitalsAndAnthropometrics : time_period_submitter_id
        
      
```




<!-- no inheritance hierarchy -->


## Slots

| Name | Cardinality and Range | Description | Inheritance |
| ---  | --- | --- | --- |
| [honest_broker_subject_id](honest_broker_subject_id.md) | * <br/> [String](String.md) |  | direct |
| [age_at_measurement](age_at_measurement.md) | * <br/> [Integer](Integer.md) |  | direct |
| [time_period_submitter_id](time_period_submitter_id.md) | * <br/> [String](String.md) |  | direct |
| [measurement_type](measurement_type.md) | * <br/> [MeasurementTypeEnum](MeasurementTypeEnum.md) |  | direct |
| [result_text](result_text.md) | * <br/> [String](String.md) |  | direct |
| [result_numeric](result_numeric.md) | * <br/> [Decimal](Decimal.md) |  | direct |
| [result_unit](result_unit.md) | * <br/> [ResultUnitEnum](ResultUnitEnum.md) |  | direct |









## Comments

* D4CGNote: One observation/row per measurement when instantiated

## Identifier and Mapping Information





### Annotations

| property | value |
| --- | --- |
| domain | testing |
| sequence_group | 16000000 |




### Schema Source


* from schema: https://example.org/pcdc/schema




## Mappings

| Mapping Type | Mapped Value |
| ---  | ---  |
| self | pcdc:VitalsAndAnthropometrics |
| native | pcdc:VitalsAndAnthropometrics |







## LinkML Source

<!-- TODO: investigate https://stackoverflow.com/questions/37606292/how-to-create-tabbed-code-blocks-in-mkdocs-or-sphinx -->

### Direct

<details>
```yaml
name: VitalsAndAnthropometrics
extensions:
  provenance:
    tag: provenance
    value:
    - agent: mwatkins
      entity: pcdc.VitalsAndAnthropometrics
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
    value: '16000000'
comments:
- 'D4CGNote: One observation/row per measurement when instantiated'
from_schema: https://example.org/pcdc/schema
slots:
- honest_broker_subject_id
- age_at_measurement
- time_period_submitter_id
- measurement_type
- result_text
- result_numeric
- result_unit

```
</details>

### Induced

<details>
```yaml
name: VitalsAndAnthropometrics
extensions:
  provenance:
    tag: provenance
    value:
    - agent: mwatkins
      entity: pcdc.VitalsAndAnthropometrics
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
    value: '16000000'
comments:
- 'D4CGNote: One observation/row per measurement when instantiated'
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
    owner: VitalsAndAnthropometrics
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
  age_at_measurement:
    name: age_at_measurement
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.VitalsAndAnthropometrics.age_at_measurement
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '16002000'
    comments:
    - ''
    from_schema: https://example.org/pcdc/schema
    rank: 1000
    slot_uri: ncit:C154628
    alias: age_at_measurement
    owner: VitalsAndAnthropometrics
    domain_of:
    - VitalsAndAnthropometrics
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
    owner: VitalsAndAnthropometrics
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
  measurement_type:
    name: measurement_type
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.VitalsAndAnthropometrics.measurement_type
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '16004000'
    comments:
    - ''
    from_schema: https://example.org/pcdc/schema
    rank: 1000
    slot_uri: ncit:C49672
    alias: measurement_type
    owner: VitalsAndAnthropometrics
    domain_of:
    - VitalsAndAnthropometrics
    - FunctionTest
    range: MeasurementTypeEnum
    required: false
    multivalued: true
  result_text:
    name: result_text
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.VitalsAndAnthropometrics.result_text
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '16005000'
    comments:
    - ''
    from_schema: https://example.org/pcdc/schema
    rank: 1000
    slot_uri: ncit:C173522
    alias: result_text
    owner: VitalsAndAnthropometrics
    domain_of:
    - VitalsAndAnthropometrics
    - LaboratoryTest
    - FunctionTest
    - Immunohistochemistry
    - Diagnosis
    - MinimalResidualDisease
    range: string
    required: false
    multivalued: true
  result_numeric:
    name: result_numeric
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.VitalsAndAnthropometrics.result_numeric
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '16006000'
    comments:
    - ''
    from_schema: https://example.org/pcdc/schema
    rank: 1000
    slot_uri: ncit:C173268
    alias: result_numeric
    owner: VitalsAndAnthropometrics
    domain_of:
    - VitalsAndAnthropometrics
    - LaboratoryTest
    - FunctionTest
    - Immunohistochemistry
    - Diagnosis
    - MinimalResidualDisease
    range: decimal
    required: false
    multivalued: true
  result_unit:
    name: result_unit
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.VitalsAndAnthropometrics.result_unit
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '16007000'
    comments:
    - 'D4CGNote: <mandatory_if>''RESULT_NUMERIC'' not null</mandatory_if>'
    from_schema: https://example.org/pcdc/schema
    rank: 1000
    slot_uri: ncit:C49675
    alias: result_unit
    owner: VitalsAndAnthropometrics
    domain_of:
    - VitalsAndAnthropometrics
    - LaboratoryTest
    - FunctionTest
    - Immunohistochemistry
    - Diagnosis
    - MinimalResidualDisease
    range: ResultUnitEnum
    required: false
    multivalued: true

```
</details>