

# Class: ProtocolTreatmentModifications 



URI: [pcdc:ProtocolTreatmentModifications](https://example.org/pcdc/ProtocolTreatmentModifications)






```mermaid
 classDiagram
    class ProtocolTreatmentModifications
    click ProtocolTreatmentModifications href "../ProtocolTreatmentModifications"
      ProtocolTreatmentModifications : age_at_modification
        
      ProtocolTreatmentModifications : honest_broker_subject_id
        
      ProtocolTreatmentModifications : modification
        
          
    
        
        
        ProtocolTreatmentModifications --> "*" ModificationEnum : modification
        click ModificationEnum href "../ModificationEnum"
    

        
      ProtocolTreatmentModifications : modification_basis
        
          
    
        
        
        ProtocolTreatmentModifications --> "*" ModificationBasisEnum : modification_basis
        click ModificationBasisEnum href "../ModificationBasisEnum"
    

        
      ProtocolTreatmentModifications : original_agent
        
          
    
        
        
        ProtocolTreatmentModifications --> "*" OriginalAgentEnum : original_agent
        click OriginalAgentEnum href "../OriginalAgentEnum"
    

        
      ProtocolTreatmentModifications : reason
        
          
    
        
        
        ProtocolTreatmentModifications --> "*" ReasonEnum : reason
        click ReasonEnum href "../ReasonEnum"
    

        
      ProtocolTreatmentModifications : sub_agent
        
          
    
        
        
        ProtocolTreatmentModifications --> "*" SubAgentEnum : sub_agent
        click SubAgentEnum href "../SubAgentEnum"
    

        
      ProtocolTreatmentModifications : time_period_submitter_id
        
      ProtocolTreatmentModifications : toxicity_detail
        
          
    
        
        
        ProtocolTreatmentModifications --> "*" ToxicityDetailEnum : toxicity_detail
        click ToxicityDetailEnum href "../ToxicityDetailEnum"
    

        
      ProtocolTreatmentModifications : toxicity_immune
        
          
    
        
        
        ProtocolTreatmentModifications --> "*" ToxicityImmuneEnum : toxicity_immune
        click ToxicityImmuneEnum href "../ToxicityImmuneEnum"
    

        
      ProtocolTreatmentModifications : toxicity_infusion
        
          
    
        
        
        ProtocolTreatmentModifications --> "*" ToxicityInfusionEnum : toxicity_infusion
        click ToxicityInfusionEnum href "../ToxicityInfusionEnum"
    

        
      
```




<!-- no inheritance hierarchy -->


## Slots

| Name | Cardinality and Range | Description | Inheritance |
| ---  | --- | --- | --- |
| [honest_broker_subject_id](honest_broker_subject_id.md) | * <br/> [String](String.md) |  | direct |
| [age_at_modification](age_at_modification.md) | * <br/> [Integer](Integer.md) |  | direct |
| [time_period_submitter_id](time_period_submitter_id.md) | * <br/> [String](String.md) |  | direct |
| [modification](modification.md) | * <br/> [ModificationEnum](ModificationEnum.md) |  | direct |
| [modification_basis](modification_basis.md) | * <br/> [ModificationBasisEnum](ModificationBasisEnum.md) |  | direct |
| [reason](reason.md) | * <br/> [ReasonEnum](ReasonEnum.md) |  | direct |
| [toxicity_detail](toxicity_detail.md) | * <br/> [ToxicityDetailEnum](ToxicityDetailEnum.md) |  | direct |
| [toxicity_immune](toxicity_immune.md) | * <br/> [ToxicityImmuneEnum](ToxicityImmuneEnum.md) |  | direct |
| [toxicity_infusion](toxicity_infusion.md) | * <br/> [ToxicityInfusionEnum](ToxicityInfusionEnum.md) |  | direct |
| [original_agent](original_agent.md) | * <br/> [OriginalAgentEnum](OriginalAgentEnum.md) |  | direct |
| [sub_agent](sub_agent.md) | * <br/> [SubAgentEnum](SubAgentEnum.md) |  | direct |









## Comments

* D4CGNote: One observation/row per MODIFICATION when instantiated.

## Identifier and Mapping Information





### Annotations

| property | value |
| --- | --- |
| domain | intervention |
| sequence_group | 28000000 |




### Schema Source


* from schema: https://example.org/pcdc/schema




## Mappings

| Mapping Type | Mapped Value |
| ---  | ---  |
| self | pcdc:ProtocolTreatmentModifications |
| native | pcdc:ProtocolTreatmentModifications |







## LinkML Source

<!-- TODO: investigate https://stackoverflow.com/questions/37606292/how-to-create-tabbed-code-blocks-in-mkdocs-or-sphinx -->

### Direct

<details>
```yaml
name: ProtocolTreatmentModifications
extensions:
  provenance:
    tag: provenance
    value:
    - agent: mwatkins
      entity: pcdc.ProtocolTreatmentModifications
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
    value: '28000000'
comments:
- 'D4CGNote: One observation/row per MODIFICATION when instantiated.'
from_schema: https://example.org/pcdc/schema
slots:
- honest_broker_subject_id
- age_at_modification
- time_period_submitter_id
- modification
- modification_basis
- reason
- toxicity_detail
- toxicity_immune
- toxicity_infusion
- original_agent
- sub_agent

```
</details>

### Induced

<details>
```yaml
name: ProtocolTreatmentModifications
extensions:
  provenance:
    tag: provenance
    value:
    - agent: mwatkins
      entity: pcdc.ProtocolTreatmentModifications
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
    value: '28000000'
comments:
- 'D4CGNote: One observation/row per MODIFICATION when instantiated.'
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
    owner: ProtocolTreatmentModifications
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
  age_at_modification:
    name: age_at_modification
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.ProtocolTreatmentModifications.age_at_modification
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '28002000'
    comments:
    - ''
    from_schema: https://example.org/pcdc/schema
    rank: 1000
    slot_uri: ''
    alias: age_at_modification
    owner: ProtocolTreatmentModifications
    domain_of:
    - ProtocolTreatmentModifications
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
    owner: ProtocolTreatmentModifications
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
  modification:
    name: modification
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.ProtocolTreatmentModifications.modification
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '28004000'
    comments:
    - ''
    from_schema: https://example.org/pcdc/schema
    rank: 1000
    slot_uri: ncit:C185632
    alias: modification
    owner: ProtocolTreatmentModifications
    domain_of:
    - ProtocolTreatmentModifications
    range: ModificationEnum
    required: false
    multivalued: true
  modification_basis:
    name: modification_basis
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.ProtocolTreatmentModifications.modification_basis
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '28005000'
    comments:
    - ''
    from_schema: https://example.org/pcdc/schema
    rank: 1000
    slot_uri: ncit:C93529
    alias: modification_basis
    owner: ProtocolTreatmentModifications
    domain_of:
    - ProtocolTreatmentModifications
    range: ModificationBasisEnum
    required: false
    multivalued: true
  reason:
    name: reason
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.ProtocolTreatmentModifications.reason
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '28006000'
    comments:
    - ''
    from_schema: https://example.org/pcdc/schema
    rank: 1000
    slot_uri: ncit:C185636
    alias: reason
    owner: ProtocolTreatmentModifications
    domain_of:
    - ProtocolTreatmentModifications
    range: ReasonEnum
    required: false
    multivalued: true
  toxicity_detail:
    name: toxicity_detail
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.ProtocolTreatmentModifications.toxicity_detail
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '28007000'
    comments:
    - ''
    from_schema: https://example.org/pcdc/schema
    rank: 1000
    slot_uri: ncit:C185693
    alias: toxicity_detail
    owner: ProtocolTreatmentModifications
    domain_of:
    - ProtocolTreatmentModifications
    range: ToxicityDetailEnum
    required: false
    multivalued: true
  toxicity_immune:
    name: toxicity_immune
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.ProtocolTreatmentModifications.toxicity_immune
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '28008000'
    comments:
    - ''
    from_schema: https://example.org/pcdc/schema
    rank: 1000
    slot_uri: ncit:C63814
    alias: toxicity_immune
    owner: ProtocolTreatmentModifications
    domain_of:
    - ProtocolTreatmentModifications
    range: ToxicityImmuneEnum
    required: false
    multivalued: true
  toxicity_infusion:
    name: toxicity_infusion
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.ProtocolTreatmentModifications.toxicity_infusion
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '28009000'
    comments:
    - ''
    from_schema: https://example.org/pcdc/schema
    rank: 1000
    slot_uri: ncit:C185649
    alias: toxicity_infusion
    owner: ProtocolTreatmentModifications
    domain_of:
    - ProtocolTreatmentModifications
    range: ToxicityInfusionEnum
    required: false
    multivalued: true
  original_agent:
    name: original_agent
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.ProtocolTreatmentModifications.original_agent
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '28010000'
    comments:
    - ''
    from_schema: https://example.org/pcdc/schema
    rank: 1000
    slot_uri: ncit:C185650
    alias: original_agent
    owner: ProtocolTreatmentModifications
    domain_of:
    - ProtocolTreatmentModifications
    range: OriginalAgentEnum
    required: false
    multivalued: true
  sub_agent:
    name: sub_agent
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.ProtocolTreatmentModifications.sub_agent
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '28011000'
    comments:
    - ''
    from_schema: https://example.org/pcdc/schema
    rank: 1000
    slot_uri: ncit:C185634
    alias: sub_agent
    owner: ProtocolTreatmentModifications
    domain_of:
    - ProtocolTreatmentModifications
    range: SubAgentEnum
    required: false
    multivalued: true

```
</details>