

# Class: BiopsyAndSurgicalProcedures 



URI: [pcdc:BiopsyAndSurgicalProcedures](https://example.org/pcdc/BiopsyAndSurgicalProcedures)






```mermaid
 classDiagram
    class BiopsyAndSurgicalProcedures
    click BiopsyAndSurgicalProcedures href "../BiopsyAndSurgicalProcedures"
      BiopsyAndSurgicalProcedures : age_at_procedure
        
      BiopsyAndSurgicalProcedures : biopsy_type
        
          
    
        
        
        BiopsyAndSurgicalProcedures --> "*" BiopsyTypeEnum : biopsy_type
        click BiopsyTypeEnum href "../BiopsyTypeEnum"
    

        
      BiopsyAndSurgicalProcedures : classification
        
          
    
        
        
        BiopsyAndSurgicalProcedures --> "*" ClassificationEnum : classification
        click ClassificationEnum href "../ClassificationEnum"
    

        
      BiopsyAndSurgicalProcedures : extent
        
          
    
        
        
        BiopsyAndSurgicalProcedures --> "*" ExtentEnum : extent
        click ExtentEnum href "../ExtentEnum"
    

        
      BiopsyAndSurgicalProcedures : honest_broker_subject_id
        
      BiopsyAndSurgicalProcedures : laterality
        
          
    
        
        
        BiopsyAndSurgicalProcedures --> "*" LateralityEnum : laterality
        click LateralityEnum href "../LateralityEnum"
    

        
      BiopsyAndSurgicalProcedures : margins
        
          
    
        
        
        BiopsyAndSurgicalProcedures --> "*" MarginsEnum : margins
        click MarginsEnum href "../MarginsEnum"
    

        
      BiopsyAndSurgicalProcedures : non_protocol_timing
        
          
    
        
        
        BiopsyAndSurgicalProcedures --> "*" NonProtocolTimingEnum : non_protocol_timing
        click NonProtocolTimingEnum href "../NonProtocolTimingEnum"
    

        
      BiopsyAndSurgicalProcedures : number_nodes
        
          
    
        
        
        BiopsyAndSurgicalProcedures --> "*" NumberNodesEnum : number_nodes
        click NumberNodesEnum href "../NumberNodesEnum"
    

        
      BiopsyAndSurgicalProcedures : number_nodes_numeric
        
      BiopsyAndSurgicalProcedures : procedure_type
        
          
    
        
        
        BiopsyAndSurgicalProcedures --> "*" ProcedureTypeEnum : procedure_type
        click ProcedureTypeEnum href "../ProcedureTypeEnum"
    

        
      BiopsyAndSurgicalProcedures : protocol_procedure
        
          
    
        
        
        BiopsyAndSurgicalProcedures --> "*" ProtocolProcedureEnum : protocol_procedure
        click ProtocolProcedureEnum href "../ProtocolProcedureEnum"
    

        
      BiopsyAndSurgicalProcedures : purpose
        
          
    
        
        
        BiopsyAndSurgicalProcedures --> "*" PurposeEnum : purpose
        click PurposeEnum href "../PurposeEnum"
    

        
      BiopsyAndSurgicalProcedures : site
        
          
    
        
        
        BiopsyAndSurgicalProcedures --> "*" SiteEnum : site
        click SiteEnum href "../SiteEnum"
    

        
      BiopsyAndSurgicalProcedures : time_period_submitter_id
        
      
```




<!-- no inheritance hierarchy -->


## Slots

| Name | Cardinality and Range | Description | Inheritance |
| ---  | --- | --- | --- |
| [honest_broker_subject_id](honest_broker_subject_id.md) | * <br/> [String](String.md) |  | direct |
| [age_at_procedure](age_at_procedure.md) | * <br/> [Integer](Integer.md) |  | direct |
| [time_period_submitter_id](time_period_submitter_id.md) | * <br/> [String](String.md) |  | direct |
| [protocol_procedure](protocol_procedure.md) | * <br/> [ProtocolProcedureEnum](ProtocolProcedureEnum.md) |  | direct |
| [non_protocol_timing](non_protocol_timing.md) | * <br/> [NonProtocolTimingEnum](NonProtocolTimingEnum.md) |  | direct |
| [classification](classification.md) | * <br/> [ClassificationEnum](ClassificationEnum.md) |  | direct |
| [procedure_type](procedure_type.md) | * <br/> [ProcedureTypeEnum](ProcedureTypeEnum.md) |  | direct |
| [biopsy_type](biopsy_type.md) | * <br/> [BiopsyTypeEnum](BiopsyTypeEnum.md) |  | direct |
| [site](site.md) | * <br/> [SiteEnum](SiteEnum.md) |  | direct |
| [laterality](laterality.md) | * <br/> [LateralityEnum](LateralityEnum.md) |  | direct |
| [extent](extent.md) | * <br/> [ExtentEnum](ExtentEnum.md) |  | direct |
| [margins](margins.md) | * <br/> [MarginsEnum](MarginsEnum.md) |  | direct |
| [number_nodes](number_nodes.md) | * <br/> [NumberNodesEnum](NumberNodesEnum.md) |  | direct |
| [number_nodes_numeric](number_nodes_numeric.md) | * <br/> [Decimal](Decimal.md) |  | direct |
| [purpose](purpose.md) | * <br/> [PurposeEnum](PurposeEnum.md) |  | direct |









## Comments

* D4CGNote: One observation/row per procedure when instantiated.

## Identifier and Mapping Information





### Annotations

| property | value |
| --- | --- |
| domain | intervention |
| sequence_group | 26000000 |




### Schema Source


* from schema: https://example.org/pcdc/schema




## Mappings

| Mapping Type | Mapped Value |
| ---  | ---  |
| self | pcdc:BiopsyAndSurgicalProcedures |
| native | pcdc:BiopsyAndSurgicalProcedures |







## LinkML Source

<!-- TODO: investigate https://stackoverflow.com/questions/37606292/how-to-create-tabbed-code-blocks-in-mkdocs-or-sphinx -->

### Direct

<details>
```yaml
name: BiopsyAndSurgicalProcedures
extensions:
  provenance:
    tag: provenance
    value:
    - agent: mwatkins
      entity: pcdc.BiopsyAndSurgicalProcedures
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
    value: '26000000'
comments:
- 'D4CGNote: One observation/row per procedure when instantiated.'
from_schema: https://example.org/pcdc/schema
slots:
- honest_broker_subject_id
- age_at_procedure
- time_period_submitter_id
- protocol_procedure
- non_protocol_timing
- classification
- procedure_type
- biopsy_type
- site
- laterality
- extent
- margins
- number_nodes
- number_nodes_numeric
- purpose

```
</details>

### Induced

<details>
```yaml
name: BiopsyAndSurgicalProcedures
extensions:
  provenance:
    tag: provenance
    value:
    - agent: mwatkins
      entity: pcdc.BiopsyAndSurgicalProcedures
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
    value: '26000000'
comments:
- 'D4CGNote: One observation/row per procedure when instantiated.'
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
    owner: BiopsyAndSurgicalProcedures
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
  age_at_procedure:
    name: age_at_procedure
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.BiopsyAndSurgicalProcedures.age_at_procedure
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '26002000'
    comments:
    - ''
    from_schema: https://example.org/pcdc/schema
    rank: 1000
    slot_uri: ncit:C175008
    alias: age_at_procedure
    owner: BiopsyAndSurgicalProcedures
    domain_of:
    - BiopsyAndSurgicalProcedures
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
    owner: BiopsyAndSurgicalProcedures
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
  protocol_procedure:
    name: protocol_procedure
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.BiopsyAndSurgicalProcedures.protocol_procedure
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '26004000'
    comments:
    - ''
    from_schema: https://example.org/pcdc/schema
    rank: 1000
    slot_uri: ''
    alias: protocol_procedure
    owner: BiopsyAndSurgicalProcedures
    domain_of:
    - BiopsyAndSurgicalProcedures
    range: ProtocolProcedureEnum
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
    owner: BiopsyAndSurgicalProcedures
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
    owner: BiopsyAndSurgicalProcedures
    domain_of:
    - GeneticAnalysis
    - DiseaseSiteAssessment
    - BiopsyAndSurgicalProcedures
    - RadiationTherapy
    range: ClassificationEnum
    required: false
    multivalued: true
  procedure_type:
    name: procedure_type
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.BiopsyAndSurgicalProcedures.procedure_type
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '26007000'
    comments:
    - ''
    from_schema: https://example.org/pcdc/schema
    rank: 1000
    slot_uri: ncit:C161601
    alias: procedure_type
    owner: BiopsyAndSurgicalProcedures
    domain_of:
    - BiopsyAndSurgicalProcedures
    range: ProcedureTypeEnum
    required: false
    multivalued: true
  biopsy_type:
    name: biopsy_type
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.BiopsyAndSurgicalProcedures.biopsy_type
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '26008000'
    comments:
    - ''
    from_schema: https://example.org/pcdc/schema
    rank: 1000
    slot_uri: ncit:C15189
    alias: biopsy_type
    owner: BiopsyAndSurgicalProcedures
    domain_of:
    - BiopsyAndSurgicalProcedures
    range: BiopsyTypeEnum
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
    owner: BiopsyAndSurgicalProcedures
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
    owner: BiopsyAndSurgicalProcedures
    domain_of:
    - DiseaseSiteAssessment
    - BiopsyAndSurgicalProcedures
    - RadiationTherapy
    range: LateralityEnum
    required: false
    multivalued: true
  extent:
    name: extent
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.BiopsyAndSurgicalProcedures.extent
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '26011000'
    comments:
    - ''
    from_schema: https://example.org/pcdc/schema
    rank: 1000
    slot_uri: ncit:C157443
    alias: extent
    owner: BiopsyAndSurgicalProcedures
    domain_of:
    - BiopsyAndSurgicalProcedures
    range: ExtentEnum
    required: false
    multivalued: true
  margins:
    name: margins
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.BiopsyAndSurgicalProcedures.margins
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '26012000'
    comments:
    - ''
    from_schema: https://example.org/pcdc/schema
    rank: 1000
    slot_uri: ncit:123560
    alias: margins
    owner: BiopsyAndSurgicalProcedures
    domain_of:
    - BiopsyAndSurgicalProcedures
    range: MarginsEnum
    required: false
    multivalued: true
  number_nodes:
    name: number_nodes
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.BiopsyAndSurgicalProcedures.number_nodes
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '26013000'
    comments:
    - ''
    from_schema: https://example.org/pcdc/schema
    rank: 1000
    slot_uri: ncit:C185516
    alias: number_nodes
    owner: BiopsyAndSurgicalProcedures
    domain_of:
    - BiopsyAndSurgicalProcedures
    range: NumberNodesEnum
    required: false
    multivalued: true
  number_nodes_numeric:
    name: number_nodes_numeric
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.BiopsyAndSurgicalProcedures.number_nodes_numeric
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '26014000'
    comments:
    - ''
    from_schema: https://example.org/pcdc/schema
    rank: 1000
    slot_uri: ncit:C124446
    alias: number_nodes_numeric
    owner: BiopsyAndSurgicalProcedures
    domain_of:
    - BiopsyAndSurgicalProcedures
    range: decimal
    required: false
    multivalued: true
  purpose:
    name: purpose
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.BiopsyAndSurgicalProcedures.purpose
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '26015000'
    comments:
    - ''
    from_schema: https://example.org/pcdc/schema
    rank: 1000
    slot_uri: ncit:C185526
    alias: purpose
    owner: BiopsyAndSurgicalProcedures
    domain_of:
    - BiopsyAndSurgicalProcedures
    range: PurposeEnum
    required: false
    multivalued: true

```
</details>