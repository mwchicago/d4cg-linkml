# Enum: EnergyTypeEnum 



URI: [EnergyTypeEnum](EnergyTypeEnum.md)

## Permissible Values

| Value | Meaning | Description |
| --- | --- | --- |
| 3D Conformal | ncit:C16035 | A process by which a dose of radiation is automatically shaped to closely con... |
| Brachytherapy | C15195 |  |
| Electrons |  |  |
| Intensity-Modulated Radiation Therapy | ncit:C16135 | An advanced form of 3-Dimensional Conformal Radiation Therapy (3D CRT) that i... |
| Photon | ncit:C88112 | A single unit of electromagnetic radiation, generally considered to be a disc... |
| Proton | ncit:66897 | A type of external beam radiation therapy using a beam of protons |
| Protons | C66897 |  |
| Other |  |  |
| Unknown | ncit:17998 | Reported as unknown by the data contributor |
| Not Reported | ncit:43234 | Not provided or available |




## Slots

| Name | Description |
| ---  | --- |
| [energy_type](energy_type.md) |  |






## Identifier and Mapping Information







### Schema Source


* from schema: https://example.org/pcdc/schema






## LinkML Source

<details>
```yaml
name: EnergyTypeEnum
from_schema: https://example.org/pcdc/schema
rank: 1000
permissible_values:
  3D Conformal:
    text: 3D Conformal
    description: A process by which a dose of radiation is automatically shaped to
      closely conform to the entire volume of the tumor, so that surrounding normal
      tissue is spared and treatment toxicity is decreased
    meaning: ncit:C16035
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.RadiationTherapy.energy_type.3D Conformal
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '29010777'
    comments:
    - ''
  Brachytherapy:
    text: Brachytherapy
    description: ''
    meaning: C15195
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.RadiationTherapy.energy_type.Brachytherapy
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '29010777'
    comments:
    - ''
  Electrons:
    text: Electrons
    description: ''
    meaning: ''
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.RadiationTherapy.energy_type.Electrons
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '29010777'
    comments:
    - ''
  Intensity-Modulated Radiation Therapy:
    text: Intensity-Modulated Radiation Therapy
    description: An advanced form of 3-Dimensional Conformal Radiation Therapy (3D
      CRT) that involves the use of varying intensities of small radiation beams to
      produce dosage distributions that are more precise than those possible with
      3D CRT.
    meaning: ncit:C16135
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.RadiationTherapy.energy_type.Intensity-Modulated Radiation
            Therapy
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '29010777'
    comments:
    - ''
  Photon:
    text: Photon
    description: A single unit of electromagnetic radiation, generally considered
      to be a discrete particle having no mass or charge.
    meaning: ncit:C88112
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.RadiationTherapy.energy_type.Photon
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '29010777'
    comments:
    - ''
  Proton:
    text: Proton
    description: A type of external beam radiation therapy using a beam of protons.
      It has the advantage of precisely localizing the radiation dose on the targeted
      tissue and avoiding damage to the healthy surrounding tissues.
    meaning: ncit:66897
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.RadiationTherapy.energy_type.Proton
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '29010777'
    comments:
    - ''
  Protons:
    text: Protons
    description: ''
    meaning: C66897
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.RadiationTherapy.energy_type.Protons
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '29010777'
    comments:
    - ''
  Other:
    text: Other
    description: ''
    meaning: ''
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.RadiationTherapy.energy_type.Other
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '29010888'
    comments:
    - ''
  Unknown:
    text: Unknown
    description: Reported as unknown by the data contributor.
    meaning: ncit:17998
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.RadiationTherapy.energy_type.Unknown
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '29010888'
    comments:
    - ''
  Not Reported:
    text: Not Reported
    description: Not provided or available.
    meaning: ncit:43234
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.RadiationTherapy.energy_type.Not Reported
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '29010999'
    comments:
    - ''

```
</details>
