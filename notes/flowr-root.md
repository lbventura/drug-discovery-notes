# FLOWR.ROOT - A flow matching-based foundation model for join multi-purpose structure-aware 3D ligand generation and affinity prediction

See [here](https://arxiv.org/abs/2510.02578)

## Summary

SE(3)-equivariant flow-matching foundation model unifying pocket-aware 3D ligand generation with multi-endpoint binding affinity prediction ($pIC_{50}$, $pK_{i}$, $pK_{d}$, $pEC_{50}$) and pLDDT-based confidence estimation in a single backbone.

A single model supports:

1. de novo pocket-conditional generation, interaction- and pharmacophore-conditional sampling,
2. scaffold hopping and elaboration,
3. fragment growing or replacement (*),

enabled by a mixed isotrop-anisotropic prior placement strategy. (*): The last two enable individual atom replacement while retaining the remainder of the molecule.

Training proceeds in 3 stages:

1. large-scale pre-training on billions of ligand conformations and millions of mixed-fidelity protein-ligand complexes,
2. refinement on curated co-crystal data,
3. project-specific adaptation via parameter-efficient Low-Rank Adaptation (LoRA) finetuning.

Because structure and affinity are modelled together, it is possible to importance sample at inference time in single- and multi-objective design without external scoring functions.

## Introduction

Fragment-based approaches have challenges when combining pocket conditioning with flexible fragment elaboration and editing.

Binding affinity prediciton is a crucial part of understanding the viability of the proposed ligands, but both classical scoring functions (inaccurate, unphysical) and physics-based methods (too costly for modern generative campaigns) have drawbacks. Machine learning scoring functions can also have dataset bias and limited generalization.

Co-folding approaches (as Boltz-2) can have high accuracy on selected targets but:

1. require structure prediction per query,
2. can limit co-adaptation between pocket geomtry and affinity, due to decoupled training,

These limiations motivate learning conditional structure generation and affinity prediction in a protein pocket context together.

Training these models is constrained by the fact that high-quality protein-ligand complexes with reliable affinity annotations is much scarcer relative to ligand-only resources, which motivates multi-stage training strategies;

1. exploit large-scale lower-fidelity data to learn broad chemical and structural priors, using small molecule conformations from ZINC3D, PubChem3D, Enamine REAL, OMol25 and mixed-fidelity protein-ligand complexes with and without affinity labels from both computational (BindingNet, SAIR, KIBA-3D, Davis-3D, Kinodata-3D) and experimental sources (Plinder, BindingMOAD),
2. refine on curated experimental datasets to improve structural accuracy and affinity prediction, using SPINDR and HiQBind to teach the model about protein-ligand interactions and binding affinity. One could also use in-house data, if available.
3. bridge the gap between public and project-specific data through inference-time scaling via importance sampling guides generation toward desired properties (affinity, ADME/T, synthetic accessibility). 

This addresses a fundamental limitation that strong benchmark performance often does not guarantee generalization to unseen structure-activity landscapes, as real-world drug discovery requires understanding nuances across related moleculues within specific binding sites. This can only captured by dense bioactivity data which differs considerably from the sparse public datasets.

## Results

### Overview

The model is built on an SE(3)-equivariant flow matching backbone that learns a mixed continuous/discrete transport map, transforming a prior distribution (either noise or fragment anchors for coordinates) to the target ligand distribution within a given protein pocket.

Protein pockets are extracted using a 7 A cutoff radius along binding sites, balancing computation tractability with interaction coverage.

Fig. 1 (Model composition):

1. Pocket encoder (equivariant self-attention followed by a feed-forward network). This processes full-atom protein features, generating invariant and equivariant representations,
2. Ligand decoder (equivariant self-attention (model intra-ligand dependencies) followed by pocket cross-attention (integrate pocket context) and a feed-forward network),

The ligand decoder features 3 output heads serving complementary purposes:

1. Structure predicts atom coordinates and types, bond orders, partial charges and hybridization states,
2. Multi-affinity predicts $pIC_{50}$, $pK_{i}$, $pK_{d}$, $pEC_{50}$,
3. Confidence provides pLDDT-based uncertainty estimation for the generated structures.

Training the structure and affinity heads together enables the downstream modes used in this work; importance-sampling-based multi-objective optimization, multi-target selectivity from a single model, coherent LoRA domain adapation of structure and affinity and finally, affinity-guided fragment elaboration.

The model is trained using MSE loss for coordinates and categorical cross-entropy (CE) losses for atom types, charges, hybridization and bond types. There are further loss terms for bond length (penalizes deviations in predicted inter-atomic distances) and bond angles (an Huber loss over valid angle triples to preserve local molecular geometry) to restrict the geometry of the generated molecules.

Preparation steps involved:

- Schroedinger's LigPrep and PrepWizard,
- protonation state determination at physiological pH,
- protein preparation with side chain completion and constrained minimization,
- protein pocket extraction using a 7 Angstrom cutoff radius around reference ligands,

No evidence was found that jointly estimating structure and affinity significantly degrades the structural quality.

Although guidance (see details below) reduces synthesizability (SA) slightly, it leads to higher druglikeness together with a compactness of the chemical sample space.

### Domain adaptation via finetuning: in-house data

Pharmaceutical projects typically generate more bioactivity data than co-crystal structure. Assay data is leveraged through the OpenEye's docking tools.

Measured compounds were first matched to existing co-crystal ligands via maximum common substructure (MCS) alignment and assigned to protein structures with the highest MCS similarity.

Both Boltz-2 and FLOWR.ROOT fail to generalize to unseen bioactivity spaces, yielding negligible or negative correlations between predicted and experimental potencies; zero-shot generalization across arbitrary structure-activity landscapes is unrealistic given the inherent complexity of the structure-activity relationships.

FLOWR.ROOT enables adaptation to the underlying data distribution via Low-Rank Adaptation finetuning, with a configuration of 3.3M trainable parameters (9% of the total model weights).

Rather than expecting models to generalize universally from a single training phase, continuous refinement should be regarded as an integral component of the discovery process.

### Ligand selectivity: CK2a and CLK3

Kinase selectivity study; simultaneously maximize binding affinity for the on-target kinase CK2a while minimizing off-target activity against CLK3.

Because the ATP-binding sites (where most competitive inhibitors bind) are similar throughout the human kinome, it is challenging for small molecules to achieve potent inhibiation of a specific kinase while not affecting other structurally similar kinases.

Note that in Fig. 7a, the bulk of the data is below the identity, which implies that FLOWR.ROOT is able to penalize ligands in the CLK3 pocket while rewarding ligands in the CK2a pocket. This is also visible from Fig. 7b.

Two major protein-ligand interactions were explored by FLOWR.ROOT

1. the interaction with the kinases' hinge (see H115) in the figures. In both cases, the hydrogen bond between the generated ligand and L238 of CLK3 shows a suboptimal angular orientation. Conversely, the CK2a-selective binder displays a quasi-optimal hydrogen bond orientation with CK2a's H115 (with an angle of 114.2'). The equivalent angle for the CLK3-selective binder is 137.9'. The latter also displays a large H-N distance.
2. the interaction with H160, identified as a critical residue. On the CK2a-selective binder, FLOWR.ROOT orients the ligand's phenyl substituent to optimize a T-stack interaction. On the other hand, for the CLK3-selective binder, a similar substituent has a different orientation (e.g, it is rotated and thereby closer to the H160).

![alt text](assets/flowr-root-ligands.png)

To obtain selectivity between two similar kinases, FLOWR.ROOT exploited two previously identified elements of selectivity.

### Conditional ligand generation vs QM binding energy calculations: TYK2 kinase, ERa and BAEC1

The goal was to find a correlation between QM binding energies and the median of predicted binding affinities.

Although the worst and best binders share some common structure (for example, the central ring), the model is able to generalize the hinge-binding motif and the solvent-exposed residue of the ligand. The major differences in ligands are caused by the usage of specific interactions.

## Discussion

Integrating pocket-aware generation with multi-endpoint affinity prediction and efficient domain adaptation can address a central challenge in computation drug design: the gap between generating geometrically realistic ligands and reliably estimating their binding properties in the context of project-specific structure-activity. 

QM validation studies provide evidence that the model geneates chemically meaningful ligands which exploit key structural motifs systematically:

- hinge-binding interactions,
- hydrogen bond geometries,
- aromatic stacking,

#### Limitations

- The model requires the pocket to be known and preferably in a holo conformation (see future work below). 
- Reliance on public datasets introduces biases: noisy affinity measurements, overrepresented protein families and uneven chemical diversity,
- Project-specific adapation is powerful but requires carefully chosen objectives and sufficient assay data to avoid overfitting,

#### Future work

- Modeling protein flexibility,
- Expand project-level adaptation via reinforcement or active learning, with physics-based and experimental feedback,
- Enhancing synthetic accessbility estimation and coupling to reaction-based generative models,

## Methods

Architecture: SE(3)-equivariant flow matching model that learns a mixed continuous/discrete transport map. This map transforms a prior distribution (for example, random noise or fragment anchors for coordinates) to the target ligand distribution within a given protein pocket.

A 7 Angstrom cutoff radius is used to define the binding site modeling region. This encompasses hydrogen bonds which are directly relevant to ligand binding (which decay rapidly beyond 5.5-6 Angstrom), captures vibrational entropy contributions from direct protein-ligand interactions and includes conformational entropy changes in the binding pocket.

This also provides sufficient coverage for neutral ligands in the case of long-range electrostatic effects. For charged ligands there is partial cancellation.

Water-mediated interactions are treated implicitly, consistent with previous ML approaches.

To enforce locality in the partial modifications (scaffold hopping/elaboration and fragment growing/replacement), a flexible prior placement strategy, which shifts the generative prior from zero center-of-mass to the local replacement site, is used.

### Training stages

(On stage 3 of training: project-specific domain adaptation) Different strategies are used to fine-tune and steer the pretrained model:

- Inference-time scaling and property steering: importance sampling and path reweighting guide the model toward desired properties such as affinity, ADME/T or synthetic accessibility,
- Direct preference alignment: the model is finetuned with project-specific preferences, such as avoiding known liability motifs or penalizing activity cliffs (**future work**),
- Finetuning: parameter efficient finetunining (namely LoRA) helps avoid catastrophic forgetting while aligning the model to project-specific structure-activity modes.

### Training and inference

- 4-layer pocket encoder with $d^{\text{enc}}_{\text{inv}}=256$ and a 12-layer ligand decoder with $d^{\text{enc}}_{\text{inv}}=384$. 
- The equivariant feature dimension is set to $d_{\text{equi}}=128$ for both the pocket encoder and ligand decoder.
- For latent attention, we used a latent size of 64 with 32 attention heads.

In total, the model as 33M trainable parameters.

To enhance model stability and generalization, residual coordinate and edge updates via Gaussian radial basis expansions were applied to the layer-wise latent message-passing outputs of the FLOWR model backbone.

Distance and cross-product computations between latent equivariant node features within the mesage-passing layers are found to improve performance. In the case of pairwise interaction between nodes, this  is done by computing a pairwise difference tensor $\mathbf{D}$ from the equivariant queries $q_{\text{equi}}$ and keys $k_{\text{equi}}$. A cross-product tensor between these, $\mathbf{C}$,  is also computed. $\mathbf{S} = |\mathbf{D}|^2$ and $\mathbf{C}$ are then stacked with the existing pairwise message tensor.

The model loss function is composed by the following terms:

- coordinate (MSE),
- atom type (CE),
- charge (CE),
- hybridization (CE),
- bond type (CE),
- bond length (CE),
- bond angle (CE),
- bond length, which is given by the mean squared error between predicted and ground truth distances for all bonded pairs,
- bond angle, which is given by the Huber loss.

Continuous (coordinates) and discrete (atom types, bond orders, charges, hybridizations) molecular features are modelled jointly. For coordinates, continuous flow matching is employed, while discrete flow models are used for categorical variables. 

The model is trained to recover the original ligand $l_1$ from a noisy ligand $l_t$ by learning the conditional distribution $p_{1|t}^\theta(l_1|l_t,t;P)$. Given a pocket structure $P$, new ligands are generated by iteratively refining an initial noisy ligand $l_0 \sim p_{\text{noise}}$. The generative process follows a learned vector field $v_t^\theta$ for continuous features and a discrete integration scheme for categorical attributes.

### Anisotropic and reference-ligand-based prior strategies

A distinguishing property of flow matching, in contrast to diffusion models where the terminal distribution is determined by the noise schedule, is that $p_0$ is not required to be a standard Gaussian; any distribution from which efficient sampling is possible suffices.

Because the velocity field is trained to transport whatever $p_0$ toward $p_1$, per-sample prior selection, as well as mixed isotropic and anisotropic batches within a single training step are enabled.

The model exploits this by constructing task-specific anisotropic Gaussian priors whose covariance encodes the spatial extent and directionality of the generation context. In particular, two are employed:

1. Shape-based covariance - spatial extent. Use in scaffold hopping, core growing, scaffold elaboration and linker inpainting
2. Directional covariance - encodes a preferred growth direction towards a target region

Both covariance types satisfy the trace invariant $\text{tr}(\Sigma)$, ensuring that the expected value of the squared norm of the initial positions is 3, when these are generated from a Gaussian distribution with zero mean and variance $\Sigma$. This guarantees consistent velocity field magnitudes across prior types and enables stable mixed-batch training (coexistence of isotropic and anisotropic samples).

### Potency and binding affinity prediction

Predicting each potency measure separately avoids treating heterogeneous affinity labels as interchangeable. These are computed from the following quantities:

1. invariant and equivariant ligand features, $\mathbf{h}_i^{inv}$ and $\mathbf{h}_i^{equi}$,
2. invariant and equivariant pocket features, $\mathbf{p}_j^{inv}$ and $\mathbf{p}_j^{equi}$,
3. ligand-pocket interaction features $\mathbf{p}_{ij}$, extracted from the ligand decoder's message-passin module.

In a nutshell, the affinity heads are a function of the ligand (chemical structure and geometry), the protein pocket (surrounding atoms and their geometry) and the ligand pose.

![alt text](assets/flowr-root-affinity-heads.png)

### Role of joint structure-affinity training

The affinity Huber loss is a marginal contribution to the gradient signal, compared to remaining 7 terms. This is consistent with the finding that multi-task learning from related auxiliary objectives provides implicit regularization rather than degradation of the primary task and supported by empirical evidence:

1. Comparing FLOWR (no affinity head) and FLOWR.ROOT (with affinity head) trained from scratch on the same data and protocol shows that the all structural quality improvements (PB-validity, strain energy) are due to architectural enhancements (as improved equivariant message-passing, residual coordinate, bond-length and bond-angle loss updates) rather than multi-task training,
2. the unconditional model, containing no pocket encoder or affinity head, achieves leading structural quality when generating drugs,
3. under affinity-guided importance sampling, structural quality metrics are largely preserved.

### Confidence prediction: Predicted local distance difference test (pLDDT)

Each atom's LDDT score is binned into $k=50$ categories for multi-class classification. The confidence head, $f_\phi$, shares the ligand decoder backbone with reduce depth, taking the generated structure as input and outputting invariant logits $\text{pLDDT}_i$ for cross-entropy loss minimization.

### Training and sampling overview

The complete ligand representation comprises coordinates $\mathbf{X}$, atom types $\mathbf{A}$, formal charges $\mathbf{Q}$, hybridization states $\mathbf{H}$, and bond types $\mathbf{B}$.

#### Algorithm 1. Training (one step)

Requires a dataset $\mathcal{D}= \left[(\mathcal{P}_i, \mathcal{l}_{1, i}) \right]$, model $f_\theta$:

1. Sample $(\mathcal{P}, \mathcal{l}_{1})$ from $\mathcal{D}$ with $l_1 = (\mathbf{X}_1, \mathbf{A}_1, ...)$,
2. Sample (task-dependent) generation mode $m$ (de novo, scaffold hopping, scaffold elaboration, linker inpainting, core/fragment growing, interaction conditional). In other words, choose generation mode m,
3. Extract fragment mask $\mathbf{m}$ (also dependent on task), see table below,
4. Sample priors: $\mathbf{X}_0 \sim \mathcal{N}(\mathbf{0}, \mathbf{\Sigma})$ and $\mathbf{A}_0 \sim \text{Uniform}({1,... F})$,
5. Ovewrite fixed atoms (e.g, $m_i = 1$),
6. Optionally shift variable-atom prior to reference-ligand center of mass,
7. Sample $t \sim \mathcal{U}(0,1)$, set $t_i \leftarrow 1$ for $m_i = 1$,
8. Interpolate $\mathbf{X}_t = (1-t) \mathbf{X}_0 + t \mathbf{X}_1 + \sigma(t) \epsilon, \quad \epsilon \sim \mathcal{N}(\mathbf{0},\mathbf{I})$,
9. Unmask atom types: $A_{t, i} = A_{1,i}$ with probability $t$, $A_{t, i} = A_{0,i}$ w.p $1-t$, independently per atom,
10. Forward pass: $(\mathbf{\hat{X}}_1, \mathbf{\hat{A}}_1) = f_\theta (l_t, t, \mathcal{P})$, predict target $l_1$,
11. Compute loss with $\mathbf{\hat{X}}_1$ and $\mathbf{X}_1$,
12. Update parameters $\theta$.

| Generation task | Fixed atoms ($m_i=1$) | Variable atoms ($m_i=0$) |
|---|---|---|
| Fragment growing or scaffold elaboration | The starting fragment or scaffold | The atoms of the extension |
| Linker inpainting | The two fragments to be connected | The atoms of the linker between them |
| Scaffold hopping | The attached groups chosen for retention | The central scaffold to be replaced |
| De novo generation | None | All ligand atoms, so $\mathbf m=\mathbf 0$ |


Shifting to reference-ligand center of mass causes the starting cloud to be centered near the reconstruction region of the model. This can make the generation easier.

#### Algorithm 2. Sampling/Inference 

Requires a pocket $(\mathcal{P}$, an optional fragment mask $\mathbf{m}$, num. atoms $N$, steps $K$, model $f_\theta$, coordinate noise $\sigma_c$ and inpainting frequency $N_{inp} \leq K$.

1. Construct $l^0 : \mathbf{X}^0 \sim \mathcal{N}(\mathbf{0}, \mathbf{\Sigma})$, $\mathbf{A}^0\sim \text{Uniform}({1,... F})$, initialize $t \leftarrow 0$.
2. If $\mathbf{m} \neq 0$: fix coordinate/types for atoms with $m_i = 1$, setting $t_i = 1$,
3. `for` $k=0, ... , K-1$ `do`:
4. Compute a estimate from the model for the final coordinates and atom types,  $\mathbf{\hat{X}}_1, \mathbf{\hat{A}}_1$,
5. Use this estimate, together with the starting distribution (at $k=0$) or the previous iteration coordinate update, to compute the update velocity, $v_t^\theta$,
6. Compute $\mathbf{X}^{k+1}$ from the previous coordinate update together with the velocity, either via ODE
7. Or SDE
8. Compute the conditional probability of atom type being $s$ at step $k+1$, given that it is $j$ at step $k$,
9. Sample the atom type for $k+1$ from this distribution,
10. Do periodic inpainting if conditions hold,
11. Update time,
12. `end for`
13. Generate the final estimate for $\mathbf{\hat{X}}_1, \mathbf{\hat{A}}_1$ using the coordinates from the loop's last step.
14. `return`$\hat{l}_1 = (\mathbf{\hat{X}}_1, \text{arg max }\mathbf{\hat{A}}_1)$

### Inference-time scaling

Allocates additional computation during generation, rather than solely relying on larger architectures. Examples of it are:

1. Generating multiple candidates and picking the best result,
2. Iterating over the generated candidate,

Flow matching models - although deterministic - enable inference-time scaling through SDE-based generation, interpolant conversion and Rollover Budget Forcing for adaptive resource allocation.

In this work, generative trajectories are sampled from the conditional target distribution given in Eq (27). The two terms can be thought as the following:

1. $r(y\mid l,\mathcal{P})$ encodes the user's preference for ligand $l$ in pocket $\mathcal{P}$. For example, if the objective is high $pK_d$, the reward rule will give samples with high $pK_d$ a larger weight,
2. $p_\theta(l\mid\mathcal{P})$ the distribution over completed ligands $l$ generated for pocket $\mathcal{P}$. In other words, the distribution of the sampling procedure associated with calls to $f_\theta$,

### Steering via Importance Sampling

The target distribution is usually intractable, especially when applying neural generative models that transport samples over time. One way to sample from the target distribution is to generate $B$ particles and resample them based on importance weights derived from scores $\exp(\lambda r(y,l, \mathcal{P}))$, via importance sampling.

The sequential Monte Carlo (SMC) method updates the importance weights of $B$ particles over time; one possible weighting scheme is:

1. evaluate the current batch of particles at time $\tau$,
2. compute their scores under the reward function $r$,
3. compute resampling weights through the softmax normalization of the scores from 2.

Particles are then resampled from a multinomial discrete distribution, with probability proportional to their weights.

### Quantum mechanical calculations of protein-ligand complexes

Conducted using ULYSSES, a general-purpose semi-empirical library offering multiple molecular Hamiltonials. In particular, the GFN2-xTB density functional method - together with the ALPB aqueous solvation - is used. The latter provides a balanced treatment of electrostatic interactions and incorporates state-of-the-art dispersion corrections.

The validation in this work used full protein domains, containing over 5k atoms. Only non-covalent binders are considered (as covalent binders could have follow-up reactions), for which cases, intermolecular interactions are treated at a level similar to full DFT.

GFN2-xTB was explicitly parameterized using non-covalent interaction datasets, employing D4 dispersion correction and an updated electrostatics model, making it suitable for modeling non-bonded interactions that dominate protein-ligand binding.


## Questions

- What are $pIC_{50}$, $pK_{i}$, $pK_{d}$, $pEC_{50}$ and how do they relate to binding affinity?
- What is pLDDT-based confidence estimation?
- What is LoRA (Low-Rank Adaptation) finetuning?
- What is preference-based alignment?
- What are invariant and equivariant representations and why is this relevant?
- What is ligand-level Tanimoto?
- What is Maximum Common Substructure (MCS) similarity?
- What are Hybrid and ShapeFit docking?
- What is the docker pose minimization via Szybki?
- How to be sure that LoRA is not simply overfitting the project data?
- Why is the bond orientation H-N-C with an angle 114.2 near optimal? What are the relevant atomic components?
- What is a T-stack interaction?
- How is the rotation of the H160 "oriented" substituent (with the red dashed cone displaying "clash") of the CLK3-binder influenced by the E287 side-chain?
- Are differences in constituent orientation less relevant/constraining than substituent replacements? How is either of these generalizable?
- Where are the hinge-binding motif and the solvent-exposed residue of the ligand in Figures 8. b/c?
- Why is binding to a kinase hinge very important in kinase inhibition?
- What is a holo conformation?
- How does the flexible prior placement strategy work?
- How are Gaussian radial basis expansions used to update residue coordinates and edges?
- How do the two variance intializations influence the final flow result?
- What is the relation between binding free energy and $pK_d$?
- What is PB-validity?
- How is the variance of Step 8. of Algorithm 1. estimated/parametrized?
- What is the inpainting frequency $N_{imp}$?
- What is interpolant conversion and Rollover Budget Forcing for adaptive resource allocation?

## Relevant concepts


### pIC50, pKi, pKd and pEC50

These quantities describe measured affinity or potency. The prefix $p$ means taking the negative base-10 logarithm of a value expressed in molar units [ChEMBL documentation](https://chembl.gitbook.io/chembl-interface-documentation/frequently-asked-questions/chembl-data-questions).:

$$pX=-\log_{10}\left(\frac{X}{1\,\mathrm{M}}\right)$$


| Indicator | Underlying quantity | Interpretation |
| --- | --- | --- |
| $pK_d$ | Equilibrium dissociation constant: $K_d=[P][L]/[PL]$ for simple protein–ligand binding. | Higher values -> stronger binding affinity. |
| $pK_i$ | Inhibition constant, describing inhibitor binding under the relevant inhibition model. | Higher values -> stronger inhibitor affinity; requires accounting for assay conditions. |
| $pIC_{50}$ | Concentration producing 50% inhibition in an assay. | Higher values -> greater inhibitory potency in that assay. |
| $pEC_{50}$ | Concentration producing half of a compound's maximal response. | Higher values -> greater functional potency, without specifying the maximum response achievable. |

Affinity contributes to potency, but assay conditions, receptor abundance and downstream signaling can also affect potency. As a result, these indicators are not interchangeable. [PubChem glossary](https://pubchem.ncbi.nlm.nih.gov/docs/glossary); [IUPHAR core pharmacology definitions](https://doi.org/10.1111/bph.16222). 


### pLDDT-based confidence estimation

pLDDT stands for predicted local distance difference test: a learned estimate of structural accuracy. In FLOWR.ROOT, its training target compares predicted and reference ligand–protein distances, considering protein atoms within 12 Å of each ligand atom. 

For each distance, it checks whether the absolute error is below 0.5, 1, 2 and 4 Å, then averages these checks over thresholds and neighbors. The resulting per-atom score lies between 0 and 1; the confidence head learns 50 score bins. At inference, it estimates confidence without a reference pose. [FLOWR.ROOT, Methods: Confidence prediction](https://arxiv.org/html/2510.02578v6).

Example: a reference ligand–protein distance of 3.0 Å predicted as 3.8 Å has an error of 0.8 Å. It passes three of the four thresholds, contributing $3/4=0.75$ before averaging over other neighbors. High predicted confidence indicates expected accuracy of the ligand's placement relative to the pocket.

### LoRA (Low-Rank Adaptation) finetuning

LoRA adapts a pretrained model by freezing a weight matrix $W$ and learning a small, factorized update:

$$W'=W+\frac{\alpha}{r}BA,\qquad B\in\mathbb{R}^{d\times r},\quad A\in\mathbb{R}^{r\times k}.$$

Here $W$ has shape $d\times k$, $r$ is a small rank limiting the update's complexity, and $\alpha/r$ scales its strength. Training $r(d+k)$ adapter parameters instead of $dk$ full-matrix parameters reduces memory and optimization costs. [Hu et al., 2022; ref. 53](https://arxiv.org/abs/2106.09685).

Example: for a $1024\times1024$ matrix, rank (r) 16 requires $16(1024+1024)=32{,}768$ adapter parameters instead of $1{,}048{,}576$ weights.  

### Preference-based alignment

Preference-based alignment finetunes a generator using pairs of preferred and less-preferred outputs. The training objective favors the preferred samples relative to a fixed reference model. In the cited DrugFlow work, preferences derive from molecular properties, and the alignment loss combines coordinate, atom-type and bond-type terms. This teaches the generator which outcomes to favor; [Schneuing et al., 2025, Section 2.4; ref. 38](https://arxiv.org/html/2508.17815v1#S2.SS4).


FLOWR.ROOT lists direct preference alignment as future work, distinct from its demonstrated LoRA finetuning and inference-time importance sampling. [FLOWR.ROOT, Overview](https://arxiv.org/html/2510.02578v6).

In direct preference alignment, the ranking itself supplies the training signal. For example, if ligand A scores better than ligand B in the same pocket, DrugFlow rewards a model update that favors A over B more strongly than the original model did. [Schneuing et al., supplementary ref. 66, Eq. (5)](https://openreview.net/pdf?id=g3VCIM94ke#page=5).


### Importance-sampling guidance

Importance-sampling guidance steers the generation process toward desired properties while keeping the trained model weights fixed. In FLOWR.ROOT the predicted $pIC_{50}$ was used to favor promising ligands during generation:

1. Generate a batch of evolving ligand candidates inside a protein pocket.
2. Score candidates using the model's affinity head.
3. Convert scores into sampling probabilities, giving higher predicted $pIC_{50}$ greater weight.
4. Resample the batch: promising candidates can be copied and others discarded, then generation continues.

#### Example: Estimating an average via importance sampling

Compute the average of a quantity $f(x)$ under a target distribution $p$, but its samples might not be easily available or tractable. Importance sampling draws samples from $q$ and weights each one by $p(x)/q(x)$ to recover the target average. This requires $q(x)>0$ wherever $p(x)>0$.

$$
\mathbb{E}_p[f(X)] = \int f(x)p(x)\,dx = \mathbb{E}_q\!\left[f(X)\frac{p(X)}{q(X)}\right].
$$

If the target is known only up to a constant, $p(x)\propto\tilde p(x)$, draw $x_1,\ldots,x_N$ from $q$ and normalize the weights across those samples:

$$
w_i=\frac{\tilde{p}(x_i)}{q(x_i)},\qquad \bar{w}_i=\frac{w_i}{\sum_{j=1}^N w_j}
$$

$$
\mathbb{E}_p[f(X)]\approx\sum_{i=1}^N\bar{w}_i f(x_i).
$$


### Invariant and equivariant representations

An invariant representation stays unchanged when the entire molecular system is rotated or translated: atom identities, interatomic distances and scalar affinity predictions should have this property. 

An equivariant representation transforms predictably with the system: predicted atom positions rotate and translate with the input, while displacement vectors rotate but are unaffected by translation. These constraints prevent the model from treating an arbitrary coordinate orientation as a chemical difference. [Irwin et al., SemlaFlow, Section 2; ref. 16](https://arxiv.org/html/2406.07266v3).


### Ligand-level Tanimoto

Ligand-level Tanimoto compares molecular fingerprints of ligands. For binary fingerprints, let $a$ and $b$ be the numbers of set bits in each fingerprint and $c$ the number shared by both:

$$T=\frac{c}{a+b-c}.$$

The score ranges from 0 (no shared set bits) to 1 (identical fingerprints). Its meaning depends on the fingerprint and its settings; it measures encoded structural similarity, without guaranteeing similar affinity or 3D binding poses [IUPAC definition](https://goldbook.iupac.org/terms/view/11523). FLOWR.ROOT includes ligand-level Tanimoto alongside protein, pocket and interaction similarities when constructing dataset splits to reduce train–test leakage. [FLOWR.ROOT, Training and inference](https://arxiv.org/html/2510.02578v6).

Example: fingerprints with 10 and 12 set bits, sharing 6, give $T=6/(10+12-6)=0.375$. In dataset splitting, a high similarity between a test ligand and a training ligand can reveal that the test mainly measures performance on familiar chemistry rather than generalization to new chemical structures.

### Kinase

An enzyme that transfers a phosphate group - usually from ATP - to a target molecule via phosphorylation.

### Maximum Common Substructure (MCS) similarity

The maximum common substructure is the largest shared atom-and-bond pattern between molecules under specified matching rules. These rules specify when atoms and bonds in two molecules can be treated as equivalent when finding their shared substructure. MCS supplies an explicit atom correspondence that can be used to align molecules. Its size can also be normalized into a similarity score. [RDKit MCS documentation](https://www.rdkit.org/docs/GettingStartedInPython.html#maximum-common-substructure).

Example: toluene ($\mathrm{C_6H_5-CH_3}$) and phenol ($\mathrm{C_6H_5-OH}$) share a six-carbon aromatic ring. The methyl carbon and hydroxyl oxygen do not match. For an illustrative atom-based normalization, $S=n_{\mathrm{shared}}/(n_A+n_B-n_{\mathrm{shared}})$, their seven-heavy-atom structures give $S=6/(7+7-6)=0.75$.

FLOWR.ROOT uses MCS similarity to assign assay compounds to protein structures with similar co-crystal ligands, providing structural templates for docking. [FLOWR.ROOT, in-house domain adaptation](https://www.nature.com/articles/s41467-026-74130-9).

### HYBRID and ShapeFit docking

Both methods use an experimentally bound reference ligand to help predict another ligand's pose in a protein pocket:

- HYBRID systematically searches rotations and translations of input conformers. It uses the reference ligand's chemical features to guide scoring, rejects poses incompatible with the pocket, and refines promising poses with a protein–ligand scoring function. [OpenEye HYBRID theory](https://docs.eyesopen.com/applications/oedocking/theory/hybrid_theory.html).
- ShapeFit overlays the query on the reference ligand, then flexibly adjusts its conformation under a shape constraint while monitoring molecular strain. Subsequent protein–ligand optimization helps resolve clashes and improve contacts. It is particularly useful when the reference provides a plausible binding-mode template. [OpenEye ShapeFit documentation](https://docs.eyesopen.com/toolkits/python/dockingtk/poseprediction.html#shapefit-method).

Examples: for an analogue replacing a methyl ($\mathrm{CH_3}$) group with ethyl ($\mathrm{C_2H_5}$), ShapeFit can preserve the shared core's placement while adjusting the larger substituent. For a changed scaffold retaining similar donor and acceptor features, HYBRID can search candidate placements that reproduce those features while fitting the pocket.

FLOWR.ROOT selects between these methods using ROCS TanimotoCombo similarity, with a threshold of 1.5. [FLOWR.ROOT, in-house domain adaptation](https://www.nature.com/articles/s41467-026-74130-9). TanimotoCombo sums shape and chemical-feature overlap scores, giving a range of 0–2. [OpenEye shape theory](https://docs.eyesopen.com/toolkits/cpp/shapetk/shape_theory.html).

### Docked-pose minimization with Szybki

A docked pose specifies a ligand's position, orientation and internal conformation in the pocket. Energy minimization adjusts atomic coordinates to lower a force-field energy, relaxing strained geometry and unfavorable contacts. 

Szybki supports optimization of protein-bound ligands; which protein atoms can move depends on the chosen setup. For example, its rigid-active-site workflow moves the ligand while holding the protein fixed [OpenEye Szybki documentation](https://docs.eyesopen.com/floe/2023-1/modules/classic-floes/docs/source/floes/SZYBKI_-_Ligand_Minimization_in_a_Rigid_Active_Site.html).

Example: a docked methyl group may sit too close to a protein side chain. Rotating the ligand's neighboring bond can relieve that clash and lower the energy while retaining the main binding orientation.


### LoRA overfitting and validation

LoRA limits the number of trainable parameters, but can still fit noise or memorize project-specific examples.

FLOWR.ROOT uses 50 validation samples and separate random test sets of 100 compounds per project (80 for Project 3). Its PDE10A evaluation also uses temporal splits; the 2013 split gives RMSE $0.44\pm0.17$ and Spearman correlation $0.95\pm0.04$. These results support predictive value on held-out data. [FLOWR.ROOT, domain adaptation and Table 2](https://www.nature.com/articles/s41467-026-74130-9).

Random splits can place close analogues in both training and test sets. To assess the intended use more convincingly, one would have to:

- Keep duplicate compounds, replicate measurements and alternative poses of a compound in the same partition.
- Use temporal splits for prediction of later project compounds, and chemical-series or similarity-cluster splits when testing transfer to different chemistry.
- Compare against the pretrained model and simple project-trained baselines; evaluate both prediction errors and ranking, ideally followed by prospective measurements on newly designed compounds.

Temporal validation approximates future prediction more closely than a random split, although no finite test guarantees performance on every future chemical series. [Sheridan, 2013](https://doi.org/10.1021/ci400084k).


### H–N–C hydrogen-bond orientation at the kinase hinge

The reported angle is $\angle H\!\cdots\!N_{\mathrm{ar}}-C_{\mathrm{ar}}$, with its vertex at the ligand's aromatic nitrogen. The atoms form part of the contact

$$N_{\mathrm{backbone}}-H\cdots N_{\mathrm{ar}}-C_{\mathrm{ar}}.$$

| Component | Relevance for the CK2α example |
| --- | --- |
| $N_{\mathrm{backbone}}-H$ | The backbone amide donor of histidine residue 115.  |
| $N_{\mathrm{ar}}$ | The ligand's pyridine-like aromatic nitrogen, whose lone pair accepts the hydrogen bond. |
| $C_{\mathrm{ar}}$ | An adjacent aromatic carbon covalently bonded to that nitrogen in the ligand ring. |

A pyridine-like nitrogen has approximately planar $sp^2$ geometry, with its lone pair directed outward in the ring plane. In an idealized six-membered ring, a hydrogen approaching along that lone-pair direction makes roughly 120° with either neighboring N–C bond. This explains why 114.2° is described as near optimal. 


Example: FLOWR.ROOT compares 114.2° for the CK2α-selective ligand with 137.9° for the CLK3-selective ligand interacting with CK2α. Their H···N distances are 2.77 and 2.97 Å, respectively. Together, the shorter distance and better acceptor orientation support the proposed stronger hinge contact[FLOWR.ROOT, Figure 7 and selectivity analysis](https://www.nature.com/articles/s41467-026-74130-9).

### T-stack interaction

A T-stack is an edge-to-face aromatic interaction: the edge of one aromatic ring approaches the face of another, with their planes approximately perpendicular. It is a noncovalent contact stabilized by a balance of dispersion and electrostatic interactions; an edge C–H group can interact with the other ring's π-electron system. Favorability depends on separation, orientation, substituents and protonation, especially for histidine. [Histidine–aromatic interaction study](https://pubmed.ncbi.nlm.nih.gov/26641514/).

Example: in FLOWR.ROOT's CK2α-selective ligand, a phenyl ring forms a T-shaped contact with the imidazole side chain of H160. In the compared CLK3-selective ligand, a rotated phenyl group instead clashes with H160. Changing ring orientation can turn a favorable contact into a repulsive one. [FLOWR.ROOT, Figure 7d](https://www.nature.com/articles/s41467-026-74130-9/figures/7).

### H160, E287 and substituent orientation

That the E287's side chain ($-\mathrm{CH_2CH_2COO^-}$) points away causes the CLK3-selective ligand's phenyl group ($-\mathrm{C_6H_5}$) to points towards it. This simultaneously causes a clash with the H160 of CK2α.  Even though H160 in CK2α and E287 in CLK3 occupy corresponding regions of the aligned pockets, the different side chains influence a well-fitting molecule. Note, however, that establishing that E287 actively causes the rotation would require comparing alternative poses of the same ligand and their energies.

### Orientation and substituent changes in selectivity

If maintained in the bound state, an orientation difference can strongly affect affinity. Its reliability depends on the energy required to rotate the group and on the alternative conformations available. A substituent change also changes these possibilities: size, charge, hydrogen bonding and steric restrictions all influence the preferred pose.

Example: a freely rotating phenyl group ($-\mathrm{C_6H_5}$) may turn away from a clash. Adding an adjacent methyl group ($-\mathrm{CH_3}$) can change the preferred rotation through steric crowding; connecting the group into a ring can further restrict its movement. Thus, orientation and chemical substitution are connected.

Generalization requires the relevant pocket geometry to persist across protein conformations and related compounds. Comparing several poses, sampling protein and ligand motion, and measuring selectivity across an analogue series tests whether the proposed contact survives those changes.

### Hinge-binding motif and solvent-exposed group in Figure 8b/c

Note the orange dashed hydrogen bond from V981 to the blue ligand nitrogen to the left of the molecule. This nitrogen and its surrounding ring form the hinge-binding motif. P982 lies just above it. In panel b, the additional ring extending toward Y980 makes the highlighted aromatic stacking contact.

To the right of the molecule, the solvent-exposed region is the halogen-bearing ring, beside the pink lipophilic subpocket. Panel b labels an exposed fluorine (F) and protected chlorine (Cl) whereas panel c labels an exposed chlorine.

“Protected” means shielded from surrounding water by the pocket. Placing the chlorine substituent ($-\mathrm{Cl}$) inside the pocket (panel b) can favor binding through close contacts with the lipophilic pocket and release of water from the buried surfaces. The exposed chlorine in panel c remains accessible to water and makes less use of these pocket contacts.

### Kinase hinge binding and inhibition

Hinge binding is important for many ATP-competitive inhibitors because it helps them bind strongly and in the right orientation at the site the kinase needs for catalysis. The hinge connects the kinase's two lobes and recognizes the adenine base ($\mathrm{C_5H_5N_5}$) of ATP ($\mathrm{C_{10}H_{16}N_5O_{13}P_3}$) through backbone hydrogen bonds. An inhibitor can reproduce these contacts to stabilize its occupation of the ATP site. While the inhibitor occupies that site, ATP cannot bind productively to transfer a phosphate group to the protein substrate, reducing phosphorylation and downstream signaling.

Because intracellular ATP is abundant, an inhibitor must have sufficient affinity at its available concentration to compete effectively. Hinge contacts can contribute to that affinity and position the rest of the ligand to make additional favorable contacts. [ATP competition in kinase inhibition](https://pmc.ncbi.nlm.nih.gov/articles/PMC4128285/).


### Holo conformation

A holo conformation is the protein geometry observed with a ligand bound; an apo conformation is observed without that ligand. Binding can change side-chain orientations, loops or larger protein regions, altering the pocket's shape. [Study of apo and holo conformations](https://pubmed.ncbi.nlm.nih.gov/17680687/).

Example: a side chain may occupy part of an empty pocket in an apo structure and turn outward in the holo structure to accommodate a ligand. Removing the ligand from the holo coordinates leaves a pocket already shaped for binding. FLOWR.ROOT prefers the holo starting geometry because modeling protein flexibility remains a limitation. 

**Note**: Using apo conformations to understand how much a ligand is sensitive to pocket conformation. 

### Flexible prior placement

The prior is the distribution of starting coordinates from which ligand generation begins. Its center can be moved to the region being edited:

$$\mathbf{x}_{0,i}=\mathbf{c}+L\mathbf{z}_i,\qquad \mathbf{z}_i\sim\mathcal{N}(\mathbf{0},I),\quad LL^\top=\Sigma.$$

Here $\mathbf{c}$ sets the location of the initial atom cloud, and $\Sigma$ sets its spread and orientation. For fragment replacement, the cloud is placed near the removed fragment; for growth, a selected target region supplies the center. Retained fragment atoms are fixed while the model generates the variable atoms and their bonds. [FLOWR.ROOT prior implementation](https://github.com/jule-c/flowr_root/blob/739a33c2aab74d074dd24605b9a2e34dc809ae9c/flowr/data/interpolate.py).

Example: when replacing a group at one end of a ligand, new atoms start around that group's former position. The flow then has a shorter distance to move them into the intended pocket region.

### Gaussian radial basis expansions and coordinate updates

The expansion allows the network to learn how an interaction varies with distance. For a pair of ligand atoms, or a ligand atom and a pocket atom, the coordinates determine the separation $d_{ij}$. The expansion expresses that same separation as a set of features, one for each reference distance $\mu_m$.

$$\phi_m(d_{ij})=\exp\left[-\frac{(d_{ij}-\mu_m)^2}{2s^2}\right].$$

Each feature peaks at its reference distance, with $s$ controlling the decay. For example, a feature centered at 3 Å lets a layer give a pair more weight near 3 Å and less weight at both 2 Å and 4 Å. 

By weighting several such features, the network can learn different responses across distance ranges. [SchNet, radial basis expansion](https://proceedings.neurips.cc/paper_files/paper/2017/file/303ed4c69846ab36c2904d3ba8573050-Paper.pdf#page=5).

FLOWR.ROOT first updates ligand coordinates using a displacement predicted from learned vector features. It then expands the updated distances and adds those features to the information stored on each edge. This lets geometry influence later coordinate updates indirectly. The size and direction of each step still come from the network. [FLOWR.ROOT, intermediate coordinate and edge updates](https://github.com/jule-c/flowr_root/blob/739a33c2aab74d074dd24605b9a2e34dc809ae9c/flowr/models/pocket_util.py#L779-L814).

### Shape-based and directional prior covariance

These are two ways to set $\Sigma$ in the starting coordinate distribution:

| Initialization | How it shapes the initial cloud | Intended use |
| --- | --- | --- |
| Shape-based covariance | Uses the principal axes and relative spread of reference atom coordinates. | Places starting atoms in a cloud resembling the region occupied by a reference fragment or ligand. |
| Directional covariance | Elongates the cloud along the line from a retained fragment toward a target region. | Encourages exploration along a selected growth axis. |

The implementation normalizes the covariance so that $\operatorname{tr}(\Sigma)=3$. For centered samples, this gives $\mathbb{E}[\|\mathbf{x}_0-\mathbf{c}\|^2]=3$: the same total initial variance, distributed differently across directions. [FLOWR.ROOT, covariance construction](https://github.com/jule-c/flowr_root/blob/739a33c2aab74d074dd24605b9a2e34dc809ae9c/flowr/data/interpolate.py#L79).

Changing the prior changes the starting samples and the transport the network must learn. With a matching, perfectly learned flow, different priors can reach the same target distribution. In practice, finite training and sampling steps mean the prior can affect placement, diversity and success in the requested region [Flow-matching formulation](https://arxiv.org/abs/2210.02747).

### Relation between binding free energy and $pK_d$

For binding $P+L\rightleftharpoons PL$,

$$\Delta G^\circ_{\mathrm{bind}}=RT\ln\left(\frac{K_d}{C^\circ}\right),\qquad C^\circ=1\,\mathrm{M}.$$

Since $pK_d=-\log_{10}(K_d/C^\circ)$,

$$pK_d=-\frac{\Delta G^\circ_{\mathrm{bind}}}{RT\ln 10}.$$

Here, $R$ is the gas constant and $T$ is temperature. At 298 K, $RT\ln 10\approx1.36$ kcal/mol. Thus, a binding free energy of approximately −10.9 kcal/mol corresponds to $pK_d=8$, or $K_d=10$ nM. [Thermodynamic relation and calculation methods](https://www.nature.com/articles/s41598-020-80769-1)

At temperature $T$, $\Delta G^\circ_{\mathrm{bind}}=\Delta H^\circ_{\mathrm{bind}}-T\Delta S^\circ_{\mathrm{bind}}$. Both terms compare the bound and unbound states of the protein, ligand and surrounding solvent.

| What changes upon binding? | Contribution to binding enthalpy ($\Delta H^\circ$) | Contribution to binding entropy ($\Delta S^\circ$) |
| --- | --- | --- |
| Contacts between ligand and protein | An attractive contact, such as a hydrogen bond, can lower the interaction energy. | If maintaining that contact restricts the ligand to a narrow range of poses, its freedom of motion decreases (and so does $\Delta S^\circ$). |
| Interactions with solvent | Losing hydrogen bonds to water ($\mathrm{H_2O}$) costs energy. New contacts, including those between water molecules, can offset that cost. | Water released from a confined site can explore more positions and orientations, increasing solvent entropy. |
| Conformations, positions and orientations | Bending the ligand into a strained conformation costs energy. | Binding typically narrows the range of positions and orientations of the ligand relative to the protein. Restricting rotatable bonds can further reduce entropy. |

These rows describe coupled effects. For example, the restriction of ligand poses in the first row is part of the loss of freedom described in the third. [Review of enthalpy and entropy in protein–ligand binding](https://pmc.ncbi.nlm.nih.gov/articles/PMC4783878/).


### PB-validity

PoseBusters validity is the fraction of generated ligand poses that pass all applicable chemical and physical plausibility checks. PoseBusters checks three categories:

1. Chemical validity: valid bonding and valences.
2. Internal geometry: reasonable bond lengths and angles, planar aromatic rings, and absence of severe internal clashes or unusually unfavorable conformations.
3. Fit within the pocket: absence of excessive overlap with the protein or cofactors.

A pose must pass every applicable check to count as valid. [PoseBusters paper](https://pubs.rsc.org/en/content/articlehtml/2024/sc/d3sc04185a).

$$\text{PB-validity}=\frac{\text{number of poses passing all applicable checks}}{\text{number of evaluated poses}}.$$

### Atom colors

| Color | Element |
| --- | --- |
| Deep blue | Nitrogen (N) |
| Red | Oxygen (O) |
| Bright green | Chlorine (Cl) |
| Light green | Fluorine (F) |
| Yellow | Sulfur (S) |
| White | Hydrogen (H) |
| Pale blue-gray in the ligand | Carbon (C) |


### Coordinate noise variance in Algorithm 1

The training code sets the standard deviation $\sigma(t)$ through a chosen schedule, in particular, $\sigma(t)=t(1-t)$.

### Inpainting frequency

Inpainting is the completion of part of a ligand while keeping a specified fragment in place. For example, in linker inpainting, one supplies two fragments with known atom types and coordinates, and the model generates the atoms that connect them.

The inpainting frequency sets how often the model’s sampling procedure resets the known part of the molecule to its supplied coordinates and atom types while building the missing part.


### Interpolant conversion and Rollover Budget Forcing

Add paragraph on interpoland conversion

Rollover Budget Forcing allocates a fixed number of model evaluations across sampling steps. Each step starts with a quota for trying candidate updates. As soon as a candidate scores higher than the current sample, the sampler advances, together with the remaining evaluations budget. For example, improving on the second of five allowed evaluations leaves three extra evaluations for later steps where improvement may be harder.

## Follow-ups

1. Review last paragraph of Page 14.
2. Review role of radial basis expansion
3. Review interpolant conversion
