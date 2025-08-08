# Enum: AlterationEffectEnum 



URI: [AlterationEffectEnum](AlterationEffectEnum.md)

## Permissible Values

| Value | Meaning | Description |
| --- | --- | --- |
| Frameshift | ncit:C17354 | A mutation occurring within the protein-coding region of a gene which results... |
| Missense | ncit:C18133 | A point mutation occurring within the protein-coding region of a gene, and wh... |
| Monosomy | ncit:C3239 | A chromosomal abnormality consisting of the absence of one chromosome from th... |
| None (inframe) | ncit:C62199 | A mutation occurring within the protein-coding region of a gene which results... |
| Nonsense | ncit:C62198 | A point mutation occurring within the protein-coding region of a gene, and wh... |
| Nullisomy | ncit:C198674 | A chromosomal abnormality consisting of the absence of both copies of a pair ... |
| Splice Acceptor | ncit:C45389 | A heritable single nucleotide polymorphism located at the acceptor splice sit... |
| Splice Donor | ncit:C45390 | An inherited single base change at a donor splice site in a genomic DNA seque... |
| Start Lost | ncit:C148649 | A mutation occurring within the start codon of a gene that results in a seque... |
| Stop Gained | ncit:C62198 | A point mutation occurring within the protein-coding region of a gene, and wh... |
| Stop Lost | ncit:C148650 | A mutation occurring within the stop codon of a gene that results in a sequen... |
| Synonymous | ncit:C20629 | A point mutation occurring within the protein-coding region of a gene, and wh... |
| Trisomy | ncit:C3421 | A chromosomal abnormality consisting of the presence of one chromosome in add... |




## Slots

| Name | Description |
| ---  | --- |
| [alteration_effect](alteration_effect.md) |  |






## Identifier and Mapping Information







### Schema Source


* from schema: https://example.org/pcdc/schema






## LinkML Source

<details>
```yaml
name: AlterationEffectEnum
from_schema: https://example.org/pcdc/schema
rank: 1000
permissible_values:
  Frameshift:
    text: Frameshift
    description: A mutation occurring within the protein-coding region of a gene which
      results in a shift in the reading frame of the encoded protein. Frameshift mutations
      often result in the premature truncation of a gene product.
    meaning: ncit:C17354
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.GeneticAnalysis.alteration_effect.Frameshift
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '18028777'
    comments:
    - ''
  Missense:
    text: Missense
    description: A point mutation occurring within the protein-coding region of a
      gene, and which codes for a different amino acid than expected.
    meaning: ncit:C18133
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.GeneticAnalysis.alteration_effect.Missense
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '18028777'
    comments:
    - ''
  Monosomy:
    text: Monosomy
    description: A chromosomal abnormality consisting of the absence of one chromosome
      from the normal diploid number.
    meaning: ncit:C3239
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.GeneticAnalysis.alteration_effect.Monosomy
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '18028777'
    comments:
    - ''
  None (inframe):
    text: None (inframe)
    description: A mutation occurring within the protein-coding region of a gene which
      results in a retention of the reading frame of the encoded protein.
    meaning: ncit:C62199
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.GeneticAnalysis.alteration_effect.None (inframe)
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '18028777'
    comments:
    - ''
  Nonsense:
    text: Nonsense
    description: A point mutation occurring within the protein-coding region of a
      gene, and which codes for a stop that can truncate the protein.
    meaning: ncit:C62198
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.GeneticAnalysis.alteration_effect.Nonsense
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '18028777'
    comments:
    - ''
  Nullisomy:
    text: Nullisomy
    description: A chromosomal abnormality consisting of the absence of both copies
      of a pair of homologous chromosomes.
    meaning: ncit:C198674
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.GeneticAnalysis.alteration_effect.Nullisomy
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '18028777'
    comments:
    - ''
  Splice Acceptor:
    text: Splice Acceptor
    description: A heritable single nucleotide polymorphism located at the acceptor
      splice site in certain allelic variants of eukaryotic genes. These sites are
      located in genes at intron to exon junctions at the 3' end of the intron.
    meaning: ncit:C45389
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.GeneticAnalysis.alteration_effect.Splice Acceptor
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '18028777'
    comments:
    - ''
  Splice Donor:
    text: Splice Donor
    description: An inherited single base change at a donor splice site in a genomic
      DNA sequence that results in an allelic variant of the wild-type gene. Donor
      splice sites are located at exon to intron junctions at the 5' end of the intron.
    meaning: ncit:C45390
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.GeneticAnalysis.alteration_effect.Splice Donor
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '18028777'
    comments:
    - ''
  Start Lost:
    text: Start Lost
    description: A mutation occurring within the start codon of a gene that results
      in a sequence that no longer encodes a start codon. This can result in a gene
      deletion or gene transcription may start from an alternative start site.
    meaning: ncit:C148649
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.GeneticAnalysis.alteration_effect.Start Lost
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '18028777'
    comments:
    - ''
  Stop Gained:
    text: Stop Gained
    description: A point mutation occurring within the protein-coding region of a
      gene, and which codes for a stop that can truncate the protein.
    meaning: ncit:C62198
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.GeneticAnalysis.alteration_effect.Stop Gained
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '18028777'
    comments:
    - ''
  Stop Lost:
    text: Stop Lost
    description: A mutation occurring within the stop codon of a gene that results
      in a sequence that no longer encodes a stop codon and results in the transcription
      of non-coding regions downstream of the gene.
    meaning: ncit:C148650
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.GeneticAnalysis.alteration_effect.Stop Lost
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '18028777'
    comments:
    - ''
  Synonymous:
    text: Synonymous
    description: A point mutation occurring within the protein-coding region of a
      gene, and which codes for the same amino acid as expected.
    meaning: ncit:C20629
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.GeneticAnalysis.alteration_effect.Synonymous
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '18028777'
    comments:
    - ''
  Trisomy:
    text: Trisomy
    description: A chromosomal abnormality consisting of the presence of one chromosome
      in addition to the normal diploid number.
    meaning: ncit:C3421
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.GeneticAnalysis.alteration_effect.Trisomy
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '18028777'
    comments:
    - ''

```
</details>
