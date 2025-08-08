

# Class: GeneticAnalysis 



URI: [pcdc:GeneticAnalysis](https://example.org/pcdc/GeneticAnalysis)






```mermaid
 classDiagram
    class GeneticAnalysis
    click GeneticAnalysis href "../GeneticAnalysis"
      GeneticAnalysis : age_at_genetic_analysis
        
      GeneticAnalysis : allele_count
        
      GeneticAnalysis : allelic_state
        
          
    
        
        
        GeneticAnalysis --> "*" AllelicStateEnum : allelic_state
        click AllelicStateEnum href "../AllelicStateEnum"
    

        
      GeneticAnalysis : alt_status
        
          
    
        
        
        GeneticAnalysis --> "*" AltStatusEnum : alt_status
        click AltStatusEnum href "../AltStatusEnum"
    

        
      GeneticAnalysis : alteration
        
          
    
        
        
        GeneticAnalysis --> "*" AlterationEnum : alteration
        click AlterationEnum href "../AlterationEnum"
    

        
      GeneticAnalysis : alteration_effect
        
          
    
        
        
        GeneticAnalysis --> "*" AlterationEffectEnum : alteration_effect
        click AlterationEffectEnum href "../AlterationEffectEnum"
    

        
      GeneticAnalysis : alteration_region
        
          
    
        
        
        GeneticAnalysis --> "*" AlterationRegionEnum : alteration_region
        click AlterationRegionEnum href "../AlterationRegionEnum"
    

        
      GeneticAnalysis : alteration_type
        
          
    
        
        
        GeneticAnalysis --> "*" AlterationTypeEnum : alteration_type
        click AlterationTypeEnum href "../AlterationTypeEnum"
    

        
      GeneticAnalysis : biological_analyte
        
          
    
        
        
        GeneticAnalysis --> "*" BiologicalAnalyteEnum : biological_analyte
        click BiologicalAnalyteEnum href "../BiologicalAnalyteEnum"
    

        
      GeneticAnalysis : cascade_testing
        
          
    
        
        
        GeneticAnalysis --> "*" CascadeTestingEnum : cascade_testing
        click CascadeTestingEnum href "../CascadeTestingEnum"
    

        
      GeneticAnalysis : cells_in_metaphase
        
      GeneticAnalysis : chromosomal_translocation_partner
        
          
    
        
        
        GeneticAnalysis --> "*" ChromosomalTranslocationPartnerEnum : chromosomal_translocation_partner
        click ChromosomalTranslocationPartnerEnum href "../ChromosomalTranslocationPartnerEnum"
    

        
      GeneticAnalysis : chromosome
        
          
    
        
        
        GeneticAnalysis --> "*" ChromosomeEnum : chromosome
        click ChromosomeEnum href "../ChromosomeEnum"
    

        
      GeneticAnalysis : classification
        
          
    
        
        
        GeneticAnalysis --> "*" ClassificationEnum : classification
        click ClassificationEnum href "../ClassificationEnum"
    

        
      GeneticAnalysis : clonal_status
        
          
    
        
        
        GeneticAnalysis --> "*" ClonalStatusEnum : clonal_status
        click ClonalStatusEnum href "../ClonalStatusEnum"
    

        
      GeneticAnalysis : copy_number
        
      GeneticAnalysis : copy_number_status
        
          
    
        
        
        GeneticAnalysis --> "*" CopyNumberStatusEnum : copy_number_status
        click CopyNumberStatusEnum href "../CopyNumberStatusEnum"
    

        
      GeneticAnalysis : course_timepoint
        
          
    
        
        
        GeneticAnalysis --> "*" CourseTimepointEnum : course_timepoint
        click CourseTimepointEnum href "../CourseTimepointEnum"
    

        
      GeneticAnalysis : cytodifferentiation
        
          
    
        
        
        GeneticAnalysis --> "*" CytodifferentiationEnum : cytodifferentiation
        click CytodifferentiationEnum href "../CytodifferentiationEnum"
    

        
      GeneticAnalysis : dna_index
        
          
    
        
        
        GeneticAnalysis --> "*" DnaIndexEnum : dna_index
        click DnaIndexEnum href "../DnaIndexEnum"
    

        
      GeneticAnalysis : dna_index_numeric
        
      GeneticAnalysis : exon_number
        
      GeneticAnalysis : external_ref_id
        
      GeneticAnalysis : external_ref_id_system
        
          
    
        
        
        GeneticAnalysis --> "*" ExternalRefIdSystemEnum : external_ref_id_system
        click ExternalRefIdSystemEnum href "../ExternalRefIdSystemEnum"
    

        
      GeneticAnalysis : gene
        
      GeneticAnalysis : gene_fusion_partner
        
      GeneticAnalysis : gene_panel_name
        
      GeneticAnalysis : gene_panel_size
        
          
    
        
        
        GeneticAnalysis --> "*" GenePanelSizeEnum : gene_panel_size
        click GenePanelSizeEnum href "../GenePanelSizeEnum"
    

        
      GeneticAnalysis : gene_panel_source
        
          
    
        
        
        GeneticAnalysis --> "*" GenePanelSourceEnum : gene_panel_source
        click GenePanelSourceEnum href "../GenePanelSourceEnum"
    

        
      GeneticAnalysis : gene_panel_version
        
      GeneticAnalysis : genomic_source_class
        
          
    
        
        
        GeneticAnalysis --> "*" GenomicSourceClassEnum : genomic_source_class
        click GenomicSourceClassEnum href "../GenomicSourceClassEnum"
    

        
      GeneticAnalysis : hgvs_accession
        
      GeneticAnalysis : hgvs_coding
        
      GeneticAnalysis : hgvs_genomic
        
      GeneticAnalysis : hgvs_protein
        
      GeneticAnalysis : honest_broker_subject_id
        
      GeneticAnalysis : independent_aberrations
        
      GeneticAnalysis : inheritance_pattern
        
          
    
        
        
        GeneticAnalysis --> "*" InheritancePatternEnum : inheritance_pattern
        click InheritancePatternEnum href "../InheritancePatternEnum"
    

        
      GeneticAnalysis : iscn
        
      GeneticAnalysis : karyotype_status
        
          
    
        
        
        GeneticAnalysis --> "*" KaryotypeStatusEnum : karyotype_status
        click KaryotypeStatusEnum href "../KaryotypeStatusEnum"
    

        
      GeneticAnalysis : maf
        
          
    
        
        
        GeneticAnalysis --> "*" MafEnum : maf
        click MafEnum href "../MafEnum"
    

        
      GeneticAnalysis : maf_numeric
        
      GeneticAnalysis : method
        
          
    
        
        
        GeneticAnalysis --> "*" MethodEnum : method
        click MethodEnum href "../MethodEnum"
    

        
      GeneticAnalysis : mitotic_rate
        
          
    
        
        
        GeneticAnalysis --> "*" MitoticRateEnum : mitotic_rate
        click MitoticRateEnum href "../MitoticRateEnum"
    

        
      GeneticAnalysis : mosaicism
        
          
    
        
        
        GeneticAnalysis --> "*" MosaicismEnum : mosaicism
        click MosaicismEnum href "../MosaicismEnum"
    

        
      GeneticAnalysis : mosaicism_percent
        
      GeneticAnalysis : parental_status
        
          
    
        
        
        GeneticAnalysis --> "*" ParentalStatusEnum : parental_status
        click ParentalStatusEnum href "../ParentalStatusEnum"
    

        
      GeneticAnalysis : reported_significance
        
          
    
        
        
        GeneticAnalysis --> "*" ReportedSignificanceEnum : reported_significance
        click ReportedSignificanceEnum href "../ReportedSignificanceEnum"
    

        
      GeneticAnalysis : review_source
        
          
    
        
        
        GeneticAnalysis --> "*" ReviewSourceEnum : review_source
        click ReviewSourceEnum href "../ReviewSourceEnum"
    

        
      GeneticAnalysis : source_pct
        
          
    
        
        
        GeneticAnalysis --> "*" SourcePctEnum : source_pct
        click SourcePctEnum href "../SourcePctEnum"
    

        
      GeneticAnalysis : source_pct_numeric
        
      GeneticAnalysis : specimen
        
          
    
        
        
        GeneticAnalysis --> "*" SpecimenEnum : specimen
        click SpecimenEnum href "../SpecimenEnum"
    

        
      GeneticAnalysis : status
        
          
    
        
        
        GeneticAnalysis --> "*" StatusEnum : status
        click StatusEnum href "../StatusEnum"
    

        
      GeneticAnalysis : time_period_submitter_id
        
      GeneticAnalysis : total_chromosomes
        
      GeneticAnalysis : vaf_numeric
        
      
```




<!-- no inheritance hierarchy -->


## Slots

| Name | Cardinality and Range | Description | Inheritance |
| ---  | --- | --- | --- |
| [honest_broker_subject_id](honest_broker_subject_id.md) | * <br/> [String](String.md) |  | direct |
| [age_at_genetic_analysis](age_at_genetic_analysis.md) | * <br/> [Integer](Integer.md) |  | direct |
| [time_period_submitter_id](time_period_submitter_id.md) | * <br/> [String](String.md) |  | direct |
| [specimen](specimen.md) | * <br/> [SpecimenEnum](SpecimenEnum.md) |  | direct |
| [method](method.md) | * <br/> [MethodEnum](MethodEnum.md) |  | direct |
| [gene_panel_source](gene_panel_source.md) | * <br/> [GenePanelSourceEnum](GenePanelSourceEnum.md) |  | direct |
| [gene_panel_name](gene_panel_name.md) | * <br/> [String](String.md) |  | direct |
| [gene_panel_version](gene_panel_version.md) | * <br/> [String](String.md) |  | direct |
| [cascade_testing](cascade_testing.md) | * <br/> [CascadeTestingEnum](CascadeTestingEnum.md) |  | direct |
| [gene_panel_size](gene_panel_size.md) | * <br/> [GenePanelSizeEnum](GenePanelSizeEnum.md) |  | direct |
| [genomic_source_class](genomic_source_class.md) | * <br/> [GenomicSourceClassEnum](GenomicSourceClassEnum.md) |  | direct |
| [mosaicism](mosaicism.md) | * <br/> [MosaicismEnum](MosaicismEnum.md) |  | direct |
| [mosaicism_percent](mosaicism_percent.md) | * <br/> [Decimal](Decimal.md) |  | direct |
| [status](status.md) | * <br/> [StatusEnum](StatusEnum.md) |  | direct |
| [alteration](alteration.md) | * <br/> [AlterationEnum](AlterationEnum.md) |  | direct |
| [chromosome](chromosome.md) | * <br/> [ChromosomeEnum](ChromosomeEnum.md) |  | direct |
| [chromosomal_translocation_partner](chromosomal_translocation_partner.md) | * <br/> [ChromosomalTranslocationPartnerEnum](ChromosomalTranslocationPartnerEnum.md) |  | direct |
| [iscn](iscn.md) | * <br/> [String](String.md) |  | direct |
| [gene](gene.md) | * <br/> [String](String.md) |  | direct |
| [gene_fusion_partner](gene_fusion_partner.md) | * <br/> [String](String.md) |  | direct |
| [hgvs_accession](hgvs_accession.md) | * <br/> [String](String.md) |  | direct |
| [hgvs_genomic](hgvs_genomic.md) | * <br/> [String](String.md) |  | direct |
| [hgvs_coding](hgvs_coding.md) | * <br/> [String](String.md) |  | direct |
| [hgvs_protein](hgvs_protein.md) | * <br/> [String](String.md) |  | direct |
| [alteration_type](alteration_type.md) | * <br/> [AlterationTypeEnum](AlterationTypeEnum.md) |  | direct |
| [copy_number_status](copy_number_status.md) | * <br/> [CopyNumberStatusEnum](CopyNumberStatusEnum.md) |  | direct |
| [copy_number](copy_number.md) | * <br/> [Decimal](Decimal.md) |  | direct |
| [alteration_effect](alteration_effect.md) | * <br/> [AlterationEffectEnum](AlterationEffectEnum.md) |  | direct |
| [alteration_region](alteration_region.md) | * <br/> [AlterationRegionEnum](AlterationRegionEnum.md) |  | direct |
| [exon_number](exon_number.md) | * <br/> [Integer](Integer.md) |  | direct |
| [allelic_state](allelic_state.md) | * <br/> [AllelicStateEnum](AllelicStateEnum.md) |  | direct |
| [parental_status](parental_status.md) | * <br/> [ParentalStatusEnum](ParentalStatusEnum.md) |  | direct |
| [reported_significance](reported_significance.md) | * <br/> [ReportedSignificanceEnum](ReportedSignificanceEnum.md) |  | direct |
| [external_ref_id_system](external_ref_id_system.md) | * <br/> [ExternalRefIdSystemEnum](ExternalRefIdSystemEnum.md) |  | direct |
| [external_ref_id](external_ref_id.md) | * <br/> [String](String.md) |  | direct |
| [maf](maf.md) | * <br/> [MafEnum](MafEnum.md) |  | direct |
| [maf_numeric](maf_numeric.md) | * <br/> [Decimal](Decimal.md) |  | direct |
| [vaf_numeric](vaf_numeric.md) | * <br/> [Decimal](Decimal.md) |  | direct |
| [dna_index](dna_index.md) | * <br/> [DnaIndexEnum](DnaIndexEnum.md) |  | direct |
| [dna_index_numeric](dna_index_numeric.md) | * <br/> [Decimal](Decimal.md) |  | direct |
| [karyotype_status](karyotype_status.md) | * <br/> [KaryotypeStatusEnum](KaryotypeStatusEnum.md) |  | direct |
| [total_chromosomes](total_chromosomes.md) | * <br/> [Decimal](Decimal.md) |  | direct |
| [independent_aberrations](independent_aberrations.md) | * <br/> [Decimal](Decimal.md) |  | direct |
| [cells_in_metaphase](cells_in_metaphase.md) | * <br/> [Decimal](Decimal.md) |  | direct |
| [allele_count](allele_count.md) | * <br/> [Decimal](Decimal.md) |  | direct |
| [inheritance_pattern](inheritance_pattern.md) | * <br/> [InheritancePatternEnum](InheritancePatternEnum.md) |  | direct |
| [review_source](review_source.md) | * <br/> [ReviewSourceEnum](ReviewSourceEnum.md) |  | direct |
| [classification](classification.md) | * <br/> [ClassificationEnum](ClassificationEnum.md) |  | direct |
| [course_timepoint](course_timepoint.md) | * <br/> [CourseTimepointEnum](CourseTimepointEnum.md) |  | direct |
| [biological_analyte](biological_analyte.md) | * <br/> [BiologicalAnalyteEnum](BiologicalAnalyteEnum.md) |  | direct |
| [source_pct](source_pct.md) | * <br/> [SourcePctEnum](SourcePctEnum.md) |  | direct |
| [source_pct_numeric](source_pct_numeric.md) | * <br/> [Decimal](Decimal.md) |  | direct |
| [clonal_status](clonal_status.md) | * <br/> [ClonalStatusEnum](ClonalStatusEnum.md) |  | direct |
| [cytodifferentiation](cytodifferentiation.md) | * <br/> [CytodifferentiationEnum](CytodifferentiationEnum.md) |  | direct |
| [mitotic_rate](mitotic_rate.md) | * <br/> [MitoticRateEnum](MitoticRateEnum.md) |  | direct |
| [alt_status](alt_status.md) | * <br/> [AltStatusEnum](AltStatusEnum.md) |  | direct |









## Comments

* D4CGNote: One observation/row per genetic alteration

## Identifier and Mapping Information





### Annotations

| property | value |
| --- | --- |
| domain | testing |
| sequence_group | 18000000 |




### Schema Source


* from schema: https://example.org/pcdc/schema




## Mappings

| Mapping Type | Mapped Value |
| ---  | ---  |
| self | pcdc:GeneticAnalysis |
| native | pcdc:GeneticAnalysis |







## LinkML Source

<!-- TODO: investigate https://stackoverflow.com/questions/37606292/how-to-create-tabbed-code-blocks-in-mkdocs-or-sphinx -->

### Direct

<details>
```yaml
name: GeneticAnalysis
extensions:
  provenance:
    tag: provenance
    value:
    - agent: mwatkins
      entity: pcdc.GeneticAnalysis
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
    value: '18000000'
comments:
- 'D4CGNote: One observation/row per genetic alteration'
from_schema: https://example.org/pcdc/schema
slots:
- honest_broker_subject_id
- age_at_genetic_analysis
- time_period_submitter_id
- specimen
- method
- gene_panel_source
- gene_panel_name
- gene_panel_version
- cascade_testing
- gene_panel_size
- genomic_source_class
- mosaicism
- mosaicism_percent
- status
- alteration
- chromosome
- chromosomal_translocation_partner
- iscn
- gene
- gene_fusion_partner
- hgvs_accession
- hgvs_genomic
- hgvs_coding
- hgvs_protein
- alteration_type
- copy_number_status
- copy_number
- alteration_effect
- alteration_region
- exon_number
- allelic_state
- parental_status
- reported_significance
- external_ref_id_system
- external_ref_id
- maf
- maf_numeric
- vaf_numeric
- dna_index
- dna_index_numeric
- karyotype_status
- total_chromosomes
- independent_aberrations
- cells_in_metaphase
- allele_count
- inheritance_pattern
- review_source
- classification
- course_timepoint
- biological_analyte
- source_pct
- source_pct_numeric
- clonal_status
- cytodifferentiation
- mitotic_rate
- alt_status

```
</details>

### Induced

<details>
```yaml
name: GeneticAnalysis
extensions:
  provenance:
    tag: provenance
    value:
    - agent: mwatkins
      entity: pcdc.GeneticAnalysis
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
    value: '18000000'
comments:
- 'D4CGNote: One observation/row per genetic alteration'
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
    owner: GeneticAnalysis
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
  age_at_genetic_analysis:
    name: age_at_genetic_analysis
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.GeneticAnalysis.age_at_genetic_analysis
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '18002000'
    comments:
    - ''
    from_schema: https://example.org/pcdc/schema
    rank: 1000
    slot_uri: ncit:C168848
    alias: age_at_genetic_analysis
    owner: GeneticAnalysis
    domain_of:
    - GeneticAnalysis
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
    owner: GeneticAnalysis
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
    owner: GeneticAnalysis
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
    owner: GeneticAnalysis
    domain_of:
    - LaboratoryTest
    - GeneticAnalysis
    - MinimalResidualDisease
    range: MethodEnum
    required: false
    multivalued: true
  gene_panel_source:
    name: gene_panel_source
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.GeneticAnalysis.gene_panel_source
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '18006000'
    comments:
    - ''
    from_schema: https://example.org/pcdc/schema
    rank: 1000
    slot_uri: ''
    alias: gene_panel_source
    owner: GeneticAnalysis
    domain_of:
    - GeneticAnalysis
    range: GenePanelSourceEnum
    required: false
    multivalued: true
  gene_panel_name:
    name: gene_panel_name
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.GeneticAnalysis.gene_panel_name
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '18007000'
    comments:
    - ''
    from_schema: https://example.org/pcdc/schema
    rank: 1000
    slot_uri: ''
    alias: gene_panel_name
    owner: GeneticAnalysis
    domain_of:
    - GeneticAnalysis
    range: string
    required: false
    multivalued: true
  gene_panel_version:
    name: gene_panel_version
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.GeneticAnalysis.gene_panel_version
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '18008000'
    comments:
    - ''
    from_schema: https://example.org/pcdc/schema
    rank: 1000
    slot_uri: ''
    alias: gene_panel_version
    owner: GeneticAnalysis
    domain_of:
    - GeneticAnalysis
    range: string
    required: false
    multivalued: true
  cascade_testing:
    name: cascade_testing
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.GeneticAnalysis.cascade_testing
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '18009000'
    comments:
    - ''
    from_schema: https://example.org/pcdc/schema
    rank: 1000
    slot_uri: ncit:C200724
    alias: cascade_testing
    owner: GeneticAnalysis
    domain_of:
    - GeneticAnalysis
    range: CascadeTestingEnum
    required: false
    multivalued: true
  gene_panel_size:
    name: gene_panel_size
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.GeneticAnalysis.gene_panel_size
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '18010000'
    comments:
    - ''
    from_schema: https://example.org/pcdc/schema
    rank: 1000
    slot_uri: ''
    alias: gene_panel_size
    owner: GeneticAnalysis
    domain_of:
    - GeneticAnalysis
    range: GenePanelSizeEnum
    required: false
    multivalued: true
  genomic_source_class:
    name: genomic_source_class
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.GeneticAnalysis.genomic_source_class
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '18011000'
    comments:
    - ''
    from_schema: https://example.org/pcdc/schema
    rank: 1000
    slot_uri: ''
    alias: genomic_source_class
    owner: GeneticAnalysis
    domain_of:
    - GeneticAnalysis
    range: GenomicSourceClassEnum
    required: false
    multivalued: true
  mosaicism:
    name: mosaicism
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.GeneticAnalysis.mosaicism
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '18012000'
    comments:
    - ''
    from_schema: https://example.org/pcdc/schema
    rank: 1000
    slot_uri: ncit:C92976
    alias: mosaicism
    owner: GeneticAnalysis
    domain_of:
    - GeneticAnalysis
    range: MosaicismEnum
    required: false
    multivalued: true
  mosaicism_percent:
    name: mosaicism_percent
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.GeneticAnalysis.mosaicism_percent
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '18013000'
    comments:
    - ''
    from_schema: https://example.org/pcdc/schema
    rank: 1000
    slot_uri: ncit:C92976
    alias: mosaicism_percent
    owner: GeneticAnalysis
    domain_of:
    - GeneticAnalysis
    range: decimal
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
    owner: GeneticAnalysis
    domain_of:
    - GeneticAnalysis
    - DiseaseSiteAssessment
    range: StatusEnum
    required: false
    multivalued: true
  alteration:
    name: alteration
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.GeneticAnalysis.alteration
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '18015000'
    comments:
    - ''
    from_schema: https://example.org/pcdc/schema
    rank: 1000
    slot_uri: ncit:C3910
    alias: alteration
    owner: GeneticAnalysis
    domain_of:
    - GeneticAnalysis
    range: AlterationEnum
    required: false
    multivalued: true
  chromosome:
    name: chromosome
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.GeneticAnalysis.chromosome
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '18016000'
    comments:
    - ''
    from_schema: https://example.org/pcdc/schema
    rank: 1000
    slot_uri: ncit:C13202
    alias: chromosome
    owner: GeneticAnalysis
    domain_of:
    - GeneticAnalysis
    range: ChromosomeEnum
    required: false
    multivalued: true
  chromosomal_translocation_partner:
    name: chromosomal_translocation_partner
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.GeneticAnalysis.chromosomal_translocation_partner
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '18017000'
    comments:
    - ''
    from_schema: https://example.org/pcdc/schema
    rank: 1000
    slot_uri: ''
    alias: chromosomal_translocation_partner
    owner: GeneticAnalysis
    domain_of:
    - GeneticAnalysis
    range: ChromosomalTranslocationPartnerEnum
    required: false
    multivalued: true
  iscn:
    name: iscn
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.GeneticAnalysis.iscn
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '18018000'
    comments:
    - ''
    from_schema: https://example.org/pcdc/schema
    rank: 1000
    slot_uri: ncit:C156450
    alias: iscn
    owner: GeneticAnalysis
    domain_of:
    - GeneticAnalysis
    range: string
    required: false
    multivalued: true
  gene:
    name: gene
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.GeneticAnalysis.gene
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '18019000'
    comments:
    - ''
    from_schema: https://example.org/pcdc/schema
    rank: 1000
    slot_uri: ncit:C173595
    alias: gene
    owner: GeneticAnalysis
    domain_of:
    - GeneticAnalysis
    range: string
    required: false
    multivalued: true
  gene_fusion_partner:
    name: gene_fusion_partner
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.GeneticAnalysis.gene_fusion_partner
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '18020000'
    comments:
    - ''
    from_schema: https://example.org/pcdc/schema
    rank: 1000
    slot_uri: ncit:C171253
    alias: gene_fusion_partner
    owner: GeneticAnalysis
    domain_of:
    - GeneticAnalysis
    range: string
    required: false
    multivalued: true
  hgvs_accession:
    name: hgvs_accession
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.GeneticAnalysis.hgvs_accession
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '18021000'
    comments:
    - ''
    from_schema: https://example.org/pcdc/schema
    rank: 1000
    slot_uri: ''
    alias: hgvs_accession
    owner: GeneticAnalysis
    domain_of:
    - GeneticAnalysis
    range: string
    required: false
    multivalued: true
  hgvs_genomic:
    name: hgvs_genomic
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.GeneticAnalysis.hgvs_genomic
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '18022000'
    comments:
    - ''
    from_schema: https://example.org/pcdc/schema
    rank: 1000
    slot_uri: ''
    alias: hgvs_genomic
    owner: GeneticAnalysis
    domain_of:
    - GeneticAnalysis
    range: string
    required: false
    multivalued: true
  hgvs_coding:
    name: hgvs_coding
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.GeneticAnalysis.hgvs_coding
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '18023000'
    comments:
    - ''
    from_schema: https://example.org/pcdc/schema
    rank: 1000
    slot_uri: ncit:C198546
    alias: hgvs_coding
    owner: GeneticAnalysis
    domain_of:
    - GeneticAnalysis
    range: string
    required: false
    multivalued: true
  hgvs_protein:
    name: hgvs_protein
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.GeneticAnalysis.hgvs_protein
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '18024000'
    comments:
    - ''
    from_schema: https://example.org/pcdc/schema
    rank: 1000
    slot_uri: ncit:C97928
    alias: hgvs_protein
    owner: GeneticAnalysis
    domain_of:
    - GeneticAnalysis
    range: string
    required: false
    multivalued: true
  alteration_type:
    name: alteration_type
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.GeneticAnalysis.alteration_type
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '18025000'
    comments:
    - ''
    from_schema: https://example.org/pcdc/schema
    rank: 1000
    slot_uri: ncit:C13202
    alias: alteration_type
    owner: GeneticAnalysis
    domain_of:
    - GeneticAnalysis
    range: AlterationTypeEnum
    required: false
    multivalued: true
  copy_number_status:
    name: copy_number_status
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.GeneticAnalysis.copy_number_status
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '18026000'
    comments:
    - ''
    from_schema: https://example.org/pcdc/schema
    rank: 1000
    slot_uri: ''
    alias: copy_number_status
    owner: GeneticAnalysis
    domain_of:
    - GeneticAnalysis
    range: CopyNumberStatusEnum
    required: false
    multivalued: true
  copy_number:
    name: copy_number
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.GeneticAnalysis.copy_number
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '18027000'
    comments:
    - ''
    from_schema: https://example.org/pcdc/schema
    rank: 1000
    slot_uri: ncit:C49142
    alias: copy_number
    owner: GeneticAnalysis
    domain_of:
    - GeneticAnalysis
    range: decimal
    required: false
    multivalued: true
  alteration_effect:
    name: alteration_effect
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.GeneticAnalysis.alteration_effect
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '18028000'
    comments:
    - ''
    from_schema: https://example.org/pcdc/schema
    rank: 1000
    slot_uri: ncit:C204195
    alias: alteration_effect
    owner: GeneticAnalysis
    domain_of:
    - GeneticAnalysis
    range: AlterationEffectEnum
    required: false
    multivalued: true
  alteration_region:
    name: alteration_region
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.GeneticAnalysis.alteration_region
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '18029000'
    comments:
    - ''
    from_schema: https://example.org/pcdc/schema
    rank: 1000
    slot_uri: ''
    alias: alteration_region
    owner: GeneticAnalysis
    domain_of:
    - GeneticAnalysis
    range: AlterationRegionEnum
    required: false
    multivalued: true
  exon_number:
    name: exon_number
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.GeneticAnalysis.exon_number
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '18030000'
    comments:
    - ''
    from_schema: https://example.org/pcdc/schema
    rank: 1000
    slot_uri: ''
    alias: exon_number
    owner: GeneticAnalysis
    domain_of:
    - GeneticAnalysis
    range: integer
    required: false
    multivalued: true
  allelic_state:
    name: allelic_state
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.GeneticAnalysis.allelic_state
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '18031000'
    comments:
    - ''
    from_schema: https://example.org/pcdc/schema
    rank: 1000
    slot_uri: ''
    alias: allelic_state
    owner: GeneticAnalysis
    domain_of:
    - GeneticAnalysis
    range: AllelicStateEnum
    required: false
    multivalued: true
  parental_status:
    name: parental_status
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.GeneticAnalysis.parental_status
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '18032000'
    comments:
    - ''
    from_schema: https://example.org/pcdc/schema
    rank: 1000
    slot_uri: ''
    alias: parental_status
    owner: GeneticAnalysis
    domain_of:
    - GeneticAnalysis
    range: ParentalStatusEnum
    required: false
    multivalued: true
  reported_significance:
    name: reported_significance
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.GeneticAnalysis.reported_significance
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '18033000'
    comments:
    - ''
    from_schema: https://example.org/pcdc/schema
    rank: 1000
    slot_uri: ''
    alias: reported_significance
    owner: GeneticAnalysis
    domain_of:
    - GeneticAnalysis
    range: ReportedSignificanceEnum
    required: false
    multivalued: true
  external_ref_id_system:
    name: external_ref_id_system
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.GeneticAnalysis.external_ref_id_system
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '18034000'
    comments:
    - ''
    from_schema: https://example.org/pcdc/schema
    rank: 1000
    slot_uri: ''
    alias: external_ref_id_system
    owner: GeneticAnalysis
    domain_of:
    - GeneticAnalysis
    range: ExternalRefIdSystemEnum
    required: false
    multivalued: true
  external_ref_id:
    name: external_ref_id
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.GeneticAnalysis.external_ref_id
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '18035000'
    comments:
    - ''
    from_schema: https://example.org/pcdc/schema
    rank: 1000
    slot_uri: ''
    alias: external_ref_id
    owner: GeneticAnalysis
    domain_of:
    - GeneticAnalysis
    range: string
    required: false
    multivalued: true
  maf:
    name: maf
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.GeneticAnalysis.maf
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '18036000'
    comments:
    - ''
    from_schema: https://example.org/pcdc/schema
    rank: 1000
    slot_uri: ''
    alias: maf
    owner: GeneticAnalysis
    domain_of:
    - GeneticAnalysis
    range: MafEnum
    required: false
    multivalued: true
  maf_numeric:
    name: maf_numeric
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.GeneticAnalysis.maf_numeric
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '18037000'
    comments:
    - ''
    from_schema: https://example.org/pcdc/schema
    rank: 1000
    slot_uri: ncit:C173545
    alias: maf_numeric
    owner: GeneticAnalysis
    domain_of:
    - GeneticAnalysis
    range: decimal
    required: false
    multivalued: true
  vaf_numeric:
    name: vaf_numeric
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.GeneticAnalysis.vaf_numeric
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '18038000'
    comments:
    - ''
    from_schema: https://example.org/pcdc/schema
    rank: 1000
    slot_uri: ''
    alias: vaf_numeric
    owner: GeneticAnalysis
    domain_of:
    - GeneticAnalysis
    range: decimal
    required: false
    multivalued: true
  dna_index:
    name: dna_index
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.GeneticAnalysis.dna_index
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '18039000'
    comments:
    - ''
    from_schema: https://example.org/pcdc/schema
    rank: 1000
    slot_uri: ''
    alias: dna_index
    owner: GeneticAnalysis
    domain_of:
    - GeneticAnalysis
    range: DnaIndexEnum
    required: false
    multivalued: true
  dna_index_numeric:
    name: dna_index_numeric
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.GeneticAnalysis.dna_index_numeric
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '18040000'
    comments:
    - ''
    from_schema: https://example.org/pcdc/schema
    rank: 1000
    slot_uri: ncit:C86972
    alias: dna_index_numeric
    owner: GeneticAnalysis
    domain_of:
    - GeneticAnalysis
    range: decimal
    required: false
    multivalued: true
  karyotype_status:
    name: karyotype_status
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.GeneticAnalysis.karyotype_status
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '18041000'
    comments:
    - ''
    from_schema: https://example.org/pcdc/schema
    rank: 1000
    slot_uri: ncit:C168871
    alias: karyotype_status
    owner: GeneticAnalysis
    domain_of:
    - GeneticAnalysis
    range: KaryotypeStatusEnum
    required: false
    multivalued: true
  total_chromosomes:
    name: total_chromosomes
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.GeneticAnalysis.total_chromosomes
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '18042000'
    comments:
    - ''
    from_schema: https://example.org/pcdc/schema
    rank: 1000
    slot_uri: ncit:C177370
    alias: total_chromosomes
    owner: GeneticAnalysis
    domain_of:
    - GeneticAnalysis
    range: decimal
    required: false
    multivalued: true
  independent_aberrations:
    name: independent_aberrations
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.GeneticAnalysis.independent_aberrations
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '18043000'
    comments:
    - ''
    from_schema: https://example.org/pcdc/schema
    rank: 1000
    slot_uri: ncit:C173279
    alias: independent_aberrations
    owner: GeneticAnalysis
    domain_of:
    - GeneticAnalysis
    range: decimal
    required: false
    multivalued: true
  cells_in_metaphase:
    name: cells_in_metaphase
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.GeneticAnalysis.cells_in_metaphase
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '18044000'
    comments:
    - ''
    from_schema: https://example.org/pcdc/schema
    rank: 1000
    slot_uri: ncit:C168918
    alias: cells_in_metaphase
    owner: GeneticAnalysis
    domain_of:
    - GeneticAnalysis
    range: decimal
    required: false
    multivalued: true
  allele_count:
    name: allele_count
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.GeneticAnalysis.allele_count
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '18045000'
    comments:
    - ''
    from_schema: https://example.org/pcdc/schema
    rank: 1000
    slot_uri: ''
    alias: allele_count
    owner: GeneticAnalysis
    domain_of:
    - GeneticAnalysis
    range: decimal
    required: false
    multivalued: true
  inheritance_pattern:
    name: inheritance_pattern
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.GeneticAnalysis.inheritance_pattern
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '18046000'
    comments:
    - ''
    from_schema: https://example.org/pcdc/schema
    rank: 1000
    slot_uri: ncit:C45827
    alias: inheritance_pattern
    owner: GeneticAnalysis
    domain_of:
    - GeneticAnalysis
    range: InheritancePatternEnum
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
    owner: GeneticAnalysis
    domain_of:
    - GeneticAnalysis
    - Diagnosis
    - DiseaseSiteAssessment
    range: ReviewSourceEnum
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
    owner: GeneticAnalysis
    domain_of:
    - GeneticAnalysis
    - DiseaseSiteAssessment
    - BiopsyAndSurgicalProcedures
    - RadiationTherapy
    range: ClassificationEnum
    required: false
    multivalued: true
  course_timepoint:
    name: course_timepoint
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.GeneticAnalysis.course_timepoint
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '18050000'
    comments:
    - ''
    from_schema: https://example.org/pcdc/schema
    rank: 1000
    slot_uri: ''
    alias: course_timepoint
    owner: GeneticAnalysis
    domain_of:
    - GeneticAnalysis
    range: CourseTimepointEnum
    required: false
    multivalued: true
  biological_analyte:
    name: biological_analyte
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.GeneticAnalysis.biological_analyte
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '18051000'
    comments:
    - ''
    from_schema: https://example.org/pcdc/schema
    rank: 1000
    slot_uri: ''
    alias: biological_analyte
    owner: GeneticAnalysis
    domain_of:
    - GeneticAnalysis
    range: BiologicalAnalyteEnum
    required: false
    multivalued: true
  source_pct:
    name: source_pct
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.GeneticAnalysis.source_pct
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '18052000'
    comments:
    - ''
    from_schema: https://example.org/pcdc/schema
    rank: 1000
    slot_uri: ''
    alias: source_pct
    owner: GeneticAnalysis
    domain_of:
    - GeneticAnalysis
    range: SourcePctEnum
    required: false
    multivalued: true
  source_pct_numeric:
    name: source_pct_numeric
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.GeneticAnalysis.source_pct_numeric
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '18053000'
    comments:
    - ''
    from_schema: https://example.org/pcdc/schema
    rank: 1000
    slot_uri: ''
    alias: source_pct_numeric
    owner: GeneticAnalysis
    domain_of:
    - GeneticAnalysis
    range: decimal
    required: false
    multivalued: true
  clonal_status:
    name: clonal_status
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.GeneticAnalysis.clonal_status
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '18054000'
    comments:
    - ''
    from_schema: https://example.org/pcdc/schema
    rank: 1000
    slot_uri: ''
    alias: clonal_status
    owner: GeneticAnalysis
    domain_of:
    - GeneticAnalysis
    range: ClonalStatusEnum
    required: false
    multivalued: true
  cytodifferentiation:
    name: cytodifferentiation
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.GeneticAnalysis.cytodifferentiation
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '18055000'
    comments:
    - ''
    from_schema: https://example.org/pcdc/schema
    rank: 1000
    slot_uri: ''
    alias: cytodifferentiation
    owner: GeneticAnalysis
    domain_of:
    - GeneticAnalysis
    range: CytodifferentiationEnum
    required: false
    multivalued: true
  mitotic_rate:
    name: mitotic_rate
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.GeneticAnalysis.mitotic_rate
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '18056000'
    comments:
    - ''
    from_schema: https://example.org/pcdc/schema
    rank: 1000
    slot_uri: ncit:C138982
    alias: mitotic_rate
    owner: GeneticAnalysis
    domain_of:
    - GeneticAnalysis
    range: MitoticRateEnum
    required: false
    multivalued: true
  alt_status:
    name: alt_status
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.GeneticAnalysis.alt_status
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '18057000'
    comments:
    - ''
    from_schema: https://example.org/pcdc/schema
    rank: 1000
    slot_uri: ''
    alias: alt_status
    owner: GeneticAnalysis
    domain_of:
    - GeneticAnalysis
    range: AltStatusEnum
    required: false
    multivalued: true

```
</details>