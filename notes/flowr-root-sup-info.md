# FLOWR.ROOT Supplementary Information

## Datasets

### Data heterogeneity and quality control

The pipeline implements the following quality control measures (on the heterogeneous multi-fidelity data):

1. SAIR complexes are filtered using several criteria (PoseBusters validity, Vina scores, Boltz-1x confidence),
2. BindingNet complexes are stratified by confidence, with only the highest-confidence treated as higher-fidelity data,
3. The progressive training paradigm ensures that Stage 2 finetuning on curated experimental data (SPINDR, HiQBind) overcomes residual noise from lower-fidelity Stage 1 sources.

### Dataset Statistics

After filtering the data and removing systems that classify the ligands as either ions, artifacts or not definable, Schrodinger's LigPrep and PrepWizard are used to prepare the ligands and protein-ligand complex. Successfully prepared systems are converted into an internal pocket-ligand representation encapsulated as `PocketComplex` instances.

Pockets are retrieved by cutting around reference ligands with a cutoff of 7A and, if necessary, trim the pocket to the max size of 800 atoms. Every `PocketComplex` instance is annotated with comprehensive metadata as:

- affinity values (when available),
- GNINA scores,
- interaction fingerprints,
- selected RDKit features (as molecular weight, logP (lipophilicity), topological polar surface area (TPSA), number of hydrogen acceptors and donors, number of rotatable bonds, number of aliphatic rings, ...),
- distribution statistics (atom, charge, bond type, bond angles/lengths, dihedral angle distributions)

## Additional results

### Domain Adaptation via Finetuning: Project-1

Following finetuning, one observes substantial adaptation to the structure-activity relationship (SAR) characteristics of the in-house distribution across predicted potency as well as a broad range of chemical properties. Even though the model performs substantially worse when comparing chemical feature distributions, it still displays high structural fidelity (as represented by the high PoseBusters score and slightly higher mean strain energy).

## Case studies

### Hsp90: Heat shock protein 90

Unlike the cases in the main text, the dynamic range of predicted affinities is considerably smaller, following the narrow - water-filled - pocket.

In test1, the model tried to explore interactions in a lipophilic subpocket of Hsp90 by replacing a terminal phenyl ring with a pyridyl, to realize that the latter is less likely to be stabilized in the lipophilic environment. It also replaced the pyrimidine ring with a quinazoline to reduce the ligand's DOF, leading to less penalizing changes in the entropy upon binding.

![alt text](assets/flowr-root-sup-fig-11b-quinazoline-phenyl.png)

It also tried to explore substitutions on the pyrimidine/quinazoline rings to further grow the ligand. Since this is a solvent-exposed domain, $\text{NH}_2$ groups are favored and lead to better interaction patterns.

## Questions

- What is the Murcko scaffold?
- What is a tautomeric state?
- What is a GNINA score?
- What is topological polar surface area (TPSA)?
- Is there no overfitting of the project data in FLOWR.ROOT (LoRA) if the distributions appear very similar (Sup Fig 8.)?
- Why are $\text{NH}_2$ groups favored in a solvent exposed domain?


## Relevant concepts

### Murcko scaffold

The Bemis–Murcko scaffold is the molecular core formed by the rings and the chains that connect them. To identify it, keep the rings, trace the bonds that join one ring to another, and remove the side chains.

For example, in $\mathrm{CH_3{-}C_6H_4{-}CH_2{-}C_6H_5}$, the terminal methyl group ($-\mathrm{CH_3}$) is a side chain. The methylene group ($-\mathrm{CH_2}-$) stays because it connects the two rings. The resulting scaffold is $\mathrm{C_6H_5{-}CH_2{-}C_6H_5}$.

### Tautomeric state

