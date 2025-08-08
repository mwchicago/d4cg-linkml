

# Slot: age_at_rt_start 



URI: [ncit:C172695](http://purl.obolibrary.org/obo/NCIT_C172695)
Alias: age_at_rt_start

<!-- no inheritance hierarchy -->





## Applicable Classes

| Name | Description | Modifies Slot |
| --- | --- | --- |
| [RadiationTherapy](RadiationTherapy.md) |  |  no  |







## Properties

* Range: [Integer](Integer.md)

* Multivalued: True





## Comments

* 

## Identifier and Mapping Information





### Annotations

| property | value |
| --- | --- |
| sequence_group | 29002000 |




### Schema Source


* from schema: https://example.org/pcdc/schema




## Mappings

| Mapping Type | Mapped Value |
| ---  | ---  |
| self | ncit:C172695 |
| native | pcdc:age_at_rt_start |




## LinkML Source

<details>
```yaml
name: age_at_rt_start
extensions:
  provenance:
    tag: provenance
    value:
    - agent: mwatkins
      entity: pcdc.RadiationTherapy.age_at_rt_start
      type: authored
      method: script
      description: Initializing PCDC Data Model LinkML schema.
      date: '20250808'
annotations:
  sequence_group:
    tag: sequence_group
    value: '29002000'
comments:
- ''
from_schema: https://example.org/pcdc/schema
rank: 1000
slot_uri: ncit:C172695
alias: age_at_rt_start
domain_of:
- RadiationTherapy
range: integer
required: false
multivalued: true

```
</details>