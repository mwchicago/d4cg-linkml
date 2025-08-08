# Enum: MethodEnum 



URI: [MethodEnum](MethodEnum.md)

## Permissible Values

| Value | Meaning | Description |
| --- | --- | --- |
| Cytology | ncit:C16491 | The light microscopic study of normal and abnormal cells in fine needle aspir... |
| ddPCR | ncit:C166064 | A type of digital polymerase chain reaction technique in which the sample is ... |
| Flow Cytometry | ncit:C16585 | A technique for counting, examining and sorting microscopic particles suspend... |
| MicroRNA Sequencing | ncit:C156057 | A next-generation or massively parallel high-throughput DNA sequencing-based ... |
| Morphology Method | ncit:C117624 | The technique used to administer the morphologic assessment |
| PCR | ncit:C17003 | A method for amplifying a DNA base sequence using multiple rounds of heat den... |
| qPCR | ncit:C51962 | An application of PCR that measures the products generated during each cycle ... |
| Other | ncit:C17649 | Different than the one(s) previously specified or mentioned |
| Unknown | ncit:C17998 | Reported as unknown by the data contributor |
| Not Reported | ncit:C43234 | Not provided or available |
| Array CGH | ncit:C18084 | Comparative genomic hybridization (CGH) is a technique that allows the detect... |
| CGH | ncit:C18084 | Comparative genomic hybridization (CGH) is a technique that allows the detect... |
| Cytogenetics, NOS | ncit:C16487 | The branch of biology that studies the cellular aspects of heredity, especial... |
| Fluorescence In Situ Hybridization | ncit:C17563 | A physical mapping approach that uses fluorescent tags to detect hybridizatio... |
| Genotyping, NOS | ncit:C45447 | The determination of the DNA sequence of an individual |
| Karyotyping | ncit:C25215 | The assessment of the chromosomal morphology and number in somatic cells of a... |
| Methylation, NOS | ncit:C16848 | The covalent chemical or biochemical addition of a methyl group(s) to a compo... |
| RT-PCR | ncit:C18136 | A laboratory procedure in which an RNA strand is first transcribed into a DNA... |
| Sequencing, Methylation Array | ncit:C165222 | The use of a high-throughput microarray where all of the known CpG islands ei... |
| Sequencing, Nanostring |  | Nanostring is an amplification-free technology that measures nucleic acid con... |
| Sequencing, NGS, lcWGS |  | Low-coverage whole genome sequencing |
| Sequencing, NGS, Multi-Gene Panel | ncit:C198412 | An application of next-generation targeted sequencing where the sequencing pr... |
| Sequencing, NGS, NOS | ncit:C101293 | Technologies that facilitate the rapid determination of the nucleotide sequen... |
| Sequencing, NGS, Single Gene DNA |  | A precise molecular biology technique used to determine the exact sequence of... |
| Sequencing, NGS, Single Site |  |  |
| Sequencing, NGS, Targeted DNA | ncit:C158253 | A cytogenetic abnormality characterized by the occurrence of a large number o... |
| Sequencing, NGS, Targeted RNA | ncit:C158252 | A type of whole transcriptome shotgun sequencing technique in which select po... |
| Sequencing, NGS, TDS |  | TDS genetic sequencing, or transcriptional disease signature sequencing, is a... |
| Sequencing, NGS, Total RNA | ncit:C124261 | A procedure that can determine the nucleotide sequence for all of the RNA tra... |
| Sequencing, NGS, Whole Exome | ncit:C101295 | A procedure that can determine the DNA sequence for all of the exons in an in... |
| Sequencing, NGS, Whole Genome | ncit:C101295 | A procedure that can determine the DNA sequence for all of the exons in an in... |
| Sequencing, Sanger, Capillary Electropheresis |  | Sanger sequencing is a DNA sequencing method that uses fluorescently labeled ... |
| Sequencing, Sanger, Gel Electropheresis |  | Sanger sequencing is a DNA sequencing method that uses fluorescently labeled ... |
| Sequencing, Sanger, NOS |  |  |
| SNP Array | ncit:C116151 | A genomic microarray-based method able to detect single nucleotide polymorphi... |
| Flow Cytometry, Different-From-Normal | ncit:C168956 | The use of flow cytometry to detect whether material or cells in a sample or ... |
| Flow Cytometry, Leukemia-Associated Immunophenotypes | ncit:C168812 | A technique with leukemia-associated immunophenotypes for counting, examining... |
| Flow Cytometry, NOS | ncit:C16585 | A technique for counting, examining and sorting microscopic particles suspend... |
| Molecular Real-time Quantitative PCR | ncit:C51962 | An application of PCR that measures the products generated during each cycle ... |
| Next Generation Sequencing | ncit:C101293 | Technologies that facilitate the rapid determination of the nucleotide sequen... |




