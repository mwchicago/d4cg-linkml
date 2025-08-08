

# Slot: response 



URI: [ncit:C50995](http://purl.obolibrary.org/obo/NCIT_C50995)
Alias: response

<!-- no inheritance hierarchy -->





## Applicable Classes

| Name | Description | Modifies Slot |
| --- | --- | --- |
| [SubjectResponse](SubjectResponse.md) |  |  no  |







## Properties

* Range: [ResponseEnum](ResponseEnum.md)

* Multivalued: True





## Comments

* 

## Identifier and Mapping Information





### Annotations

| property | value |
| --- | --- |
| sequence_group | 33005000 |




### Schema Source


* from schema: https://example.org/pcdc/schema




## Mappings

| Mapping Type | Mapped Value |
| ---  | ---  |
| self | ncit:C50995 |
| native | pcdc:response |




## LinkML Source

<details>
```yaml
name: response
extensions:
  provenance:
    tag: provenance
    value:
    - agent: mwatkins
      entity: pcdc.SubjectResponse.response
      type: authored
      method: script
      description: Initializing PCDC Data Model LinkML schema.
      date: '20250808'
annotations:
  sequence_group:
    tag: sequence_group
    value: '33005000'
comments:
- ''
from_schema: https://example.org/pcdc/schema
rank: 1000
slot_uri: ncit:C50995
alias: response
domain_of:
- SubjectResponse
range: ResponseEnum
required: false
multivalued: true

```
</details>