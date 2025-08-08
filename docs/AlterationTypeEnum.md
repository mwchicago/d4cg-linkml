# Enum: AlterationTypeEnum 



URI: [AlterationTypeEnum](AlterationTypeEnum.md)

## Permissible Values

| Value | Meaning | Description |
| --- | --- | --- |
| Chromosomal Alteration, NOS | ncit:C3420 | A genetic exchange where a piece of one chromosome is transferred to another ... |
| Chromosomal Deletion | ncit:C9484 | Loss of a portion of a chromosome arm |
| Chromosomal Duplication | ncit:C6829 | An irregularity in the number of chromosomes, usually in the form of a gain o... |
| Chromosomal Inversion | ncit:C6827 | A type of chromosome rearrangement in which a segment has been turned through... |
| Chromosomal Translocation | ncit:C3420 | A genetic exchange where a piece of one chromosome is transferred to another ... |
| Chromosome Arm Gain | ncit:C36438 | A cytogenetic abnormality that refers to gain of an entire chromosome, a chro... |
| Chromosome Arm Loss | ncit:C36315 | Loss of an entire chromosome or chromosome arm |
| Chromosome Sub-Aim-Level Gain |  | A structure found in cells that is comprised of a strand of linearized double... |
| Chromosome Sub-Aim-Level Loss |  |  |
| Chromothripsis | ncit:C129355 | A cytogenetic abnormality characterized by the occurrence of a large number o... |
| Deletion | ncit:C16606 | A deletion that results in the loss of a DNA segment encompassing an entire g... |
| Gene Fusion | ncit:C20195 | Any hybrid gene formed from two previously separate genes |
| Gene Rearrangement | ncit:C133155 | A molecular abnormality characterized by rearrangement of a gene sequence tha... |
| Insertion | SO:0000667 | The sequence of one or more nucleotides added between two adjacent nucleotide... |
| Insertion, Duplication |  |  |
| Isochromosome | ncit:C3897 | An abnormal chromosome with identical arms, formed by transverse splitting of... |
| SNV/Mutation, NOS | ncit:C164674 | A variation of a single nucleotide at a specific location of the genome due t... |
| Substitution | SO:1000002 | A sequence alteration where the length of the change in the variant is the sa... |
| Whole Chromosome Gain | ncit:C36438 | A cytogenetic abnormality that refers to gain of an entire chromosome, a chro... |
| Whole Chromosome Loss | ncit:C36315 | Loss of an entire chromosome or chromosome arm |




## Slots

| Name | Description |
| ---  | --- |
| [alteration_type](alteration_type.md) |  |






## Identifier and Mapping Information







### Schema Source


* from schema: https://example.org/pcdc/schema






## LinkML Source

