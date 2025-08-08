

# Slot: condition 



URI: [ncit:C185318](http://purl.obolibrary.org/obo/NCIT_C185318)
Alias: condition

<!-- no inheritance hierarchy -->





## Applicable Classes

| Name | Description | Modifies Slot |
| --- | --- | --- |
| [FamilyMedicalHistory](FamilyMedicalHistory.md) |  |  no  |







## Properties

* Range: [String](String.md)

* Multivalued: True





## Comments

* 

## Identifier and Mapping Information





### Annotations

| property | value |
| --- | --- |
| sequence_group | 15003000 |




### Schema Source


* from schema: https://example.org/pcdc/schema




## Mappings

| Mapping Type | Mapped Value |
| ---  | ---  |
| self | ncit:C185318 |
| native | pcdc:condition |




## LinkML Source

<details>
```yaml
name: condition
extensions:
  provenance:
    tag: provenance
    value:
    - agent: mwatkins
      entity: pcdc.FamilyMedicalHistory.condition
      type: authored
      method: script
      description: Initializing PCDC Data Model LinkML schema.
      date: '20250808'
annotations:
  sequence_group:
    tag: sequence_group
    value: '15003000'
comments:
- ''
from_schema: https://example.org/pcdc/schema
rank: 1000
slot_uri: ncit:C185318
alias: condition
domain_of:
- FamilyMedicalHistory
range: string
required: false
multivalued: true

```
</details>