

# Slot: route 



URI: [ncit:C186559](http://purl.obolibrary.org/obo/NCIT_C186559)
Alias: route

<!-- no inheritance hierarchy -->





## Applicable Classes

| Name | Description | Modifies Slot |
| --- | --- | --- |
| [Medication](Medication.md) |  |  no  |







## Properties

* Range: [RouteEnum](RouteEnum.md)

* Multivalued: True





## Comments

* 

## Identifier and Mapping Information





### Annotations

| property | value |
| --- | --- |
| sequence_group | 27009000 |




### Schema Source


* from schema: https://example.org/pcdc/schema




## Mappings

| Mapping Type | Mapped Value |
| ---  | ---  |
| self | ncit:C186559 |
| native | pcdc:route |




## LinkML Source

<details>
```yaml
name: route
extensions:
  provenance:
    tag: provenance
    value:
    - agent: mwatkins
      entity: pcdc.Medication.route
      type: authored
      method: script
      description: Initializing PCDC Data Model LinkML schema.
      date: '20250808'
annotations:
  sequence_group:
    tag: sequence_group
    value: '27009000'
comments:
- ''
from_schema: https://example.org/pcdc/schema
rank: 1000
slot_uri: ncit:C186559
alias: route
domain_of:
- Medication
range: RouteEnum
required: false
multivalued: true

```
</details>