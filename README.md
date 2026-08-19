# In Silico Drug Repurposing for Non-Small Cell Lung Cancer (NSCLC) via Cell Cycle Network Analysis

**Author:** George Karaklis  
**Academic Standing:** 87% Final Grade in HarvardX Principles of Biochemistry | C2 English Proficiency (LRN)  
**Methodology:** Transcriptomic Data Mining (NCBI GEO: GSE116959), Functional Interaction Mapping (STRING-db), and Targeted Therapeutics Identification (DGIdb) [GSE116959].

## Abstract
This independent research project leverages advanced transcriptomic pipelines to identify novel therapeutic vectors for Non-Small Cell Lung Cancer (NSCLC). By executing differential gene expression analysis on human patient profiles, we map key mitotic regulators to uncover high-affinity targets for non-canonical small-molecule inhibitors.

## Methodology & Pipeline
1. **Data Acquisition:** Raw RNA-seq profiles from dataset GSE116959 (NCBI Gene Expression Omnibus) were cross-examined, comparing squamous cell carcinoma tissues against normal lung parenchyma [GSE116959].
2. **Differential Expression:** Deployed GEO2R algorithms with a stringency filter of `adj.P.Val < 0.05` to isolate significantly upregulated transcript structures.
3. **Interactome Mapping:** Top-tier overexpressed sequences were exported into STRING-db (*Homo sapiens*) to construct a strict Protein-Protein Interaction (PPI) network with high confidence scores.

## Results: Hub Gene Discovery
The network topological analysis revealed a highly interconnected module comprising five major hub genes driving uncontrolled tumor proliferation:
*   **CDK1** (Cyclin-Dependent Kinase 1)
*   **CCNA2** (Cyclin A2)
*   **CDC20** (Cell Division Cycle 20)
*   **BUB1B** (BUB1 Mitotic Checkpoint Serine/Threonine Kinase B)
*   **TOP2A** (DNA Topoisomerase II Alpha)

Functional enrichment profiles confirmed that these proteins converge exclusively on the **Cell Cycle Pathway**, specifically regulating the G2/M transition state.

## Proposed Drug Repurposing
By cross-referencing this lethal hub network with the Drug-Gene Interaction Database (DGIdb), this study proposes the therapeutic repurposing of **Palbociclib**—a potent, FDA-approved CDK inhibitor traditionally utilized in breast cancer treatments—as a highly selective, targeted intervention mechanism to induce cell cycle arrest and disrupt the proliferative architecture of NSCLC.
