

# Class: MinimalResidualDisease 



URI: [pcdc:MinimalResidualDisease](https://example.org/pcdc/MinimalResidualDisease)






```mermaid
 classDiagram
    class MinimalResidualDisease
    click MinimalResidualDisease href "../MinimalResidualDisease"
      MinimalResidualDisease : age_at_mrd_assessment
        
      MinimalResidualDisease : honest_broker_subject_id
        
      MinimalResidualDisease : method
        
          
    
        
        
        MinimalResidualDisease --> "*" MethodEnum : method
        click MethodEnum href "../MethodEnum"
    

        
      MinimalResidualDisease : molecular_markers
        
          
    
        
        
        MinimalResidualDisease --> "*" MolecularMarkersEnum : molecular_markers
        click MolecularMarkersEnum href "../MolecularMarkersEnum"
    

        
      MinimalResidualDisease : result_numeric
        
      MinimalResidualDisease : result_text
        
      MinimalResidualDisease : result_unit
        
          
    
        
        
        MinimalResidualDisease --> "*" ResultUnitEnum : result_unit
        click ResultUnitEnum href "../ResultUnitEnum"
    

        
      MinimalResidualDisease : sensitivity
        
      MinimalResidualDisease : specimen
        
          
    
        
        
        MinimalResidualDisease --> "*" SpecimenEnum : specimen
        click SpecimenEnum href "../SpecimenEnum"
    

        
      MinimalResidualDisease : time_period_submitter_id
        
      
```




<!-- no inheritance hierarchy -->


## Slots

| Name | Cardinality and Range | Description | Inheritance |
| ---  | --- | --- | --- |
| [honest_broker_subject_id](honest_broker_subject_id.md) | * <br/> [String](String.md) |  | direct |
| [age_at_mrd_assessment](age_at_mrd_assessment.md) | * <br/> [Integer](Integer.md) |  | direct |
| [time_period_submitter_id](time_period_submitter_id.md) | * <br/> [String](String.md) |  | direct |
| [method](method.md) | * <br/> [MethodEnum](MethodEnum.md) |  | direct |
| [result_text](result_text.md) | * <br/> [String](String.md) |  | direct |
| [result_numeric](result_numeric.md) | * <br/> [Decimal](Decimal.md) |  | direct |
| [result_unit](result_unit.md) | * <br/> [ResultUnitEnum](ResultUnitEnum.md) |  | direct |
| [sensitivity](sensitivity.md) | * <br/> [Decimal](Decimal.md) |  | direct |
| [specimen](specimen.md) | * <br/> [SpecimenEnum](SpecimenEnum.md) |  | direct |
| [molecular_markers](molecular_markers.md) | * <br/> [MolecularMarkersEnum](MolecularMarkersEnum.md) |  | direct |









## Comments

* D4CGNote: One observation/row per result when instantiated.

## Identifier and Mapping Information





### Annotations

| property | value |
| --- | --- |
| domain | monitoring |
| sequence_group | 34000000 |




### Schema Source


* from schema: https://example.org/pcdc/schema




## Mappings

| Mapping Type | Mapped Value |
| ---  | ---  |
| self | pcdc:MinimalResidualDisease |
| native | pcdc:MinimalResidualDisease |







## LinkML Source

<!-- TODO: investigate https://stackoverflow.com/questions/37606292/how-to-create-tabbed-code-blocks-in-mkdocs-or-sphinx -->

### Direct

<details>
```yaml
name: MinimalResidualDisease
extensions:
  provenance:
    tag: provenance
    value:
    - agent: mwatkins
      entity: pcdc.MinimalResidualDisease
      type: authored
      method: script
      description: Initializing PCDC Data Model LinkML schema.
      date: '20250808'
annotations:
  domain:
    tag: domain
    value: monitoring
  sequence_group:
    tag: sequence_group
    value: '34000000'
comments:
- 'D4CGNote: One observation/row per result when instantiated.'
from_schema: https://example.org/pcdc/schema
slots:
- honest_broker_subject_id
- age_at_mrd_assessment
- time_period_submitter_id
- method
- result_text
- result_numeric
- result_unit
- sensitivity
- specimen
- molecular_markers

```
</details>

### Induced

<details>
```yaml
name: MinimalResidualDisease
extensions:
  provenance:
    tag: provenance
    value:
    - agent: mwatkins
      entity: pcdc.MinimalResidualDisease
      type: authored
      method: script
      description: Initializing PCDC Data Model LinkML schema.
      date: '20250808'
annotations:
  domain:
    tag: domain
    value: monitoring
  sequence_group:
    tag: sequence_group
    value: '34000000'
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
    owner: MinimalResidualDisease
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
  age_at_mrd_assessment:
    name: age_at_mrd_assessment
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.MinimalResidualDisease.age_at_mrd_assessment
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '34002000'
    comments:
    - ''
    from_schema: https://example.org/pcdc/schema
    rank: 1000
    slot_uri: ncit:C168855
    alias: age_at_mrd_assessment
    owner: MinimalResidualDisease
    domain_of:
    - MinimalResidualDisease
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
    owner: MinimalResidualDisease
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
    owner: MinimalResidualDisease
    domain_of:
    - LaboratoryTest
    - GeneticAnalysis
    - MinimalResidualDisease
    range: MethodEnum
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
    owner: MinimalResidualDisease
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
    owner: MinimalResidualDisease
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
    owner: MinimalResidualDisease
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
  sensitivity:
    name: sensitivity
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.MinimalResidualDisease.sensitivity
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '34008000'
    comments:
    - ''
    from_schema: https://example.org/pcdc/schema
    rank: 1000
    slot_uri: ncit:C168957
    alias: sensitivity
    owner: MinimalResidualDisease
    domain_of:
    - MinimalResidualDisease
    range: decimal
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
    owner: MinimalResidualDisease
    domain_of:
    - LaboratoryTest
    - GeneticAnalysis
    - Immunohistochemistry
    - MinimalResidualDisease
    range: SpecimenEnum
    required: false
    multivalued: true
  molecular_markers:
    name: molecular_markers
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.MinimalResidualDisease.molecular_markers
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '34010000'
    comments:
    - ''
    from_schema: https://example.org/pcdc/schema
    rank: 1000
    slot_uri: ncit:C168895
    alias: molecular_markers
    owner: MinimalResidualDisease
    domain_of:
    - MinimalResidualDisease
    range: MolecularMarkersEnum
    required: false
    multivalued: true

```
</details>