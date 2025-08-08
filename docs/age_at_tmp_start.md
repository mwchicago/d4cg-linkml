

# Slot: age_at_tmp_start 



URI: [ncit:C172697](http://purl.obolibrary.org/obo/NCIT_C172697)
Alias: age_at_tmp_start

<!-- no inheritance hierarchy -->





## Applicable Classes

| Name | Description | Modifies Slot |
| --- | --- | --- |
| [TransfusionMedicineProcedure](TransfusionMedicineProcedure.md) |  |  no  |







## Properties

* Range: [Integer](Integer.md)

* Multivalued: True





## Comments

* 

## Identifier and Mapping Information





### Annotations

| property | value |
| --- | --- |
| sequence_group | 31002000 |




### Schema Source


* from schema: https://example.org/pcdc/schema




## Mappings

| Mapping Type | Mapped Value |
| ---  | ---  |
| self | ncit:C172697 |
| native | pcdc:age_at_tmp_start |




## LinkML Source

<details>
```yaml
name: age_at_tmp_start
extensions:
  provenance:
    tag: provenance
    value:
    - agent: mwatkins
      entity: pcdc.TransfusionMedicineProcedure.age_at_tmp_start
      type: authored
      method: script
      description: Initializing PCDC Data Model LinkML schema.
      date: '20250808'
annotations:
  sequence_group:
    tag: sequence_group
    value: '31002000'
comments:
- ''
from_schema: https://example.org/pcdc/schema
rank: 1000
slot_uri: ncit:C172697
alias: age_at_tmp_start
domain_of:
- TransfusionMedicineProcedure
range: integer
required: false
multivalued: true

```
</details>