<details>
```yaml
name: AlterationTypeEnum
from_schema: https://example.org/pcdc/schema
rank: 1000
permissible_values:
  Chromosomal Alteration, NOS:
    text: Chromosomal Alteration, NOS
    description: A genetic exchange where a piece of one chromosome is transferred
      to another chromosome.
    meaning: ncit:C3420
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.GeneticAnalysis.alteration_type.Chromosomal Alteration, NOS
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '18025777'
    comments:
    - ''
  Chromosomal Deletion:
    text: Chromosomal Deletion
    description: Loss of a portion of a chromosome arm.
    meaning: ncit:C9484
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.GeneticAnalysis.alteration_type.Chromosomal Deletion
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '18025777'
    comments:
    - ''
  Chromosomal Duplication:
    text: Chromosomal Duplication
    description: An irregularity in the number of chromosomes, usually in the form
      of a gain of genetic material.
    meaning: ncit:C6829
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.GeneticAnalysis.alteration_type.Chromosomal Duplication
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '18025777'
    comments:
    - ''
  Chromosomal Inversion:
    text: Chromosomal Inversion
    description: A type of chromosome rearrangement in which a segment has been turned
      through 180 degrees (inverted), and inserted back into its original location
      on the chromosome.
    meaning: ncit:C6827
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.GeneticAnalysis.alteration_type.Chromosomal Inversion
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '18025777'
    comments:
    - ''
  Chromosomal Translocation:
    text: Chromosomal Translocation
    description: A genetic exchange where a piece of one chromosome is transferred
      to another chromosome.
    meaning: ncit:C3420
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.GeneticAnalysis.alteration_type.Chromosomal Translocation
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '18025777'
    comments:
    - ''
  Chromosome Arm Gain:
    text: Chromosome Arm Gain
    description: A cytogenetic abnormality that refers to gain of an entire chromosome,
      a chromosome arm or a chromosomal band.
    meaning: ncit:C36438
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.GeneticAnalysis.alteration_type.Chromosome Arm Gain
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '18025777'
    comments:
    - ''
  Chromosome Arm Loss:
    text: Chromosome Arm Loss
    description: Loss of an entire chromosome or chromosome arm.
    meaning: ncit:C36315
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.GeneticAnalysis.alteration_type.Chromosome Arm Loss
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '18025777'
    comments:
    - ''
  Chromosome Sub-Aim-Level Gain:
    text: Chromosome Sub-Aim-Level Gain
    description: A structure found in cells that is comprised of a strand of linearized
      double-stranded DNA plus proteins that package the DNA in a condensed coil form
      and regulate chromosomal function. This sub-aim investigates the implications
      of these genetic gains, which can be critical for understanding certain diseases,
      such as cancer, where such chromosomal alterations play a significant role in
      disease progression and prognosis.
    meaning: ''
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.GeneticAnalysis.alteration_type.Chromosome Sub-Aim-Level Gain
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '18025777'
    comments:
    - ''
  Chromosome Sub-Aim-Level Loss:
    text: Chromosome Sub-Aim-Level Loss
    description: ''
    meaning: ''
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.GeneticAnalysis.alteration_type.Chromosome Sub-Aim-Level Loss
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '18025777'
    comments:
    - ''
  Chromothripsis:
    text: Chromothripsis
    description: A cytogenetic abnormality characterized by the occurrence of a large
      number of chromosomal rearrangements that are restricted to sites in one or
      a few chromosomes. Chromothripsis may result from a single catastrophic event
      that causes multiple double-strand breaks, which are subsequently repaired or
      reassembled by error-prone DNA repair pathways or through aberrant DNA replication
      mechanisms.
    meaning: ncit:C129355
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.GeneticAnalysis.alteration_type.Chromothripsis
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '18025777'
    comments:
    - ''
  Deletion:
    text: Deletion
    description: A deletion that results in the loss of a DNA segment encompassing
      an entire gene sequence.
    meaning: ncit:C16606
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.GeneticAnalysis.alteration_type.Deletion
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '18025777'
    comments:
    - ''
  Gene Fusion:
    text: Gene Fusion
    description: Any hybrid gene formed from two previously separate genes. Such fusions
      occur as a result of translocation, intersititial deletion or chromosomal inversion,
      and often result in gene products with functions different from the two fusion
      partners. Gene fusions are associated frequently with hematological cancers,
      sarcomas and prostate cancer.
    meaning: ncit:C20195
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.GeneticAnalysis.alteration_type.Gene Fusion
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '18025777'
    comments:
    - ''
  Gene Rearrangement:
    text: Gene Rearrangement
    description: A molecular abnormality characterized by rearrangement of a gene
      sequence that results in either aberrant gene expression or the translation
      of a novel protein.
    meaning: ncit:C133155
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.GeneticAnalysis.alteration_type.Gene Rearrangement
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '18025777'
    comments:
    - ''
  Insertion:
    text: Insertion
    description: The sequence of one or more nucleotides added between two adjacent
      nucleotides in the sequence.
    meaning: SO:0000667
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.GeneticAnalysis.alteration_type.Insertion
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '18025777'
    comments:
    - ''
  Insertion, Duplication:
    text: Insertion, Duplication
    description: ''
    meaning: ''
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.GeneticAnalysis.alteration_type.Insertion, Duplication
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '18025777'
    comments:
    - ''
  Isochromosome:
    text: Isochromosome
    description: An abnormal chromosome with identical arms, formed by transverse
      splitting of the centromere during chromosomal replication.
    meaning: ncit:C3897
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.GeneticAnalysis.alteration_type.Isochromosome
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '18025777'
    comments:
    - ''
  SNV/Mutation, NOS:
    text: SNV/Mutation, NOS
    description: A variation of a single nucleotide at a specific location of the
      genome due to base substitution, which is found at any frequency in the population.
    meaning: ncit:C164674
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.GeneticAnalysis.alteration_type.SNV/Mutation, NOS
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '18025777'
    comments:
    - ''
  Substitution:
    text: Substitution
    description: A sequence alteration where the length of the change in the variant
      is the same as that of the reference.
    meaning: SO:1000002
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.GeneticAnalysis.alteration_type.Substitution
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '18025777'
    comments:
    - ''
  Whole Chromosome Gain:
    text: Whole Chromosome Gain
    description: A cytogenetic abnormality that refers to gain of an entire chromosome,
      a chromosome arm or a chromosomal band.
    meaning: ncit:C36438
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.GeneticAnalysis.alteration_type.Whole Chromosome Gain
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '18025777'
    comments:
    - ''
  Whole Chromosome Loss:
    text: Whole Chromosome Loss
    description: Loss of an entire chromosome or chromosome arm.
    meaning: ncit:C36315
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.GeneticAnalysis.alteration_type.Whole Chromosome Loss
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '18025777'
    comments:
    - ''

```
</details>
