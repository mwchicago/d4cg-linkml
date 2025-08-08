

# Slot: age_at_procedure 



URI: [ncit:C175008](http://purl.obolibrary.org/obo/NCIT_C175008)
Alias: age_at_procedure

<!-- no inheritance hierarchy -->





## Applicable Classes

| Name | Description | Modifies Slot |
| --- | --- | --- |
| [BiopsyAndSurgicalProcedures](BiopsyAndSurgicalProcedures.md) |  |  no  |







## Properties

* Range: [Integer](Integer.md)

* Multivalued: True





## Comments

* 

## Identifier and Mapping Information





### Annotations

| property | value |
| --- | --- |
| sequence_group | 26002000 |




### Schema Source


* from schema: https://example.org/pcdc/schema




## Mappings

| Mapping Type | Mapped Value |
| ---  | ---  |
| self | ncit:C175008 |
| native | pcdc:age_at_procedure |




## LinkML Source

<details>
```yaml
name: age_at_procedure
extensions:
  provenance:
    tag: provenance
    value:
    - agent: mwatkins
      entity: pcdc.BiopsyAndSurgicalProcedures.age_at_procedure
      type: authored
      method: script
      description: Initializing PCDC Data Model LinkML schema.
      date: '20250808'
annotations:
  sequence_group:
    tag: sequence_group
    value: '26002000'
comments:
- ''
from_schema: https://example.org/pcdc/schema
rank: 1000
slot_uri: ncit:C175008
alias: age_at_procedure
domain_of:
- BiopsyAndSurgicalProcedures
range: integer
required: false
multivalued: true

```
</details>