A common form of tautomerism occurs when a hydrogen atom changes position and a double bond shifts. The two forms have the same molecular formula and net charge, but they can present different hydrogen-bond donors and acceptors to the pocket. The supplement reports that LigPrep considered different tautomers when preparing the ligands. [IUPAC, keto–enol tautomerization](https://goldbook.iupac.org/terms/view/08181).

For example, acetone ($\mathrm{CH_3{-}C(=O){-}CH_3}$) and its enol ($\mathrm{CH_2{=}C(OH){-}CH_3}$) both have formula $\mathrm{C_3H_6O}$. In the enol, a hydrogen has moved from carbon to oxygen. The resulting $\mathrm{O{-}H}$ group can donate a hydrogen bond to the protein.

### GNINA score

GNINA evaluates a ligand's 3D pose in a protein pocket. Its CNNscore ranges from 0 to 1 and estimates how likely the pose is to resemble an experimentally observed binding pose. GNINA also reports CNNaffinity, a separate prediction of binding strength. The supplement lists “GNINA scores” as metadata without naming the output field. [GNINA 1.0, scoring functions](https://link.springer.com/article/10.1186/s13321-021-00522-2).

For example, if two poses of the same ligand receive CNNscores of 0.8 and 0.3, GNINA ranks the first pose as more plausible. To compare predicted binding strengths, the relevant output would be CNNaffinity.

### Topological polar surface area (TPSA)

TPSA estimates the area associated with a molecule's polar atoms, in Å². RDKit calculates it from the 2D bonding pattern by adding a contribution for each polar atom according to its chemical environment. Supplementary Fig. 5 uses TPSA to compare ligand polarity across datasets. [Ertl et al., fragment-based polar surface area](https://pubmed.ncbi.nlm.nih.gov/11020286/).

For example, ethanol ($\mathrm{CH_3CH_2OH}$) has one hydroxyl group and a TPSA of about 20 Å². Ethylene glycol ($\mathrm{HOCH_2CH_2OH}$) has two hydroxyl groups in similar environments, so their contributions add to about 40 Å².

### LoRA overfitting in Supplementary Fig. 8

The overlap shows that finetuning brought the generated ligands closer to Project-1 chemistry. Both learning the project’s chemistry and copying training compounds could produce similar curves. Panel a compares predicted $pIC_{50}$ values for generated ligands with experimental values for the test compounds. Even if the two distributions matched exactly, a model could still assign the highest potency to the wrong compounds. [Supplementary Fig. 8, p. 16](../annotated/2026-cremer-flowr-roots-sup-mat-an.pdf#page=16).

Two checks address different aspects of overfitting. To test potency prediction, compare predictions with measurements for the same held-out compounds, preferably from a later project stage or a different chemical series. To test whether the generator copies training examples, compare each generated structure with its closest training ligand and count exact matches and close analogues. [LoRA overfitting and validation](flowr-root.md#lora-overfitting-and-validation).

### Solvent-exposed amino groups in Hsp90

An amino group ($-\mathrm{NH_2}$) can donate a hydrogen bond to water ($\mathrm{H_2O}$). At the solvent-facing edge of the Hsp90 pocket, it can remain hydrated when the ligand binds. If buried, it may lose favorable contacts with water and would need a suitably placed protein or water atom to replace them. The benefit therefore depends on which contacts change between the free and bound ligand. [Molecular interactions and solvation](https://pmc.ncbi.nlm.nih.gov/articles/PMC2905122/).

For example, Supplementary Fig. 11b shows a dashed hydrogen bond between a ligand amino group and an oxygen of Asp93. This illustrates how the group can also contact the protein directly. The authors describe amino substitution as favorable in this series, but the two ligands differ at several positions, so the figure alone cannot quantify the amino group’s contribution to affinity. [Supplementary Fig. 11, pp. 18–19](../annotated/2026-cremer-flowr-roots-sup-mat-an.pdf#page=19).

### Aliphatic rings

Also known as an alicyclic ring is a closed ring which is not aromatic; since their carbons are mostly $sp^3$-hybridized, these are usually non-planar.
