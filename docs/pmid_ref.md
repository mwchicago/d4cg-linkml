

# Slot: pmid_ref 



URI: [ncit:C127797](http://purl.obolibrary.org/obo/NCIT_C127797)
Alias: pmid_ref

<!-- no inheritance hierarchy -->





## Applicable Classes

| Name | Description | Modifies Slot |
| --- | --- | --- |
| [LaboratoryTest](LaboratoryTest.md) |  |  no  |







## Properties

* Range: [Decimal](Decimal.md)

* Multivalued: True





## Comments

* 

## Identifier and Mapping Information





### Annotations

| property | value |
| --- | --- |
| sequence_group | 17016000 |




### Schema Source


* from schema: https://example.org/pcdc/schema




## Mappings

| Mapping Type | Mapped Value |
| ---  | ---  |
| self | ncit:C127797 |
| native | pcdc:pmid_ref |




## LinkML Source

<details>
```yaml
name: pmid_ref
extensions:
  provenance:
    tag: provenance
    value:
    - agent: mwatkins
      entity: pcdc.LaboratoryTest.pmid_ref
      type: authored
      method: script
      description: Initializing PCDC Data Model LinkML schema.
      date: '20250808'
annotations:
  sequence_group:
    tag: sequence_group
    value: '17016000'
comments:
- ''
from_schema: https://example.org/pcdc/schema
rank: 1000
slot_uri: ncit:C127797
alias: pmid_ref
domain_of:
- LaboratoryTest
range: decimal
required: false
multivalued: true

```
</details>