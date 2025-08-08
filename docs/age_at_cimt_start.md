

# Slot: age_at_cimt_start 



URI: [ncit:C173195](http://purl.obolibrary.org/obo/NCIT_C173195)
Alias: age_at_cimt_start

<!-- no inheritance hierarchy -->





## Applicable Classes

| Name | Description | Modifies Slot |
| --- | --- | --- |
| [CellularImmunotherapy](CellularImmunotherapy.md) |  |  no  |







## Properties

* Range: [Integer](Integer.md)

* Multivalued: True





## Comments

* 

## Identifier and Mapping Information





### Annotations

| property | value |
| --- | --- |
| sequence_group | 32002000 |




### Schema Source


* from schema: https://example.org/pcdc/schema




## Mappings

| Mapping Type | Mapped Value |
| ---  | ---  |
| self | ncit:C173195 |
| native | pcdc:age_at_cimt_start |




## LinkML Source

<details>
```yaml
name: age_at_cimt_start
extensions:
  provenance:
    tag: provenance
    value:
    - agent: mwatkins
      entity: pcdc.CellularImmunotherapy.age_at_cimt_start
      type: authored
      method: script
      description: Initializing PCDC Data Model LinkML schema.
      date: '20250808'
annotations:
  sequence_group:
    tag: sequence_group
    value: '32002000'
comments:
- ''
from_schema: https://example.org/pcdc/schema
rank: 1000
slot_uri: ncit:C173195
alias: age_at_cimt_start
domain_of:
- CellularImmunotherapy
range: integer
required: false
multivalued: true

```
</details>