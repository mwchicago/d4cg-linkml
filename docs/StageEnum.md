# Enum: StageEnum 



URI: [StageEnum](StageEnum.md)

## Permissible Values

| Value | Meaning | Description |
| --- | --- | --- |
| AJCC, Stage 0 | ncit:C4523 | Stage 0 includes: pTis, N0, M0, S0 |
| AJCC, Stage I | ncit:C7901 | Stage I includes: pT1-4, N0, M0, SX |
| AJCC, Stage IA | ncit:C6361 | Stage IA includes: pT1, N0, M0, S0 |
| AJCC, Stage IB | ncit:C6362 | Stage IB includes: (pT2, N0, M0, S0); (pT3, N0, M0, S0); (pT4, N0, M0, S0) |
| AJCC, Stage II | ncit:C9073 | Stage II includes: Any pT/TX, N1-3, M0, SX |
| AJCC, Stage IIA | ncit:C6364 | Stage IIA includes: (Any pT/TX, N1, M0, S0); (Any pT/TX, N1, M0, S1) |
| AJCC, Stage IIB | ncit:C6365 | Stage IIB includes: (Any pT/TX, N2, M0, S0); (Any pT/TX, N2, M0, S1) |
| AJCC, Stage IIC | ncit:C6366 | Stage IIC includes: (Any pT/TX, N3, M0, S0); (Any pT/TX, N3, M0, S1) |
| AJCC, Stage III | ncit:C9074 | Stage III includes: Any pT/TX, Any N, M1, SX |
| AJCC, Stage IIIA | ncit:C6369 | Stage IIIA includes: (Any pT/TX, Any N, M1a, S0); (Any pT/TX, Any N, M1a, S1) |
| AJCC, Stage IIIB | ncit:C6368 | Stage IIIB includes: (Any pT/TX, N1-3, M0, S2); (Any pT/TX, Any N, M1a, S2) |
| AJCC, Stage IIIC | ncit:C6367 | Stage IIIC includes: (Any pT/TX, N1-3, M0, S3); (Any pT/TX, Any N, M1a, S3); ... |
| AJCC, Stage IS | ncit:C6363 | Stage IS includes: Any pT/TX, N0, M0, S1-3 |
| Ann Arbor, Stage I | ncit:C8071 | Ann Arbor Classification: Stage I: Involvement of a single lymph node region ... |
| Ann Arbor, Stage II | ncit:C8116 | Ann Arbor Classification: Stage II: Involvement of two or more lymph node reg... |
| Ann Arbor, Stage III | ncit:C8129 | Ann Arbor Classification: Stage III: Involvement of lymph node regions on bot... |
| Ann Arbor, Stage IV | ncit:C8142 | Ann Arbor Classification: Stage IV: Diffuse or disseminated involvement of on... |
| COG, Stage I | ncit:C27966 | Invasive cancer confined to the original anatomic site of growth without lymp... |
| COG, Stage II | ncit:C28054 | Invasive cancer more extensive than stage I, usually involving local lymph no... |
| COG, Stage III | ncit:C27970 | Locally advanced cancer that has spread to nearby organs but not to distant a... |
| COG, Stage IV | ncit:C27971 | Cancer that has spread to distant anatomic sites beyond its original site of ... |
| EVANS, Stage I | C27966 | Invasive cancer confined to the original anatomic site of growth without lymp... |
| EVANS, Stage II | C28054 | Invasive cancer more extensive than stage I, usually involving local lymph no... |
| EVANS, Stage III | C27970 | Locally advanced cancer that has spread to nearby organs but not to distant a... |
| EVANS, Stage IV | C27971 | Cancer that has spread to distant anatomic sites beyond its original site of ... |
| EVANS, Stage IVs |  |  |
| FIGO, Stage I | ncit:C96244 | A FIGO stage term that applies to gynecologic cancers |
| FIGO, Stage II | ncit:C96252 | A FIGO stage term that applies to gynecologic cancers |
| FIGO, Stage III | ncit:C96255 | A FIGO stage term that applies to gynecologic cancers |
| FIGO, Stage IV | ncit:C96261 | A FIGO stage term that applies to gynecologic cancers |
| INRGSS, Stage L1 |  |  |
| INRGSS, Stage L2 |  |  |
| INRGSS, Stage M |  |  |
| INRGSS, Stage MS |  |  |
| INSS, Stage 1 |  | A relatively early stage of cancer that is usually small and contained within... |
| INSS, Stage 2a |  |  |
| INSS, Stage 2b |  |  |
| INSS, Stage 3 |  |  |
| INSS, Stage 4 |  |  |
| INSS, Stage 4s |  |  |
| Unknown | ncit:17998 | Reported as unknown by the data contributor |
| Not Reported | ncit:43234 | Not provided or available |




