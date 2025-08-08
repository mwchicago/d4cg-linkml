# Enum: OriginalAgentEnum 



URI: [OriginalAgentEnum](OriginalAgentEnum.md)

## Permissible Values

| Value | Meaning | Description |
| --- | --- | --- |
| Bendamustine | ncit:C73261 | A bifunctional mechlorethamine derivative with alkylating and antimetabolite ... |
| Bleomycin | ncit:C313 | A mixture of glycopeptide antineoplastic antibiotics isolated from the bacter... |
| Brentuximab Vedotin | ncit:C66944 | An antibody-drug conjugate (ADC) directed against the tumor necrosis factor (... |
| Busulfan | ncit:C321 | A synthetic derivative of dimethane-sulfonate with antineoplastic and cytotox... |
| Carboplatin | ncit:C1282 | A second-generation platinum compound with a broad spectrum of antineoplastic... |
| Carmustine | ncit:C349 | An antineoplastic nitrosourea |
| Cisplatin | ncit:C376 | An alkylating-like inorganic platinum agent (cis-diamminedichloroplatinum) wi... |
| Cyclophosphamide | ncit:C405 | A synthetic alkylating agent chemically related to the nitrogen mustards with... |
| Cytarabine | ncit:C408 | An antimetabolite analogue of cytidine with a modified sugar moiety (arabinos... |
| Dacarbazine | ncit:C411 | A triazene derivative with antineoplastic activity |
| Dexamethasone | ncit:C422 | A synthetic adrenal corticosteroid with potent anti-inflammatory properties |
| Doxorubicin | ncit:C456 | An anthracycline antibiotic with antineoplastic activity |
| Etoposide | ncit:C491 | A semisynthetic derivative of podophyllotoxin, a substance extracted from the... |
| Etoposide Phosphate | ncit:C1093 | A phosphate salt of a semisynthetic derivative of podophyllotoxin |
| Fludarabine | ncit:C1094 | A fluorinated nucleotide antimetabolite analog of the antiviral agent vidarab... |
| Gemcitabine | ncit:C66876 | A broad-spectrum antimetabolite and deoxycytidine analogue with antineoplasti... |
| Ifosfamide | ncit:C564 | A synthetic analogue of the nitrogen mustard cyclophosphamide with antineopla... |
| Melphalan | ncit:C633 | A phenylalanine derivative of nitrogen mustard with antineoplastic activity |
| Methotrexate | ncit:C642 | An antimetabolite and antifolate agent with antineoplastic and immunosuppress... |
| Nitrogen Mustard | ncit:C62056 | A synthetic agent related to sulphur mustard with antineoplastic and immunosu... |
| Nivolumab | ncit:C68814 | A fully human immunoglobulin (Ig) G4 monoclonal antibody directed against the... |
| Pembrolizumab | ncit:C106432 | A humanized monoclonal immunoglobulin (Ig) G4 antibody directed against human... |
| Prednisone | ncit:C770 | A synthetic glucocorticoid with anti-inflammatory and immunomodulating proper... |
| Procarbazine | ncit:C62072 | A methylhydrazine derivative with antineoplastic and mutagenic activities |
| Thiotepa | ncit:C875 | A polyfunctional, organophosphorus alkylating agent and a stable derivative o... |
| Vinblastine | ncit:C930 | A natural alkaloid isolated from the plant Vinca rosea Linn |
| Vincristine | ncit:C933 | A natural alkaloid isolated from the plant Vinca rosea Linn |
| Vinorelbine | ncit:C1275 | A semisynthetic vinca alkaloid |
| Other | ncit:C17649 | Different than the one(s) previously specified or mentioned |




## Slots

| Name | Description |
| ---  | --- |
| [original_agent](original_agent.md) |  |






## Identifier and Mapping Information







### Schema Source


* from schema: https://example.org/pcdc/schema






## LinkML Source

<details>
```yaml
name: OriginalAgentEnum
from_schema: https://example.org/pcdc/schema
rank: 1000
permissible_values:
  Bendamustine:
    text: Bendamustine
    description: A bifunctional mechlorethamine derivative with alkylating and antimetabolite
      activities. Although the exact mechanism of action of bendamustine is unknown,
      this agent appears to alkylate and crosslink macromolecules, resulting in DNA,
      RNA and protein synthesis inhibition, and eventually the induction of apoptosis.
    meaning: ncit:C73261
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.ProtocolTreatmentModifications.original_agent.Bendamustine
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '28010777'
    comments:
    - ''
  Bleomycin:
    text: Bleomycin
    description: A mixture of glycopeptide antineoplastic antibiotics isolated from
      the bacterium Streptomyces verticillus. Bleomycin forms complexes with iron
      that reduce molecular oxygen to superoxide and hydroxyl radicals which cause
      single- and double-stranded breaks in DNA; these reactive oxygen species also
      induce lipid peroxidation, carbohydrate oxidation, and alterations in prostaglandin
      synthesis and degradation.
    meaning: ncit:C313
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.ProtocolTreatmentModifications.original_agent.Bleomycin
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '28010777'
    comments:
    - ''
  Brentuximab Vedotin:
    text: Brentuximab Vedotin
    description: An antibody-drug conjugate (ADC) directed against the tumor necrosis
      factor (TNF) receptor CD30 with potential antineoplastic activity. Brentuximab
      vedotin is generated by conjugating the chimeric anti-CD30 monoclonal antibody
      SGN-30 to the cytotoxic agent monomethyl auristatin E (MMAE) via a valine-citrulline
      peptide linker. Upon administration and internalization by CD30-positive tumor
      cells, brentuximab vedotin undergoes enzymatic cleavage, releasing MMAE into
      the cytosol; MMAE binds to tubulin and inhibits tubulin polymerization, which
      may result in G2/M phase arrest and tumor cell apoptosis. Transiently activated
      during lymphocyte activation, CD30 (tumor necrosis factor receptor superfamily,
      member 8;TNFRSF8) may be constitutively expressed in hematologic malignancies
      including Hodgkin lymphoma and some T-cell non-Hodgkin lymphomas. The linkage
      system in brentuximab vedotin is highly stable in plasma, resulting in cytotoxic
      specificity for CD30-positive cells.
    meaning: ncit:C66944
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.ProtocolTreatmentModifications.original_agent.Brentuximab Vedotin
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '28010777'
    comments:
    - ''
  Busulfan:
    text: Busulfan
    description: A synthetic derivative of dimethane-sulfonate with antineoplastic
      and cytotoxic properties. Although its mechanism of action is not fully understood,
      busulfan appears to act through the alkylation of DNA. Following systemic absorption
      of busulfan, carbonium ions are formed, resulting in DNA alkylation and DNA
      breaks and inhibition of DNA replication and RNA transcription. (NCI04)
    meaning: ncit:C321
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.ProtocolTreatmentModifications.original_agent.Busulfan
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '28010777'
    comments:
    - ''
  Carboplatin:
    text: Carboplatin
    description: A second-generation platinum compound with a broad spectrum of antineoplastic
      properties. Carboplatin contains a platinum atom complexed with two ammonia
      groups and a cyclobutane-dicarboxyl residue. This agent is activated intracellularly
      to form reactive platinum complexes that bind to nucleophilic groups such as
      GC-rich sites in DNA, thereby inducing intrastrand and interstrand DNA cross-links,
      as well as DNA-protein cross-links. These carboplatin-induced DNA and protein
      effects result in apoptosis and cell growth inhibition. This agent possesses
      tumoricidal activity similar to that of its parent compound, cisplatin, but
      is more stable and less toxic. (NCI04)
    meaning: ncit:C1282
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.ProtocolTreatmentModifications.original_agent.Carboplatin
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '28010777'
    comments:
    - ''
  Carmustine:
    text: Carmustine
    description: An antineoplastic nitrosourea. Carmustine alkylates and cross-links
      DNA during all phases of the cell cycle, resulting in disruption of DNA function,
      cell cycle arrest, and apoptosis. This agent also carbamoylates proteins, including
      DNA repair enzymes, resulting in an enhanced cytotoxic effect. Carmustine is
      highly lipophilic and crosses the blood-brain barrier readily. (NCI04)
    meaning: ncit:C349
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.ProtocolTreatmentModifications.original_agent.Carmustine
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '28010777'
    comments:
    - ''
  Cisplatin:
    text: Cisplatin
    description: An alkylating-like inorganic platinum agent (cis-diamminedichloroplatinum)
      with antineoplastic activity. Cisplatin forms highly reactive, charged, platinum
      complexes which bind to nucleophilic groups such as GC-rich sites in DNA inducing
      intrastrand and interstrand DNA cross-links, as well as DNA-protein cross-links.
      These cross-links result in apoptosis and cell growth inhibition.
    meaning: ncit:C376
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.ProtocolTreatmentModifications.original_agent.Cisplatin
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '28010777'
    comments:
    - ''
  Cyclophosphamide:
    text: Cyclophosphamide
    description: A synthetic alkylating agent chemically related to the nitrogen mustards
      with antineoplastic and immunosuppressive activities. In the liver, cyclophosphamide
      is converted to the active metabolites aldophosphamide and phosphoramide mustard,
      which bind to DNA, thereby inhibiting DNA replication and initiating cell death.
    meaning: ncit:C405
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.ProtocolTreatmentModifications.original_agent.Cyclophosphamide
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '28010777'
    comments:
    - ''
  Cytarabine:
    text: Cytarabine
    description: An antimetabolite analogue of cytidine with a modified sugar moiety
      (arabinose instead of ribose). Cytarabine is converted to the triphosphate form
      within the cell and then competes with cytidine for incorporation into DNA.
      Because the arabinose sugar sterically hinders the rotation of the molecule
      within DNA, DNA replication ceases, specifically during the S phase of the cell
      cycle. This agent also inhibits DNA polymerase, resulting in a decrease in DNA
      replication and repair. (NCI04)
    meaning: ncit:C408
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.ProtocolTreatmentModifications.original_agent.Cytarabine
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '28010777'
    comments:
    - ''
  Dacarbazine:
    text: Dacarbazine
    description: A triazene derivative with antineoplastic activity. Dacarbazine alkylates
      and cross-links DNA during all phases of the cell cycle, resulting in disruption
      of DNA function, cell cycle arrest, and apoptosis. (NCI04)
    meaning: ncit:C411
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.ProtocolTreatmentModifications.original_agent.Dacarbazine
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '28010777'
    comments:
    - ''
  Dexamethasone:
    text: Dexamethasone
    description: A synthetic adrenal corticosteroid with potent anti-inflammatory
      properties. In addition to binding to specific nuclear steroid receptors, dexamethasone
      also interferes with NF-kB activation and apoptotic pathways. This agent lacks
      the salt-retaining properties of other related adrenal hormones. (NCI04)
    meaning: ncit:C422
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.ProtocolTreatmentModifications.original_agent.Dexamethasone
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '28010777'
    comments:
    - ''
  Doxorubicin:
    text: Doxorubicin
    description: An anthracycline antibiotic with antineoplastic activity. Doxorubicin,
      isolated from the bacterium Streptomyces peucetius var. caesius, is the hydroxylated
      congener of daunorubicin. Doxorubicin intercalates between base pairs in the
      DNA helix, thereby preventing DNA replication and ultimately inhibiting protein
      synthesis. Additionally, doxorubicin inhibits topoisomerase II which results
      in an increased and stabilized cleavable enzyme-DNA linked complex during DNA
      replication and subsequently prevents the ligation of the nucleotide strand
      after double-strand breakage. Doxorubicin also forms oxygen free radicals resulting
      in cytotoxicity secondary to lipid peroxidation of cell membrane lipids; the
      formation of oxygen free radicals also contributes to the toxicity of the anthracycline
      antibiotics, namely the cardiac and cutaneous vascular effects.
    meaning: ncit:C456
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.ProtocolTreatmentModifications.original_agent.Doxorubicin
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '28010777'
    comments:
    - ''
  Etoposide:
    text: Etoposide
    description: A semisynthetic derivative of podophyllotoxin, a substance extracted
      from the mandrake root Podophyllum peltatum. Possessing potent antineoplastic
      properties, etoposide binds to and inhibits topoisomerase II and its function
      in ligating cleaved DNA molecules, resulting in the accumulation of single-
      or double-strand DNA breaks, the inhibition of DNA replication and transcription,
      and apoptotic cell death. Etoposide acts primarily in the G2 and S phases of
      the cell cycle. (NCI04)
    meaning: ncit:C491
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.ProtocolTreatmentModifications.original_agent.Etoposide
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '28010777'
    comments:
    - ''
  Etoposide Phosphate:
    text: Etoposide Phosphate
    description: A phosphate salt of a semisynthetic derivative of podophyllotoxin.
      Etoposide binds to the enzyme topoisomerase II, inducing double-strand DNA breaks,
      inhibiting DNA repair, and resulting in decreased DNA synthesis and tumor cell
      proliferation. Cells in the S and G2 phases of the cell cycle are most sensitive
      to this agent. (NCI04)
    meaning: ncit:C1093
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.ProtocolTreatmentModifications.original_agent.Etoposide Phosphate
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '28010777'
    comments:
    - ''
  Fludarabine:
    text: Fludarabine
    description: A fluorinated nucleotide antimetabolite analog of the antiviral agent
      vidarabine (ara-A) with antineoplastic activity. Administered parenterally as
      a phosphate salt, fludarabine phosphate is rapidly dephosphorylated to 2-fluoro-ara-A
      and then phosphorylated intracellularly by deoxycytidine kinase to the active
      triphosphate, 2-fluoro-ara-ATP. This metabolite may inhibit DNA polymerase alpha,
      ribonucleotide reductase and DNA primase, thereby interrupting DNA synthesis
      and inhibiting tumor cell growth. (NCI04)
    meaning: ncit:C1094
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.ProtocolTreatmentModifications.original_agent.Fludarabine
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '28010777'
    comments:
    - ''
  Gemcitabine:
    text: Gemcitabine
    description: A broad-spectrum antimetabolite and deoxycytidine analogue with antineoplastic
      activity. Upon administration, gemcitabine is converted into the active metabolites
      difluorodeoxycytidine diphosphate (dFdCDP) and difluorodeoxycytidine triphosphate
      (dFdCTP) by deoxycytidine kinase. dFdCTP competes with deoxycytidine triphosphate
      (dCTP) and is incorporated into DNA. This locks DNA polymerase thereby resulting
      in "masked termination" during DNA replication. On the other hand, dFdCDP inhibits
      ribonucleotide reductase, thereby decreasing the deoxynucleotide pool available
      for DNA synthesis. The reduction in the intracellular concentration of dCTP
      potentiates the incorporation of dFdCTP into DNA.
    meaning: ncit:C66876
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.ProtocolTreatmentModifications.original_agent.Gemcitabine
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '28010777'
    comments:
    - ''
  Ifosfamide:
    text: Ifosfamide
    description: A synthetic analogue of the nitrogen mustard cyclophosphamide with
      antineoplastic activity. Ifosfamide alkylates and forms DNA crosslinks, thereby
      preventing DNA strand separation and DNA replication. This agent is a prodrug
      that must be activated through hydroxylation by hepatic microsomal enzymes.
      (NCI04)
    meaning: ncit:C564
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.ProtocolTreatmentModifications.original_agent.Ifosfamide
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '28010777'
    comments:
    - ''
  Melphalan:
    text: Melphalan
    description: A phenylalanine derivative of nitrogen mustard with antineoplastic
      activity. Melphalan alkylates DNA at the N7 position of guanine and induces
      DNA inter-strand cross-linkages, resulting in the inhibition of DNA and RNA
      synthesis and cytotoxicity against both dividing and non-dividing tumor cells.
    meaning: ncit:C633
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.ProtocolTreatmentModifications.original_agent.Melphalan
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '28010777'
    comments:
    - ''
  Methotrexate:
    text: Methotrexate
    description: An antimetabolite and antifolate agent with antineoplastic and immunosuppressant
      activities. Methotrexate binds to and inhibits the enzyme dihydrofolate reductase,
      resulting in inhibition of purine nucleotide and thymidylate synthesis and,
      subsequently, inhibition of DNA and RNA syntheses. Methotrexate also exhibits
      potent immunosuppressant activity although the mechanism(s) of actions is unclear.
    meaning: ncit:C642
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.ProtocolTreatmentModifications.original_agent.Methotrexate
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '28010777'
    comments:
    - ''
  Nitrogen Mustard:
    text: Nitrogen Mustard
    description: A synthetic agent related to sulphur mustard with antineoplastic
      and immunosuppressive properties. Nitrogen mustard (a member of a family of
      chemotherapy agents including cyclophosphamide and chlorambucil) is an irritant
      and carcinogenic agent metabolized to a highly reactive ethylene immonium derivative;
      the ethylene immonium derivative alkylates DNA and inhibits DNA replication.
      This agent also exhibits lympholytic properties. (NCI04)
    meaning: ncit:C62056
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.ProtocolTreatmentModifications.original_agent.Nitrogen Mustard
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '28010777'
    comments:
    - ''
  Nivolumab:
    text: Nivolumab
    description: A fully human immunoglobulin (Ig) G4 monoclonal antibody directed
      against the negative immunoregulatory human cell surface receptor programmed
      death-1 (PD-1, PCD-1) with immune checkpoint inhibitory and antineoplastic activities.
      Upon administration, nivolumab binds to and blocks the activation of PD-1, an
      immunoglobulin superfamily (IgSF) transmembrane protein, by its ligands programmed
      cell death ligand 1 (PD-L1), which is overexpressed on certain cancer cells,
      and programmed cell death ligand 2 (PD-L2), which is primarily expressed on
      antigen-presenting cells (APCs). This results in the activation of T-cells and
      cell-mediated immune responses against tumor cells. Activated PD-1 negatively
      regulates T-cell activation and plays a key role in tumor evasion from host
      immunity.
    meaning: ncit:C68814
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.ProtocolTreatmentModifications.original_agent.Nivolumab
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '28010777'
    comments:
    - ''
  Pembrolizumab:
    text: Pembrolizumab
    description: A humanized monoclonal immunoglobulin (Ig) G4 antibody directed against
      human cell surface receptor PD-1 (programmed death-1 or programmed cell death-1)
      with potential immune checkpoint inhibitory and antineoplastic activities. Upon
      administration, pembrolizumab binds to PD-1, an inhibitory signaling receptor
      expressed on the surface of activated T cells, and blocks the binding to and
      activation of PD-1 by its ligands, which results in the activation of T-cell-mediated
      immune responses against tumor cells. The ligands for PD-1 include programmed
      cell death ligand 1 (PD-L1), overexpressed on certain cancer cells, and programmed
      cell death ligand 2 (PD-L2), which is primarily expressed on APCs. Activated
      PD-1 negatively regulates T-cell activation and plays a key role in in tumor
      evasion from host immunity.
    meaning: ncit:C106432
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.ProtocolTreatmentModifications.original_agent.Pembrolizumab
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '28010777'
    comments:
    - ''
  Prednisone:
    text: Prednisone
    description: A synthetic glucocorticoid with anti-inflammatory and immunomodulating
      properties. After cell surface receptor attachment and cell entry, prednisone
      enters the nucleus where it binds to and activates specific nuclear receptors,
      resulting in an altered gene expression and inhibition of proinflammatory cytokine
      production. This agent also decreases the number of circulating lymphocytes,
      induces cell differentiation, and stimulates apoptosis in sensitive tumor cell
      populations.
    meaning: ncit:C770
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.ProtocolTreatmentModifications.original_agent.Prednisone
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '28010777'
    comments:
    - ''
  Procarbazine:
    text: Procarbazine
    description: A methylhydrazine derivative with antineoplastic and mutagenic activities.
      Although the exact mode of cytotoxicity has not been elucidated, procarbazine,
      after metabolic activation, appears to inhibit the trans-methylation of methionine
      into transfer RNA (t-RNA), thereby preventing protein synthesis and consequently
      DNA and RNA synthesis. This agent may also undergo auto-oxidation, resulting
      in the formation of cytotoxic free radicals which damage DNA through an alkylation
      reaction.
    meaning: ncit:C62072
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.ProtocolTreatmentModifications.original_agent.Procarbazine
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '28010777'
    comments:
    - ''
  Thiotepa:
    text: Thiotepa
    description: A polyfunctional, organophosphorus alkylating agent and a stable
      derivative of N,N',N''-triethylenephosphoramide (TEPA), with antineoplastic
      activity. Upon administration, thiotepa is converted into highly reactive ethylenimine
      groups, which covalently bind to nucleophilic groups in DNA and demonstrate
      a preference for the N7 position of guanine bases. This induces crosslinking
      of alkylated guanine bases in double-stranded DNA, interferes with both DNA
      replication and cell division, and results in both the induction of apoptosis
      and the inhibition of cell growth.
    meaning: ncit:C875
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.ProtocolTreatmentModifications.original_agent.Thiotepa
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '28010777'
    comments:
    - ''
  Vinblastine:
    text: Vinblastine
    description: A natural alkaloid isolated from the plant Vinca rosea Linn. Vinblastine
      binds to tubulin and inhibits microtubule formation, resulting in disruption
      of mitotic spindle assembly and arrest of tumor cells in the M phase of the
      cell cycle. This agent may also interfere with amino acid, cyclic AMP, and glutathione
      metabolism; calmodulin-dependent Ca++ -transport ATPase activity; cellular respiration;
      and nucleic acid and lipid biosynthesis. (NCI04)
    meaning: ncit:C930
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.ProtocolTreatmentModifications.original_agent.Vinblastine
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '28010777'
    comments:
    - ''
  Vincristine:
    text: Vincristine
    description: A natural alkaloid isolated from the plant Vinca rosea Linn. Vincristine
      binds irreversibly to microtubules and spindle proteins in S phase of the cell
      cycle and interferes with the formation of the mitotic spindle, thereby arresting
      tumor cells in metaphase. This agent also depolymerizes microtubules and may
      also interfere with amino acid, cyclic AMP, and glutathione metabolism; calmodulin-dependent
      Ca++ -transport ATPase activity; cellular respiration; and nucleic acid and
      lipid biosynthesis. (NCI04)
    meaning: ncit:C933
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.ProtocolTreatmentModifications.original_agent.Vincristine
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '28010777'
    comments:
    - ''
  Vinorelbine:
    text: Vinorelbine
    description: A semisynthetic vinca alkaloid. Vinorelbine binds to tubulin and
      prevents formation of the mitotic spindle, resulting in the arrest of tumor
      cell growth in metaphase. This agent may also interfere with amino acid, cyclic
      AMP. and glutathione metabolism; calmodulin-dependent Ca++ -transport ATPase
      activity; cellular respiration; and nucleic acid and lipid biosynthesis.
    meaning: ncit:C1275
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.ProtocolTreatmentModifications.original_agent.Vinorelbine
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '28010777'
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
          entity: pcdc.ProtocolTreatmentModifications.original_agent.Other
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '28010888'
    comments:
    - ''

```
</details>
