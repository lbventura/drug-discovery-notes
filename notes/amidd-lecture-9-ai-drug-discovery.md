# AIMDD Lecture 9: AI in drug discovery

## TabPFN lead to a paradigm shift

- Until TabPFN, one investigated which models could have generated this data and use it for prediction,
- Since, one generates a large number of causal models to generate synthesized data and then train ML models for prediction,

## Limiting factor in Drug Discovery

![alt text](assets/drug-discovery-bottleneck.png)

This system's constraint is failure in Phase 2 trials, often due to the lack of efficacy.

## AI's clinical impact: emerging signals but evidence and attribution remain limited

![alt text](assets/ai-clinical-impact.png)

## Challenges and opportunities of applying ML/AI to chemical data

1. Huge chemical space,
2. Test-set performance can overstate future performance, particularly under distribution shift,
3. Model trained for different properties cover different chemical spaces,
4. Artefacts and bias exist due to causal structures. For example, why does the presence of sugar rings predicts bitterness of compounds? 

## Protein-ligand cofolding

Performance has improved rapidly but robust translation into drug-discovery decisions remains limited.

## Missing physics of co-folding

The underlying issue is that deep learning models for co-folding does not always learn the physics of protein-ligand interactions.

The experiment investigates whether deep learning models have learned:

- why a ligand binds to a particular protein pocket or,
- learned to reproduce binding patterns previously observed in their training data.

The binding pocket is modified to make the original protein–ligand interactions physically unfavorable and observe whether the models adapt their predictions accordingly.

