# Enum: ConditioningTypeEnum 



URI: [ConditioningTypeEnum](ConditioningTypeEnum.md)

## Permissible Values

| Value | Meaning | Description |
| --- | --- | --- |
| Myeloablative | ncit:C131679 | A conditioning regimen with high doses of chemotherapy or radiation to elimin... |
| Non-Myeloablative | ncit:C62714 | A modification of the standard method of allogeneic hematopoietic stem cell t... |
| Reduced Intensity Conditioning/Reduced Toxicity Conditioning | ncit:C116471 | A method of preparation for stem cell transplant that uses less than standard... |
| Other | ncit:C17649 | Different than the one(s) previously specified or mentioned |
| Unknown | ncit:C17998 | Reported as unknown by the data contributor |
| Not Reported | ncit:C43234 | Not provided or available |




## Slots

| Name | Description |
| ---  | --- |
| [conditioning_type](conditioning_type.md) |  |






## Identifier and Mapping Information







### Schema Source


* from schema: https://example.org/pcdc/schema






## LinkML Source

<details>
```yaml
name: ConditioningTypeEnum
from_schema: https://example.org/pcdc/schema
rank: 1000
permissible_values:
  Myeloablative:
    text: Myeloablative
    description: A conditioning regimen with high doses of chemotherapy or radiation
      to eliminate host hematopoietic stem cells prior to restitution via transplantation.
    meaning: ncit:C131679
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.StemCellTransplant.conditioning_type.Myeloablative
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '30017777'
    comments:
    - ''
  Non-Myeloablative:
    text: Non-Myeloablative
    description: A modification of the standard method of allogeneic hematopoietic
      stem cell transplantation developed to allow for the therapy to be extended
      to a patient population that is unable to tolerate treatment with the conventional
      procedure due to its toxicity.
    meaning: ncit:C62714
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.StemCellTransplant.conditioning_type.Non-Myeloablative
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '30017777'
    comments:
    - ''
  Reduced Intensity Conditioning/Reduced Toxicity Conditioning:
    text: Reduced Intensity Conditioning/Reduced Toxicity Conditioning
    description: A method of preparation for stem cell transplant that uses less than
      standard doses of chemotherapy and radiation prior to the transfer of stem cells,
      with the goal of providing protection against graft vs. host disease, while
      simultaneously minimizing the toxic effects of the conditioning treatment.
    meaning: ncit:C116471
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.StemCellTransplant.conditioning_type.Reduced Intensity Conditioning/Reduced
            Toxicity Conditioning
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '30017777'
    comments:
    - ''
  Other:
    text: Other
    description: Different than the one(s) previously specified or mentioned.
    meaning: ncit:C17649
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.StemCellTransplant.conditioning_type.Other
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '30017888'
    comments:
    - ''
  Unknown:
    text: Unknown
    description: Reported as unknown by the data contributor.
    meaning: ncit:C17998
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.StemCellTransplant.conditioning_type.Unknown
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '30017888'
    comments:
    - ''
  Not Reported:
    text: Not Reported
    description: Not provided or available.
    meaning: ncit:C43234
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.StemCellTransplant.conditioning_type.Not Reported
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '30017999'
    comments:
    - ''

```
</details>
