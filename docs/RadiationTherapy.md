

# Class: RadiationTherapy 



URI: [pcdc:RadiationTherapy](https://example.org/pcdc/RadiationTherapy)






```mermaid
 classDiagram
    class RadiationTherapy
    click RadiationTherapy href "../RadiationTherapy"
      RadiationTherapy : age_at_rt_end
        
      RadiationTherapy : age_at_rt_start
        
      RadiationTherapy : boost
        
          
    
        
        
        RadiationTherapy --> "*" BoostEnum : boost
        click BoostEnum href "../BoostEnum"
    

        
      RadiationTherapy : boost_dose
        
      RadiationTherapy : classification
        
          
    
        
        
        RadiationTherapy --> "*" ClassificationEnum : classification
        click ClassificationEnum href "../ClassificationEnum"
    

        
      RadiationTherapy : dose
        
      RadiationTherapy : dose_unit
        
          
    
        
        
        RadiationTherapy --> "*" DoseUnitEnum : dose_unit
        click DoseUnitEnum href "../DoseUnitEnum"
    

        
      RadiationTherapy : energy_type
        
          
    
        
        
        RadiationTherapy --> "*" EnergyTypeEnum : energy_type
        click EnergyTypeEnum href "../EnergyTypeEnum"
    

        
      RadiationTherapy : honest_broker_subject_id
        
      RadiationTherapy : laterality
        
          
    
        
        
        RadiationTherapy --> "*" LateralityEnum : laterality
        click LateralityEnum href "../LateralityEnum"
    

        
      RadiationTherapy : non_protocol_timing
        
          
    
        
        
        RadiationTherapy --> "*" NonProtocolTimingEnum : non_protocol_timing
        click NonProtocolTimingEnum href "../NonProtocolTimingEnum"
    

        
      RadiationTherapy : num_fraction
        
      RadiationTherapy : protocol_radiation_therapy
        
          
    
        
        
        RadiationTherapy --> "*" ProtocolRadiationTherapyEnum : protocol_radiation_therapy
        click ProtocolRadiationTherapyEnum href "../ProtocolRadiationTherapyEnum"
    

        
      RadiationTherapy : site
        
          
    
        
        
        RadiationTherapy --> "*" SiteEnum : site
        click SiteEnum href "../SiteEnum"
    

        
      RadiationTherapy : time_period_submitter_id
        
      
```




<!-- no inheritance hierarchy -->


## Slots

| Name | Cardinality and Range | Description | Inheritance |
| ---  | --- | --- | --- |
| [honest_broker_subject_id](honest_broker_subject_id.md) | * <br/> [String](String.md) |  | direct |
| [age_at_rt_start](age_at_rt_start.md) | * <br/> [Integer](Integer.md) |  | direct |
| [age_at_rt_end](age_at_rt_end.md) | * <br/> [Integer](Integer.md) |  | direct |
| [time_period_submitter_id](time_period_submitter_id.md) | * <br/> [String](String.md) |  | direct |
| [protocol_radiation_therapy](protocol_radiation_therapy.md) | * <br/> [ProtocolRadiationTherapyEnum](ProtocolRadiationTherapyEnum.md) |  | direct |
| [non_protocol_timing](non_protocol_timing.md) | * <br/> [NonProtocolTimingEnum](NonProtocolTimingEnum.md) |  | direct |
| [classification](classification.md) | * <br/> [ClassificationEnum](ClassificationEnum.md) |  | direct |
| [site](site.md) | * <br/> [SiteEnum](SiteEnum.md) |  | direct |
| [laterality](laterality.md) | * <br/> [LateralityEnum](LateralityEnum.md) |  | direct |
| [energy_type](energy_type.md) | * <br/> [EnergyTypeEnum](EnergyTypeEnum.md) |  | direct |
| [dose](dose.md) | * <br/> [Decimal](Decimal.md) |  | direct |
| [dose_unit](dose_unit.md) | * <br/> [DoseUnitEnum](DoseUnitEnum.md) |  | direct |
| [boost](boost.md) | * <br/> [BoostEnum](BoostEnum.md) |  | direct |
| [num_fraction](num_fraction.md) | * <br/> [Decimal](Decimal.md) |  | direct |
| [boost_dose](boost_dose.md) | * <br/> [Decimal](Decimal.md) |  | direct |









## Comments

* D4CGNote: One observation/row per cycle OR course when instantiated.

## Identifier and Mapping Information





### Annotations

| property | value |
| --- | --- |
| domain | intervention |
| sequence_group | 29000000 |




### Schema Source


* from schema: https://example.org/pcdc/schema




## Mappings

| Mapping Type | Mapped Value |
| ---  | ---  |
| self | pcdc:RadiationTherapy |
| native | pcdc:RadiationTherapy |







## LinkML Source

<!-- TODO: investigate https://stackoverflow.com/questions/37606292/how-to-create-tabbed-code-blocks-in-mkdocs-or-sphinx -->

### Direct

<details>
```yaml
name: RadiationTherapy
extensions:
  provenance:
    tag: provenance
    value:
    - agent: mwatkins
      entity: pcdc.RadiationTherapy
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
    value: '29000000'
comments:
- 'D4CGNote: One observation/row per cycle OR course when instantiated.'
from_schema: https://example.org/pcdc/schema
slots:
- honest_broker_subject_id
- age_at_rt_start
- age_at_rt_end
- time_period_submitter_id
- protocol_radiation_therapy
- non_protocol_timing
- classification
- site
- laterality
- energy_type
- dose
- dose_unit
- boost
- num_fraction
- boost_dose

```
</details>

### Induced

<details>
```yaml
name: RadiationTherapy
extensions:
  provenance:
    tag: provenance
    value:
    - agent: mwatkins
      entity: pcdc.RadiationTherapy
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
    value: '29000000'
comments:
- 'D4CGNote: One observation/row per cycle OR course when instantiated.'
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
    owner: RadiationTherapy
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
  age_at_rt_start:
    name: age_at_rt_start
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.RadiationTherapy.age_at_rt_start
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '29002000'
    comments:
    - ''
    from_schema: https://example.org/pcdc/schema
    rank: 1000
    slot_uri: ncit:C172695
    alias: age_at_rt_start
    owner: RadiationTherapy
    domain_of:
    - RadiationTherapy
    range: integer
    required: false
    multivalued: true
  age_at_rt_end:
    name: age_at_rt_end
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.RadiationTherapy.age_at_rt_end
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '29003000'
    comments:
    - ''
    from_schema: https://example.org/pcdc/schema
    rank: 1000
    slot_uri: ncit:C172696
    alias: age_at_rt_end
    owner: RadiationTherapy
    domain_of:
    - RadiationTherapy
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
    owner: RadiationTherapy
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
  protocol_radiation_therapy:
    name: protocol_radiation_therapy
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.RadiationTherapy.protocol_radiation_therapy
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '29005000'
    comments:
    - ''
    from_schema: https://example.org/pcdc/schema
    rank: 1000
    slot_uri: ''
    alias: protocol_radiation_therapy
    owner: RadiationTherapy
    domain_of:
    - RadiationTherapy
    range: ProtocolRadiationTherapyEnum
    required: false
    multivalued: true
  non_protocol_timing:
    name: non_protocol_timing
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.BiopsyAndSurgicalProcedures.non_protocol_timing
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '26005000'
    comments:
    - ''
    from_schema: https://example.org/pcdc/schema
    rank: 1000
    slot_uri: ncit:C175038
    alias: non_protocol_timing
    owner: RadiationTherapy
    domain_of:
    - BiopsyAndSurgicalProcedures
    - Medication
    - RadiationTherapy
    - StemCellTransplant
    range: NonProtocolTimingEnum
    required: false
    multivalued: true
  classification:
    name: classification
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.GeneticAnalysis.classification
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '18049000'
    comments:
    - ''
    from_schema: https://example.org/pcdc/schema
    rank: 1000
    slot_uri: ncit:C174459
    alias: classification
    owner: RadiationTherapy
    domain_of:
    - GeneticAnalysis
    - DiseaseSiteAssessment
    - BiopsyAndSurgicalProcedures
    - RadiationTherapy
    range: ClassificationEnum
    required: false
    multivalued: true
  site:
    name: site
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.DiseaseSiteAssessment.site
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '24011000'
    comments:
    - ''
    from_schema: https://example.org/pcdc/schema
    rank: 1000
    slot_uri: ncit:C173263
    alias: site
    owner: RadiationTherapy
    domain_of:
    - DiseaseSiteAssessment
    - BiopsyAndSurgicalProcedures
    - RadiationTherapy
    range: SiteEnum
    required: false
    multivalued: true
  laterality:
    name: laterality
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.DiseaseSiteAssessment.laterality
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '24013000'
    comments:
    - ''
    from_schema: https://example.org/pcdc/schema
    rank: 1000
    slot_uri: ncit:C119931
    alias: laterality
    owner: RadiationTherapy
    domain_of:
    - DiseaseSiteAssessment
    - BiopsyAndSurgicalProcedures
    - RadiationTherapy
    range: LateralityEnum
    required: false
    multivalued: true
  energy_type:
    name: energy_type
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.RadiationTherapy.energy_type
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '29010000'
    comments:
    - ''
    from_schema: https://example.org/pcdc/schema
    rank: 1000
    slot_uri: ncit:C15213
    alias: energy_type
    owner: RadiationTherapy
    domain_of:
    - RadiationTherapy
    range: EnergyTypeEnum
    required: false
    multivalued: true
  dose:
    name: dose
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.RadiationTherapy.dose
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '29011000'
    comments:
    - ''
    from_schema: https://example.org/pcdc/schema
    rank: 1000
    slot_uri: ncit:C173282
    alias: dose
    owner: RadiationTherapy
    domain_of:
    - RadiationTherapy
    range: decimal
    required: false
    multivalued: true
  dose_unit:
    name: dose_unit
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.RadiationTherapy.dose_unit
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '29012000'
    comments:
    - ''
    from_schema: https://example.org/pcdc/schema
    rank: 1000
    slot_uri: ncit:C18068
    alias: dose_unit
    owner: RadiationTherapy
    domain_of:
    - RadiationTherapy
    range: DoseUnitEnum
    required: false
    multivalued: true
  boost:
    name: boost
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.RadiationTherapy.boost
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '29013000'
    comments:
    - ''
    from_schema: https://example.org/pcdc/schema
    rank: 1000
    slot_uri: ncit:C137812
    alias: boost
    owner: RadiationTherapy
    domain_of:
    - RadiationTherapy
    range: BoostEnum
    required: false
    multivalued: true
  num_fraction:
    name: num_fraction
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.RadiationTherapy.num_fraction
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '29014000'
    comments:
    - ''
    from_schema: https://example.org/pcdc/schema
    rank: 1000
    slot_uri: ncit:C175034
    alias: num_fraction
    owner: RadiationTherapy
    domain_of:
    - RadiationTherapy
    range: decimal
    required: false
    multivalued: true
  boost_dose:
    name: boost_dose
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.RadiationTherapy.boost_dose
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '29015000'
    comments:
    - ''
    from_schema: https://example.org/pcdc/schema
    rank: 1000
    slot_uri: ncit:C185679
    alias: boost_dose
    owner: RadiationTherapy
    domain_of:
    - RadiationTherapy
    range: decimal
    required: false
    multivalued: true

```
</details>