# AIMDD Lecture 10: Lead identification and optimization

Frequency distribution of the most common non-covalent interactions observed in protein-ligands extracted from the PDB:

1. Hydrophobic,
2. Hydrogen bonding,
3. Pi-stacking,
4. Weak hydrogen bonding,
5. Salt bridge,
6. Amide stacking,
7. Cation-Pi,

## Non-covalent protein–ligand interactions


| Interaction | Definition | Strength in context |
| --- | --- | --- |
| Hydrophobic contact | Nonpolar molecules or groups pack together when in water. | Individual dispersion contacts are weak, but many close contacts and burial of nonpolar surface can together favor binding. |
| Hydrogen bonding | An electrostatic attractive force of between a $\mathrm{H}$ atom covalently bonded to a more electronegative donor atom or group (for example, oxygen) and another electronegative atom bearing a lone pair of electrons (the hydrogen bond acceptor). These bonds result from a combination of electrostatics, covalency and dispersion. One example is the hydrogen bond between water and amonia. | An hydrogen bond is typically stronger than a single dispersion contact (caused by London dispersion forces) and weaker than a covalent $\mathrm{N{-}H}$ bond. Its contribution to binding also depends on which hydrogen bonds to water it replaces. |
| π-stacking | Driven by multiple factors; London disperson and van der Waals forces, electrostatic forces, as well as substituent/donor-acceptor effects. | Weaker than covalent bonds and typically weaker than hydrogen bonds. Its strength depends on the nature of the constituents. |
| Weak hydrogen bonding | The hydrogen in a $\mathrm{C{-}H}$ bond acts as the donor. For example, a ligand ring $\mathrm{C{-}H}$ can point toward a protein carbonyl oxygen to form a $\mathrm{C{-}H\cdots O}$ contact. | Generally weaker than an otherwise comparable $\mathrm{N{-}H\cdots O}$ or $\mathrm{O{-}H\cdots O}$ bond because $\mathrm{C{-}H}$ is usually a less polar donor bond. |
| Salt bridge | Combination of two interactions - hydrogen and ionic bonding - between two groups. For example, a ligand carboxylate ($-\mathrm{COO^-}$) can pair with the positively charged end of a lysine side chain ($-\mathrm{NH_3^+}$). | The direct attraction can be strong because both groups carry full charges. In water, screening and the cost of removing water from the two ions can reduce the net gain in binding affinity. |
| Amide stacking | A planar amide, such as a backbone peptide group ($-\mathrm{C(=O){-}NH}-$), packs against an aromatic ring. Dispersion and interactions between the amide’s dipole and the ring’s charge distribution contribute to the contact. | Like π-stacking, it depends on how the two surfaces are positioned. A favorable contact can add to binding alongside other interactions in the pocket. |
| Cation–π interaction | A positive charge attracts the electron-rich face of an aromatic ring. For example, a lysine side chain ($-\mathrm{NH_3^+}$) can sit above a ligand phenyl ring ($-\mathrm{C_6H_5}$). | It can be stronger than stacking between two neutral rings because one partner carries a formal charge. The ring’s electron density and how well water solvates the cation affect the net benefit. |

## The MAGL (monoglyceride lipase) protein

This protein links metabolism and inflammation and may be exploited for therapeutics. It is encoded in the MGGL gene in the human genome. MAGL is a key enzyme in the hydrolysis of 2-AG, converting it into arachidonic acid (AA) and glycerol.

![MAGL functions and proposed effects of inhibition across tissues](assets/magl-functions-and-inhibition-effects.png)

## Screening hit 7a and early optimizations

