

# Slot: data_contributor_id 



URI: [ncit:C168950](http://purl.obolibrary.org/obo/NCIT_C168950)
Alias: data_contributor_id

<!-- no inheritance hierarchy -->





## Applicable Classes

| Name | Description | Modifies Slot |
| --- | --- | --- |
| [DataContributorSubject](DataContributorSubject.md) |  |  no  |







## Properties

* Range: [DataContributorIdEnum](DataContributorIdEnum.md)

* Multivalued: True





## Comments

* 

## Identifier and Mapping Information





### Annotations

| property | value |
| --- | --- |
| sequence_group | 10002000 |




### Schema Source


* from schema: https://example.org/pcdc/schema




## Mappings

| Mapping Type | Mapped Value |
| ---  | ---  |
| self | ncit:C168950 |
| native | pcdc:data_contributor_id |




## LinkML Source

<details>
```yaml
name: data_contributor_id
extensions:
  provenance:
    tag: provenance
    value:
    - agent: mwatkins
      entity: pcdc.DataContributorSubject.data_contributor_id
      type: authored
      method: script
      description: Initializing PCDC Data Model LinkML schema.
      date: '20250808'
annotations:
  sequence_group:
    tag: sequence_group
    value: '10002000'
comments:
- ''
from_schema: https://example.org/pcdc/schema
rank: 1000
slot_uri: ncit:C168950
alias: data_contributor_id
domain_of:
- DataContributorSubject
range: DataContributorIdEnum
required: false
multivalued: true

```
</details>