The figure represents the interaction between the Cyclin-dependent kinase 2 (CDK2) protein and the Adenosine triphosphate ($\mathrm{C_{10}H_{16}N_5O_{13}P_3}$) ligand, see also [PDB 1B38](https://www.rcsb.org/structure/1B38).

| Color | Meaning |
|---|---|
| Cyan | Predicted amino acid residues forming the binding pocket |
| Green | Predicted ligand pose |
| Grey | Experimentally determined ligand pose in the original, unmodified protein |
| Red | Oxygen atoms |
| Blue | Nitrogen atoms |
| Orange | Phosphorus atoms |


#### 1. Wild type

Each model is provided with the original protein sequence and ATP.

All four models reproduce the general binding mode relatively well, with AlphaFold3 achieving an RMSD of only 0.2 Å. This particular protein–ligand complex was however present in the training data.

There are therefore two possible explanations for this success:

1. The model has learned the physical interactions that make ATP binding energetically favorable.
2. The model recognizes CDK2 and has learned where ATP is typically located in this protein.

The following experiments attempt to distinguish between these hypotheses.

#### 2. Binding site removal

The amino acids forming the binding pocket were replaced with glycine ($\mathrm{C_2H_5NO_2}$). Glycine has the simplest possible side chain, consisting of a single hydrogen atom.

This modification removes most of the original side-chain interactions responsible for stabilizing ATP; one example is that ATP contains negatively charged phosphate groups that interact with positively charged amino acid side chains. Replacing these residues with glycine removes those electrostatic attractions.

The expected physical behavior is that ATP binding should become considerably weaker, although some interactions with the protein backbone remain possible. However, the observed behavior is that all four models continue to predict approximately the original binding pose.

#### 3. Binding site packing

All 11 binding-site residues are now replaced with phenylalanine ($\mathrm{C_9H_{11}NO_2}$).

Phenylalanine has a bulky, hydrophobic side chain containing an aromatic ring ($-\mathrm{CH_2C_6H_5}$). This modification introduces two issues:

- The aromatic rings occupy space previously available to ATP.
- The hydrophobic environment becomes unfavorable for the negatively charged phosphate groups.

The expected physical behavior is that ATP should be displaced from the pocket because of steric repulsion and the loss of favorable interactions. However, the models are not able to fully displace ATP from the pocket; AlphaFold3 and Boltz-1 partially displace it whereas RoseTTAFold All-Atom and Chai-1 continue to place it entirely within the pocket.

The authors also identify physically unrealistic clashes between protein and ligand atoms in several predictions.

#### 4. Binding site inversion

The amino acids forming the pocket were replaced with amino acids possessing substantially different physicochemical properties.

This changes the geometry, charge distribution and hydrogen-bonding capabilities of the binding pocket.

For example, consider replacing a positively charged side chain with a negatively charged one near a phosphate group.

| Original interaction | Modified interaction |
|---|---|
| Positive side chain and negative phosphate | Negative side chain and negative phosphate |
| Electrostatic attraction | Electrostatic repulsion |
| Favorable contribution to binding | Unfavorable contribution to binding |

One expects that ATP should adopt a substantially different pose or dissociate from the pocket. One observes, however, that all four models retain a strong preference for the original binding site, despite the altered chemical environment.

[Masters et al. (2025), Figure 1 and accompanying discussion](https://www.nature.com/articles/s41467-025-63947-5#Fig1).

A model that has successfully learned the relevant physics of protein–ligand interactions should exhibit sensitivity to changes in the following quantities:

| Physical property | Expected learned behavior |
|---|---|
| Electrostatic interactions | Opposite charges attract and identical charges repel. |
| Steric repulsion | Atoms cannot approach arbitrarily close to one another. |
| Hydrogen bonding | Favorable interactions depend on donor–acceptor distances and orientations. |
| Hydrophobic interactions | Nonpolar ligand groups preferentially occupy suitable hydrophobic regions. |
| Solvation | Binding must compensate for favorable interactions lost with surrounding solvent. |

Ultimately, the probability of observing a particular molecular configuration at equilibrium is related to its energy through the Boltzmann distribution:

$$
p(x)\propto e^{-U(x)/(k_BT)}
$$

where $x$ represents the molecular configuration and $U(x)$ its potential energy. Introducing severe steric clashes or electrostatic repulsion substantially increases the energy of the original configuration. Its probability should consequently decrease.

A model that has learned these physical relationships should adapt its predictions when the underlying interactions change, even if it has never encountered that particular mutated protein.

### 5. Modelling issues

Consider a hypothetical training dataset containing thousands of kinase structures with ATP or ATP-like ligands occupying similar pockets.

A neural network can learn the following statistical association:

$$
\text{Kinase-like protein}+\text{ATP}
\longrightarrow
\text{ATP in the canonical binding pocket}
$$

This association is extremely effective for predicting naturally occurring structures.

However, when 11 amino acids in CDK2 are mutated, the overall protein sequence and three-dimensional fold remain highly recognizable. The model can therefore continue to predict the familiar binding geometry even though the local physical interactions responsible for binding have been destroyed.

Multiple-sequence alignments (MSAs) and structural templates may reinforce this behavior because the mutated protein can retrieve essentially the same evolutionary and structural information as the original protein.

[Masters et al. (2025), Figure 3 and Discussion](https://www.nature.com/articles/s41467-025-63947-5#Fig3).

## Wet-lab validation remains essential to test in-silico results

Adaptyv Nipah Binder Challenge: AI models were used to design proteins capable of binding to a target protein of the Nipah virus.

- The blue bars represent the percentage of computational designs for which protein production was experimentally confirmed.
- The purple bars represent the percentage of submitted designs for which binding to the target was experimentally confirmed.


## Proxy assays may not predict relevant observables

1. An organoid assay for drug-induced liver injury is associated with actual clinical liver injury, but the correlation can be - depending on the context and use-case - too weak to be useful,
2. Thermal-shift measurements of ligand-target pairs correlate only weakly with the enzymatic activity they are intended to approximate. 

A model cannot recover information that is absent from (or weakly related to) its endpoint.

## Conditionality presents fundamental challenges for biological data

Measured biological phenotypes at macroscopic, microscopic and molecular scales can change substantially with changes (but not limited) to the following factors:

- Genotype,
- Lifestyle,
- Metabolism,
- Microbiome,
- Cell type and, in case of culture, passage number,
- Experimental conditions,
- For diseases: disease subtype and stage,
- For treatments: dose and treatment duration,
- Time point,
- Variance across devices, assays, or even consumable batches,

As consequences:
1. The same perturbation can produce different outcomes depending on the biological system,
2. Labels as active/inactive, toxic/non-toxic, responder/non-responder are often arbitrary/ignore unrecorded conditions and can be misleading,

## Which models are useful

Accepting that models will necessary fail to capture all the dynamics, one should shift from model validation (e.g, (only) improving model performance) to process validation (e.g, improving drug discovery). The question each aims to answer is different:

1. Model validation: can the model predict a held-out dataset accurately?
2. Process validation: does using this model improve the actual drug-discovery decision?

## Downstream activities dictate desired assay performance: teratogenicity case study

![alt text](assets/teratogenicity-assay-performance.png)

Given the imbalanced cases of teratogens vs non-teratogens, an ideal screening assay needs to have extremely high specificity; otherwise predicted teratogens are actually non-teratogens, which is only found later in the development process. Negative predictions are more valuable than positive ones because of the high false-positive (predict teratogen but actually a non-teratogen) rate.

## Higher quality of phase I/II delivers largest savings

Increased success rates in phases I (safety, PK) and II (dose finding, efficacy, patient stratification) trials would lead to the largest development cost savings. Possibilities include:

1. Develop new mechanisms of action (MoA) and modalities for validated targets (degraders, molecular glues, macrocyclic peptides, ...),
2. Identify better targets by levering genetics and functional genomics,
3. Phenotypic drug discovery in disease-relevant models,
4. Combination modalities and therapies,
5. Improve physicochemical properties, ADME/PK/drug-drug interaction (DDI) predictions and PBPK modeling capabilities,
6. Prioritize trial sites and accelerate patient enrollment,

## Challenges and implications

| Challenge | Implications |
|---|---|
| Apply AI where data already exists, rather than where it matters | Start with clinically-relevant project driven questions. Far better an approximate answer to the right question than an exact answer to the wrong question. |
| Biological data are conditional and relevant data can be difficult to capture | Accept conditionality and make both the model and process robust with QC and curation |
| Proxy measurements lack predictive validity | Decision makers should be aware of their limitations. |
| Chemical space is enormous and models are almost always local | Perform rigorous prospective studies, quantify prediction uncertainty and continuously update the model with newly generated data. |
| Data is often extremely sparse, high-dimensional and biased | Be aware not to fool yourself. |
| Metrics are context-dependent and benchmarks do not reflect translational and clinical utility | Choose appropriate metrics and models for the context. Instead of focusing on SOTA improvement, ask how models help project teams and clinical outcomes. |
| Preclinical and clinical learnings are often disconnected | Perform rigorous QC and critical assessment of clinical data. The outcome - positive or negative - should be reported to inform decisions. |
| Model validation != process validation | AI models should be considered in the context of project need and downstream activities. Focus on using models to inform decisions given uncertainties and risks. |
| Data quantity and algorithm complexity is often mistaken for information | Prefer high-quality data and parsimonious models to more data/fancier models. |


## Notes

### Degraders

Protein degraders are molecules that direct a cell to break down a specific protein. A PROTAC, for example, binds the target at one end and an E3 ubiquitin ligase at the other. If the target is positioned correctly, a chain of ubiquitin molecules can be attached to it, marking it for degradation by the proteasome. 

### Proteasome

Large protein complex present inside cells which breaks down proteins into smaller peptides that can then be repurposed.

### Molecular glues

Molecular glues are small molecules that help two proteins bind to each other, some of which can act as degraders. For example, lenalidomide (C₁₃H₁₃N₃O₃) binds to cereblon and changes its surface so that it can recognize the proteins IKZF1 and IKZF3. [Krönke et al., 2014](https://doi.org/10.1126/science.1244851)

### Macrocyclic peptides

Macrocyclic peptides are chains of amino acids in which a covalent bond closes all or part of the chain into a large ring. The ring restricts movement and can hold several amino acid side chains in positions that allow them to contact a broad protein surface. This makes them useful for blocking interactions between proteins. [Cyclic peptide design](https://www.nature.com/articles/s41467-021-23609-8)

### Improved target identification through genetics and functional genomics

Human genetics is the study of how inherited differences in DNA affect traits such as disease risk. Functional genomics examines how changes in gene activity affect cells or tissues. Together, they help identify drug targets and determine whether increasing or decreasing their activity could be beneficial. For example, people with variants that reduce PCSK9 activity have a lower risk of coronary heart disease. This finding supported the development of PCSK9 inhibitors. [Human genetics and target validation](https://www.nature.com/articles/s41467-021-25731-z)

### Phenotypic drug discovery

A way of finding drugs by screening for a desired change in an observable trait, called a phenotype. For example, compounds could be tested for their ability to restore a regular beat in heart muscle cells derived from patients with an arrhythmia. The molecular target responsible for the effect can be identified afterwards. [Phenotypic screening and target identification](https://www.nature.com/articles/nchembio.2007.53)

### CYP induction

CYP induction is an increase in the amount of a cytochrome P450 enzyme produced by cells in response to a compound. For example, if more CYP3A4 is produced in the liver, a second drug metabolized by this enzyme may be broken down faster, reducing its plasma concentration. [CYP induction in liver cells](https://www.nature.com/articles/s41598-019-52174-w)

### Off-target binding and potency

Off-target binding occurs when a compound binds to a protein other than its intended target. Binding affinity describes how tightly the compound binds, whereas functional potency describes the concentration needed to change the protein’s activity by a given amount. [Binding and functional selectivity](https://www.nature.com/articles/s41589-022-01247-5)

