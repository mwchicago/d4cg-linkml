

# Slot: biopsy_type 



URI: [ncit:C15189](http://purl.obolibrary.org/obo/NCIT_C15189)
Alias: biopsy_type

<!-- no inheritance hierarchy -->





## Applicable Classes

| Name | Description | Modifies Slot |
| --- | --- | --- |
| [BiopsyAndSurgicalProcedures](BiopsyAndSurgicalProcedures.md) |  |  no  |







## Properties

* Range: [BiopsyTypeEnum](BiopsyTypeEnum.md)

* Multivalued: True





## Comments

* 

## Identifier and Mapping Information





### Annotations

| property | value |
| --- | --- |
| sequence_group | 26008000 |




### Schema Source


* from schema: https://example.org/pcdc/schema




## Mappings

| Mapping Type | Mapped Value |
| ---  | ---  |
| self | ncit:C15189 |
| native | pcdc:biopsy_type |




## LinkML Source

<details>
```yaml
name: biopsy_type
extensions:
  provenance:
    tag: provenance
    value:
    - agent: mwatkins
      entity: pcdc.BiopsyAndSurgicalProcedures.biopsy_type
      type: authored
      method: script
      description: Initializing PCDC Data Model LinkML schema.
      date: '20250808'
annotations:
  sequence_group:
    tag: sequence_group
    value: '26008000'
comments:
- ''
from_schema: https://example.org/pcdc/schema
rank: 1000
slot_uri: ncit:C15189
alias: biopsy_type
domain_of:
- BiopsyAndSurgicalProcedures
range: BiopsyTypeEnum
required: false
multivalued: true

```
</details>