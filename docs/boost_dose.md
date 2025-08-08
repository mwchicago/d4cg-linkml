

# Slot: boost_dose 



URI: [ncit:C185679](http://purl.obolibrary.org/obo/NCIT_C185679)
Alias: boost_dose

<!-- no inheritance hierarchy -->





## Applicable Classes

| Name | Description | Modifies Slot |
| --- | --- | --- |
| [RadiationTherapy](RadiationTherapy.md) |  |  no  |







## Properties

* Range: [Decimal](Decimal.md)

* Multivalued: True





## Comments

* 

## Identifier and Mapping Information





### Annotations

| property | value |
| --- | --- |
| sequence_group | 29015000 |




### Schema Source


* from schema: https://example.org/pcdc/schema




## Mappings

| Mapping Type | Mapped Value |
| ---  | ---  |
| self | ncit:C185679 |
| native | pcdc:boost_dose |




## LinkML Source

<details>
```yaml
name: boost_dose
extensions:
  provenance:
    tag: provenance
    value:
    - agent: mwatkins
      entity: pcdc.RadiationTherapy.boost_dose
      type: authored
      method: script
      description: Initializing PCDC Data Model LinkML schema.
      date: '20250808'
annotations:
  sequence_group:
    tag: sequence_group
    value: '29015000'
comments:
- ''
from_schema: https://example.org/pcdc/schema
rank: 1000
slot_uri: ncit:C185679
alias: boost_dose
domain_of:
- RadiationTherapy
range: decimal
required: false
multivalued: true

```
</details>