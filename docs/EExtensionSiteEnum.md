# Enum: EExtensionSiteEnum 



URI: [EExtensionSiteEnum](EExtensionSiteEnum.md)

## Permissible Values

| Value | Meaning | Description |
| --- | --- | --- |
| Bone | ncit:C12366 | The structural organ comprised of specialized connective tissue that forms th... |
| Chest Wall | ncit:C62484 | The total system of structures outside the lungs that move as a part of breat... |
| Heart | ncit:C12727 | A hollow organ located slightly to the left of the middle portion of the ches... |
| Lungs | ncit:C12468 | One of a pair of viscera occupying the pulmonary cavities of the thorax, the ... |
| Soft Tissue | ncit:C12471 | A general term comprising tissue that is not hardened or calcified; including... |
| Other | ncit:C17649 | Different than the one(s) previously specified or mentioned |




## Slots

| Name | Description |
| ---  | --- |
| [e_extension_site](e_extension_site.md) |  |






## Identifier and Mapping Information







### Schema Source


* from schema: https://example.org/pcdc/schema






## LinkML Source

<details>
```yaml
name: EExtensionSiteEnum
from_schema: https://example.org/pcdc/schema
rank: 1000
permissible_values:
  Bone:
    text: Bone
    description: The structural organ comprised of specialized connective tissue that
      forms the skeletal components of the body.
    meaning: ncit:C12366
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.DiseaseSiteAssessment.e_extension_site.Bone
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '24014777'
    comments:
    - ''
  Chest Wall:
    text: Chest Wall
    description: The total system of structures outside the lungs that move as a part
      of breathing; it includes all structures from the skin to the parietal pleura.
    meaning: ncit:C62484
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.DiseaseSiteAssessment.e_extension_site.Chest Wall
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '24014777'
    comments:
    - ''
  Heart:
    text: Heart
    description: 'A hollow organ located slightly to the left of the middle portion
      of the chest. It is composed of muscle and it is divided by a septum into two
      sides: the right side which receives de-oxygenated blood from the body and the
      left side which sends newly oxygenated blood to the body. Each side is composed
      of two chambers: the atrium (receiving blood) and ventricle (ejecting blood).'
    meaning: ncit:C12727
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.DiseaseSiteAssessment.e_extension_site.Heart
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '24014777'
    comments:
    - ''
  Lungs:
    text: Lungs
    description: One of a pair of viscera occupying the pulmonary cavities of the
      thorax, the organs of respiration in which aeration of the blood takes place.
      As a rule, the right lung is slightly larger than the left and is divided into
      three lobes (an upper, a middle, and a lower or basal), while the left has two
      lobes (an upper and a lower or basal). Each lung is irregularly conical in shape,
      presenting a blunt upper extremity (the apex), a concave base following the
      curve of the diaphragm, an outer convex surface (costal surface), an inner or
      mediastinal surface (mediastinal surface), a thin and sharp anterior border,
      and a thick and rounded posterior border.
    meaning: ncit:C12468
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.DiseaseSiteAssessment.e_extension_site.Lungs
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '24014777'
    comments:
    - ''
  Soft Tissue:
    text: Soft Tissue
    description: A general term comprising tissue that is not hardened or calcified;
      including muscle, fat, blood vessels, nerves, tendons, ligaments and fascia.
    meaning: ncit:C12471
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.DiseaseSiteAssessment.e_extension_site.Soft Tissue
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '24014777'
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
          entity: pcdc.DiseaseSiteAssessment.e_extension_site.Other
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '24014888'
    comments:
    - ''

```
</details>