## Slots

| Name | Description |
| ---  | --- |
| [stage](stage.md) |  |






## Identifier and Mapping Information







### Schema Source


* from schema: https://example.org/pcdc/schema






## LinkML Source

<details>
```yaml
name: StageEnum
from_schema: https://example.org/pcdc/schema
rank: 1000
permissible_values:
  AJCC, Stage 0:
    text: AJCC, Stage 0
    description: 'Stage 0 includes: pTis, N0, M0, S0. pTis: Intratubular germ cell
      neoplasia (carcinoma in situ). N0: regional lymph node metastasis. M0: No distant
      metastasis. S0: Marker study levels within normal limits. (AJCC 6th and 7th
      eds.)'
    meaning: ncit:C4523
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.Staging.stage.AJCC, Stage 0
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '23004777'
    comments:
    - ''
  AJCC, Stage I:
    text: AJCC, Stage I
    description: 'Stage I includes: pT1-4, N0, M0, SX. pT1: Tumor limited to the testis
      and epididymis without vascular/lymphatic invasion; tumor may invade into the
      tunica albuginea but not the tunica vaginalis. pT2: Tumor limited to the testis
      and epididymis with vascular/lymphatic invasion, or tumor extending through
      the tunica albuginea with involvement of the tunica vaginalis. pT3: Tumor invades
      the spermatic cord with or without vascular/lymphatic invasion. pT4: Tumor invades
      the scrotum with or without vascular/lymphatic invasion. N0: No regional lymph
      node metastasis. M0: No distant metastasis. SX: Marker studies not available
      or not performed. (AJCC 6th and 7th eds.)'
    meaning: ncit:C7901
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.Staging.stage.AJCC, Stage I
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '23004777'
    comments:
    - ''
  AJCC, Stage IA:
    text: AJCC, Stage IA
    description: 'Stage IA includes: pT1, N0, M0, S0. pT1: Tumor limited to the testis
      and epididymis without vascular/lymphatic invasion; tumor may invade into the
      tunica albuginea but not the tunica vaginalis. N0: No regional lymph node metastasis.
      M0: No distant metastasis. S0: Marker study levels within normal limits. (AJCC
      6th and 7th eds.)'
    meaning: ncit:C6361
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.Staging.stage.AJCC, Stage IA
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '23004777'
    comments:
    - ''
  AJCC, Stage IB:
    text: AJCC, Stage IB
    description: 'Stage IB includes: (pT2, N0, M0, S0); (pT3, N0, M0, S0); (pT4, N0,
      M0, S0). pT2: Tumor limited to the testis and epididymis with vascular/lymphatic
      invasion, or tumor extending through the tunica albuginea with involvement of
      the tunica vaginalis. pT3: Tumor invades the spermatic cord with or without
      vascular/lymphatic invasion. pT4: Tumor invades the scrotum with or without
      vascular/lymphatic invasion. N0: No regional lymph node metastasis. M0: No distant
      metastasis. S0: Marker study levels within normal limits. (AJCC 6th and 7th
      eds.)'
    meaning: ncit:C6362
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.Staging.stage.AJCC, Stage IB
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '23004777'
    comments:
    - ''
  AJCC, Stage II:
    text: AJCC, Stage II
    description: 'Stage II includes: Any pT/TX, N1-3, M0, SX. pTX: Primary tumor cannot
      be assessed. N1: Metastasis with a lymph node mass 2 cm or less in greatest
      dimension; or multiple lymph nodes, none more than 2cm in greatest dimension.
      N2: Metastasis with a lymph node mass more than 2 cm but not more than 5 cm
      in greatest dimension; or multiple lymph nodes, any one mass greater than 2
      cm but not more than 5 cm in greatest dimension. N3: Metastasis with a lymph
      node mass more than 5 cm in greatest dimension. M0: No distant metastasis. SX:
      Marker studies not available or not performed. (AJCC 6th and 7th eds.)'
    meaning: ncit:C9073
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.Staging.stage.AJCC, Stage II
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '23004777'
    comments:
    - ''
  AJCC, Stage IIA:
    text: AJCC, Stage IIA
    description: 'Stage IIA includes: (Any pT/TX, N1, M0, S0); (Any pT/TX, N1, M0,
      S1). TX: Testicular cancer in which the primary tumor cannot be assessed. N1:
      Testicular cancer with metastasis with a lymph node mass 2 cm or smaller in
      greatest dimension and less than or equal to five nodes positive, none larger
      than 2 cm in greatest dimension. M0: Testicular cancer without evidence of distant
      metastasis. S0: Marker study levels within normal limits. S1: LDH less than
      1.5 x N and hCG (mlU/mL) less than 5,000 and AFP (ng/mL) less than 1,000. N
      indicates the upper limit of normal for the LDH assay. (AJCC 8th ed.)'
    meaning: ncit:C6364
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.Staging.stage.AJCC, Stage IIA
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '23004777'
    comments:
    - ''
  AJCC, Stage IIB:
    text: AJCC, Stage IIB
    description: 'Stage IIB includes: (Any pT/TX, N2, M0, S0); (Any pT/TX, N2, M0,
      S1). pTX: Primary tumor cannot be assessed. N2: Metastasis with a lymph node
      mass more than 2 cm but not more than 5 cm in greatest dimension; or multiple
      lymph nodes, any one mass greater than 2 cm but not more than 5 cm in greatest
      dimension. M0: No distant metastasis. S0: Marker study levels within normal
      limits. S1: LDH less than 1.5 x N (N indicates the upper limit of normal for
      the LDH assay) and hCG less than 5,000 and AFP less than 1,000. (AJCC 6th and
      7th eds.)'
    meaning: ncit:C6365
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.Staging.stage.AJCC, Stage IIB
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '23004777'
    comments:
    - ''
  AJCC, Stage IIC:
    text: AJCC, Stage IIC
    description: 'Stage IIC includes: (Any pT/TX, N3, M0, S0); (Any pT/TX, N3, M0,
      S1). pTX: Primary tumor cannot be assessed. N3: Metastasis with a lymph node
      mass more than 5 cm in greatest dimension. M0: No distant metastasis. S0: Marker
      study levels within normal limits. S1: LDH less than 1.5 x N (N indicates the
      upper limit of normal for the LDH assay) and hCG less than 5,000 and AFP less
      than 1,000. (AJCC 6th and 7th eds.)'
    meaning: ncit:C6366
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.Staging.stage.AJCC, Stage IIC
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '23004777'
    comments:
    - ''
  AJCC, Stage III:
    text: AJCC, Stage III
    description: 'Stage III includes: Any pT/TX, Any N, M1, SX. M1: Distant metastasis.
      SX: Marker studies not available or not performed. (AJCC 6th and 7th eds.)'
    meaning: ncit:C9074
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.Staging.stage.AJCC, Stage III
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '23004777'
    comments:
    - ''
  AJCC, Stage IIIA:
    text: AJCC, Stage IIIA
    description: 'Stage IIIA includes: (Any pT/TX, Any N, M1a, S0); (Any pT/TX, Any
      N, M1a, S1). M1a: Non-regional nodal or pulmonary metastasis. S0: Marker study
      levels within normal limits. S1: LDH less than 1.5 x N (N indicates the upper
      limit of normal for the LDH assay) and hCG less than 5,000 and AFP less than
      1,000. (AJCC 6th and 7th eds.)'
    meaning: ncit:C6369
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.Staging.stage.AJCC, Stage IIIA
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '23004777'
    comments:
    - ''
  AJCC, Stage IIIB:
    text: AJCC, Stage IIIB
    description: 'Stage IIIB includes: (Any pT/TX, N1-3, M0, S2); (Any pT/TX, Any
      N, M1a, S2). N1: Metastasis with a lymph node mass 2 cm or less in greatest
      dimension; or multiple lymph nodes, none more than 2cm in greatest dimension.
      N2: Metastasis with a lymph node mass more than 2 cm but not more than 5 cm
      in greatest dimension; or multiple lymph nodes, any one mass greater than 2
      cm but not more than 5 cm in greatest dimension. N3: Metastasis with a lymph
      node mass more than 5 cm in greatest dimension. M0: No distant metastasis. M1a:
      Non-regional nodal or pulmonary metastasis. S2: LDH 1.5-10 x N (N indicates
      the upper limit of normal for the LDH assay) or hCG 5,000-50,000 or AFP 1,000-10,000.
      (AJCC 6th and 7th eds.)'
    meaning: ncit:C6368
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.Staging.stage.AJCC, Stage IIIB
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '23004777'
    comments:
    - ''
  AJCC, Stage IIIC:
    text: AJCC, Stage IIIC
    description: 'Stage IIIC includes: (Any pT/TX, N1-3, M0, S3); (Any pT/TX, Any
      N, M1a, S3); (Any pT/TX, Any N, M1b, Any S). N1: Metastasis with a lymph node
      mass 2 cm or less in greatest dimension; or multiple lymph nodes, none more
      than 2cm in greatest dimension. N2: Metastasis with a lymph node mass more than
      2 cm but not more than 5 cm in greatest dimension; or multiple lymph nodes,
      any one mass greater than 2 cm but not more than 5 cm in greatest dimension.
      N3: Metastasis with a lymph node mass more than 5 cm in greatest dimension.
      M0: No distant metastasis. M1a: Non-regional nodal or pulmonary metastasis.
      M1b: Distant metastasis other than to non-regional lymph nodes and lung. S3:
      LDH more than 10 x N (N indicates the upper limit of normal for the LDH assay)
      or hCG more than 50,000 or AFP more than 10,000. (AJCC 6th and 7th eds.)'
    meaning: ncit:C6367
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.Staging.stage.AJCC, Stage IIIC
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '23004777'
    comments:
    - ''
  AJCC, Stage IS:
    text: AJCC, Stage IS
    description: 'Stage IS includes: Any pT/TX, N0, M0, S1-3. pTX: Primary tumor cannot
      be assessed. N0: No regional lymph node metastasis. M0: No distant metastasis.
      S1: LDH less than 1.5 x N (N indicates the upper limit of normal for the LDH
      assay) and hCG less than 5,000 and AFP less than 1,000. S2: LDH 1.5-10 x N or
      hCG 5,000-50,000 or AFP 1,000-10,000. S3: LDH more than 10 x N or hCG more than
      50,000 or AFP more than 10,000. (AJCC 6th and 7th eds.)'
    meaning: ncit:C6363
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.Staging.stage.AJCC, Stage IS
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '23004777'
    comments:
    - ''
  Ann Arbor, Stage I:
    text: Ann Arbor, Stage I
    description: 'Ann Arbor Classification: Stage I: Involvement of a single lymph
      node region (I); or localized involvement of a single extralymphatic organ or
      site in the absence of any lymph node involvement (IE).'
    meaning: ncit:C8071
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.Staging.stage.Ann Arbor, Stage I
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '23004777'
    comments:
    - ''
  Ann Arbor, Stage II:
    text: Ann Arbor, Stage II
    description: 'Ann Arbor Classification: Stage II: Involvement of two or more lymph
      node regions on the same side of the diaphragm (II); or localized involvement
      of a single extralymphatic organ or site in association with regional lymph
      node involvement with or without involvement of other lymph node regions on
      the same side of the diaphragm (IIE).'
    meaning: ncit:C8116
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.Staging.stage.Ann Arbor, Stage II
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '23004777'
    comments:
    - ''
  Ann Arbor, Stage III:
    text: Ann Arbor, Stage III
    description: 'Ann Arbor Classification: Stage III: Involvement of lymph node regions
      on both sides of the diaphragm (III), which also may be accompanied by extralymphatic
      extension in association with adjacent lymph node involvement (IIIE) or by involvement
      of the spleen (IIIS) or both (IIIE,S).'
    meaning: ncit:C8129
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.Staging.stage.Ann Arbor, Stage III
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '23004777'
    comments:
    - ''
  Ann Arbor, Stage IV:
    text: Ann Arbor, Stage IV
    description: 'Ann Arbor Classification: Stage IV: Diffuse or disseminated involvement
      of one or more extralymphatic organs, with or without associated lymph node
      involvement; or isolated extralymphatic organ involvement in the absence of
      adjacent regional lymph node involvement, but in conjunction with disease in
      distant site(s); or any involvement of the liver or bone marrow, lungs (other
      than by direct extension from another site), or cerebrospinal fluid.'
    meaning: ncit:C8142
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.Staging.stage.Ann Arbor, Stage IV
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '23004777'
    comments:
    - ''
  COG, Stage I:
    text: COG, Stage I
    description: Invasive cancer confined to the original anatomic site of growth
      without lymph node involvement.
    meaning: ncit:C27966
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.Staging.stage.COG, Stage I
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '23004777'
    comments:
    - ''
  COG, Stage II:
    text: COG, Stage II
    description: Invasive cancer more extensive than stage I, usually involving local
      lymph nodes without spread to distant anatomic sites.
    meaning: ncit:C28054
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.Staging.stage.COG, Stage II
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '23004777'
    comments:
    - ''
  COG, Stage III:
    text: COG, Stage III
    description: Locally advanced cancer that has spread to nearby organs but not
      to distant anatomic sites.
    meaning: ncit:C27970
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.Staging.stage.COG, Stage III
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '23004777'
    comments:
    - ''
  COG, Stage IV:
    text: COG, Stage IV
    description: Cancer that has spread to distant anatomic sites beyond its original
      site of growth.
    meaning: ncit:C27971
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.Staging.stage.COG, Stage IV
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '23004777'
    comments:
    - ''
  EVANS, Stage I:
    text: EVANS, Stage I
    description: Invasive cancer confined to the original anatomic site of growth
      without lymph node involvement.
    meaning: C27966
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.Staging.stage.EVANS, Stage I
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '23004777'
    comments:
    - ''
  EVANS, Stage II:
    text: EVANS, Stage II
    description: Invasive cancer more extensive than stage I, usually involving local
      lymph nodes without spread to distant anatomic sites.
    meaning: C28054
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.Staging.stage.EVANS, Stage II
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '23004777'
    comments:
    - ''
  EVANS, Stage III:
    text: EVANS, Stage III
    description: Locally advanced cancer that has spread to nearby organs but not
      to distant anatomic sites.
    meaning: C27970
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.Staging.stage.EVANS, Stage III
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '23004777'
    comments:
    - ''
  EVANS, Stage IV:
    text: EVANS, Stage IV
    description: Cancer that has spread to distant anatomic sites beyond its original
      site of growth.
    meaning: C27971
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.Staging.stage.EVANS, Stage IV
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '23004777'
    comments:
    - ''
  EVANS, Stage IVs:
    text: EVANS, Stage IVs
    description: ''
    meaning: ''
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.Staging.stage.EVANS, Stage IVs
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '23004777'
    comments:
    - ''
  FIGO, Stage I:
    text: FIGO, Stage I
    description: A FIGO stage term that applies to gynecologic cancers. For cervical
      cancer, it refers to invasive cancer that is confined to the cervix; for endometrial
      cancer, it refers to cancer confined to the corpus uteri with no or less than
      one-half myometrial invasion (IA) or invasion of one-half or more of the myometrium
      (IB).
    meaning: ncit:C96244
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.Staging.stage.FIGO, Stage I
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '23004777'
    comments:
    - ''
  FIGO, Stage II:
    text: FIGO, Stage II
    description: A FIGO stage term that applies to gynecologic cancers. For cervical
      cancer, it refers to cancer that invades beyond the cervix, but not to the pelvic
      wall or lower third of the vagina; for endometrial cancer, it refers to cancer
      that invades the stromal connective tissue of the cervix, but it does not extend
      beyond the uterus.
    meaning: ncit:C96252
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.Staging.stage.FIGO, Stage II
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '23004777'
    comments:
    - ''
  FIGO, Stage III:
    text: FIGO, Stage III
    description: A FIGO stage term that applies to gynecologic cancers. For cervical
      cancer, it refers to cancer that extends to the pelvic wall, and/or involves
      the lower third of vagina, and/or causes hydronephrosis or non-functioning kidney;
      for endometrial cancer, FIGO stage III is subdivided into stages IIIA and IIIB;
      in FIGO stage IIIA, there is involvement of the serosa and/or the adnexa; for
      FIGO stage IIIB, there is vaginal or parametrial involvement.
    meaning: ncit:C96255
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.Staging.stage.FIGO, Stage III
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '23004777'
    comments:
    - ''
  FIGO, Stage IV:
    text: FIGO, Stage IV
    description: A FIGO stage term that applies to gynecologic cancers. For cervical
      cancer, it refers to cancer that invades the mucosa of bladder or rectum, and/or
      extends beyond the true pelvis (FIGO stage IVA), or to cancer with distant metastases
      (FIGO stage IVB); for endometrial cancer, it refers to cancer that invades the
      bladder mucosa and/or the bowel mucosa (FIGO stage IVA), or to cancer with distant
      metastases (FIGO stage IVB).
    meaning: ncit:C96261
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.Staging.stage.FIGO, Stage IV
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '23004777'
    comments:
    - ''
  INRGSS, Stage L1:
    text: INRGSS, Stage L1
    description: ''
    meaning: ''
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.Staging.stage.INRGSS, Stage L1
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '23004777'
    comments:
    - ''
  INRGSS, Stage L2:
    text: INRGSS, Stage L2
    description: ''
    meaning: ''
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.Staging.stage.INRGSS, Stage L2
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '23004777'
    comments:
    - ''
  INRGSS, Stage M:
    text: INRGSS, Stage M
    description: ''
    meaning: ''
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.Staging.stage.INRGSS, Stage M
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '23004777'
    comments:
    - ''
  INRGSS, Stage MS:
    text: INRGSS, Stage MS
    description: ''
    meaning: ''
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.Staging.stage.INRGSS, Stage MS
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '23004777'
    comments:
    - ''
  INSS, Stage 1:
    text: INSS, Stage 1
    description: A relatively early stage of cancer that is usually small and contained
      within the organ it started in, and hasn't spread to other parts of the body
    meaning: ''
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.Staging.stage.INSS, Stage 1
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '23004777'
    comments:
    - ''
  INSS, Stage 2a:
    text: INSS, Stage 2a
    description: ''
    meaning: ''
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.Staging.stage.INSS, Stage 2a
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '23004777'
    comments:
    - ''
  INSS, Stage 2b:
    text: INSS, Stage 2b
    description: ''
    meaning: ''
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.Staging.stage.INSS, Stage 2b
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '23004777'
    comments:
    - ''
  INSS, Stage 3:
    text: INSS, Stage 3
    description: ''
    meaning: ''
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.Staging.stage.INSS, Stage 3
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '23004777'
    comments:
    - ''
  INSS, Stage 4:
    text: INSS, Stage 4
    description: ''
    meaning: ''
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.Staging.stage.INSS, Stage 4
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '23004777'
    comments:
    - ''
  INSS, Stage 4s:
    text: INSS, Stage 4s
    description: ''
    meaning: ''
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.Staging.stage.INSS, Stage 4s
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '23004777'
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
          entity: pcdc.Staging.stage.Unknown
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '23004888'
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
          entity: pcdc.Staging.stage.Not Reported
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '23004999'
    comments:
    - ''

```
</details>
