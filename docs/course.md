

# Slot: course 



URI: [ncit:C168807](http://purl.obolibrary.org/obo/NCIT_C168807)
Alias: course

<!-- no inheritance hierarchy -->





## Applicable Classes

| Name | Description | Modifies Slot |
| --- | --- | --- |
| [Timing](Timing.md) |  |  no  |







## Properties

* Range: [CourseEnum](CourseEnum.md)

* Multivalued: True





## Comments

* D4CGNote: <mandatory_if>'TIME_PERIOD_TYPE' == 'Course'</mandatory_if>

## Identifier and Mapping Information





### Annotations

| property | value |
| --- | --- |
| sequence_group | 12006000 |




### Schema Source


* from schema: https://example.org/pcdc/schema




## Mappings

| Mapping Type | Mapped Value |
| ---  | ---  |
| self | ncit:C168807 |
| native | pcdc:course |




## LinkML Source

<details>
```yaml
name: course
extensions:
  provenance:
    tag: provenance
    value:
    - agent: mwatkins
      entity: pcdc.Timing.course
      type: authored
      method: script
      description: Initializing PCDC Data Model LinkML schema.
      date: '20250808'
annotations:
  sequence_group:
    tag: sequence_group
    value: '12006000'
comments:
- 'D4CGNote: <mandatory_if>''TIME_PERIOD_TYPE'' == ''Course''</mandatory_if>'
from_schema: https://example.org/pcdc/schema
rank: 1000
slot_uri: ncit:C168807
alias: course
domain_of:
- Timing
range: CourseEnum
required: false
multivalued: true

```
</details>