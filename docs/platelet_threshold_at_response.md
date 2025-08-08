

# Slot: platelet_threshold_at_response 



URI: [ncit:C168964](http://purl.obolibrary.org/obo/NCIT_C168964)
Alias: platelet_threshold_at_response

<!-- no inheritance hierarchy -->





## Applicable Classes

| Name | Description | Modifies Slot |
| --- | --- | --- |
| [SubjectResponse](SubjectResponse.md) |  |  no  |







## Properties

* Range: [PlateletThresholdAtResponseEnum](PlateletThresholdAtResponseEnum.md)

* Multivalued: True





## Comments

* 

## Identifier and Mapping Information





### Annotations

| property | value |
| --- | --- |
| sequence_group | 33011000 |




### Schema Source


* from schema: https://example.org/pcdc/schema




## Mappings

| Mapping Type | Mapped Value |
| ---  | ---  |
| self | ncit:C168964 |
| native | pcdc:platelet_threshold_at_response |




## LinkML Source

<details>
```yaml
name: platelet_threshold_at_response
extensions:
  provenance:
    tag: provenance
    value:
    - agent: mwatkins
      entity: pcdc.SubjectResponse.platelet_threshold_at_response
      type: authored
      method: script
      description: Initializing PCDC Data Model LinkML schema.
      date: '20250808'
annotations:
  sequence_group:
    tag: sequence_group
    value: '33011000'
comments:
- ''
from_schema: https://example.org/pcdc/schema
rank: 1000
slot_uri: ncit:C168964
alias: platelet_threshold_at_response
domain_of:
- SubjectResponse
range: PlateletThresholdAtResponseEnum
required: false
multivalued: true

```
</details>