\# HBB E6V Protein Mutation Analysis



\## Project Overview



This project investigates the structural differences between wild-type human haemoglobin subunit beta (HBB) and the E6V mutant associated with sickle cell disease.



The analysis focuses on how a single amino acid substitution changes the chemical properties and predicted local structural environment of the protein.



\*\*Mutation:\*\* Glutamic acid (GLU) → Valine (VAL)

\*\*Mature-chain position:\*\* 6

\*\*Precursor sequence position:\*\* 7

\*\*Protein:\*\* Human haemoglobin subunit beta (HBB)

\*\*UniProt accession:\*\* P68871



\## Research Objective



To compare wild-type and E6V-mutant HBB protein structures using computational protein modelling, molecular visualization and Python-based structural analysis.



\## Tools and Technologies



\- \*\*ColabFold / AlphaFold2:\*\* Protein structure prediction.

\- \*\*Mol\\\* Viewer:\*\* 3D structure visualization and comparison.

\- \*\*Python:\*\* Structural analysis and data processing.

\- \*\*Biopython:\*\* Protein structure analysis.

\- \*\*NumPy:\*\* Numerical calculations.

\- \*\*Matplotlib:\*\* Data visualization.

\- \*\*Google Colab:\*\* Cloud-based computational environment.



\## Methodology



1\. Retrieved the human HBB protein sequence from UniProt.

2\. Created the E6V mutant sequence by replacing glutamic acid with valine.

3\. Predicted wild-type and mutant protein structures using ColabFold.

4\. Visualized and superimposed both structures using Mol\\\*.

5\. Compared their sequences and calculated structural alignment RMSD.

6\. Investigated local backbone differences around the mutation.

7\. Analysed side-chain properties, solvent accessibility, residue contacts and side-chain orientation.

8\. Examined local prediction confidence using pLDDT values.



\## Key Results



| Analysis | Result |

|---|---|

| Sequence difference | E7 → V7 |

| Aligned Cα atoms | 147 |

| Global Cα RMSD | 0.0701 Å |

| Wild-type GLU SASA | 129.238 Å² |

| Mutant VAL SASA | 113.116 Å² |

| Wild-type GLU RSA | 57.95% |

| Mutant VAL RSA | 65.01% |

| Wild-type residue 7 pLDDT | 97.25 |

| Mutant residue 7 pLDDT | 96.88 |



The mutation replaces a negatively charged, hydrophilic glutamic acid residue with a nonpolar, hydrophobic valine residue.



Although the predicted monomer structures showed a low global RMSD, differences were observed in side-chain chemistry, orientation and solvent accessibility.



\## Important Limitations



This project uses computationally predicted protein structures rather than experimentally determined structures.



The analysis focuses on individual HBB protein chains. It does not model haemoglobin tetramer formation, intermolecular polymerization or the oxygen-dependent conditions involved in sickle haemoglobin aggregation.



Therefore, these results do not independently demonstrate the complete molecular mechanism of sickle cell disease.



pLDDT represents prediction confidence, not experimental accuracy or protein stability.



\## Conclusion



This project demonstrates how a single amino acid substitution can alter the chemical properties and predicted local environment of a protein.



By combining protein structure prediction, molecular visualization and Python-based analysis, the project explores the structural consequences of the HBB E6V mutation while recognizing the limitations of monomer-based computational modelling.



\## References



\- Cock, P. J. A., et al. (2009). Biopython: Freely available Python tools for computational molecular biology and bioinformatics. \*Bioinformatics, 25\*(11), 1422–1423.

\- Jumper, J., et al. (2021). Highly accurate protein structure prediction with AlphaFold. \*Nature, 596\*, 583–589.

\- Mirdita, M., et al. (2022). ColabFold: Making protein folding accessible to all. \*Nature Methods, 19\*, 679–682.

\- Sehnal, D., et al. (2021). Mol\\\*: Towards a common library and tools for web molecular graphics. \*Nucleic Acids Research, 49\*(W1), W431–W437.

\- Shrake, A., \& Rupley, J. A. (1973). Environment and exposure to solvent of protein atoms. \*Journal of Molecular Biology, 79\*(2), 351–371.

\- Tien, M. Z., et al. (2013). Maximum allowed solvent accessibilities of residues in proteins. \*PLOS ONE, 8\*(11), e80635.

\- UniProt Consortium. UniProtKB: Human haemoglobin subunit beta (P68871).



\---



\*\*Author:\*\* Aysha Nizamudeen

\*\*Project Area:\*\* Bioinformatics | Structural Biology | Medical Laboratory Technology

