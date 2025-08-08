

# Class: FunctionTest 



URI: [pcdc:FunctionTest](https://example.org/pcdc/FunctionTest)






```mermaid
 classDiagram
    class FunctionTest
    click FunctionTest href "../FunctionTest"
      FunctionTest : age_at_function_test
        
      FunctionTest : honest_broker_subject_id
        
      FunctionTest : measurement_type
        
          
    
        
        
        FunctionTest --> "*" MeasurementTypeEnum : measurement_type
        click MeasurementTypeEnum href "../MeasurementTypeEnum"
    

        
      FunctionTest : result_numeric
        
      FunctionTest : result_text
        
      FunctionTest : result_unit
        
          
    
        
        
        FunctionTest --> "*" ResultUnitEnum : result_unit
        click ResultUnitEnum href "../ResultUnitEnum"
    

        
      FunctionTest : test
        
          
    
        
        
        FunctionTest --> "*" TestEnum : test
        click TestEnum href "../TestEnum"
    

        
      FunctionTest : time_period_submitter_id
        
      
```




<!-- no inheritance hierarchy -->


## Slots

| Name | Cardinality and Range | Description | Inheritance |
| ---  | --- | --- | --- |
| [honest_broker_subject_id](honest_broker_subject_id.md) | * <br/> [String](String.md) |  | direct |
| [age_at_function_test](age_at_function_test.md) | * <br/> [Integer](Integer.md) |  | direct |
| [time_period_submitter_id](time_period_submitter_id.md) | * <br/> [String](String.md) |  | direct |
| [test](test.md) | * <br/> [TestEnum](TestEnum.md) |  | direct |
| [measurement_type](measurement_type.md) | * <br/> [MeasurementTypeEnum](MeasurementTypeEnum.md) |  | direct |
| [result_text](result_text.md) | * <br/> [String](String.md) |  | direct |
| [result_numeric](result_numeric.md) | * <br/> [Decimal](Decimal.md) |  | direct |
| [result_unit](result_unit.md) | * <br/> [ResultUnitEnum](ResultUnitEnum.md) |  | direct |









## Comments

* D4CGNote: One observation/row per result when instantiated

## Identifier and Mapping Information





### Annotations

| property | value |
| --- | --- |
| domain | testing |
| sequence_group | 20000000 |




### Schema Source


* from schema: https://example.org/pcdc/schema




## Mappings

| Mapping Type | Mapped Value |
| ---  | ---  |
| self | pcdc:FunctionTest |
| native | pcdc:FunctionTest |







## LinkML Source

<!-- TODO: investigate https://stackoverflow.com/questions/37606292/how-to-create-tabbed-code-blocks-in-mkdocs-or-sphinx -->

### Direct

<details>
```yaml
name: FunctionTest
extensions:
  provenance:
    tag: provenance
    value:
    - agent: mwatkins
      entity: pcdc.FunctionTest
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
    value: '20000000'
comments:
- 'D4CGNote: One observation/row per result when instantiated'
from_schema: https://example.org/pcdc/schema
slots:
- honest_broker_subject_id
- age_at_function_test
- time_period_submitter_id
- test
- measurement_type
- result_text
- result_numeric
- result_unit

```
</details>

### Induced

<details>
```yaml
name: FunctionTest
extensions:
  provenance:
    tag: provenance
    value:
    - agent: mwatkins
      entity: pcdc.FunctionTest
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
    value: '20000000'
comments:
- 'D4CGNote: One observation/row per result when instantiated'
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
    owner: FunctionTest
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
  age_at_function_test:
    name: age_at_function_test
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.FunctionTest.age_at_function_test
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '20002000'
    comments:
    - ''
    from_schema: https://example.org/pcdc/schema
    rank: 1000
    slot_uri: ncit:C185624
    alias: age_at_function_test
    owner: FunctionTest
    domain_of:
    - FunctionTest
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
    owner: FunctionTest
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
  test:
    name: test
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.LaboratoryTest.test
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '17005000'
    comments:
    - ''
    from_schema: https://example.org/pcdc/schema
    rank: 1000
    slot_uri: ncit:C117142
    alias: test
    owner: FunctionTest
    domain_of:
    - LaboratoryTest
    - FunctionTest
    range: TestEnum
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
    owner: FunctionTest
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
    owner: FunctionTest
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
    owner: FunctionTest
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
    owner: FunctionTest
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