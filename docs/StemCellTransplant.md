

# Class: StemCellTransplant 



URI: [pcdc:StemCellTransplant](https://example.org/pcdc/StemCellTransplant)






```mermaid
 classDiagram
    class StemCellTransplant
    click StemCellTransplant href "../StemCellTransplant"
      StemCellTransplant : age_at_sct
        
      StemCellTransplant : cd34_collect
        
      StemCellTransplant : conditioning_type
        
          
    
        
        
        StemCellTransplant --> "*" ConditioningTypeEnum : conditioning_type
        click ConditioningTypeEnum href "../ConditioningTypeEnum"
    

        
      StemCellTransplant : donor_relationship
        
          
    
        
        
        StemCellTransplant --> "*" DonorRelationshipEnum : donor_relationship
        click DonorRelationshipEnum href "../DonorRelationshipEnum"
    

        
      StemCellTransplant : hla_a_result
        
          
    
        
        
        StemCellTransplant --> "*" HlaAResultEnum : hla_a_result
        click HlaAResultEnum href "../HlaAResultEnum"
    

        
      StemCellTransplant : hla_b_result
        
          
    
        
        
        StemCellTransplant --> "*" HlaBResultEnum : hla_b_result
        click HlaBResultEnum href "../HlaBResultEnum"
    

        
      StemCellTransplant : hla_c_result
        
          
    
        
        
        StemCellTransplant --> "*" HlaCResultEnum : hla_c_result
        click HlaCResultEnum href "../HlaCResultEnum"
    

        
      StemCellTransplant : hla_dq_result
        
          
    
        
        
        StemCellTransplant --> "*" HlaDqResultEnum : hla_dq_result
        click HlaDqResultEnum href "../HlaDqResultEnum"
    

        
      StemCellTransplant : hla_drb1_result
        
          
    
        
        
        StemCellTransplant --> "*" HlaDrb1ResultEnum : hla_drb1_result
        click HlaDrb1ResultEnum href "../HlaDrb1ResultEnum"
    

        
      StemCellTransplant : hla_match
        
          
    
        
        
        StemCellTransplant --> "*" HlaMatchEnum : hla_match
        click HlaMatchEnum href "../HlaMatchEnum"
    

        
      StemCellTransplant : honest_broker_subject_id
        
      StemCellTransplant : non_protocol_timing
        
          
    
        
        
        StemCellTransplant --> "*" NonProtocolTimingEnum : non_protocol_timing
        click NonProtocolTimingEnum href "../NonProtocolTimingEnum"
    

        
      StemCellTransplant : number_hla
        
      StemCellTransplant : number_matches
        
      StemCellTransplant : prior_tbi
        
          
    
        
        
        StemCellTransplant --> "*" PriorTbiEnum : prior_tbi
        click PriorTbiEnum href "../PriorTbiEnum"
    

        
      StemCellTransplant : protocol_sct
        
          
    
        
        
        StemCellTransplant --> "*" ProtocolSctEnum : protocol_sct
        click ProtocolSctEnum href "../ProtocolSctEnum"
    

        
      StemCellTransplant : sct_type
        
          
    
        
        
        StemCellTransplant --> "*" SctTypeEnum : sct_type
        click SctTypeEnum href "../SctTypeEnum"
    

        
      StemCellTransplant : stem_cell_source
        
          
    
        
        
        StemCellTransplant --> "*" StemCellSourceEnum : stem_cell_source
        click StemCellSourceEnum href "../StemCellSourceEnum"
    

        
      StemCellTransplant : time_period_submitter_id
        
      StemCellTransplant : total_cycles
        
      
```




<!-- no inheritance hierarchy -->


## Slots

| Name | Cardinality and Range | Description | Inheritance |
| ---  | --- | --- | --- |
| [honest_broker_subject_id](honest_broker_subject_id.md) | * <br/> [String](String.md) |  | direct |
| [age_at_sct](age_at_sct.md) | * <br/> [Integer](Integer.md) |  | direct |
| [time_period_submitter_id](time_period_submitter_id.md) | * <br/> [String](String.md) |  | direct |
| [non_protocol_timing](non_protocol_timing.md) | * <br/> [NonProtocolTimingEnum](NonProtocolTimingEnum.md) |  | direct |
| [protocol_sct](protocol_sct.md) | * <br/> [ProtocolSctEnum](ProtocolSctEnum.md) |  | direct |
| [sct_type](sct_type.md) | * <br/> [SctTypeEnum](SctTypeEnum.md) |  | direct |
| [stem_cell_source](stem_cell_source.md) | * <br/> [StemCellSourceEnum](StemCellSourceEnum.md) |  | direct |
| [donor_relationship](donor_relationship.md) | * <br/> [DonorRelationshipEnum](DonorRelationshipEnum.md) |  | direct |
| [hla_match](hla_match.md) | * <br/> [HlaMatchEnum](HlaMatchEnum.md) |  | direct |
| [number_hla](number_hla.md) | * <br/> [Decimal](Decimal.md) |  | direct |
| [number_matches](number_matches.md) | * <br/> [Decimal](Decimal.md) |  | direct |
| [hla_a_result](hla_a_result.md) | * <br/> [HlaAResultEnum](HlaAResultEnum.md) |  | direct |
| [hla_b_result](hla_b_result.md) | * <br/> [HlaBResultEnum](HlaBResultEnum.md) |  | direct |
| [hla_c_result](hla_c_result.md) | * <br/> [HlaCResultEnum](HlaCResultEnum.md) |  | direct |
| [hla_drb1_result](hla_drb1_result.md) | * <br/> [HlaDrb1ResultEnum](HlaDrb1ResultEnum.md) |  | direct |
| [hla_dq_result](hla_dq_result.md) | * <br/> [HlaDqResultEnum](HlaDqResultEnum.md) |  | direct |
| [conditioning_type](conditioning_type.md) | * <br/> [ConditioningTypeEnum](ConditioningTypeEnum.md) |  | direct |
| [prior_tbi](prior_tbi.md) | * <br/> [PriorTbiEnum](PriorTbiEnum.md) |  | direct |
| [total_cycles](total_cycles.md) | * <br/> [Integer](Integer.md) |  | direct |
| [cd34_collect](cd34_collect.md) | * <br/> [Decimal](Decimal.md) |  | direct |









## Comments

* D4CGNote: One observation/row per SCT when instantiated.

## Identifier and Mapping Information





### Annotations

| property | value |
| --- | --- |
| domain | intervention |
| sequence_group | 30000000 |




### Schema Source


* from schema: https://example.org/pcdc/schema




## Mappings

| Mapping Type | Mapped Value |
| ---  | ---  |
| self | pcdc:StemCellTransplant |
| native | pcdc:StemCellTransplant |







## LinkML Source

<!-- TODO: investigate https://stackoverflow.com/questions/37606292/how-to-create-tabbed-code-blocks-in-mkdocs-or-sphinx -->

### Direct

<details>
```yaml
name: StemCellTransplant
extensions:
  provenance:
    tag: provenance
    value:
    - agent: mwatkins
      entity: pcdc.StemCellTransplant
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
    value: '30000000'
comments:
- 'D4CGNote: One observation/row per SCT when instantiated.'
from_schema: https://example.org/pcdc/schema
slots:
- honest_broker_subject_id
- age_at_sct
- time_period_submitter_id
- non_protocol_timing
- protocol_sct
- sct_type
- stem_cell_source
- donor_relationship
- hla_match
- number_hla
- number_matches
- hla_a_result
- hla_b_result
- hla_c_result
- hla_drb1_result
- hla_dq_result
- conditioning_type
- prior_tbi
- total_cycles
- cd34_collect

```
</details>

### Induced

<details>
```yaml
name: StemCellTransplant
extensions:
  provenance:
    tag: provenance
    value:
    - agent: mwatkins
      entity: pcdc.StemCellTransplant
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
    value: '30000000'
comments:
- 'D4CGNote: One observation/row per SCT when instantiated.'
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
    owner: StemCellTransplant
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
  age_at_sct:
    name: age_at_sct
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.StemCellTransplant.age_at_sct
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '30002000'
    comments:
    - ''
    from_schema: https://example.org/pcdc/schema
    rank: 1000
    slot_uri: ncit:C168853
    alias: age_at_sct
    owner: StemCellTransplant
    domain_of:
    - StemCellTransplant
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
    owner: StemCellTransplant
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
    owner: StemCellTransplant
    domain_of:
    - BiopsyAndSurgicalProcedures
    - Medication
    - RadiationTherapy
    - StemCellTransplant
    range: NonProtocolTimingEnum
    required: false
    multivalued: true
  protocol_sct:
    name: protocol_sct
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.StemCellTransplant.protocol_sct
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '30005000'
    comments:
    - ''
    from_schema: https://example.org/pcdc/schema
    rank: 1000
    slot_uri: ''
    alias: protocol_sct
    owner: StemCellTransplant
    domain_of:
    - StemCellTransplant
    range: ProtocolSctEnum
    required: false
    multivalued: true
  sct_type:
    name: sct_type
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.StemCellTransplant.sct_type
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '30006000'
    comments:
    - ''
    from_schema: https://example.org/pcdc/schema
    rank: 1000
    slot_uri: ncit:C168864
    alias: sct_type
    owner: StemCellTransplant
    domain_of:
    - StemCellTransplant
    range: SctTypeEnum
    required: false
    multivalued: true
  stem_cell_source:
    name: stem_cell_source
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.StemCellTransplant.stem_cell_source
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '30007000'
    comments:
    - ''
    from_schema: https://example.org/pcdc/schema
    rank: 1000
    slot_uri: ncit:C168870
    alias: stem_cell_source
    owner: StemCellTransplant
    domain_of:
    - StemCellTransplant
    range: StemCellSourceEnum
    required: false
    multivalued: true
  donor_relationship:
    name: donor_relationship
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.StemCellTransplant.donor_relationship
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '30008000'
    comments:
    - ''
    from_schema: https://example.org/pcdc/schema
    rank: 1000
    slot_uri: ncit:C168869
    alias: donor_relationship
    owner: StemCellTransplant
    domain_of:
    - StemCellTransplant
    range: DonorRelationshipEnum
    required: false
    multivalued: true
  hla_match:
    name: hla_match
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.StemCellTransplant.hla_match
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '30009000'
    comments:
    - ''
    from_schema: https://example.org/pcdc/schema
    rank: 1000
    slot_uri: ncit:C169009
    alias: hla_match
    owner: StemCellTransplant
    domain_of:
    - StemCellTransplant
    range: HlaMatchEnum
    required: false
    multivalued: true
  number_hla:
    name: number_hla
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.StemCellTransplant.number_hla
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '30010000'
    comments:
    - ''
    from_schema: https://example.org/pcdc/schema
    rank: 1000
    slot_uri: ncit:C173301
    alias: number_hla
    owner: StemCellTransplant
    domain_of:
    - StemCellTransplant
    range: decimal
    required: false
    multivalued: true
  number_matches:
    name: number_matches
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.StemCellTransplant.number_matches
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '30011000'
    comments:
    - ''
    from_schema: https://example.org/pcdc/schema
    rank: 1000
    slot_uri: ncit:C173302
    alias: number_matches
    owner: StemCellTransplant
    domain_of:
    - StemCellTransplant
    range: decimal
    required: false
    multivalued: true
  hla_a_result:
    name: hla_a_result
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.StemCellTransplant.hla_a_result
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '30012000'
    comments:
    - ''
    from_schema: https://example.org/pcdc/schema
    rank: 1000
    slot_uri: ncit:C168923
    alias: hla_a_result
    owner: StemCellTransplant
    domain_of:
    - StemCellTransplant
    range: HlaAResultEnum
    required: false
    multivalued: true
  hla_b_result:
    name: hla_b_result
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.StemCellTransplant.hla_b_result
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '30013000'
    comments:
    - ''
    from_schema: https://example.org/pcdc/schema
    rank: 1000
    slot_uri: ncit:C168924
    alias: hla_b_result
    owner: StemCellTransplant
    domain_of:
    - StemCellTransplant
    range: HlaBResultEnum
    required: false
    multivalued: true
  hla_c_result:
    name: hla_c_result
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.StemCellTransplant.hla_c_result
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '30014000'
    comments:
    - ''
    from_schema: https://example.org/pcdc/schema
    rank: 1000
    slot_uri: ncit:C168925
    alias: hla_c_result
    owner: StemCellTransplant
    domain_of:
    - StemCellTransplant
    range: HlaCResultEnum
    required: false
    multivalued: true
  hla_drb1_result:
    name: hla_drb1_result
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.StemCellTransplant.hla_drb1_result
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '30015000'
    comments:
    - ''
    from_schema: https://example.org/pcdc/schema
    rank: 1000
    slot_uri: ncit:C168926
    alias: hla_drb1_result
    owner: StemCellTransplant
    domain_of:
    - StemCellTransplant
    range: HlaDrb1ResultEnum
    required: false
    multivalued: true
  hla_dq_result:
    name: hla_dq_result
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.StemCellTransplant.hla_dq_result
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '30016000'
    comments:
    - ''
    from_schema: https://example.org/pcdc/schema
    rank: 1000
    slot_uri: ncit:C168927
    alias: hla_dq_result
    owner: StemCellTransplant
    domain_of:
    - StemCellTransplant
    range: HlaDqResultEnum
    required: false
    multivalued: true
  conditioning_type:
    name: conditioning_type
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.StemCellTransplant.conditioning_type
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '30017000'
    comments:
    - ''
    from_schema: https://example.org/pcdc/schema
    rank: 1000
    slot_uri: ncit:C169014
    alias: conditioning_type
    owner: StemCellTransplant
    domain_of:
    - StemCellTransplant
    range: ConditioningTypeEnum
    required: false
    multivalued: true
  prior_tbi:
    name: prior_tbi
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.StemCellTransplant.prior_tbi
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '30018000'
    comments:
    - ''
    from_schema: https://example.org/pcdc/schema
    rank: 1000
    slot_uri: ncit:C15350
    alias: prior_tbi
    owner: StemCellTransplant
    domain_of:
    - StemCellTransplant
    range: PriorTbiEnum
    required: false
    multivalued: true
  total_cycles:
    name: total_cycles
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.StemCellTransplant.total_cycles
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '30019000'
    comments:
    - ''
    from_schema: https://example.org/pcdc/schema
    rank: 1000
    slot_uri: ncit:C177373
    alias: total_cycles
    owner: StemCellTransplant
    domain_of:
    - StemCellTransplant
    range: integer
    required: false
    multivalued: true
  cd34_collect:
    name: cd34_collect
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.StemCellTransplant.cd34_collect
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '30020000'
    comments:
    - ''
    from_schema: https://example.org/pcdc/schema
    rank: 1000
    slot_uri: ncit:C175036
    alias: cd34_collect
    owner: StemCellTransplant
    domain_of:
    - StemCellTransplant
    range: decimal
    required: false
    multivalued: true

```
</details>