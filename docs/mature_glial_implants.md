

# Slot: mature_glial_implants 



URI: [ncit:C177363](http://purl.obolibrary.org/obo/NCIT_C177363)
Alias: mature_glial_implants

<!-- no inheritance hierarchy -->





## Applicable Classes

| Name | Description | Modifies Slot |
| --- | --- | --- |
| [Diagnosis](Diagnosis.md) |  |  no  |







## Properties

* Range: [MatureGlialImplantsEnum](MatureGlialImplantsEnum.md)

* Multivalued: True





## Comments

* 

## Identifier and Mapping Information





### Annotations

| property | value |
| --- | --- |
| sequence_group | 22017000 |




### Schema Source


* from schema: https://example.org/pcdc/schema




## Mappings

| Mapping Type | Mapped Value |
| ---  | ---  |
| self | ncit:C177363 |
| native | pcdc:mature_glial_implants |




## LinkML Source

<details>
```yaml
name: mature_glial_implants
extensions:
  provenance:
    tag: provenance
    value:
    - agent: mwatkins
      entity: pcdc.Diagnosis.mature_glial_implants
      type: authored
      method: script
      description: Initializing PCDC Data Model LinkML schema.
      date: '20250808'
annotations:
  sequence_group:
    tag: sequence_group
    value: '22017000'
comments:
- ''
from_schema: https://example.org/pcdc/schema
rank: 1000
slot_uri: ncit:C177363
alias: mature_glial_implants
domain_of:
- Diagnosis
range: MatureGlialImplantsEnum
required: false
multivalued: true

```
</details>