Hit 7a (see [here](https://pubs.acs.org/jmcmar/article-abstract/67/20/18448/170888)) was selected because of high ligand efficiency (LE). This is defined the ratio of binding energy ($\Delta G_{\text{bind}}$) and the number of non-hydrogen atoms.

## From hit to lead to in vivo candidate

![Annotated structures of MAGL hit 7a, lead 7c and candidate 7o](assets/magl-hit-lead-candidate-structures.png)

![MAGL inhibitor potency, lipophilicity and solubility across two rounds of optimization](assets/magl-inhibitor-optimization-data.png)

Two experiments:

1. Varying the left end of 7a to improve potency (e.g, reduce $IC_{50}$). 
2. Varying the fused rings on the right - with the left end fixed - to improve solubility.

| Compound | Human MAGL $IC_{50}$ (nM) | $pIC_{50}$ ± SD | Ligand efficiency | $\log D$ at pH 7.4 | Aqueous solubility at pH 6.5 (µg/mL) |
| --- | ---: | ---: | ---: | ---: | ---: |
| Hit 7a ($\mathrm{C_{21}H_{22}N_2O_3}$) | 75 | 7.13 ± 0.08 | 0.38 | 3.2 | 1.1 |
| Lead 7c ($\mathrm{C_{22}H_{21}F_3N_2O_3}$) | 32 | 7.54 ± 0.24 | 0.34 | 3.8 | 4.1 |
| Candidate 7o ($\mathrm{C_{21}H_{26}F_3N_3O_3}$) | 32 | 7.55 ± 0.22 | 0.34 | 3.3 | 231 |


### Filling the hydrophobic pocket (7a → 7c)

The crystal structure on slide 17 displays a gap around the leftmost phenyl ring ($-\mathrm{C_6H_5}$) in a hydrophobic pocket of MAGL. The highlighted red hydrogen (the para position) was replaced with a trifluoromethyl group ($-\mathrm{CF_3}$) with the expectation that the larger group would fill the hydrophobic pocket better and strengthen dispersion interactions with the pocket walls.

A single fluorine ($-\mathrm{F}$) replacement in 7b lowered the $IC_{50}$ from 75 to 62 nM. With $-\mathrm{CF_3}$, it fell to 32 nM, a 2.3-fold gain in potency over 7a. Ligand efficiency fell slightly because the potency gain was modest for the four additional non-hydrogen atoms. The lead is more lipophilic but still dissolved poorly in water.

### Improving solubility while preserving potency (7c → 7o)

The next step was to replace the highlighted aromatic ring (see green highlight) with a piperidine ring. Its nitrogen connects directly to the central carbonyl ($\mathrm{C{=}O}$), forming a urea linkage ($-\mathrm{N{-}C(=O){-}N}-$). This linkage favors a similar angle of rotation around the bond to the carbonyl (see green highlight), allowing one to change the ring shape while keeping the groups that hydrogen-bond to MAGL in place (which are part of the rightmost ring).

The dashed bonds in 7o show that the two hydrogens at the ring junction lie on the same side (cis). In the crystal structure, the central carbonyl oxygen still accepts hydrogen bonds from the backbone $\mathrm{N{-}H}$ groups of Ala51 and Met123. The cyclic amide ($-\mathrm{NH{-}C(=O)}-$) at the far right also lines up with its counterpart in 7a. The exact orientation is important as the mirror image of 7o, compound 7p, was about 69 times less potent ($IC_{50}=2{,}200$ nM).

The authors suggest that the bent shape of the cis rings makes the polar groups more accessible to water. From 7c to 7o, solubility increased 56-fold (4.1 to 231 µg/mL) and $\log D$ fell from 3.8 to 3.3, while $IC_{50}$ stayed at 32 nM. The fraction of compound unbound to proteins in human plasma also rose from 0.5% to 4.3%.

![Table of physicochemical properties for candidate 7o](assets/magl-candidate-7o-physicochemical-properties.png)

## In vitro pharmacology, ADME and safety profile
See the relevant concepts in the "Notes" section below.

## In vivo PK profiles

### Panel b: Distribution and clearance

$V_{ss}=\dfrac{A_{\text{body,ss}}}{C_{\text{plasma,ss}}}$ is the apparent volume required to contain the total amount of drug in the body at the concentration measured in the plasma. A high $V_{ss}$ generally indicates that a substantial fraction of the compound distributes into the tissues.

$CL_p=\dfrac{\text{Rate of drug elimination}}{C_{\text{plasma}}}$ is the equivalent volume of plasma from which the organism removes the drug per unit of time. This also defines the elimination half-time in a one-compartment model, $t_{1/2}=\dfrac{\ln(2)\,V_{ss}}{CL_p}$.
See also microsomal clearance below for a related concept.

### Panel c: Intravenous administration

Following intravenous distribution, the drug immediately enters systemic circulation. A compound with low clearance produces greater systemic exposure (the integral of the concentration over time) for the same administered dose.

### Panel d: Oral administration

Because the compounds must first dissolve in the gastrointestinal fluid, cross the intestinal epithelium and survive intestine/liver metabolism before reaching systemic circulation, its plasma concentration first increases (as absorption through the above path is greater than elimination), then stabilizes and eventually decreases (as elimination becomes greater than absorption).

Note that poor aqueous solubility can limit how much compounds is available for intestinal absorption, which can reduce peak concentration ($C_{\text{max}}$) and systemic exposure.

### Panel e: Bioavailability

The ratio of oral and IV systemic exposures (each divided by its respective dosage). This estimates the fraction of the administered dose which can reach systemic circulation.

## Compound 7a shows reasonable target engament

A drug with a plasma half-life of approximately 3h can sustain substantial target inhibition for longer than that provided that its initial concentration is high relative to its potency.

## Biomarker study confirms a brain-specific anti-inflammatory effect

### Experimental setup

Lipopolysaccharide (LPS), a component of the outer membrane of Gram-negative bacteria was used to trigger an immune response and induce inflammation.

The experiment was split into five groups:

| Label | LPS dose | 7o dose | Relevance |
|---|---:|---:|---|
| Vehicle | 0 mg/kg | 0 mg/kg | Negative control. Establish baseline inflammation. |
| 0 | 5 mg/kg | 0 mg/kg | Positive control. Establish inflammation induced by LPS. |
| 3 | 5 mg/kg | 3 mg/kg | Evaluate a low dose of 7o. |
| 10 | 5 mg/kg | 10 mg/kg | Evaluate an intermediate dose of 7o. |
| 30 | 5 mg/kg | 30 mg/kg | Evaluate a high dose of 7o. |


Six hours after administration, tissue samples were collected and measured the expression of two genes associated with inflammation using droplet digital quantitative reverse transcription PCR (dd-qRT-PCR).

### Gene biomarkers

Two biomarkers were used to quantify the inflammatory response.

| Gene | Encoded protein | Relationship with inflammation |
|---|---|---|
| Lcn2 | Lipocalin-2 | An inflammation-associated protein whose expression increases during immune activation and neuroinflammation. |
| Il1b | Interleukin-1 beta | A pro-inflammatory cytokine that promotes and amplifies immune responses. |

When inflammation occurs, cells increase the transcription of these genes, producing more messenger RNA (mRNA), which also leads to protein translation. Quantifying the amount of mRNA corresponding to each gene gives an insight of how strongly the inflammatory response has activated its expression.

### Fold change

This measures how many times larger or smaller a quantity is relative to a reference value. In this experiment, the reference is the vehicle group for the corresponding gene and tissue.

$$
\text{Fold change}
=
\frac{\text{Normalized gene expression in experimental group}}
{\text{Normalized gene expression in vehicle group}}
$$

In an hypothetical example:

| Group | Normalized mRNA abundance | Fold change |
|---|---:|---:|
| Vehicle | 10 | 1 |
| LPS + 0 mg/kg | 1,800 | 180 |
| LPS + 3 mg/kg | 1,100 | 110 |
| LPS + 10 mg/kg | 700 | 70 |
| LPS + 30 mg/kg | 600 | 60 |

A fold change of 180 then means that Lcn2 expression is 180 times higher than its baseline value [Gene expression and fold change calculation](https://pmc.ncbi.nlm.nih.gov/articles/PMC8229287/).

### Comparing the different biomarkers

| Treatment | Lcn2 brain | Il1b brain | Il1b liver | Lcn2 liver |
|---|---:|---:|---:|---:|
| Vehicle | 1 | 1 | 1 | 1 |
| LPS + 0 mg/kg | 180 | 210 | 105 | 10 |
| LPS + 3 mg/kg | 110 | 85 | 145 | 14 |
| LPS + 10 mg/kg | 70 | 30 | 110 | 10 |
| LPS + 30 mg/kg | 60 | 30 | 90 | 9 |

#### Charts 1 and 2 — Brain

LPS induces a substantial increase in the expression of both inflammatory biomarkers. As the administered dose of 7o increases, their expression decreases. The reduction relative to the LPS-only group, $\frac{E_{\mathrm{LPS}}-E_{\mathrm{LPS+7o}}}{E_{\mathrm{LPS}}}\times100$ at 30 mg/kg is for

- Lcn2 expression about 67%.
- Il1b expression about 86%.

The inflammatory response is substantially attenuated, although expression remains above physiological baseline.


#### Charts 3 and 4 — Liver

LPS also induces inflammation in the liver. However, increasing the dose of 7o produces no statistically significant reduction in either inflammatory biomarker.

#### Note: Asterisk and ns meaning

The horizontal brackets identify the groups being statistically compared. The conventional notation is:

| Symbol | Statistical significance |
|---|---|
| ns | Not statistically significant |
| * | $p<0.05$ |
| ** | $p<0.01$ |
| *** | $p<0.001$ |
| **** | $p<0.0001$ |

### 5. MAGL inhibition anf anti-inflammatory effect

MAGL hydrolyzes 2-arachidonoylglycerol (2-AG), producing arachidonic acid (AA) and glycerol.

$$
\mathrm{C_{23}H_{38}O_4 \text(2-AG) + H_2O}
\xrightarrow{\mathrm{MAGL}}
\mathrm{C_{20}H_{32}O_2 (AA) +C_3H_8O_3}
$$

Arachidonic acid is a precursor of several pro-inflammatory molecules, including prostaglandins. The proposed mechanism is then:

```mermaid
flowchart TD
    A["Administration of 7o"] --> B["MAGL inhibition"]
    B --> C["Reduced hydrolysis of 2-AG"]
    C --> D["Increased 2-AG concentration"]
    C --> E["Reduced arachidonic acid production"]
    E --> F["Reduced production of pro-inflammatory prostaglandins"]
    F --> G["Attenuated inflammatory signaling"]
    G --> H["Reduced expression of Lcn2 and Il1b"]
```

Previous research established that MAGL supplies a major source of arachidonic acid for the synthesis of inflammatory prostaglandins in the brain. Other tissues can rely on different enzymatic pathways, which helps explain why MAGL inhibition can have tissue-dependent effects. [Nomura et al., Science, 2011](https://pubmed.ncbi.nlm.nih.gov/22021672/).

## Workflow in a target-based drug discovery program

1. Build a library of compounds (either small or large molecules, RNA therapeutics, ...)
2. Screen compounds with (bio)assays to determine potency of a chemical on the relevant entities (proteins, cells, etc...),
3. Hit identification and clustering
4. Cycle:
    1. Use complementary assays, usually more relevant biologically,
    2. Analyze ligand-target interactions. This might involve generating the co-structure of both protein and hit,
    3. Drug design - e.g, modify the hit structure to improve potency, solubility, ...,
    4. Repeat step 1-2 with the potential improved structure, 
  5. Multi-dimensional optimization: optimize potency, selectivity, safety, bioavailability,
  6. In vitro, ex vivo and in vivo testing
  7. Phase 0 or 1 clinical trial

## Different options for determining protein structures

| Method | Obtaining a structure | Usage |
| --- | --- | --- |
| X-ray crystallography | A protein crystal diffracts X-rays. Researchers reconstruct an electron density map from the diffraction data and fit an atomic model into it. | To locate a ligand precisely when the protein crystallizes well. The MAGL–7a structure revealed room for a substituent beside the terminal phenyl ring (−C₆H₅). |
| Single-particle cryo-electron microscopy (cryo-EM) | An electron microscope images many copies of a protein frozen in thin, glass-like ice. Researchers group the images by conformation and combine different views into a 3D map for each state. | For large complexes or membrane proteins that are hard to crystallize. Separate maps can show an ion channel in its open and closed states. |
| Solution nuclear magnetic resonance (NMR) | Radiofrequency pulses excite atomic nuclei in a magnetic field. The spectra constrain distances and angles, yielding a family of structures consistent with the measurements. | For smaller soluble proteins, especially to study motion in solution or identify residues whose surroundings change when a ligand binds. |

[RCSB PDB guide to experimental methods](https://pdb101.rcsb.org/learn/guide-to-understanding-pdb-data/methods-for-determining-structure) · [MAGL bound to 7a](https://www.rcsb.org/structure/9F8A)

### Molecular similarity and similarity measures


| Similarity | Comparison | Usage |
| --- | --- | --- |
| Chemical properties | Molecular weight, lipophilicity and flexibility. | To find compounds with similar physical properties across different chemical scaffolds. |
| 2D molecular structure | Atoms, bonds and connected fragments. | To search a large library quickly for close analogues of a hit. |
| 3D molecular structure | The shapes and positions of chemical groups when candidate conformations are overlaid with a known active conformation. The result depends on the conformations tested. | To find molecules that match a known ligand’s shape and may form the same hydrogen bonds, even if their core structures differ. |
| Biological activity | Assay results across targets. | To assess selectivity.  |
| Global similarity | Whole molecules, for example through their complete molecular fingerprints. | To cluster a library by overall structural similarity. |
| Local similarity | Selected regions of each molecule. | To preserve the groups that contact a binding pocket while allowing the rest of the molecule to vary. |


| Measure | Purpose |
| --- | --- |
| Manhattan distance | Sum absolute differences. Two one-unit differences count as much as a two-unit difference in one property. |
| Euclidean distance | Penalize a large mismatch in one property more heavily. In the example above, it favors the two smaller differences. |
| Cosine similarity | Match relative fragment frequencies. Doubling every fragment count preserves the score. |
| Tanimoto similarity | Find analogues of an active compound by ranking the fraction of fingerprint features shared out of all features present in either molecule. |
| Dice similarity | Measure overlap relative to the average number of features per molecule. For binary fingerprints it ranks neighbours exactly as Tanimoto does, on a different scale. |
| Soergel distance | Use the fraction of unshared features to cluster binary fingerprints when the algorithm requires distances. The closest neighbours are the highest Tanimoto matches. |

### Extended-connectivity fingerprints (ECFPs) and Functional-class fingerprints (FCFPs)

These grow a radius around each non-hydrogen atom, one bond at a time. At each round, the algorithm hashes the atom and its surroundings into a numerical identifier. A bit records presence, while a count records frequency.

In benzamide (C₆H₅CONH₂) on slide 30, start at ring carbon 1. The first round reaches carbons 2, 6 and 7. The second reaches carbons 3 and 5, oxygen 8 and nitrogen 9. Two rounds correspond to a radius of two bonds, leading to the diameter of four in ECFP4 and FCFP4.

- ECFPs label atoms by properties such as element, charge and number of attached hydrogens. This can be used to find close structural analogues or relate specific substitutions to changes in potency.
- FCFPs label atoms by roles such as hydrogen-bond donor, acceptor, aromatic atom or halogen. This can be used to search for replacements that preserve the pattern of potential interactions even when atom identities change.

For example, 4-chlorobenzamide (C₇H₆ClNO) and 4-bromobenzamide (C₇H₆BrNO) differ by one halogen. With 2,048-bit RDKit Morgan fingerprints of radius two, their Tanimoto similarity is 0.57 using atom identities and 1.00 using functional classes. The latter assigns chlorine and bromine the same halogen label. [Rogers and Hahn, 2010](https://doi.org/10.1021/ci100050t) · [RDKit Morgan fingerprints](https://www.rdkit.org/docs/GettingStartedInPython.html#morgan-fingerprints-circular-fingerprints)

## Notes

### Hydrolysis

Chemical reaction in which a water molecule splits to break chemical bonds in a compound. One of the fragments of the compound gains an hydrogen ion (in the example below, acetic acid) while the other gains a hydroxyl group (in the example below, methanol).

![Methyl acetate hydrolysis reaction](assets/methyl-acetate-hydrolysis.png)

### Urea Linkage

A urea linkage is a chemical functional group consisting of a carbonyl group (C=O), which contains an hydrogen-bond acceptor, flanked by two nitrogen atoms (-NH-C(=O)-NH-), which contains two hydrogen-bond donors. Its structural (e.g, flat) rigidity allows for an efficient hydrogen bonding.


### LIMBA

Lipid membrane binding assay. A lower value indicates a lower risk of non-specific binding in the brain (e.g, brain accumulation).

### PAMPA

Parallel artificial membrane permeability assay. A higher value indicates more efficiency at penetrating the cell membrane.

### SPR

Surface Plasmon resonance is an optical technique used to measure molecular interactions in real time. See also [Harvard SPR](https://cmi.hms.harvard.edu/surface-plasmon-resonance) and notebook derivation to understand how to compute analyte/ligand interaction constants from the resonant angle shift $\Delta \theta_{\text{SPR}}$.

![alt text](assets/surface-plasmon-resonance.png)

### $K_d$, $k_{\text{on}}$ and $k_{\text{off}}$

 $K_d \equiv k_{\text{off}}/k_{\text{on}}$ is the equilibrium dissociation constant and has units of molar concentration (M). 

For reversible 1:1 binding, $k_{\text{on}}$ ($\mathrm{M^{-1}\,s^{-1}}$) describes how quickly the ligand binds to the protein, and $k_{\text{off}}$ ($\mathrm{s^{-1}}$) describes how quickly the complex dissociates. 

At equilibrium, half the binding sites are occupied when the free ligand concentration equals $K_d$. A lower $K_d$ indicates higher affinity.

### Microsomal clearance

Measure of how fast a compound is metabolized by enzymes in the liver microsomes. This is usually reported as intrinsic clearance $CL_{\text{int}}$ in units of µL/min/mg. For humans,  $CL_{\text{int}} < 8.6$ is considered low whereas $CL_{\text{int}} > 47.0$ is considered high. 

### Plasma protein binding

The fraction of the drug in the blood bound to plasma proteins. This should be low in order for an effective fraction of the drug to reach the biological target.

### Efflux ratio (ER)

In a bidirectional permeability assay, this is the rate of drug transport out of the cell (basolateral-to-apical, $P_{\text{app, } B \rightarrow A}$) divided by transport into the cell, apical-to-basolateral. Weak substracts have an efflux ratio of human P-glycoprotein of 2-5 (such that the compound is only modestly pumped out of the cells), whereas strong substracts can have an ER greater than 10.

### CYP inhibition

See Lecture 4.

### GSH (glutathione) adducts

Stable chemical conjugates formed when glutathione (which is the liver's main protective antioxidant) traps a chemically reactive metabolite produced during drug metabolism. Their existence results from the degradation of a possible drug by one of the liver enzymes (as the CYP) and can display possible unwanted reactive intermediates.

### hERG $\text{IC}_{50}$

Interfering with hERG potassium ion channel in the heart can lead to cardiac arrhythmia. An $1 < \text{IC}_{50} < 10$ (µM) is considered moderate risk, while values smaller (greater) than 1 (10) correspond to high (low) risk. Whether a value of $\text{IC}_{50} = 7.7 µM$ is acceptible depends on the therapeutic plasma concentration (e.g, in the blood), $C_{\text{max,u}}$, with a 30x ratio of the two considered a basic safety margin.

### Ames test

A bacterial assay that screens whether a certain chemical compound can cause genetic mutations, serving as a early warning for potential carcinogenicity. 

The assay contains special strains of either *Salmonella typhimurium* or *Escherichia coli* that carry a mutation which prevents them from creating the amino acid histidine. As a result, these cannot grow on histidine-free plates. If, while on these plates, the bacteria develop mutations after interacting with the compound - restoring their ability to generate histidine - the compound is flagged as mutagenic.

### Micronucleus test (MNT)

A mammalian cell assay that screens whether a drug causes structural or numerical chromosome damage (genotoxicity). If the drug is genotoxic, cell division will lead to damaged chromosome fragments which remain outside of the resulting nuclei. The cell wraps these by-products in a nuclear membrane, creating micronucleus. Their presence is counted via microscopy or flow cytometry.

The drug can interfere with cell division in two ways:

1. By interacting with DNA (clastogenic effect), either by binding to it or inhibiting DNA repair,
2. By disrupting the mitotic spindle (aneugenic effect), by binding to tubulin or kinetochore proteins, preventing chromossomes from being pulled apart during mitoses.

### Phototoxicity

A drug absorbing visible or UV light can transfer its energy to the surrounding tissue, generating cell-damaging reactive oxygen species or toxic photoproducts. This can be tested with the 3T3 Neutral Red Update test with mouse fibroblast cells; cells are exposed to the drug and either exposed to simulated sunlight or in the dark. After incubating these, one measures cell viability using Neutral Red dye (only absorbed in the lysosomes of living cells), comparing cell death with the control.