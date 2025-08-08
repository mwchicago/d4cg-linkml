

# Slot: nodular_splenic 



URI: [ncit:C185322](http://purl.obolibrary.org/obo/NCIT_C185322)
Alias: nodular_splenic

<!-- no inheritance hierarchy -->





## Applicable Classes

| Name | Description | Modifies Slot |
| --- | --- | --- |
| [SubjectResponse](SubjectResponse.md) |  |  no  |
| [DiseaseSiteAssessment](DiseaseSiteAssessment.md) |  |  no  |







## Properties

* Range: [NodularSplenicEnum](NodularSplenicEnum.md)

* Multivalued: True





## Comments

* 

## Identifier and Mapping Information





### Annotations

| property | value |
| --- | --- |
| sequence_group | 24029000 |




### Schema Source


* from schema: https://example.org/pcdc/schema




## Mappings

| Mapping Type | Mapped Value |
| ---  | ---  |
| self | ncit:C185322 |
| native | pcdc:nodular_splenic |




## LinkML Source

<details>
```yaml
name: nodular_splenic
extensions:
  provenance:
    tag: provenance
    value:
    - agent: mwatkins
      entity: pcdc.DiseaseSiteAssessment.nodular_splenic
      type: authored
      method: script
      description: Initializing PCDC Data Model LinkML schema.
      date: '20250808'
annotations:
  sequence_group:
    tag: sequence_group
    value: '24029000'
comments:
- ''
from_schema: https://example.org/pcdc/schema
rank: 1000
slot_uri: ncit:C185322
alias: nodular_splenic
domain_of:
- DiseaseSiteAssessment
- SubjectResponse
range: NodularSplenicEnum
required: false
multivalued: true

```
</details>