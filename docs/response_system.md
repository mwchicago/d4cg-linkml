

# Slot: response_system 



URI: [ncit:C125932](http://purl.obolibrary.org/obo/NCIT_C125932)
Alias: response_system

<!-- no inheritance hierarchy -->





## Applicable Classes

| Name | Description | Modifies Slot |
| --- | --- | --- |
| [SubjectResponse](SubjectResponse.md) |  |  no  |







## Properties

* Range: [ResponseSystemEnum](ResponseSystemEnum.md)

* Multivalued: True





## Comments

* 

## Identifier and Mapping Information





### Annotations

| property | value |
| --- | --- |
| sequence_group | 33013000 |




### Schema Source


* from schema: https://example.org/pcdc/schema




## Mappings

| Mapping Type | Mapped Value |
| ---  | ---  |
| self | ncit:C125932 |
| native | pcdc:response_system |




## LinkML Source

<details>
```yaml
name: response_system
extensions:
  provenance:
    tag: provenance
    value:
    - agent: mwatkins
      entity: pcdc.SubjectResponse.response_system
      type: authored
      method: script
      description: Initializing PCDC Data Model LinkML schema.
      date: '20250808'
annotations:
  sequence_group:
    tag: sequence_group
    value: '33013000'
comments:
- ''
from_schema: https://example.org/pcdc/schema
rank: 1000
slot_uri: ncit:C125932
alias: response_system
domain_of:
- SubjectResponse
range: ResponseSystemEnum
required: false
multivalued: true

```
</details>