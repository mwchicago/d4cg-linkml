# Enum: InheritancePatternEnum 



URI: [InheritancePatternEnum](InheritancePatternEnum.md)

## Permissible Values

| Value | Meaning | Description |
| --- | --- | --- |
| Autosomal Dominant | ncit:C94245 | Autosomal dominant inheritance refers to genetic conditions that occur when a... |
| Autosomal Recessive | ncit:C94246 | Autosomal recessive inheritance refers to genetic conditions that occur only ... |
| X-Linked Dominant |  | X-linked dominant inheritance is a type of genetic inheritance pattern in whi... |
| X-linked Recessive | ncit:C94247 | X-linked recessive inheritance refers to genetic conditions associated with m... |




## Slots

| Name | Description |
| ---  | --- |
| [inheritance_pattern](inheritance_pattern.md) |  |






## Identifier and Mapping Information







### Schema Source


* from schema: https://example.org/pcdc/schema






## LinkML Source

<details>
```yaml
name: InheritancePatternEnum
from_schema: https://example.org/pcdc/schema
rank: 1000
permissible_values:
  Autosomal Dominant:
    text: Autosomal Dominant
    description: Autosomal dominant inheritance refers to genetic conditions that
      occur when a mutation is present in one copy of a given gene (i.e., the person
      is heterozygous).
    meaning: ncit:C94245
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.GeneticAnalysis.inheritance_pattern.Autosomal Dominant
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '18046001'
    comments:
    - ''
  Autosomal Recessive:
    text: Autosomal Recessive
    description: Autosomal recessive inheritance refers to genetic conditions that
      occur only when mutations are present in both copies of a given gene (i.e.,
      the person is homozygous for a mutation, or carries two different mutations
      of the same gene, a state referred to as compound heterozygosity).
    meaning: ncit:C94246
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.GeneticAnalysis.inheritance_pattern.Autosomal Recessive
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '18046002'
    comments:
    - ''
  X-Linked Dominant:
    text: X-Linked Dominant
    description: X-linked dominant inheritance is a type of genetic inheritance pattern
      in which a dominant gene mutation located on the X chromosome leads to the expression
      of a particular trait or disorder in individuals who carry the mutation. This
      mode of inheritance is associated with genes located on the X chromosome, one
      of the two sex chromosomes.
    meaning: ''
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.GeneticAnalysis.inheritance_pattern.X-Linked Dominant
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '18046003'
    comments:
    - ''
  X-linked Recessive:
    text: X-linked Recessive
    description: X-linked recessive inheritance refers to genetic conditions associated
      with mutations in genes on the X chromosome. A male carrying such a mutation
      will be affected, because he carries only one X chromosome. A female carrying
      a mutation in one gene, with a normal gene on the other X chromosome, will be
      unaffected.
    meaning: ncit:C94247
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.GeneticAnalysis.inheritance_pattern.X-linked Recessive
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '18046004'
    comments:
    - ''

```
</details>
