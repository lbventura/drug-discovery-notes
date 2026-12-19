# AIMDD Lecture 9: Lead identification and optimization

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

[missing formula: Volume of distribution at steady state] the apparent volument required to contain the total amount of drug in the body at the concentration measured in the plasma. A high $V_{ss}$ generally indicates that a substantial fraction of the compound distributes into the tissues.

[missing formula: Plasma clearance] The equivalent volume of plasma from which the organism removes the drug per unit of time. This also defines the elimination half-time in a one-compartment model, [$t_{1/2}$ formula] 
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

 $K_d \equiv k_{\text{off}}/k_{\text{on}}$ is the equilibrium dissociation constant and has units of molar concentration (M). [Codex to fill details]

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