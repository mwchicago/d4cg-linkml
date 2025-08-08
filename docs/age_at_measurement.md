

# Slot: age_at_measurement 



URI: [ncit:C154628](http://purl.obolibrary.org/obo/NCIT_C154628)
Alias: age_at_measurement

<!-- no inheritance hierarchy -->





## Applicable Classes

| Name | Description | Modifies Slot |
| --- | --- | --- |
| [VitalsAndAnthropometrics](VitalsAndAnthropometrics.md) |  |  no  |







## Properties

* Range: [Integer](Integer.md)

* Multivalued: True





## Comments

* 

## Identifier and Mapping Information





### Annotations

| property | value |
| --- | --- |
| sequence_group | 16002000 |




### Schema Source


* from schema: https://example.org/pcdc/schema




## Mappings

| Mapping Type | Mapped Value |
| ---  | ---  |
| self | ncit:C154628 |
| native | pcdc:age_at_measurement |




## LinkML Source

<details>
```yaml
name: age_at_measurement
extensions:
  provenance:
    tag: provenance
    value:
    - agent: mwatkins
      entity: pcdc.VitalsAndAnthropometrics.age_at_measurement
      type: authored
      method: script
      description: Initializing PCDC Data Model LinkML schema.
      date: '20250808'
annotations:
  sequence_group:
    tag: sequence_group
    value: '16002000'
comments:
- ''
from_schema: https://example.org/pcdc/schema
rank: 1000
slot_uri: ncit:C154628
alias: age_at_measurement
domain_of:
- VitalsAndAnthropometrics
range: integer
required: false
multivalued: true

```
</details>