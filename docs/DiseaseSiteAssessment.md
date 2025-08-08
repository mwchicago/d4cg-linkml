

# Class: DiseaseSiteAssessment 



URI: [pcdc:DiseaseSiteAssessment](https://example.org/pcdc/DiseaseSiteAssessment)






```mermaid
 classDiagram
    class DiseaseSiteAssessment
    click DiseaseSiteAssessment href "../DiseaseSiteAssessment"
      DiseaseSiteAssessment : age_at_disease_site_assessment
        
      DiseaseSiteAssessment : bulk_nodal_aggregate
        
          
    
        
        
        DiseaseSiteAssessment --> "*" BulkNodalAggregateEnum : bulk_nodal_aggregate
        click BulkNodalAggregateEnum href "../BulkNodalAggregateEnum"
    

        
      DiseaseSiteAssessment : bulky_disease
        
          
    
        
        
        DiseaseSiteAssessment --> "*" BulkyDiseaseEnum : bulky_disease
        click BulkyDiseaseEnum href "../BulkyDiseaseEnum"
    

        
      DiseaseSiteAssessment : classification
        
          
    
        
        
        DiseaseSiteAssessment --> "*" ClassificationEnum : classification
        click ClassificationEnum href "../ClassificationEnum"
    

        
      DiseaseSiteAssessment : depth
        
          
    
        
        
        DiseaseSiteAssessment --> "*" DepthEnum : depth
        click DepthEnum href "../DepthEnum"
    

        
      DiseaseSiteAssessment : detection_method
        
          
    
        
        
        DiseaseSiteAssessment --> "*" DetectionMethodEnum : detection_method
        click DetectionMethodEnum href "../DetectionMethodEnum"
    

        
      DiseaseSiteAssessment : diameter1
        
      DiseaseSiteAssessment : diameter1_axis
        
          
    
        
        
        DiseaseSiteAssessment --> "*" Diameter1AxisEnum : diameter1_axis
        click Diameter1AxisEnum href "../Diameter1AxisEnum"
    

        
      DiseaseSiteAssessment : diameter1_unit
        
          
    
        
        
        DiseaseSiteAssessment --> "*" Diameter1UnitEnum : diameter1_unit
        click Diameter1UnitEnum href "../Diameter1UnitEnum"
    

        
      DiseaseSiteAssessment : diameter2
        
      DiseaseSiteAssessment : diameter2_axis
        
          
    
        
        
        DiseaseSiteAssessment --> "*" Diameter2AxisEnum : diameter2_axis
        click Diameter2AxisEnum href "../Diameter2AxisEnum"
    

        
      DiseaseSiteAssessment : diameter2_unit
        
          
    
        
        
        DiseaseSiteAssessment --> "*" Diameter2UnitEnum : diameter2_unit
        click Diameter2UnitEnum href "../Diameter2UnitEnum"
    

        
      DiseaseSiteAssessment : diameter3
        
      DiseaseSiteAssessment : diameter3_axis
        
          
    
        
        
        DiseaseSiteAssessment --> "*" Diameter3AxisEnum : diameter3_axis
        click Diameter3AxisEnum href "../Diameter3AxisEnum"
    

        
      DiseaseSiteAssessment : diameter3_unit
        
          
    
        
        
        DiseaseSiteAssessment --> "*" Diameter3UnitEnum : diameter3_unit
        click Diameter3UnitEnum href "../Diameter3UnitEnum"
    

        
      DiseaseSiteAssessment : e_extension_site
        
          
    
        
        
        DiseaseSiteAssessment --> "*" EExtensionSiteEnum : e_extension_site
        click EExtensionSiteEnum href "../EExtensionSiteEnum"
    

        
      DiseaseSiteAssessment : honest_broker_subject_id
        
      DiseaseSiteAssessment : invasiveness
        
          
    
        
        
        DiseaseSiteAssessment --> "*" InvasivenessEnum : invasiveness
        click InvasivenessEnum href "../InvasivenessEnum"
    

        
      DiseaseSiteAssessment : laterality
        
          
    
        
        
        DiseaseSiteAssessment --> "*" LateralityEnum : laterality
        click LateralityEnum href "../LateralityEnum"
    

        
      DiseaseSiteAssessment : med_ratio
        
      DiseaseSiteAssessment : nodal_clinical
        
          
    
        
        
        DiseaseSiteAssessment --> "*" NodalClinicalEnum : nodal_clinical
        click NodalClinicalEnum href "../NodalClinicalEnum"
    

        
      DiseaseSiteAssessment : nodal_pathology
        
          
    
        
        
        DiseaseSiteAssessment --> "*" NodalPathologyEnum : nodal_pathology
        click NodalPathologyEnum href "../NodalPathologyEnum"
    

        
      DiseaseSiteAssessment : nodular_splenic
        
          
    
        
        
        DiseaseSiteAssessment --> "*" NodularSplenicEnum : nodular_splenic
        click NodularSplenicEnum href "../NodularSplenicEnum"
    

        
      DiseaseSiteAssessment : parameningeal_extension
        
          
    
        
        
        DiseaseSiteAssessment --> "*" ParameningealExtensionEnum : parameningeal_extension
        click ParameningealExtensionEnum href "../ParameningealExtensionEnum"
    

        
      DiseaseSiteAssessment : pericardial_effusion
        
          
    
        
        
        DiseaseSiteAssessment --> "*" PericardialEffusionEnum : pericardial_effusion
        click PericardialEffusionEnum href "../PericardialEffusionEnum"
    

        
      DiseaseSiteAssessment : pleural_effusion
        
          
    
        
        
        DiseaseSiteAssessment --> "*" PleuralEffusionEnum : pleural_effusion
        click PleuralEffusionEnum href "../PleuralEffusionEnum"
    

        
      DiseaseSiteAssessment : primary_tumor_submitter_id
        
      DiseaseSiteAssessment : review_source
        
          
    
        
        
        DiseaseSiteAssessment --> "*" ReviewSourceEnum : review_source
        click ReviewSourceEnum href "../ReviewSourceEnum"
    

        
      DiseaseSiteAssessment : site
        
          
    
        
        
        DiseaseSiteAssessment --> "*" SiteEnum : site
        click SiteEnum href "../SiteEnum"
    

        
      DiseaseSiteAssessment : site_other
        
      DiseaseSiteAssessment : state
        
          
    
        
        
        DiseaseSiteAssessment --> "*" StateEnum : state
        click StateEnum href "../StateEnum"
    

        
      DiseaseSiteAssessment : status
        
          
    
        
        
        DiseaseSiteAssessment --> "*" StatusEnum : status
        click StatusEnum href "../StatusEnum"
    

        
      DiseaseSiteAssessment : time_period_submitter_id
        
      DiseaseSiteAssessment : tumor_size
        
          
    
        
        
        DiseaseSiteAssessment --> "*" TumorSizeEnum : tumor_size
        click TumorSizeEnum href "../TumorSizeEnum"
    

        
      DiseaseSiteAssessment : tumor_submitter_id
        
      
```




<!-- no inheritance hierarchy -->


## Slots

| Name | Cardinality and Range | Description | Inheritance |
| ---  | --- | --- | --- |
| [honest_broker_subject_id](honest_broker_subject_id.md) | * <br/> [String](String.md) |  | direct |
| [age_at_disease_site_assessment](age_at_disease_site_assessment.md) | * <br/> [Integer](Integer.md) |  | direct |
| [time_period_submitter_id](time_period_submitter_id.md) | * <br/> [String](String.md) |  | direct |
| [tumor_submitter_id](tumor_submitter_id.md) | * <br/> [String](String.md) |  | direct |
| [primary_tumor_submitter_id](primary_tumor_submitter_id.md) | * <br/> [String](String.md) |  | direct |
| [review_source](review_source.md) | * <br/> [ReviewSourceEnum](ReviewSourceEnum.md) |  | direct |
| [status](status.md) | * <br/> [StatusEnum](StatusEnum.md) |  | direct |
| [state](state.md) | * <br/> [StateEnum](StateEnum.md) |  | direct |
| [detection_method](detection_method.md) | * <br/> [DetectionMethodEnum](DetectionMethodEnum.md) |  | direct |
| [classification](classification.md) | * <br/> [ClassificationEnum](ClassificationEnum.md) |  | direct |
| [site](site.md) | * <br/> [SiteEnum](SiteEnum.md) |  | direct |
| [site_other](site_other.md) | * <br/> [String](String.md) |  | direct |
| [laterality](laterality.md) | * <br/> [LateralityEnum](LateralityEnum.md) |  | direct |
| [e_extension_site](e_extension_site.md) | * <br/> [EExtensionSiteEnum](EExtensionSiteEnum.md) |  | direct |
| [diameter1](diameter1.md) | * <br/> [Decimal](Decimal.md) |  | direct |
| [diameter1_unit](diameter1_unit.md) | * <br/> [Diameter1UnitEnum](Diameter1UnitEnum.md) |  | direct |
| [diameter1_axis](diameter1_axis.md) | * <br/> [Diameter1AxisEnum](Diameter1AxisEnum.md) |  | direct |
| [diameter2](diameter2.md) | * <br/> [Decimal](Decimal.md) |  | direct |
| [diameter2_unit](diameter2_unit.md) | * <br/> [Diameter2UnitEnum](Diameter2UnitEnum.md) |  | direct |
| [diameter2_axis](diameter2_axis.md) | * <br/> [Diameter2AxisEnum](Diameter2AxisEnum.md) |  | direct |
| [diameter3](diameter3.md) | * <br/> [Decimal](Decimal.md) |  | direct |
| [diameter3_unit](diameter3_unit.md) | * <br/> [Diameter3UnitEnum](Diameter3UnitEnum.md) |  | direct |
| [diameter3_axis](diameter3_axis.md) | * <br/> [Diameter3AxisEnum](Diameter3AxisEnum.md) |  | direct |
| [bulky_disease](bulky_disease.md) | * <br/> [BulkyDiseaseEnum](BulkyDiseaseEnum.md) |  | direct |
| [pleural_effusion](pleural_effusion.md) | * <br/> [PleuralEffusionEnum](PleuralEffusionEnum.md) |  | direct |
| [pericardial_effusion](pericardial_effusion.md) | * <br/> [PericardialEffusionEnum](PericardialEffusionEnum.md) |  | direct |
| [bulk_nodal_aggregate](bulk_nodal_aggregate.md) | * <br/> [BulkNodalAggregateEnum](BulkNodalAggregateEnum.md) |  | direct |
| [med_ratio](med_ratio.md) | * <br/> [Decimal](Decimal.md) |  | direct |
| [nodular_splenic](nodular_splenic.md) | * <br/> [NodularSplenicEnum](NodularSplenicEnum.md) |  | direct |
| [tumor_size](tumor_size.md) | * <br/> [TumorSizeEnum](TumorSizeEnum.md) |  | direct |
| [invasiveness](invasiveness.md) | * <br/> [InvasivenessEnum](InvasivenessEnum.md) |  | direct |
| [depth](depth.md) | * <br/> [DepthEnum](DepthEnum.md) |  | direct |
| [nodal_pathology](nodal_pathology.md) | * <br/> [NodalPathologyEnum](NodalPathologyEnum.md) |  | direct |
| [nodal_clinical](nodal_clinical.md) | * <br/> [NodalClinicalEnum](NodalClinicalEnum.md) |  | direct |
| [parameningeal_extension](parameningeal_extension.md) | * <br/> [ParameningealExtensionEnum](ParameningealExtensionEnum.md) |  | direct |









## Comments

* D4CGNote: One observation/row per tumor or lesion when instantiated. Multiple tumors or lesions can be reported in a single obvservation/row if no individual characteristics (e.g. different sites, individual classifications or measurements, etc.) need to be included.

## Identifier and Mapping Information





### Annotations

| property | value |
| --- | --- |
| domain | disease_attributes |
| sequence_group | 24000000 |




### Schema Source


* from schema: https://example.org/pcdc/schema




## Mappings

| Mapping Type | Mapped Value |
| ---  | ---  |
| self | pcdc:DiseaseSiteAssessment |
| native | pcdc:DiseaseSiteAssessment |







## LinkML Source

<!-- TODO: investigate https://stackoverflow.com/questions/37606292/how-to-create-tabbed-code-blocks-in-mkdocs-or-sphinx -->

### Direct

<details>
```yaml
name: DiseaseSiteAssessment
extensions:
  provenance:
    tag: provenance
    value:
    - agent: mwatkins
      entity: pcdc.DiseaseSiteAssessment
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
    value: '24000000'
comments:
- 'D4CGNote: One observation/row per tumor or lesion when instantiated. Multiple tumors
  or lesions can be reported in a single obvservation/row if no individual characteristics
  (e.g. different sites, individual classifications or measurements, etc.) need to
  be included.'
from_schema: https://example.org/pcdc/schema
slots:
- honest_broker_subject_id
- age_at_disease_site_assessment
- time_period_submitter_id
- tumor_submitter_id
- primary_tumor_submitter_id
- review_source
- status
- state
- detection_method
- classification
- site
- site_other
- laterality
- e_extension_site
- diameter1
- diameter1_unit
- diameter1_axis
- diameter2
- diameter2_unit
- diameter2_axis
- diameter3
- diameter3_unit
- diameter3_axis
- bulky_disease
- pleural_effusion
- pericardial_effusion
- bulk_nodal_aggregate
- med_ratio
- nodular_splenic
- tumor_size
- invasiveness
- depth
- nodal_pathology
- nodal_clinical
- parameningeal_extension

```
</details>

### Induced

<details>
```yaml
name: DiseaseSiteAssessment
extensions:
  provenance:
    tag: provenance
    value:
    - agent: mwatkins
      entity: pcdc.DiseaseSiteAssessment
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
    value: '24000000'
comments:
- 'D4CGNote: One observation/row per tumor or lesion when instantiated. Multiple tumors
  or lesions can be reported in a single obvservation/row if no individual characteristics
  (e.g. different sites, individual classifications or measurements, etc.) need to
  be included.'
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
    owner: DiseaseSiteAssessment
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
  age_at_disease_site_assessment:
    name: age_at_disease_site_assessment
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.DiseaseSiteAssessment.age_at_disease_site_assessment
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '24002000'
    comments:
    - ''
    from_schema: https://example.org/pcdc/schema
    rank: 1000
    slot_uri: ncit:C174997
    alias: age_at_disease_site_assessment
    owner: DiseaseSiteAssessment
    domain_of:
    - DiseaseSiteAssessment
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
    owner: DiseaseSiteAssessment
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
  tumor_submitter_id:
    name: tumor_submitter_id
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.DiseaseSiteAssessment.tumor_submitter_id
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '24004000'
    comments:
    - ''
    from_schema: https://example.org/pcdc/schema
    rank: 1000
    slot_uri: ''
    alias: tumor_submitter_id
    owner: DiseaseSiteAssessment
    domain_of:
    - DiseaseSiteAssessment
    range: string
    required: false
    multivalued: true
  primary_tumor_submitter_id:
    name: primary_tumor_submitter_id
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.DiseaseSiteAssessment.primary_tumor_submitter_id
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '24005000'
    comments:
    - ''
    from_schema: https://example.org/pcdc/schema
    rank: 1000
    slot_uri: ''
    alias: primary_tumor_submitter_id
    owner: DiseaseSiteAssessment
    domain_of:
    - DiseaseSiteAssessment
    range: string
    required: false
    multivalued: true
  review_source:
    name: review_source
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.GeneticAnalysis.review_source
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '18048000'
    comments:
    - ''
    from_schema: https://example.org/pcdc/schema
    rank: 1000
    slot_uri: ncit:C185324
    alias: review_source
    owner: DiseaseSiteAssessment
    domain_of:
    - GeneticAnalysis
    - Diagnosis
    - DiseaseSiteAssessment
    range: ReviewSourceEnum
    required: false
    multivalued: true
  status:
    name: status
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.GeneticAnalysis.status
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '18014000'
    comments:
    - ''
    from_schema: https://example.org/pcdc/schema
    rank: 1000
    slot_uri: ncit:C25688
    alias: status
    owner: DiseaseSiteAssessment
    domain_of:
    - GeneticAnalysis
    - DiseaseSiteAssessment
    range: StatusEnum
    required: false
    multivalued: true
  state:
    name: state
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.DiseaseSiteAssessment.state
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '24008000'
    comments:
    - ''
    from_schema: https://example.org/pcdc/schema
    rank: 1000
    slot_uri: ''
    alias: state
    owner: DiseaseSiteAssessment
    domain_of:
    - DiseaseSiteAssessment
    range: StateEnum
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
    owner: DiseaseSiteAssessment
    domain_of:
    - DiseaseSiteAssessment
    - DiseaseCharacteristics
    range: DetectionMethodEnum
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
    owner: DiseaseSiteAssessment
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
    owner: DiseaseSiteAssessment
    domain_of:
    - DiseaseSiteAssessment
    - BiopsyAndSurgicalProcedures
    - RadiationTherapy
    range: SiteEnum
    required: false
    multivalued: true
  site_other:
    name: site_other
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.DiseaseSiteAssessment.site_other
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '24012000'
    comments:
    - ''
    from_schema: https://example.org/pcdc/schema
    rank: 1000
    slot_uri: ''
    alias: site_other
    owner: DiseaseSiteAssessment
    domain_of:
    - DiseaseSiteAssessment
    range: string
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
    owner: DiseaseSiteAssessment
    domain_of:
    - DiseaseSiteAssessment
    - BiopsyAndSurgicalProcedures
    - RadiationTherapy
    range: LateralityEnum
    required: false
    multivalued: true
  e_extension_site:
    name: e_extension_site
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.DiseaseSiteAssessment.e_extension_site
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '24014000'
    comments:
    - ''
    from_schema: https://example.org/pcdc/schema
    rank: 1000
    slot_uri: ncit:C185478
    alias: e_extension_site
    owner: DiseaseSiteAssessment
    domain_of:
    - DiseaseSiteAssessment
    range: EExtensionSiteEnum
    required: false
    multivalued: true
  diameter1:
    name: diameter1
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.DiseaseSiteAssessment.diameter1
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '24015000'
    comments:
    - ''
    from_schema: https://example.org/pcdc/schema
    rank: 1000
    slot_uri: ncit:C96684
    alias: diameter1
    owner: DiseaseSiteAssessment
    domain_of:
    - DiseaseSiteAssessment
    range: decimal
    required: false
    multivalued: true
  diameter1_unit:
    name: diameter1_unit
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.DiseaseSiteAssessment.diameter1_unit
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '24016000'
    comments:
    - ''
    from_schema: https://example.org/pcdc/schema
    rank: 1000
    slot_uri: ''
    alias: diameter1_unit
    owner: DiseaseSiteAssessment
    domain_of:
    - DiseaseSiteAssessment
    range: Diameter1UnitEnum
    required: false
    multivalued: true
  diameter1_axis:
    name: diameter1_axis
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.DiseaseSiteAssessment.diameter1_axis
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '24017000'
    comments:
    - ''
    from_schema: https://example.org/pcdc/schema
    rank: 1000
    slot_uri: ''
    alias: diameter1_axis
    owner: DiseaseSiteAssessment
    domain_of:
    - DiseaseSiteAssessment
    range: Diameter1AxisEnum
    required: false
    multivalued: true
  diameter2:
    name: diameter2
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.DiseaseSiteAssessment.diameter2
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '24018000'
    comments:
    - ''
    from_schema: https://example.org/pcdc/schema
    rank: 1000
    slot_uri: ncit:C96684
    alias: diameter2
    owner: DiseaseSiteAssessment
    domain_of:
    - DiseaseSiteAssessment
    range: decimal
    required: false
    multivalued: true
  diameter2_unit:
    name: diameter2_unit
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.DiseaseSiteAssessment.diameter2_unit
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '24019000'
    comments:
    - ''
    from_schema: https://example.org/pcdc/schema
    rank: 1000
    slot_uri: ''
    alias: diameter2_unit
    owner: DiseaseSiteAssessment
    domain_of:
    - DiseaseSiteAssessment
    range: Diameter2UnitEnum
    required: false
    multivalued: true
  diameter2_axis:
    name: diameter2_axis
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.DiseaseSiteAssessment.diameter2_axis
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '24020000'
    comments:
    - ''
    from_schema: https://example.org/pcdc/schema
    rank: 1000
    slot_uri: ''
    alias: diameter2_axis
    owner: DiseaseSiteAssessment
    domain_of:
    - DiseaseSiteAssessment
    range: Diameter2AxisEnum
    required: false
    multivalued: true
  diameter3:
    name: diameter3
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.DiseaseSiteAssessment.diameter3
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '24021000'
    comments:
    - ''
    from_schema: https://example.org/pcdc/schema
    rank: 1000
    slot_uri: ncit:C16809
    alias: diameter3
    owner: DiseaseSiteAssessment
    domain_of:
    - DiseaseSiteAssessment
    range: decimal
    required: false
    multivalued: true
  diameter3_unit:
    name: diameter3_unit
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.DiseaseSiteAssessment.diameter3_unit
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '24022000'
    comments:
    - ''
    from_schema: https://example.org/pcdc/schema
    rank: 1000
    slot_uri: ''
    alias: diameter3_unit
    owner: DiseaseSiteAssessment
    domain_of:
    - DiseaseSiteAssessment
    range: Diameter3UnitEnum
    required: false
    multivalued: true
  diameter3_axis:
    name: diameter3_axis
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.DiseaseSiteAssessment.diameter3_axis
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '24023000'
    comments:
    - ''
    from_schema: https://example.org/pcdc/schema
    rank: 1000
    slot_uri: ''
    alias: diameter3_axis
    owner: DiseaseSiteAssessment
    domain_of:
    - DiseaseSiteAssessment
    range: Diameter3AxisEnum
    required: false
    multivalued: true
  bulky_disease:
    name: bulky_disease
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.DiseaseSiteAssessment.bulky_disease
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '24024000'
    comments:
    - ''
    from_schema: https://example.org/pcdc/schema
    rank: 1000
    slot_uri: ncit:C38655
    alias: bulky_disease
    owner: DiseaseSiteAssessment
    domain_of:
    - DiseaseSiteAssessment
    range: BulkyDiseaseEnum
    required: false
    multivalued: true
  pleural_effusion:
    name: pleural_effusion
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.DiseaseSiteAssessment.pleural_effusion
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '24025000'
    comments:
    - ''
    from_schema: https://example.org/pcdc/schema
    rank: 1000
    slot_uri: ncit:C3331
    alias: pleural_effusion
    owner: DiseaseSiteAssessment
    domain_of:
    - DiseaseSiteAssessment
    range: PleuralEffusionEnum
    required: false
    multivalued: true
  pericardial_effusion:
    name: pericardial_effusion
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.DiseaseSiteAssessment.pericardial_effusion
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '24026000'
    comments:
    - ''
    from_schema: https://example.org/pcdc/schema
    rank: 1000
    slot_uri: ncit:C3319
    alias: pericardial_effusion
    owner: DiseaseSiteAssessment
    domain_of:
    - DiseaseSiteAssessment
    range: PericardialEffusionEnum
    required: false
    multivalued: true
  bulk_nodal_aggregate:
    name: bulk_nodal_aggregate
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.DiseaseSiteAssessment.bulk_nodal_aggregate
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '24027000'
    comments:
    - ''
    from_schema: https://example.org/pcdc/schema
    rank: 1000
    slot_uri: ncit:C185476
    alias: bulk_nodal_aggregate
    owner: DiseaseSiteAssessment
    domain_of:
    - DiseaseSiteAssessment
    range: BulkNodalAggregateEnum
    required: false
    multivalued: true
  med_ratio:
    name: med_ratio
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.DiseaseSiteAssessment.med_ratio
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '24028000'
    comments:
    - ''
    from_schema: https://example.org/pcdc/schema
    rank: 1000
    slot_uri: ncit:C185323
    alias: med_ratio
    owner: DiseaseSiteAssessment
    domain_of:
    - DiseaseSiteAssessment
    range: decimal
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
    owner: DiseaseSiteAssessment
    domain_of:
    - DiseaseSiteAssessment
    - SubjectResponse
    range: NodularSplenicEnum
    required: false
    multivalued: true
  tumor_size:
    name: tumor_size
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.DiseaseSiteAssessment.tumor_size
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '24030000'
    comments:
    - ''
    from_schema: https://example.org/pcdc/schema
    rank: 1000
    slot_uri: ''
    alias: tumor_size
    owner: DiseaseSiteAssessment
    domain_of:
    - DiseaseSiteAssessment
    range: TumorSizeEnum
    required: false
    multivalued: true
  invasiveness:
    name: invasiveness
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.DiseaseSiteAssessment.invasiveness
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '24031000'
    comments:
    - ''
    from_schema: https://example.org/pcdc/schema
    rank: 1000
    slot_uri: ''
    alias: invasiveness
    owner: DiseaseSiteAssessment
    domain_of:
    - DiseaseSiteAssessment
    range: InvasivenessEnum
    required: false
    multivalued: true
  depth:
    name: depth
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.DiseaseSiteAssessment.depth
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '24032000'
    comments:
    - ''
    from_schema: https://example.org/pcdc/schema
    rank: 1000
    slot_uri: ncit:C25333
    alias: depth
    owner: DiseaseSiteAssessment
    domain_of:
    - DiseaseSiteAssessment
    range: DepthEnum
    required: false
    multivalued: true
  nodal_pathology:
    name: nodal_pathology
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.DiseaseSiteAssessment.nodal_pathology
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '24033000'
    comments:
    - ''
    from_schema: https://example.org/pcdc/schema
    rank: 1000
    slot_uri: ''
    alias: nodal_pathology
    owner: DiseaseSiteAssessment
    domain_of:
    - DiseaseSiteAssessment
    range: NodalPathologyEnum
    required: false
    multivalued: true
  nodal_clinical:
    name: nodal_clinical
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.DiseaseSiteAssessment.nodal_clinical
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '24034000'
    comments:
    - ''
    from_schema: https://example.org/pcdc/schema
    rank: 1000
    slot_uri: ''
    alias: nodal_clinical
    owner: DiseaseSiteAssessment
    domain_of:
    - DiseaseSiteAssessment
    range: NodalClinicalEnum
    required: false
    multivalued: true
  parameningeal_extension:
    name: parameningeal_extension
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.DiseaseSiteAssessment.parameningeal_extension
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '24035000'
    comments:
    - ''
    from_schema: https://example.org/pcdc/schema
    rank: 1000
    slot_uri: ''
    alias: parameningeal_extension
    owner: DiseaseSiteAssessment
    domain_of:
    - DiseaseSiteAssessment
    range: ParameningealExtensionEnum
    required: false
    multivalued: true

```
</details>