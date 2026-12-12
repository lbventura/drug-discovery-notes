# Working in this repository

Write clear, concise Python that fits the existing project. Prefer straightforward code and small, cohesive functions over cleverness or unnecessary abstraction. Avoid writing defensive code if possible.

Use Clean Code, DRY, KISS, YAGNI, and SOLID as guidance; apply them with judgment rather than adding layers or generality without a current need.

# When answering questions or explaining concepts

Use simple and concise language with little adjectives. Avoid using bold and italics. Confirm guesses with online research on major publications (Springer Nature, Science). If the user query pertains a paper, use this as context. When referring to chemical compounds, always add the chemical formula; for example, methyl group (($-\mathrm{CH_3}$))

Avoid adding "do not" clarification sentences as most of the time these are superfluous. For example, 
```
TanimotoCombo sums shape and chemical-feature overlap scores, giving a range of 0–2; it differs from the binary fingerprint Tanimoto described above.
```
should simply be
```
TanimotoCombo sums shape and chemical-feature overlap scores, giving a range of 0–2;
```
Or
```
The backbone amide donor of histidine residue 115. “H115” means histidine at position 115; it is not an atom named H115.
```
should simply be
```
The backbone amide donor of histidine residue 115.
```