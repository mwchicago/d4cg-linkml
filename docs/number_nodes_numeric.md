

# Slot: number_nodes_numeric 



URI: [ncit:C124446](http://purl.obolibrary.org/obo/NCIT_C124446)
Alias: number_nodes_numeric

<!-- no inheritance hierarchy -->





## Applicable Classes

| Name | Description | Modifies Slot |
| --- | --- | --- |
| [BiopsyAndSurgicalProcedures](BiopsyAndSurgicalProcedures.md) |  |  no  |







## Properties

* Range: [Decimal](Decimal.md)

* Multivalued: True





## Comments

* 

## Identifier and Mapping Information





### Annotations

| property | value |
| --- | --- |
| sequence_group | 26014000 |




### Schema Source


* from schema: https://example.org/pcdc/schema




## Mappings

| Mapping Type | Mapped Value |
| ---  | ---  |
| self | ncit:C124446 |
| native | pcdc:number_nodes_numeric |




## LinkML Source

<details>
```yaml
name: number_nodes_numeric
extensions:
  provenance:
    tag: provenance
    value:
    - agent: mwatkins
      entity: pcdc.BiopsyAndSurgicalProcedures.number_nodes_numeric
      type: authored
      method: script
      description: Initializing PCDC Data Model LinkML schema.
      date: '20250808'
annotations:
  sequence_group:
    tag: sequence_group
    value: '26014000'
comments:
- ''
from_schema: https://example.org/pcdc/schema
rank: 1000
slot_uri: ncit:C124446
alias: number_nodes_numeric
domain_of:
- BiopsyAndSurgicalProcedures
range: decimal
required: false
multivalued: true

```
</details>