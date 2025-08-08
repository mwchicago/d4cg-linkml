# Enum: AlterationRegionEnum 



URI: [AlterationRegionEnum](AlterationRegionEnum.md)

## Permissible Values

| Value | Meaning | Description |
| --- | --- | --- |
| Intronic | ncit:C45387 | Single Nucleotide Polymorphism in Intronic Sequences (Intronic SNP) consists ... |
| Promoter | ncit:C13297 | A DNA sequence at which RNA polymerase binds and initiates transcription |
| 5' UTR | ncit:C13371 | Sequences on the 5' end of messenger RNAs that are not translated into protei... |
| 3' UTR | ncit:C13373 | Sequences on the 3' end of messenger RNAs that are not translated into protei... |
| Splice Site | ncit:C45574 | An inherited single base substitution in a sequence of eukaryotic DNA located... |




## Slots

| Name | Description |
| ---  | --- |
| [alteration_region](alteration_region.md) |  |






## Identifier and Mapping Information







### Schema Source


* from schema: https://example.org/pcdc/schema






## LinkML Source

<details>
```yaml
name: AlterationRegionEnum
from_schema: https://example.org/pcdc/schema
rank: 1000
permissible_values:
  Intronic:
    text: Intronic
    description: Single Nucleotide Polymorphism in Intronic Sequences (Intronic SNP)
      consists of a variation at an appreciable frequency between individuals of a
      single interbreeding population of a single nucleotide, due to base substitution,
      at an equivalent location within a transcribed non-coding intervening DNA sequence
      separating protein-coding sequences (exons) in an eukaryotic nuclear gene. Poorly
      conserved and of variable length and number, intron sequences are removed from
      nascent message RNA transcripts in the nucleus after the 5' cap and polyA tail
      have been added. Self-complementary sequences at exon-intron junctions form
      a hairpin structure recognized by enzymes that splice exons together into a
      mature mRNA that is ready for translation in the cytoplasm. When the intron
      is removed, the donor junction at the 5' end of the intron is spliced to the
      acceptor junction at the 3' end of the intron.
    meaning: ncit:C45387
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.GeneticAnalysis.alteration_region.Intronic
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '18029001'
    comments:
    - ''
  Promoter:
    text: Promoter
    description: A DNA sequence at which RNA polymerase binds and initiates transcription.
    meaning: ncit:C13297
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.GeneticAnalysis.alteration_region.Promoter
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '18029002'
    comments:
    - ''
  5' UTR:
    text: 5' UTR
    description: Sequences on the 5' end of messenger RNAs that are not translated
      into protein.  5'UTR extends from the transcription start site to just before
      the ATG translation initiation codon.  This region contains the ribosome binding
      site and other transcription and translation regulating sequences.
    meaning: ncit:C13371
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.GeneticAnalysis.alteration_region.5' UTR
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '18029003'
    comments:
    - ''
  3' UTR:
    text: 3' UTR
    description: Sequences on the 3' end of messenger RNAs that are not translated
      into protein. The 3'UTR is involved in many post-transcriptional regulatory
      pathways, including regulating translation efficiency, mRNA stability, and polyadenylation
      signals.
    meaning: ncit:C13373
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.GeneticAnalysis.alteration_region.3' UTR
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '18029004'
    comments:
    - ''
  Splice Site:
    text: Splice Site
    description: An inherited single base substitution in a sequence of eukaryotic
      DNA located in either an acceptor (3' or downstream) or donor (5' or upstream)
      splice site of a gene. Functional single nucleotide polymorphisms in these intron-exon
      junctions can cause incorrect RNA splicing which, in turn, alters gene expression.
    meaning: ncit:C45574
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.GeneticAnalysis.alteration_region.Splice Site
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '18029005'
    comments:
    - ''

```
</details>
