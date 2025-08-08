

# Class: LaboratoryTest 



URI: [pcdc:LaboratoryTest](https://example.org/pcdc/LaboratoryTest)






```mermaid
 classDiagram
    class LaboratoryTest
    click LaboratoryTest href "../LaboratoryTest"
      LaboratoryTest : age_at_lab
        
      LaboratoryTest : category
        
          
    
        
        
        LaboratoryTest --> "*" CategoryEnum : category
        click CategoryEnum href "../CategoryEnum"
    

        
      LaboratoryTest : honest_broker_subject_id
        
      LaboratoryTest : method
        
          
    
        
        
        LaboratoryTest --> "*" MethodEnum : method
        click MethodEnum href "../MethodEnum"
    

        
      LaboratoryTest : pmid_ref
        
      LaboratoryTest : result
        
          
    
        
        
        LaboratoryTest --> "*" ResultEnum : result
        click ResultEnum href "../ResultEnum"
    

        
      LaboratoryTest : result_numeric
        
      LaboratoryTest : result_text
        
      LaboratoryTest : result_unit
        
          
    
        
        
        LaboratoryTest --> "*" ResultUnitEnum : result_unit
        click ResultUnitEnum href "../ResultUnitEnum"
    

        
      LaboratoryTest : seq_method
        
          
    
        
        
        LaboratoryTest --> "*" SeqMethodEnum : seq_method
        click SeqMethodEnum href "../SeqMethodEnum"
    

        
      LaboratoryTest : specimen
        
          
    
        
        
        LaboratoryTest --> "*" SpecimenEnum : specimen
        click SpecimenEnum href "../SpecimenEnum"
    

        
      LaboratoryTest : test
        
          
    
        
        
        LaboratoryTest --> "*" TestEnum : test
        click TestEnum href "../TestEnum"
    

        
      LaboratoryTest : threshold_high
        
      LaboratoryTest : threshold_low
        
      LaboratoryTest : time_period_submitter_id
        
      LaboratoryTest : traumatic_tap
        
          
    
        
        
        LaboratoryTest --> "*" TraumaticTapEnum : traumatic_tap
        click TraumaticTapEnum href "../TraumaticTapEnum"
    

        
      
```




<!-- no inheritance hierarchy -->


## Slots

| Name | Cardinality and Range | Description | Inheritance |
| ---  | --- | --- | --- |
| [honest_broker_subject_id](honest_broker_subject_id.md) | * <br/> [String](String.md) |  | direct |
| [age_at_lab](age_at_lab.md) | * <br/> [Integer](Integer.md) |  | direct |
| [time_period_submitter_id](time_period_submitter_id.md) | * <br/> [String](String.md) |  | direct |
| [category](category.md) | * <br/> [CategoryEnum](CategoryEnum.md) |  | direct |
| [test](test.md) | * <br/> [TestEnum](TestEnum.md) |  | direct |
| [specimen](specimen.md) | * <br/> [SpecimenEnum](SpecimenEnum.md) |  | direct |
| [method](method.md) | * <br/> [MethodEnum](MethodEnum.md) |  | direct |
| [result](result.md) | * <br/> [ResultEnum](ResultEnum.md) |  | direct |
| [result_text](result_text.md) | * <br/> [String](String.md) |  | direct |
| [result_numeric](result_numeric.md) | * <br/> [Decimal](Decimal.md) |  | direct |
| [result_unit](result_unit.md) | * <br/> [ResultUnitEnum](ResultUnitEnum.md) |  | direct |
| [traumatic_tap](traumatic_tap.md) | * <br/> [TraumaticTapEnum](TraumaticTapEnum.md) |  | direct |
| [seq_method](seq_method.md) | * <br/> [SeqMethodEnum](SeqMethodEnum.md) |  | direct |
| [threshold_high](threshold_high.md) | * <br/> [Decimal](Decimal.md) |  | direct |
| [threshold_low](threshold_low.md) | * <br/> [Decimal](Decimal.md) |  | direct |
| [pmid_ref](pmid_ref.md) | * <br/> [Decimal](Decimal.md) |  | direct |









## Comments

* D4CGNote: One observation/row per result when instantiated

## Identifier and Mapping Information





### Annotations

| property | value |
| --- | --- |
| domain | testing |
| sequence_group | 17000000 |




### Schema Source


* from schema: https://example.org/pcdc/schema




## Mappings

| Mapping Type | Mapped Value |
| ---  | ---  |
| self | pcdc:LaboratoryTest |
| native | pcdc:LaboratoryTest |







## LinkML Source

<!-- TODO: investigate https://stackoverflow.com/questions/37606292/how-to-create-tabbed-code-blocks-in-mkdocs-or-sphinx -->

### Direct

<details>
```yaml
name: LaboratoryTest
extensions:
  provenance:
    tag: provenance
    value:
    - agent: mwatkins
      entity: pcdc.LaboratoryTest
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
    value: '17000000'
comments:
- 'D4CGNote: One observation/row per result when instantiated'
from_schema: https://example.org/pcdc/schema
slots:
- honest_broker_subject_id
- age_at_lab
- time_period_submitter_id
- category
- test
- specimen
- method
- result
- result_text
- result_numeric
- result_unit
- traumatic_tap
- seq_method
- threshold_high
- threshold_low
- pmid_ref

```
</details>

### Induced

<details>
```yaml
name: LaboratoryTest
extensions:
  provenance:
    tag: provenance
    value:
    - agent: mwatkins
      entity: pcdc.LaboratoryTest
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
    value: '17000000'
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
    owner: LaboratoryTest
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
  age_at_lab:
    name: age_at_lab
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.LaboratoryTest.age_at_lab
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '17002000'
    comments:
    - ''
    from_schema: https://example.org/pcdc/schema
    rank: 1000
    slot_uri: ncit:C172691
    alias: age_at_lab
    owner: LaboratoryTest
    domain_of:
    - LaboratoryTest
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
    owner: LaboratoryTest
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
  category:
    name: category
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.LaboratoryTest.category
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '17004000'
    comments:
    - ''
    from_schema: https://example.org/pcdc/schema
    rank: 1000
    slot_uri: ncit:C83017
    alias: category
    owner: LaboratoryTest
    domain_of:
    - LaboratoryTest
    - Medication
    range: CategoryEnum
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
    owner: LaboratoryTest
    domain_of:
    - LaboratoryTest
    - FunctionTest
    range: TestEnum
    required: false
    multivalued: true
  specimen:
    name: specimen
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.LaboratoryTest.specimen
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '17006000'
    comments:
    - ''
    from_schema: https://example.org/pcdc/schema
    rank: 1000
    slot_uri: ncit:C70713
    alias: specimen
    owner: LaboratoryTest
    domain_of:
    - LaboratoryTest
    - GeneticAnalysis
    - Immunohistochemistry
    - MinimalResidualDisease
    range: SpecimenEnum
    required: false
    multivalued: true
  method:
    name: method
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.LaboratoryTest.method
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '17007000'
    comments:
    - ''
    from_schema: https://example.org/pcdc/schema
    rank: 1000
    slot_uri: ncit:C83312
    alias: method
    owner: LaboratoryTest
    domain_of:
    - LaboratoryTest
    - GeneticAnalysis
    - MinimalResidualDisease
    range: MethodEnum
    required: false
    multivalued: true
  result:
    name: result
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.LaboratoryTest.result
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '17008000'
    comments:
    - ''
    from_schema: https://example.org/pcdc/schema
    rank: 1000
    slot_uri: ncit:C36292
    alias: result
    owner: LaboratoryTest
    domain_of:
    - LaboratoryTest
    range: ResultEnum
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
    owner: LaboratoryTest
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
    owner: LaboratoryTest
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
    owner: LaboratoryTest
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
  traumatic_tap:
    name: traumatic_tap
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.LaboratoryTest.traumatic_tap
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '17012000'
    comments:
    - ''
    from_schema: https://example.org/pcdc/schema
    rank: 1000
    slot_uri: ncit:C168879
    alias: traumatic_tap
    owner: LaboratoryTest
    domain_of:
    - LaboratoryTest
    range: TraumaticTapEnum
    required: false
    multivalued: true
  seq_method:
    name: seq_method
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.LaboratoryTest.seq_method
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '17013000'
    comments:
    - ''
    from_schema: https://example.org/pcdc/schema
    rank: 1000
    slot_uri: ncit:C49142
    alias: seq_method
    owner: LaboratoryTest
    domain_of:
    - LaboratoryTest
    range: SeqMethodEnum
    required: false
    multivalued: true
  threshold_high:
    name: threshold_high
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.LaboratoryTest.threshold_high
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '17014000'
    comments:
    - ''
    from_schema: https://example.org/pcdc/schema
    rank: 1000
    slot_uri: ncit:C177365
    alias: threshold_high
    owner: LaboratoryTest
    domain_of:
    - LaboratoryTest
    range: decimal
    required: false
    multivalued: true
  threshold_low:
    name: threshold_low
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.LaboratoryTest.threshold_low
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '17015000'
    comments:
    - ''
    from_schema: https://example.org/pcdc/schema
    rank: 1000
    slot_uri: ncit:C177366
    alias: threshold_low
    owner: LaboratoryTest
    domain_of:
    - LaboratoryTest
    range: decimal
    required: false
    multivalued: true
  pmid_ref:
    name: pmid_ref
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.LaboratoryTest.pmid_ref
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '17016000'
    comments:
    - ''
    from_schema: https://example.org/pcdc/schema
    rank: 1000
    slot_uri: ncit:C127797
    alias: pmid_ref
    owner: LaboratoryTest
    domain_of:
    - LaboratoryTest
    range: decimal
    required: false
    multivalued: true

```
</details>