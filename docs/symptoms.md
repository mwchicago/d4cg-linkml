

# Slot: symptoms 



URI: [ncit:C25269](http://purl.obolibrary.org/obo/NCIT_C25269)
Alias: symptoms

<!-- no inheritance hierarchy -->





## Applicable Classes

| Name | Description | Modifies Slot |
| --- | --- | --- |
| [SubjectResponse](SubjectResponse.md) |  |  no  |







## Properties

* Range: [SymptomsEnum](SymptomsEnum.md)

* Multivalued: True





## Comments

* 

## Identifier and Mapping Information





### Annotations

| property | value |
| --- | --- |
| sequence_group | 33017000 |




### Schema Source


* from schema: https://example.org/pcdc/schema




## Mappings

| Mapping Type | Mapped Value |
| ---  | ---  |
| self | ncit:C25269 |
| native | pcdc:symptoms |




## LinkML Source

<details>
```yaml
name: symptoms
extensions:
  provenance:
    tag: provenance
    value:
    - agent: mwatkins
      entity: pcdc.SubjectResponse.symptoms
      type: authored
      method: script
      description: Initializing PCDC Data Model LinkML schema.
      date: '20250808'
annotations:
  sequence_group:
    tag: sequence_group
    value: '33017000'
comments:
- ''
from_schema: https://example.org/pcdc/schema
rank: 1000
slot_uri: ncit:C25269
alias: symptoms
domain_of:
- SubjectResponse
range: SymptomsEnum
required: false
multivalued: true

```
</details>