

# Slot: route_detail 



URI: [ncit:C38114](http://purl.obolibrary.org/obo/NCIT_C38114)
Alias: route_detail

<!-- no inheritance hierarchy -->





## Applicable Classes

| Name | Description | Modifies Slot |
| --- | --- | --- |
| [Medication](Medication.md) |  |  no  |







## Properties

* Range: [RouteDetailEnum](RouteDetailEnum.md)

* Multivalued: True





## Comments

* 

## Identifier and Mapping Information





### Annotations

| property | value |
| --- | --- |
| sequence_group | 27010000 |




### Schema Source


* from schema: https://example.org/pcdc/schema




## Mappings

| Mapping Type | Mapped Value |
| ---  | ---  |
| self | ncit:C38114 |
| native | pcdc:route_detail |




## LinkML Source

<details>
```yaml
name: route_detail
extensions:
  provenance:
    tag: provenance
    value:
    - agent: mwatkins
      entity: pcdc.Medication.route_detail
      type: authored
      method: script
      description: Initializing PCDC Data Model LinkML schema.
      date: '20250808'
annotations:
  sequence_group:
    tag: sequence_group
    value: '27010000'
comments:
- ''
from_schema: https://example.org/pcdc/schema
rank: 1000
slot_uri: ncit:C38114
alias: route_detail
domain_of:
- Medication
range: RouteDetailEnum
required: false
multivalued: true

```
</details>