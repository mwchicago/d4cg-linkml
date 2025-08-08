# Enum: MarkersEnum 



URI: [MarkersEnum](MarkersEnum.md)

## Permissible Values

| Value | Meaning | Description |
| --- | --- | --- |
| beta-catenin | ncit:C17478 | Catenin beta-1 (781 aa, ~85 kDa) is encoded by the human CTNNB1 gene |
| CD20 | ncit:C38896 | B-lymphocyte antigen CD20 (297 aa, ~33 kDa) is encoded by the human MS4A1 gen... |
| CD30 | ncit:C38906 | Tumor necrosis factor receptor superfamily member 8 (595 aa, ~ 64 kDa) is enc... |
| EBER | ncit:C111618 | Small non-coding RNA that is encoded by Epstein-Barr virus DNA and transcribe... |
| GPC3 | ncit:C88175 | Glypican-3 (580 aa, ~66 kDa) is encoded by the human GPC3 gene |
| LMP1 | ncit:C18863 | Latent membrane protein 1 (386 aa, ~42 kDa) is encoded by the Epstein-Barr vi... |




## Slots

| Name | Description |
| ---  | --- |
| [markers](markers.md) |  |






## Identifier and Mapping Information







### Schema Source


* from schema: https://example.org/pcdc/schema






## LinkML Source

<details>
```yaml
name: MarkersEnum
from_schema: https://example.org/pcdc/schema
rank: 1000
permissible_values:
  beta-catenin:
    text: beta-catenin
    description: Catenin beta-1 (781 aa, ~85 kDa) is encoded by the human CTNNB1 gene.
      This protein is involved in Wnt signaling, adherens junction structure, and
      the regulation of cell growth.
    meaning: ncit:C17478
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.Immunohistochemistry.markers.beta-catenin
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '21004777'
    comments:
    - ''
  CD20:
    text: CD20
    description: B-lymphocyte antigen CD20 (297 aa, ~33 kDa) is encoded by the human
      MS4A1 gene. This protein plays a role in both the activation and proliferation
      of B-cells.
    meaning: ncit:C38896
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.Immunohistochemistry.markers.CD20
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '21004777'
    comments:
    - ''
  CD30:
    text: CD30
    description: Tumor necrosis factor receptor superfamily member 8 (595 aa, ~ 64
      kDa) is encoded by the human TNFRSF8 gene. This protein is involved in ligand-mediated
      signal transduction, the positive regulation of apoptosis and the inhibition
      of cell proliferation.
    meaning: ncit:C38906
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.Immunohistochemistry.markers.CD30
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '21004777'
    comments:
    - ''
  EBER:
    text: EBER
    description: Small non-coding RNA that is encoded by Epstein-Barr virus DNA and
      transcribed by virally-infected cells throughout the latent cycle. Expression
      of these oligonucleotides may be associated with the regulation of host ribosome
      function.
    meaning: ncit:C111618
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.Immunohistochemistry.markers.EBER
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '21004777'
    comments:
    - ''
  GPC3:
    text: GPC3
    description: Glypican-3 (580 aa, ~66 kDa) is encoded by the human GPC3 gene. This
      protein is involved in the mediation of proteoglycan binding to the cell surface.
    meaning: ncit:C88175
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.Immunohistochemistry.markers.GPC3
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '21004777'
    comments:
    - ''
  LMP1:
    text: LMP1
    description: Latent membrane protein 1 (386 aa, ~42 kDa) is encoded by the Epstein-Barr
      virus LMP1 gene. This protein is involved in both the activation of nuclear
      factor-kappa-B family signaling pathways and the inhibition of apoptosis of
      infected B-lymphocytes.
    meaning: ncit:C18863
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.Immunohistochemistry.markers.LMP1
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '21004777'
    comments:
    - ''

```
</details>
