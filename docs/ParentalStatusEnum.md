# Enum: ParentalStatusEnum 



URI: [ParentalStatusEnum](ParentalStatusEnum.md)

## Permissible Values

| Value | Meaning | Description |
| --- | --- | --- |
| Paternally Inherited |  | Paternally inherited genes are the genes and genetic material that an individ... |
| Maternally Inherited |  | Maternally inherited genes are specific genetic traits or alleles that are in... |
| De Novo | ncit:C93106 | A gene mutation in an individual that was not present in or transmitted from ... |
| Mosaic | ncit:C88144 | An individual containing two or more populations of genetically different cel... |
| Unknown | ncit:C17998 | Reported as unknown by the data contributor |




## Slots

| Name | Description |
| ---  | --- |
| [parental_status](parental_status.md) |  |






## Identifier and Mapping Information







### Schema Source


* from schema: https://example.org/pcdc/schema






## LinkML Source

<details>
```yaml
name: ParentalStatusEnum
from_schema: https://example.org/pcdc/schema
rank: 1000
permissible_values:
  Paternally Inherited:
    text: Paternally Inherited
    description: Paternally inherited genes are the genes and genetic material that
      an individual inherits from their biological father. In humans, each individual
      inherits half of their genetic material from their biological mother and half
      from their biological father. These genetic contributions determine an individual's
      genotype, which includes the specific combination of alleles (gene variants)
      at various genetic loci (locations on chromosomes).
    meaning: ''
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.GeneticAnalysis.parental_status.Paternally Inherited
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '18032001'
    comments:
    - ''
  Maternally Inherited:
    text: Maternally Inherited
    description: Maternally inherited genes are specific genetic traits or alleles
      that are inherited exclusively from an individual's biological mother. In humans
      and many other organisms, mitochondrial DNA (mtDNA) is an example of genetic
      material that is maternally inherited.
    meaning: ''
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.GeneticAnalysis.parental_status.Maternally Inherited
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '18032002'
    comments:
    - ''
  De Novo:
    text: De Novo
    description: A gene mutation in an individual that was not present in or transmitted
      from their ancestors. This type of mutation generally occurs spontaneously during
      the process of cell division-associated DNA replication during embryonic or
      fetal development.
    meaning: ncit:C93106
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.GeneticAnalysis.parental_status.De Novo
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '18032003'
    comments:
    - ''
  Mosaic:
    text: Mosaic
    description: An individual containing two or more populations of genetically different
      cells that arose from a single zygote.
    meaning: ncit:C88144
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.GeneticAnalysis.parental_status.Mosaic
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '18032004'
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
          entity: pcdc.GeneticAnalysis.parental_status.Unknown
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '18032888'
    comments:
    - ''

```
</details>