## Slots

| Name | Description |
| ---  | --- |
| [method](method.md) |  |






## Identifier and Mapping Information







### Schema Source


* from schema: https://example.org/pcdc/schema






## LinkML Source

<details>
```yaml
name: MethodEnum
from_schema: https://example.org/pcdc/schema
rank: 1000
permissible_values:
  Cytology:
    text: Cytology
    description: The light microscopic study of normal and abnormal cells in fine
      needle aspirates (FNAs), body cavity fluids, and smears.
    meaning: ncit:C16491
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.LaboratoryTest.method.Cytology
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '17007777'
    comments:
    - ''
  ddPCR:
    text: ddPCR
    description: A type of digital polymerase chain reaction technique in which the
      sample is fractionated into thousands of tiny droplets using a water-oil emulsion
      droplet technology, within which individual PCR reactions occur in each droplet
    meaning: ncit:C166064
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.LaboratoryTest.method.ddPCR
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '17007777'
    comments:
    - ''
  Flow Cytometry:
    text: Flow Cytometry
    description: A technique for counting, examining and sorting microscopic particles
      suspended in a stream of fluid.
    meaning: ncit:C16585
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.LaboratoryTest.method.Flow Cytometry
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '17007777'
    comments:
    - ''
  MicroRNA Sequencing:
    text: MicroRNA Sequencing
    description: A next-generation or massively parallel high-throughput DNA sequencing-based
      procedure that can identify and quantify the microRNA sequences present in a
      biological sample.
    meaning: ncit:C156057
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.LaboratoryTest.method.MicroRNA Sequencing
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '17007777'
    comments:
    - ''
  Morphology Method:
    text: Morphology Method
    description: The technique used to administer the morphologic assessment.
    meaning: ncit:C117624
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.LaboratoryTest.method.Morphology Method
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '17007777'
    comments:
    - ''
  PCR:
    text: PCR
    description: A method for amplifying a DNA base sequence using multiple rounds
      of heat denaturation of the DNA and annealing of oligonucleotide primers complementary
      to flanking regions in the presence of a heat-stable polymerase. This results
      in duplication of the targeted DNA region. Newly synthesized DNA strands can
      subsequently serve as additional templates for the same primer sequences, so
      that successive rounds of primer annealing, strand elongation, and dissociation
      produce rapid and highly specific amplification of the desired sequence. PCR
      also can be used to detect the existence of the defined sequence in a DNA sample.
    meaning: ncit:C17003
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.GeneticAnalysis.method.PCR
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '18005777'
    comments:
    - ''
  qPCR:
    text: qPCR
    description: An application of PCR that measures the products generated during
      each cycle of the polymerase chain reaction process in order to determine the
      starting amount of template in the reaction.
    meaning: ncit:C51962
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.LaboratoryTest.method.qPCR
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '17007777'
    comments:
    - ''
  Other:
    text: Other
    description: Different than the one(s) previously specified or mentioned.
    meaning: ncit:C17649
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.MinimalResidualDisease.method.Other
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '34004888'
    comments:
    - ''
  Unknown:
    text: Unknown
    description: Reported as unknown by the data contributor.
    meaning: ncit:C17998
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.MinimalResidualDisease.method.Unknown
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '34004888'
    comments:
    - ''
  Not Reported:
    text: Not Reported
    description: Not provided or available.
    meaning: ncit:C43234
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.MinimalResidualDisease.method.Not Reported
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '34004999'
    comments:
    - ''
  Array CGH:
    text: Array CGH
    description: Comparative genomic hybridization (CGH) is a technique that allows
      the detection of losses and gains in DNA copy number across the entire genome
      without prior knowledge of specific chromosomal abnormalities. Comparative genomic
      hybridization utilizes the hybridization of differentially labeled tumor and
      reference DNA to generate a map of DNA copy number changes in tumor genomes.
      Comparative genomic hybridization is an ideal tool for analyzing chromosomal
      imbalances in archived tumor material and for examining possible correlations
      between these findings and tumor phenotypes.
    meaning: ncit:C18084
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.GeneticAnalysis.method.Array CGH
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '18005777'
    comments:
    - ''
  CGH:
    text: CGH
    description: Comparative genomic hybridization (CGH) is a technique that allows
      the detection of losses and gains in DNA copy number across the entire genome
      without prior knowledge of specific chromosomal abnormalities. Comparative genomic
      hybridization utilizes the hybridization of differentially labeled tumor and
      reference DNA to generate a map of DNA copy number changes in tumor genomes.
      Comparative genomic hybridization is an ideal tool for analyzing chromosomal
      imbalances in archived tumor material and for examining possible correlations
      between these findings and tumor phenotypes.
    meaning: ncit:C18084
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.GeneticAnalysis.method.CGH
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '18005777'
    comments:
    - ''
  Cytogenetics, NOS:
    text: Cytogenetics, NOS
    description: The branch of biology that studies the cellular aspects of heredity,
      especially the chromosomes. Includes the study of disease states caused by numerical
      and structural chromosome abnormalities.
    meaning: ncit:C16487
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.GeneticAnalysis.method.Cytogenetics, NOS
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '18005777'
    comments:
    - ''
  Fluorescence In Situ Hybridization:
    text: Fluorescence In Situ Hybridization
    description: A physical mapping approach that uses fluorescent tags to detect
      hybridization of probes within metaphase chromosomes or less condensed somatic
      interphase chromatin. This technique can be used for identification of chromosomal
      abnormalities and for gene mapping.
    meaning: ncit:C17563
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.GeneticAnalysis.method.Fluorescence In Situ Hybridization
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '18005777'
    comments:
    - ''
  Genotyping, NOS:
    text: Genotyping, NOS
    description: The determination of the DNA sequence of an individual.
    meaning: ncit:C45447
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.GeneticAnalysis.method.Genotyping, NOS
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '18005777'
    comments:
    - ''
  Karyotyping:
    text: Karyotyping
    description: The assessment of the chromosomal morphology and number in somatic
      cells of an individual.
    meaning: ncit:C25215
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.GeneticAnalysis.method.Karyotyping
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '18005777'
    comments:
    - ''
  Methylation, NOS:
    text: Methylation, NOS
    description: The covalent chemical or biochemical addition of a methyl group(s)
      to a compound.
    meaning: ncit:C16848
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.GeneticAnalysis.method.Methylation, NOS
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '18005777'
    comments:
    - ''
  RT-PCR:
    text: RT-PCR
    description: A laboratory procedure in which an RNA strand is first transcribed
      into a DNA complement and then subjected to PCR amplification. Transcribing
      an RNA strand into a DNA complement is termed reverse transcription and is done
      by the enzyme reverse transcriptase.
    meaning: ncit:C18136
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.GeneticAnalysis.method.RT-PCR
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '18005777'
    comments:
    - ''
  Sequencing, Methylation Array:
    text: Sequencing, Methylation Array
    description: The use of a high-throughput microarray where all of the known CpG
      islands either in a single specimen or all of the known promoter sequences of
      a specimen or a population group are coupled to beads or microwells to determine
      which are methylated.
    meaning: ncit:C165222
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.GeneticAnalysis.method.Sequencing, Methylation Array
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '18005777'
    comments:
    - ''
  Sequencing, Nanostring:
    text: Sequencing, Nanostring
    description: Nanostring is an amplification-free technology that measures nucleic
      acid content by counting molecules directly.
    meaning: ''
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.GeneticAnalysis.method.Sequencing, Nanostring
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '18005777'
    comments:
    - ''
  Sequencing, NGS, lcWGS:
    text: Sequencing, NGS, lcWGS
    description: Low-coverage whole genome sequencing
    meaning: ''
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.GeneticAnalysis.method.Sequencing, NGS, lcWGS
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '18005777'
    comments:
    - ''
  Sequencing, NGS, Multi-Gene Panel:
    text: Sequencing, NGS, Multi-Gene Panel
    description: An application of next-generation targeted sequencing where the sequencing
      primers are designed to specifically target a panel of multiple genes or loci
      of interest.
    meaning: ncit:C198412
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.GeneticAnalysis.method.Sequencing, NGS, Multi-Gene Panel
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '18005777'
    comments:
    - ''
  Sequencing, NGS, NOS:
    text: Sequencing, NGS, NOS
    description: Technologies that facilitate the rapid determination of the nucleotide
      sequence of large numbers of strands or segments of DNA or RNA.
    meaning: ncit:C101293
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.GeneticAnalysis.method.Sequencing, NGS, NOS
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '18005777'
    comments:
    - ''
  Sequencing, NGS, Single Gene DNA:
    text: Sequencing, NGS, Single Gene DNA
    description: A precise molecular biology technique used to determine the exact
      sequence of nucleotides (adenine, thymine, cytosine, and guanine) in a specific
      gene. This method focuses on a single gene, allowing researchers and clinicians
      to identify genetic variants, mutations, and polymorphisms that may be associated
      with particular diseases, traits, or biological functions. Single gene sequencing
      is commonly employed in diagnostic genetics, personalized medicine, and research
      to provide detailed insights into the genetic basis of health and disease.
    meaning: ''
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.GeneticAnalysis.method.Sequencing, NGS, Single Gene DNA
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '18005777'
    comments:
    - ''
  Sequencing, NGS, Single Site:
    text: Sequencing, NGS, Single Site
    description: ''
    meaning: ''
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.GeneticAnalysis.method.Sequencing, NGS, Single Site
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '18005777'
    comments:
    - ''
  Sequencing, NGS, Targeted DNA:
    text: Sequencing, NGS, Targeted DNA
    description: A cytogenetic abnormality characterized by the occurrence of a large
      number of chromosomal rearrangements that are restricted to sites in one or
      a few chromosomes. Chromothripsis may result from a single catastrophic event
      that causes multiple double-strand breaks, which are subsequently repaired or
      reassembled by error-prone DNA repair pathways or through aberrant DNA replication
      mechanisms.
    meaning: ncit:C158253
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.GeneticAnalysis.method.Sequencing, NGS, Targeted DNA
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '18005777'
    comments:
    - ''
  Sequencing, NGS, Targeted RNA:
    text: Sequencing, NGS, Targeted RNA
    description: A type of whole transcriptome shotgun sequencing technique in which
      select portions of the transcriptome are selected for sequencing.
    meaning: ncit:C158252
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.GeneticAnalysis.method.Sequencing, NGS, Targeted RNA
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '18005777'
    comments:
    - ''
  Sequencing, NGS, TDS:
    text: Sequencing, NGS, TDS
    description: TDS genetic sequencing, or transcriptional disease signature sequencing,
      is a type of genetic sequencing that is used to identify genes that are differentially
      expressed in a disease state. In TDS genetic sequencing, a sample of DNA from
      a patient with a disease is compared to DNA from a healthy individual. The genes
      that are expressed at different levels in the two samples are then identified.
      These genes are called the TDS.
    meaning: ''
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.GeneticAnalysis.method.Sequencing, NGS, TDS
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '18005777'
    comments:
    - ''
  Sequencing, NGS, Total RNA:
    text: Sequencing, NGS, Total RNA
    description: A procedure that can determine the nucleotide sequence for all of
      the RNA transcripts in an individual.
    meaning: ncit:C124261
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.GeneticAnalysis.method.Sequencing, NGS, Total RNA
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '18005777'
    comments:
    - ''
  Sequencing, NGS, Whole Exome:
    text: Sequencing, NGS, Whole Exome
    description: A procedure that can determine the DNA sequence for all of the exons
      in an individual.
    meaning: ncit:C101295
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.GeneticAnalysis.method.Sequencing, NGS, Whole Exome
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '18005777'
    comments:
    - ''
  Sequencing, NGS, Whole Genome:
    text: Sequencing, NGS, Whole Genome
    description: A procedure that can determine the DNA sequence for all of the exons
      in an individual.
    meaning: ncit:C101295
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.GeneticAnalysis.method.Sequencing, NGS, Whole Genome
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '18005777'
    comments:
    - ''
  Sequencing, Sanger, Capillary Electropheresis:
    text: Sequencing, Sanger, Capillary Electropheresis
    description: Sanger sequencing is a DNA sequencing method that uses fluorescently
      labeled nucleotides and capillary electrophoresis to determine the sequence
      of a DNA molecule. Capillary electrophoresis is a technique used to separate
      charged molecules based on their size and charge, and is used in Sanger sequencing
      to separate the DNA fragments generated during the sequencing reaction based
      on their size.
    meaning: ''
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.GeneticAnalysis.method.Sequencing, Sanger, Capillary Electropheresis
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '18005777'
    comments:
    - ''
  Sequencing, Sanger, Gel Electropheresis:
    text: Sequencing, Sanger, Gel Electropheresis
    description: Sanger sequencing is a DNA sequencing method that uses fluorescently
      labeled nucleotides and capillary electrophoresis to determine the sequence
      of a DNA molecule. Gel electrophoresis is a technique used to separate DNA fragments
      based on their size and charge.
    meaning: ''
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.GeneticAnalysis.method.Sequencing, Sanger, Gel Electropheresis
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '18005777'
    comments:
    - ''
  Sequencing, Sanger, NOS:
    text: Sequencing, Sanger, NOS
    description: ''
    meaning: ''
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.GeneticAnalysis.method.Sequencing, Sanger, NOS
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '18005777'
    comments:
    - ''
  SNP Array:
    text: SNP Array
    description: A genomic microarray-based method able to detect single nucleotide
      polymorphisms.
    meaning: ncit:C116151
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.GeneticAnalysis.method.SNP Array
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '18005777'
    comments:
    - ''
  Flow Cytometry, Different-From-Normal:
    text: Flow Cytometry, Different-From-Normal
    description: The use of flow cytometry to detect whether material or cells in
      a sample or specimen is sorted differently than a normal control analyte.
    meaning: ncit:C168956
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.MinimalResidualDisease.method.Flow Cytometry, Different-From-Normal
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '34004777'
    comments:
    - ''
  Flow Cytometry, Leukemia-Associated Immunophenotypes:
    text: Flow Cytometry, Leukemia-Associated Immunophenotypes
    description: A technique with leukemia-associated immunophenotypes for counting,
      examining or sorting microscopic particles suspended in a stream of fluid based
      on tagging the population of interest with antibody-based reagents.
    meaning: ncit:C168812
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.MinimalResidualDisease.method.Flow Cytometry, Leukemia-Associated
            Immunophenotypes
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '34004777'
    comments:
    - ''
  Flow Cytometry, NOS:
    text: Flow Cytometry, NOS
    description: A technique for counting, examining and sorting microscopic particles
      suspended in a stream of fluid.
    meaning: ncit:C16585
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.MinimalResidualDisease.method.Flow Cytometry, NOS
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '34004777'
    comments:
    - ''
  Molecular Real-time Quantitative PCR:
    text: Molecular Real-time Quantitative PCR
    description: An application of PCR that measures the products generated during
      each cycle of the polymerase chain reaction process in order to determine the
      starting amount of template in the reaction.
    meaning: ncit:C51962
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.MinimalResidualDisease.method.Molecular Real-time Quantitative
            PCR
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '34004777'
    comments:
    - ''
  Next Generation Sequencing:
    text: Next Generation Sequencing
    description: Technologies that facilitate the rapid determination of the nucleotide
      sequence of large numbers of strands or segments of DNA or RNA.
    meaning: ncit:C101293
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.MinimalResidualDisease.method.Next Generation Sequencing
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '34004777'
    comments:
    - ''

```
</details>
