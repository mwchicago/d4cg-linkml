

# Slot: number_units 



URI: [ncit:C185656](http://purl.obolibrary.org/obo/NCIT_C185656)
Alias: number_units

<!-- no inheritance hierarchy -->





## Applicable Classes

| Name | Description | Modifies Slot |
| --- | --- | --- |
| [TransfusionMedicineProcedure](TransfusionMedicineProcedure.md) |  |  no  |







## Properties

* Range: [Decimal](Decimal.md)

* Multivalued: True





## Comments

* 

## Identifier and Mapping Information





### Annotations

| property | value |
| --- | --- |
| sequence_group | 31007000 |




### Schema Source


* from schema: https://example.org/pcdc/schema




## Mappings

| Mapping Type | Mapped Value |
| ---  | ---  |
| self | ncit:C185656 |
| native | pcdc:number_units |




## LinkML Source

<details>
```yaml
name: number_units
extensions:
  provenance:
    tag: provenance
    value:
    - agent: mwatkins
      entity: pcdc.TransfusionMedicineProcedure.number_units
      type: authored
      method: script
      description: Initializing PCDC Data Model LinkML schema.
      date: '20250808'
annotations:
  sequence_group:
    tag: sequence_group
    value: '31007000'
comments:
- ''
from_schema: https://example.org/pcdc/schema
rank: 1000
slot_uri: ncit:C185656
alias: number_units
domain_of:
- TransfusionMedicineProcedure
range: decimal
required: false
multivalued: true

```
</details>