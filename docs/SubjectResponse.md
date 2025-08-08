

# Class: SubjectResponse 



URI: [pcdc:SubjectResponse](https://example.org/pcdc/SubjectResponse)






```mermaid
 classDiagram
    class SubjectResponse
    click SubjectResponse href "../SubjectResponse"
      SubjectResponse : age_at_response
        
      SubjectResponse : anc_at_response
        
      SubjectResponse : anc_threshold_at_response
        
          
    
        
        
        SubjectResponse --> "*" AncThresholdAtResponseEnum : anc_threshold_at_response
        click AncThresholdAtResponseEnum href "../AncThresholdAtResponseEnum"
    

        
      SubjectResponse : bm_analysis_method_at_response
        
          
    
        
        
        SubjectResponse --> "*" BmAnalysisMethodAtResponseEnum : bm_analysis_method_at_response
        click BmAnalysisMethodAtResponseEnum href "../BmAnalysisMethodAtResponseEnum"
    

        
      SubjectResponse : bm_pct_blasts_at_response
        
      SubjectResponse : honest_broker_subject_id
        
      SubjectResponse : interim_response
        
          
    
        
        
        SubjectResponse --> "*" InterimResponseEnum : interim_response
        click InterimResponseEnum href "../InterimResponseEnum"
    

        
      SubjectResponse : necrosis
        
          
    
        
        
        SubjectResponse --> "*" NecrosisEnum : necrosis
        click NecrosisEnum href "../NecrosisEnum"
    

        
      SubjectResponse : necrosis_pct
        
      SubjectResponse : nodular_splenic
        
          
    
        
        
        SubjectResponse --> "*" NodularSplenicEnum : nodular_splenic
        click NodularSplenicEnum href "../NodularSplenicEnum"
    

        
      SubjectResponse : palpable_nodes
        
          
    
        
        
        SubjectResponse --> "*" PalpableNodesEnum : palpable_nodes
        click PalpableNodesEnum href "../PalpableNodesEnum"
    

        
      SubjectResponse : pct_change
        
      SubjectResponse : platelet_count_at_response
        
      SubjectResponse : platelet_threshold_at_response
        
          
    
        
        
        SubjectResponse --> "*" PlateletThresholdAtResponseEnum : platelet_threshold_at_response
        click PlateletThresholdAtResponseEnum href "../PlateletThresholdAtResponseEnum"
    

        
      SubjectResponse : response
        
          
    
        
        
        SubjectResponse --> "*" ResponseEnum : response
        click ResponseEnum href "../ResponseEnum"
    

        
      SubjectResponse : response_category
        
          
    
        
        
        SubjectResponse --> "*" ResponseCategoryEnum : response_category
        click ResponseCategoryEnum href "../ResponseCategoryEnum"
    

        
      SubjectResponse : response_method
        
          
    
        
        
        SubjectResponse --> "*" ResponseMethodEnum : response_method
        click ResponseMethodEnum href "../ResponseMethodEnum"
    

        
      SubjectResponse : response_system
        
          
    
        
        
        SubjectResponse --> "*" ResponseSystemEnum : response_system
        click ResponseSystemEnum href "../ResponseSystemEnum"
    

        
      SubjectResponse : response_system_version
        
      SubjectResponse : symptoms
        
          
    
        
        
        SubjectResponse --> "*" SymptomsEnum : symptoms
        click SymptomsEnum href "../SymptomsEnum"
    

        
      SubjectResponse : time_period_submitter_id
        
      SubjectResponse : tx_prior_response
        
          
    
        
        
        SubjectResponse --> "*" TxPriorResponseEnum : tx_prior_response
        click TxPriorResponseEnum href "../TxPriorResponseEnum"
    

        
      
```




<!-- no inheritance hierarchy -->


## Slots

| Name | Cardinality and Range | Description | Inheritance |
| ---  | --- | --- | --- |
| [honest_broker_subject_id](honest_broker_subject_id.md) | * <br/> [String](String.md) |  | direct |
| [age_at_response](age_at_response.md) | * <br/> [Integer](Integer.md) |  | direct |
| [time_period_submitter_id](time_period_submitter_id.md) | * <br/> [String](String.md) |  | direct |
| [response_category](response_category.md) | * <br/> [ResponseCategoryEnum](ResponseCategoryEnum.md) |  | direct |
| [response](response.md) | * <br/> [ResponseEnum](ResponseEnum.md) |  | direct |
| [bm_pct_blasts_at_response](bm_pct_blasts_at_response.md) | * <br/> [Decimal](Decimal.md) |  | direct |
| [bm_analysis_method_at_response](bm_analysis_method_at_response.md) | * <br/> [BmAnalysisMethodAtResponseEnum](BmAnalysisMethodAtResponseEnum.md) |  | direct |
| [anc_at_response](anc_at_response.md) | * <br/> [Decimal](Decimal.md) |  | direct |
| [anc_threshold_at_response](anc_threshold_at_response.md) | * <br/> [AncThresholdAtResponseEnum](AncThresholdAtResponseEnum.md) |  | direct |
| [platelet_count_at_response](platelet_count_at_response.md) | * <br/> [Decimal](Decimal.md) |  | direct |
| [platelet_threshold_at_response](platelet_threshold_at_response.md) | * <br/> [PlateletThresholdAtResponseEnum](PlateletThresholdAtResponseEnum.md) |  | direct |
| [response_method](response_method.md) | * <br/> [ResponseMethodEnum](ResponseMethodEnum.md) |  | direct |
| [response_system](response_system.md) | * <br/> [ResponseSystemEnum](ResponseSystemEnum.md) |  | direct |
| [response_system_version](response_system_version.md) | * <br/> [String](String.md) |  | direct |
| [interim_response](interim_response.md) | * <br/> [InterimResponseEnum](InterimResponseEnum.md) |  | direct |
| [pct_change](pct_change.md) | * <br/> [Decimal](Decimal.md) |  | direct |
| [symptoms](symptoms.md) | * <br/> [SymptomsEnum](SymptomsEnum.md) |  | direct |
| [palpable_nodes](palpable_nodes.md) | * <br/> [PalpableNodesEnum](PalpableNodesEnum.md) |  | direct |
| [nodular_splenic](nodular_splenic.md) | * <br/> [NodularSplenicEnum](NodularSplenicEnum.md) |  | direct |
| [tx_prior_response](tx_prior_response.md) | * <br/> [TxPriorResponseEnum](TxPriorResponseEnum.md) |  | direct |
| [necrosis](necrosis.md) | * <br/> [NecrosisEnum](NecrosisEnum.md) |  | direct |
| [necrosis_pct](necrosis_pct.md) | * <br/> [Decimal](Decimal.md) |  | direct |









## Comments

* D4CGNote: One observation/row per result when instantiated.

## Identifier and Mapping Information





### Annotations

| property | value |
| --- | --- |
| domain | monitoring |
| sequence_group | 33000000 |




### Schema Source


* from schema: https://example.org/pcdc/schema




## Mappings

| Mapping Type | Mapped Value |
| ---  | ---  |
| self | pcdc:SubjectResponse |
| native | pcdc:SubjectResponse |







## LinkML Source

<!-- TODO: investigate https://stackoverflow.com/questions/37606292/how-to-create-tabbed-code-blocks-in-mkdocs-or-sphinx -->

### Direct

<details>
```yaml
name: SubjectResponse
extensions:
  provenance:
    tag: provenance
    value:
    - agent: mwatkins
      entity: pcdc.SubjectResponse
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
    value: '33000000'
comments:
- 'D4CGNote: One observation/row per result when instantiated.'
from_schema: https://example.org/pcdc/schema
slots:
- honest_broker_subject_id
- age_at_response
- time_period_submitter_id
- response_category
- response
- bm_pct_blasts_at_response
- bm_analysis_method_at_response
- anc_at_response
- anc_threshold_at_response
- platelet_count_at_response
- platelet_threshold_at_response
- response_method
- response_system
- response_system_version
- interim_response
- pct_change
- symptoms
- palpable_nodes
- nodular_splenic
- tx_prior_response
- necrosis
- necrosis_pct

```
</details>

### Induced

<details>
```yaml
name: SubjectResponse
extensions:
  provenance:
    tag: provenance
    value:
    - agent: mwatkins
      entity: pcdc.SubjectResponse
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
    value: '33000000'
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
    owner: SubjectResponse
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
  age_at_response:
    name: age_at_response
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.SubjectResponse.age_at_response
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '33002000'
    comments:
    - ''
    from_schema: https://example.org/pcdc/schema
    rank: 1000
    slot_uri: ncit:C168856
    alias: age_at_response
    owner: SubjectResponse
    domain_of:
    - SubjectResponse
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
    owner: SubjectResponse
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
  response_category:
    name: response_category
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.SubjectResponse.response_category
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '33004000'
    comments:
    - ''
    from_schema: https://example.org/pcdc/schema
    rank: 1000
    slot_uri: ncit:C173306
    alias: response_category
    owner: SubjectResponse
    domain_of:
    - SubjectResponse
    range: ResponseCategoryEnum
    required: false
    multivalued: true
  response:
    name: response
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.SubjectResponse.response
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '33005000'
    comments:
    - ''
    from_schema: https://example.org/pcdc/schema
    rank: 1000
    slot_uri: ncit:C50995
    alias: response
    owner: SubjectResponse
    domain_of:
    - SubjectResponse
    range: ResponseEnum
    required: false
    multivalued: true
  bm_pct_blasts_at_response:
    name: bm_pct_blasts_at_response
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.SubjectResponse.bm_pct_blasts_at_response
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '33006000'
    comments:
    - ''
    from_schema: https://example.org/pcdc/schema
    rank: 1000
    slot_uri: ncit:C168959
    alias: bm_pct_blasts_at_response
    owner: SubjectResponse
    domain_of:
    - SubjectResponse
    range: decimal
    required: false
    multivalued: true
  bm_analysis_method_at_response:
    name: bm_analysis_method_at_response
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.SubjectResponse.bm_analysis_method_at_response
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '33007000'
    comments:
    - ''
    from_schema: https://example.org/pcdc/schema
    rank: 1000
    slot_uri: ncit:C168960
    alias: bm_analysis_method_at_response
    owner: SubjectResponse
    domain_of:
    - SubjectResponse
    range: BmAnalysisMethodAtResponseEnum
    required: false
    multivalued: true
  anc_at_response:
    name: anc_at_response
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.SubjectResponse.anc_at_response
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '33008000'
    comments:
    - ''
    from_schema: https://example.org/pcdc/schema
    rank: 1000
    slot_uri: ncit:C168961
    alias: anc_at_response
    owner: SubjectResponse
    domain_of:
    - SubjectResponse
    range: decimal
    required: false
    multivalued: true
  anc_threshold_at_response:
    name: anc_threshold_at_response
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.SubjectResponse.anc_threshold_at_response
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '33009000'
    comments:
    - ''
    from_schema: https://example.org/pcdc/schema
    rank: 1000
    slot_uri: ncit:C168962
    alias: anc_threshold_at_response
    owner: SubjectResponse
    domain_of:
    - SubjectResponse
    range: AncThresholdAtResponseEnum
    required: false
    multivalued: true
  platelet_count_at_response:
    name: platelet_count_at_response
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.SubjectResponse.platelet_count_at_response
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '33010000'
    comments:
    - ''
    from_schema: https://example.org/pcdc/schema
    rank: 1000
    slot_uri: ncit:C168963
    alias: platelet_count_at_response
    owner: SubjectResponse
    domain_of:
    - SubjectResponse
    range: decimal
    required: false
    multivalued: true
  platelet_threshold_at_response:
    name: platelet_threshold_at_response
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.SubjectResponse.platelet_threshold_at_response
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '33011000'
    comments:
    - ''
    from_schema: https://example.org/pcdc/schema
    rank: 1000
    slot_uri: ncit:C168964
    alias: platelet_threshold_at_response
    owner: SubjectResponse
    domain_of:
    - SubjectResponse
    range: PlateletThresholdAtResponseEnum
    required: false
    multivalued: true
  response_method:
    name: response_method
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.SubjectResponse.response_method
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '33012000'
    comments:
    - ''
    from_schema: https://example.org/pcdc/schema
    rank: 1000
    slot_uri: ncit:C178148
    alias: response_method
    owner: SubjectResponse
    domain_of:
    - SubjectResponse
    range: ResponseMethodEnum
    required: false
    multivalued: true
  response_system:
    name: response_system
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.SubjectResponse.response_system
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '33013000'
    comments:
    - ''
    from_schema: https://example.org/pcdc/schema
    rank: 1000
    slot_uri: ncit:C125932
    alias: response_system
    owner: SubjectResponse
    domain_of:
    - SubjectResponse
    range: ResponseSystemEnum
    required: false
    multivalued: true
  response_system_version:
    name: response_system_version
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.SubjectResponse.response_system_version
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '33014000'
    comments:
    - ''
    from_schema: https://example.org/pcdc/schema
    rank: 1000
    slot_uri: ncit:C175042
    alias: response_system_version
    owner: SubjectResponse
    domain_of:
    - SubjectResponse
    range: string
    required: false
    multivalued: true
  interim_response:
    name: interim_response
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.SubjectResponse.interim_response
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '33015000'
    comments:
    - ''
    from_schema: https://example.org/pcdc/schema
    rank: 1000
    slot_uri: ncit:C185657
    alias: interim_response
    owner: SubjectResponse
    domain_of:
    - SubjectResponse
    range: InterimResponseEnum
    required: false
    multivalued: true
  pct_change:
    name: pct_change
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.SubjectResponse.pct_change
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '33016000'
    comments:
    - ''
    from_schema: https://example.org/pcdc/schema
    rank: 1000
    slot_uri: ncit:C185497
    alias: pct_change
    owner: SubjectResponse
    domain_of:
    - SubjectResponse
    range: decimal
    required: false
    multivalued: true
  symptoms:
    name: symptoms
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.SubjectResponse.symptoms
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '33017000'
    comments:
    - ''
    from_schema: https://example.org/pcdc/schema
    rank: 1000
    slot_uri: ncit:C25269
    alias: symptoms
    owner: SubjectResponse
    domain_of:
    - SubjectResponse
    range: SymptomsEnum
    required: false
    multivalued: true
  palpable_nodes:
    name: palpable_nodes
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.SubjectResponse.palpable_nodes
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '33018000'
    comments:
    - ''
    from_schema: https://example.org/pcdc/schema
    rank: 1000
    slot_uri: ncit:C185660
    alias: palpable_nodes
    owner: SubjectResponse
    domain_of:
    - SubjectResponse
    range: PalpableNodesEnum
    required: false
    multivalued: true
  nodular_splenic:
    name: nodular_splenic
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.DiseaseSiteAssessment.nodular_splenic
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '24029000'
    comments:
    - ''
    from_schema: https://example.org/pcdc/schema
    rank: 1000
    slot_uri: ncit:C185322
    alias: nodular_splenic
    owner: SubjectResponse
    domain_of:
    - DiseaseSiteAssessment
    - SubjectResponse
    range: NodularSplenicEnum
    required: false
    multivalued: true
  tx_prior_response:
    name: tx_prior_response
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.SubjectResponse.tx_prior_response
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '33020000'
    comments:
    - ''
    from_schema: https://example.org/pcdc/schema
    rank: 1000
    slot_uri: ''
    alias: tx_prior_response
    owner: SubjectResponse
    domain_of:
    - SubjectResponse
    range: TxPriorResponseEnum
    required: false
    multivalued: true
  necrosis:
    name: necrosis
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.SubjectResponse.necrosis
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '33021000'
    comments:
    - ''
    from_schema: https://example.org/pcdc/schema
    rank: 1000
    slot_uri: ''
    alias: necrosis
    owner: SubjectResponse
    domain_of:
    - SubjectResponse
    range: NecrosisEnum
    required: false
    multivalued: true
  necrosis_pct:
    name: necrosis_pct
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.SubjectResponse.necrosis_pct
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '33022000'
    comments:
    - ''
    from_schema: https://example.org/pcdc/schema
    rank: 1000
    slot_uri: ''
    alias: necrosis_pct
    owner: SubjectResponse
    domain_of:
    - SubjectResponse
    range: decimal
    required: false
    multivalued: true

```
</details>