

# Class: DiseaseCharacteristics 



URI: [pcdc:DiseaseCharacteristics](https://example.org/pcdc/DiseaseCharacteristics)






```mermaid
 classDiagram
    class DiseaseCharacteristics
    click DiseaseCharacteristics href "../DiseaseCharacteristics"
      DiseaseCharacteristics : deauville_score
        
          
    
        
        
        DiseaseCharacteristics --> "*" DeauvilleScoreEnum : deauville_score
        click DeauvilleScoreEnum href "../DeauvilleScoreEnum"
    

        
      DiseaseCharacteristics : detection_method
        
          
    
        
        
        DiseaseCharacteristics --> "*" DetectionMethodEnum : detection_method
        click DetectionMethodEnum href "../DetectionMethodEnum"
    

        
      DiseaseCharacteristics : fever
        
          
    
        
        
        DiseaseCharacteristics --> "*" FeverEnum : fever
        click FeverEnum href "../FeverEnum"
    

        
      DiseaseCharacteristics : gts_treatment
        
          
    
        
        
        DiseaseCharacteristics --> "*" GtsTreatmentEnum : gts_treatment
        click GtsTreatmentEnum href "../GtsTreatmentEnum"
    

        
      DiseaseCharacteristics : honest_broker_subject_id
        
      DiseaseCharacteristics : imaging_result
        
          
    
        
        
        DiseaseCharacteristics --> "*" ImagingResultEnum : imaging_result
        click ImagingResultEnum href "../ImagingResultEnum"
    

        
      DiseaseCharacteristics : initial_treatment_category
        
          
    
        
        
        DiseaseCharacteristics --> "*" InitialTreatmentCategoryEnum : initial_treatment_category
        click InitialTreatmentCategoryEnum href "../InitialTreatmentCategoryEnum"
    

        
      DiseaseCharacteristics : mki
        
          
    
        
        
        DiseaseCharacteristics --> "*" MkiEnum : mki
        click MkiEnum href "../MkiEnum"
    

        
      DiseaseCharacteristics : night_sweats
        
          
    
        
        
        DiseaseCharacteristics --> "*" NightSweatsEnum : night_sweats
        click NightSweatsEnum href "../NightSweatsEnum"
    

        
      DiseaseCharacteristics : performance_score
        
          
    
        
        
        DiseaseCharacteristics --> "*" PerformanceScoreEnum : performance_score
        click PerformanceScoreEnum href "../PerformanceScoreEnum"
    

        
      DiseaseCharacteristics : qpet_score
        
      DiseaseCharacteristics : risk_group
        
          
    
        
        
        DiseaseCharacteristics --> "*" RiskGroupEnum : risk_group
        click RiskGroupEnum href "../RiskGroupEnum"
    

        
      DiseaseCharacteristics : time_period_submitter_id
        
      DiseaseCharacteristics : weight_loss
        
          
    
        
        
        DiseaseCharacteristics --> "*" WeightLossEnum : weight_loss
        click WeightLossEnum href "../WeightLossEnum"
    

        
      
```




<!-- no inheritance hierarchy -->


## Slots

| Name | Cardinality and Range | Description | Inheritance |
| ---  | --- | --- | --- |
| [honest_broker_subject_id](honest_broker_subject_id.md) | * <br/> [String](String.md) |  | direct |
| [time_period_submitter_id](time_period_submitter_id.md) | * <br/> [String](String.md) |  | direct |
| [detection_method](detection_method.md) | * <br/> [DetectionMethodEnum](DetectionMethodEnum.md) |  | direct |
| [risk_group](risk_group.md) | * <br/> [RiskGroupEnum](RiskGroupEnum.md) |  | direct |
| [gts_treatment](gts_treatment.md) | * <br/> [GtsTreatmentEnum](GtsTreatmentEnum.md) |  | direct |
| [imaging_result](imaging_result.md) | * <br/> [ImagingResultEnum](ImagingResultEnum.md) |  | direct |
| [deauville_score](deauville_score.md) | * <br/> [DeauvilleScoreEnum](DeauvilleScoreEnum.md) |  | direct |
| [qpet_score](qpet_score.md) | * <br/> [Decimal](Decimal.md) |  | direct |
| [performance_score](performance_score.md) | * <br/> [PerformanceScoreEnum](PerformanceScoreEnum.md) |  | direct |
| [fever](fever.md) | * <br/> [FeverEnum](FeverEnum.md) |  | direct |
| [night_sweats](night_sweats.md) | * <br/> [NightSweatsEnum](NightSweatsEnum.md) |  | direct |
| [weight_loss](weight_loss.md) | * <br/> [WeightLossEnum](WeightLossEnum.md) |  | direct |
| [initial_treatment_category](initial_treatment_category.md) | * <br/> [InitialTreatmentCategoryEnum](InitialTreatmentCategoryEnum.md) |  | direct |
| [mki](mki.md) | * <br/> [MkiEnum](MkiEnum.md) |  | direct |









## Comments

* D4CGNote: One observation/row per characteristic when instantiated.

## Identifier and Mapping Information





### Annotations

| property | value |
| --- | --- |
| domain | disease_attributes |
| sequence_group | 25000000 |




### Schema Source


* from schema: https://example.org/pcdc/schema




## Mappings

| Mapping Type | Mapped Value |
| ---  | ---  |
| self | pcdc:DiseaseCharacteristics |
| native | pcdc:DiseaseCharacteristics |







## LinkML Source

<!-- TODO: investigate https://stackoverflow.com/questions/37606292/how-to-create-tabbed-code-blocks-in-mkdocs-or-sphinx -->

### Direct

<details>
```yaml
name: DiseaseCharacteristics
extensions:
  provenance:
    tag: provenance
    value:
    - agent: mwatkins
      entity: pcdc.DiseaseCharacteristics
      type: authored
      method: script
      description: Initializing PCDC Data Model LinkML schema.
      date: '20250808'
annotations:
  domain:
    tag: domain
    value: disease_attributes
  sequence_group:
    tag: sequence_group
    value: '25000000'
comments:
- 'D4CGNote: One observation/row per characteristic when instantiated.'
from_schema: https://example.org/pcdc/schema
slots:
- honest_broker_subject_id
- time_period_submitter_id
- detection_method
- risk_group
- gts_treatment
- imaging_result
- deauville_score
- qpet_score
- performance_score
- fever
- night_sweats
- weight_loss
- initial_treatment_category
- mki

```
</details>

### Induced

<details>
```yaml
name: DiseaseCharacteristics
extensions:
  provenance:
    tag: provenance
    value:
    - agent: mwatkins
      entity: pcdc.DiseaseCharacteristics
      type: authored
      method: script
      description: Initializing PCDC Data Model LinkML schema.
      date: '20250808'
annotations:
  domain:
    tag: domain
    value: disease_attributes
  sequence_group:
    tag: sequence_group
    value: '25000000'
comments:
- 'D4CGNote: One observation/row per characteristic when instantiated.'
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
    owner: DiseaseCharacteristics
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
    owner: DiseaseCharacteristics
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
  detection_method:
    name: detection_method
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.DiseaseSiteAssessment.detection_method
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '24009000'
    comments:
    - ''
    from_schema: https://example.org/pcdc/schema
    rank: 1000
    slot_uri: ncit:C173262
    alias: detection_method
    owner: DiseaseCharacteristics
    domain_of:
    - DiseaseSiteAssessment
    - DiseaseCharacteristics
    range: DetectionMethodEnum
    required: false
    multivalued: true
  risk_group:
    name: risk_group
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.DiseaseCharacteristics.risk_group
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '25004000'
    comments:
    - ''
    from_schema: https://example.org/pcdc/schema
    rank: 1000
    slot_uri: ''
    alias: risk_group
    owner: DiseaseCharacteristics
    domain_of:
    - DiseaseCharacteristics
    range: RiskGroupEnum
    required: false
    multivalued: true
  gts_treatment:
    name: gts_treatment
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.DiseaseCharacteristics.gts_treatment
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '25005000'
    comments:
    - ''
    from_schema: https://example.org/pcdc/schema
    rank: 1000
    slot_uri: ncit:C177376
    alias: gts_treatment
    owner: DiseaseCharacteristics
    domain_of:
    - DiseaseCharacteristics
    range: GtsTreatmentEnum
    required: false
    multivalued: true
  imaging_result:
    name: imaging_result
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.DiseaseCharacteristics.imaging_result
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '25006000'
    comments:
    - ''
    from_schema: https://example.org/pcdc/schema
    rank: 1000
    slot_uri: ncit:C176708
    alias: imaging_result
    owner: DiseaseCharacteristics
    domain_of:
    - DiseaseCharacteristics
    range: ImagingResultEnum
    required: false
    multivalued: true
  deauville_score:
    name: deauville_score
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.DiseaseCharacteristics.deauville_score
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '25007000'
    comments:
    - ''
    from_schema: https://example.org/pcdc/schema
    rank: 1000
    slot_uri: ncit:C99723
    alias: deauville_score
    owner: DiseaseCharacteristics
    domain_of:
    - DiseaseCharacteristics
    range: DeauvilleScoreEnum
    required: false
    multivalued: true
  qpet_score:
    name: qpet_score
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.DiseaseCharacteristics.qpet_score
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '25008000'
    comments:
    - ''
    from_schema: https://example.org/pcdc/schema
    rank: 1000
    slot_uri: ncit:C185623
    alias: qpet_score
    owner: DiseaseCharacteristics
    domain_of:
    - DiseaseCharacteristics
    range: decimal
    required: false
    multivalued: true
  performance_score:
    name: performance_score
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.DiseaseCharacteristics.performance_score
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '25009000'
    comments:
    - ''
    from_schema: https://example.org/pcdc/schema
    rank: 1000
    slot_uri: ''
    alias: performance_score
    owner: DiseaseCharacteristics
    domain_of:
    - DiseaseCharacteristics
    range: PerformanceScoreEnum
    required: false
    multivalued: true
  fever:
    name: fever
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.DiseaseCharacteristics.fever
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '25010000'
    comments:
    - ''
    from_schema: https://example.org/pcdc/schema
    rank: 1000
    slot_uri: ncit:C3038
    alias: fever
    owner: DiseaseCharacteristics
    domain_of:
    - DiseaseCharacteristics
    range: FeverEnum
    required: false
    multivalued: true
  night_sweats:
    name: night_sweats
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.DiseaseCharacteristics.night_sweats
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '25011000'
    comments:
    - ''
    from_schema: https://example.org/pcdc/schema
    rank: 1000
    slot_uri: ncit:C3279
    alias: night_sweats
    owner: DiseaseCharacteristics
    domain_of:
    - DiseaseCharacteristics
    range: NightSweatsEnum
    required: false
    multivalued: true
  weight_loss:
    name: weight_loss
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.DiseaseCharacteristics.weight_loss
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '25012000'
    comments:
    - ''
    from_schema: https://example.org/pcdc/schema
    rank: 1000
    slot_uri: ncit:C55339
    alias: weight_loss
    owner: DiseaseCharacteristics
    domain_of:
    - DiseaseCharacteristics
    range: WeightLossEnum
    required: false
    multivalued: true
  initial_treatment_category:
    name: initial_treatment_category
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.DiseaseCharacteristics.initial_treatment_category
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '25013000'
    comments:
    - ''
    from_schema: https://example.org/pcdc/schema
    rank: 1000
    slot_uri: ''
    alias: initial_treatment_category
    owner: DiseaseCharacteristics
    domain_of:
    - DiseaseCharacteristics
    range: InitialTreatmentCategoryEnum
    required: false
    multivalued: true
  mki:
    name: mki
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.DiseaseCharacteristics.mki
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '25014000'
    comments:
    - ''
    from_schema: https://example.org/pcdc/schema
    rank: 1000
    slot_uri: ''
    alias: mki
    owner: DiseaseCharacteristics
    domain_of:
    - DiseaseCharacteristics
    range: MkiEnum
    required: false
    multivalued: true

```
</details>