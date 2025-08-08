

# Slot: bm_analysis_method_at_response 



URI: [ncit:C168960](http://purl.obolibrary.org/obo/NCIT_C168960)
Alias: bm_analysis_method_at_response

<!-- no inheritance hierarchy -->





## Applicable Classes

| Name | Description | Modifies Slot |
| --- | --- | --- |
| [SubjectResponse](SubjectResponse.md) |  |  no  |







## Properties

* Range: [BmAnalysisMethodAtResponseEnum](BmAnalysisMethodAtResponseEnum.md)

* Multivalued: True





## Comments

* 

## Identifier and Mapping Information





### Annotations

| property | value |
| --- | --- |
| sequence_group | 33007000 |




### Schema Source


* from schema: https://example.org/pcdc/schema




## Mappings

| Mapping Type | Mapped Value |
| ---  | ---  |
| self | ncit:C168960 |
| native | pcdc:bm_analysis_method_at_response |




## LinkML Source

<details>
```yaml
name: bm_analysis_method_at_response
extensions:
  provenance:
    tag: provenance
    value:
    - agent: mwatkins
      entity: pcdc.SubjectResponse.bm_analysis_method_at_response
      type: authored
      method: script
      description: Initializing PCDC Data Model LinkML schema.
      date: '20250808'
annotations:
  sequence_group:
    tag: sequence_group
    value: '33007000'
comments:
- ''
from_schema: https://example.org/pcdc/schema
rank: 1000
slot_uri: ncit:C168960
alias: bm_analysis_method_at_response
domain_of:
- SubjectResponse
range: BmAnalysisMethodAtResponseEnum
required: false
multivalued: true

```
</details>