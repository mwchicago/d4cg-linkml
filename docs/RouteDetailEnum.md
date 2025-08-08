# Enum: RouteDetailEnum 



URI: [RouteDetailEnum](RouteDetailEnum.md)

## Permissible Values

| Value | Meaning | Description |
| --- | --- | --- |
| Parenteral | ncit:C38291 | Administration of a substance by some means other than through the gastrointe... |
| Oral | ncit:C38288 | The introduction of a substance to the mouth or into the gastrointestinal tra... |




## Slots

| Name | Description |
| ---  | --- |
| [route_detail](route_detail.md) |  |






## Identifier and Mapping Information







### Schema Source


* from schema: https://example.org/pcdc/schema






## LinkML Source

<details>
```yaml
name: RouteDetailEnum
from_schema: https://example.org/pcdc/schema
rank: 1000
permissible_values:
  Parenteral:
    text: Parenteral
    description: 'Administration of a substance by some means other than through the
      gastrointestinal tract: usually through injection, infusion, or implantation.
      Predominantly, the drug action is systemic, but in some cases, it is confined
      to local area.'
    meaning: ncit:C38291
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.Medication.route_detail.Parenteral
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '27010001'
    comments:
    - ''
  Oral:
    text: Oral
    description: The introduction of a substance to the mouth or into the gastrointestinal
      tract by the way of the mouth, usually for systemic action. It is the most common,
      convenient, and usually the safest and least expensive route of drug administration,
      but it uses the most complicated pathway to the tissues and bioavailability
      varies. The disadvantages of method are hepatic first pass metabolism and enzymatic
      degradation of the drug within the gastrointestinal tract. This prohibits oral
      administration of certain classes of drugs especially peptides and proteins.
    meaning: ncit:C38288
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.Medication.route_detail.Oral
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '27010002'
    comments:
    - ''

```
</details>
