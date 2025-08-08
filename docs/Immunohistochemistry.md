

# Class: Immunohistochemistry 



URI: [pcdc:Immunohistochemistry](https://example.org/pcdc/Immunohistochemistry)






```mermaid
 classDiagram
    class Immunohistochemistry
    click Immunohistochemistry href "../Immunohistochemistry"
      Immunohistochemistry : age_at_ihc
        
      Immunohistochemistry : honest_broker_subject_id
        
      Immunohistochemistry : markers
        
          
    
        
        
        Immunohistochemistry --> "*" MarkersEnum : markers
        click MarkersEnum href "../MarkersEnum"
    

        
      Immunohistochemistry : result_numeric
        
      Immunohistochemistry : result_text
        
      Immunohistochemistry : result_unit
        
          
    
        
        
        Immunohistochemistry --> "*" ResultUnitEnum : result_unit
        click ResultUnitEnum href "../ResultUnitEnum"
    

        
      Immunohistochemistry : specimen
        
          
    
        
        
        Immunohistochemistry --> "*" SpecimenEnum : specimen
        click SpecimenEnum href "../SpecimenEnum"
    

        
      Immunohistochemistry : time_period_submitter_id
        
      
```




<!-- no inheritance hierarchy -->


## Slots

| Name | Cardinality and Range | Description | Inheritance |
| ---  | --- | --- | --- |
| [honest_broker_subject_id](honest_broker_subject_id.md) | * <br/> [String](String.md) |  | direct |
| [age_at_ihc](age_at_ihc.md) | * <br/> [Integer](Integer.md) |  | direct |
| [time_period_submitter_id](time_period_submitter_id.md) | * <br/> [String](String.md) |  | direct |
| [markers](markers.md) | * <br/> [MarkersEnum](MarkersEnum.md) |  | direct |
| [specimen](specimen.md) | * <br/> [SpecimenEnum](SpecimenEnum.md) |  | direct |
| [result_text](result_text.md) | * <br/> [String](String.md) |  | direct |
| [result_numeric](result_numeric.md) | * <br/> [Decimal](Decimal.md) |  | direct |
| [result_unit](result_unit.md) | * <br/> [ResultUnitEnum](ResultUnitEnum.md) |  | direct |









## Comments

* D4CGNote: One observation/row per result when instantiated.

## Identifier and Mapping Information





### Annotations

| property | value |
| --- | --- |
| domain | testing |
| sequence_group | 21000000 |




### Schema Source


* from schema: https://example.org/pcdc/schema




## Mappings

| Mapping Type | Mapped Value |
| ---  | ---  |
| self | pcdc:Immunohistochemistry |
| native | pcdc:Immunohistochemistry |







## LinkML Source

<!-- TODO: investigate https://stackoverflow.com/questions/37606292/how-to-create-tabbed-code-blocks-in-mkdocs-or-sphinx -->

### Direct

<details>
```yaml
name: Immunohistochemistry
extensions:
  provenance:
    tag: provenance
    value:
    - agent: mwatkins
      entity: pcdc.Immunohistochemistry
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
    value: '21000000'
comments:
- 'D4CGNote: One observation/row per result when instantiated.'
from_schema: https://example.org/pcdc/schema
slots:
- honest_broker_subject_id
- age_at_ihc
- time_period_submitter_id
- markers
- specimen
- result_text
- result_numeric
- result_unit

```
</details>

### Induced

<details>
```yaml
name: Immunohistochemistry
extensions:
  provenance:
    tag: provenance
    value:
    - agent: mwatkins
      entity: pcdc.Immunohistochemistry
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
    value: '21000000'
comments:
- 'D4CGNote: One observation/row per result when instantiated.'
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
    owner: Immunohistochemistry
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
  age_at_ihc:
    name: age_at_ihc
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.Immunohistochemistry.age_at_ihc
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '21002000'
    comments:
    - ''
    from_schema: https://example.org/pcdc/schema
    rank: 1000
    slot_uri: ncit:C175006
    alias: age_at_ihc
    owner: Immunohistochemistry
    domain_of:
    - Immunohistochemistry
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
    owner: Immunohistochemistry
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
  markers:
    name: markers
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.Immunohistochemistry.markers
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '21004000'
    comments:
    - ''
    from_schema: https://example.org/pcdc/schema
    rank: 1000
    slot_uri: ncit:C51944
    alias: markers
    owner: Immunohistochemistry
    domain_of:
    - Immunohistochemistry
    range: MarkersEnum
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
    owner: Immunohistochemistry
    domain_of:
    - LaboratoryTest
    - GeneticAnalysis
    - Immunohistochemistry
    - MinimalResidualDisease
    range: SpecimenEnum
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
    owner: Immunohistochemistry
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
    owner: Immunohistochemistry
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
    owner: Immunohistochemistry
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