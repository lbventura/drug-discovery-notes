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

## Related Works

Denoising Diffusion Probabilistic Models (DDPMs) learn a reverse process to transform noise into data samples, while score-based models formulate generation via reverse-time stochastic differential equations (SDEs) or their probability-flow ODE counterparts.

Flow matching directly regresses the velocity field along a prescribed probability path to train continuous normalizing flows. Stochastic intepolant theory then offers a unified perspective of diffusion and flow models.

One important subfield of AI-driven structure-based drug design (SBDD) is pocket-conditional, structure-aware ligand design. Models like DiffSBDDD and TargetDiff have demonstrated that SE(3)-equivariant diffusion models can generate ligands directly within protein prockets.

Practical lead optimization requires flexible navigation between the de novo and fragment-based strategies, as fragment growing or scaffold hopping under interaction constraints. Most current frameworks do not address this adequately. Furthermore, most models do not incorporate the geometric constraints imposed by protein pockets.

Expecting universal generalization without adaptation is unrealistic; instead, models should function as dynamic companions that continuously refine their understanding of project-specific SARs through sustained interaction with incoming data. 

Techniques as multi-objective guidance via inference-time importance samplign can steer generation towards pre-specified desired properties. Larger distribution mismatches or activity cliffs can be addressed through direct preference alignment when suitable data is available.

### Molecule generation

Symmetry-aware models demonstrated that enforcing E(3) symmetries and conditioning signals can substantially improve the validity and controllability of generated 3D structures.

### Fragment-based drug discovery

Motivates models that start from fragments and perform growth, linking or merging under pocket constraints.

### Binding affinity prediction

Estimating the change in free energy upon binding $\Delta G_{\text{bind}}$ accurately remains a cornerstone of structure-enabled small-molecule discovery. Binding affinity is relevant for all stages of drug discovery:

- hit identification, where the goal is to find tight and selective binders,
- hit-to-lead and lead optimization, where potency must be balanced with absorption, distribution, metabolism, excretion, safety, toxicity and efficacy,


## Questions

- What is the Murcko scaffold?
- What is a tautomeric state?
- What is a GNINA score?
- What is topological polar surface area (TPSA)?
- Is there no overfitting of the project data in FLOWR.ROOT (LoRA) if the distributions appear very similar (Sup Fig. 8)?
- Why are $\text{NH}_2$ groups favored in a solvent exposed domain?
- Was the binder in panel e (Sup Fig. 11) generated via the FLOWR.ROOT model with water molecules in the environment?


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

TPSA estimates the area associated with a molecule's polar atoms, in squared Å. RDKit calculates it from the 2D bonding pattern by adding a contribution for each polar atom according to its chemical environment. Supplementary Fig. 5 uses TPSA to compare ligand polarity across datasets. [Ertl et al., fragment-based polar surface area](https://pubmed.ncbi.nlm.nih.gov/11020286/).

For example, ethanol ($\mathrm{CH_3CH_2OH}$) has one hydroxyl group and a TPSA of about 20 squared Å. Ethylene glycol ($\mathrm{HOCH_2CH_2OH}$) has two hydroxyl groups in similar environments, so their contributions add to about 40 squared Å.

### LoRA overfitting in Supplementary Fig. 8

Overfitting can occur during LoRA finetuning. LoRA freezes the original weights, but its trainable low-rank updates can still learn patterns peculiar to a small project dataset, such as a chance association between a substituent and measured potency that disappears in new compounds.

It is not clear whether LoRA caused the Project-1 ligand generator to overfit. Supplementary Fig. 8 shows that its outputs resemble the project compounds in potency and chemical properties. To determine this, one would need to know how often generated ligands duplicate or closely resemble individual training compounds.

For potency prediction, there is direct evidence of generalization within Project-1. On 100 randomly held-out complexes, finetuning improved $R^2$ from $-1.58$ to $0.73$. The predictor therefore learned something that transferred to unseen project compounds.

### Aliphatic rings

Also known as an alicyclic ring is a closed ring which is not aromatic; since their carbons are mostly $sp^3$-hybridized, these are usually non-planar.

## Follow-ups

1. Review LoRA overfitting in Project-1. Does the paper compare generated ligands with their nearest training compounds to check for memorization beyond the distribution overlap in Supplementary Fig. 8?
2. Revisit amino substitution in Hsp90 (Supplementary Fig. 11b–c). What is the influence of amino groups ($-\mathrm{NH_2}$) in the binder's affinity?
3. How was the binder in Fig. 11 (panel e) generated? Were explicit water molecules ($\mathrm{H_2O}$) introduced?
