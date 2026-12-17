---
title: Types of Changes
publish: true
---
| Building in images | Footprint agrees | ALS agrees | Type              | What it is                                                                                                                                                | Interpretation          | Likelihood                                     |
| ------------------ | ---------------- | ---------- | ----------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------- | ---------------------------------------------- |
| ✓                  | ✓                | ✓          | **(a)**           | Unchanged, or both sources fine but the reconstruction wrong                                                                                              | —                       | Most common                                    |
| ✓                  | ✗                | ✓          | **(b)**           | Omission (no footprint, ALS shows it), or footprint wrong shape or shifted                                                                                | Correction              | Common: your 16 cases                          |
| ✓                  | ✓                | ✗          | **(c)**           | Roof remade or raised after the ALS flight, or a gap in the ALS                                                                                           | Real change, or ALS gap | Plausible                                      |
| ✓                  | ✗                | ✗          | **(d)**           | New construction (neither source shows it), or extension or rebuild after the ALS                                                                         | Real change             | Plausible                                      |
| ✗                  | ✗                | ✗          | **Removal**       | Demolished after the ALS flight: footprint and ALS still show it                                                                                          | Real change             | Plausible                                      |
| ✗                  | ✗                | ✓          | **(b) → removal** | Phantom footprint: the ALS already saw ground, e.g. demolished before the ALS and never removed from the footprint                                        | Correction              | Plausible, rarer                               |
| ✗                  | ✓                | ✗          | —                 | ALS shows a building where there's no footprint and nothing now: a structure omitted and then demolished, or ALS misclassification (vehicles, vegetation) | ALS error               | Very unlikely, and no model object is affected |
| ✗                  | ✓                | ✓          | —                 | Empty ground, nothing modelled                                                                                                                            | —                       | Not a building case (background)               |

## What the full table shows

**1. Demolition splits in two, by its cause.** The two "no building now" rows differ only in what the ALS says:

- ALS still shows the building → demolished **after** the flight → **real change**;
- ALS shows ground → demolished **before** the flight, the footprint was just never updated → **correction**.

Same action, removal, but different interpretations. And the second one fits your quadrants with no special rule: it's (b), and the corrected footprint is simply empty.

**2. No combination is strictly impossible.** One is very unlikely and affects no model, and one is background. So these three questions cover the space completely, which is a good property to claim in a paper.

**3. Presence still matters, inside the rows.** Within (b) and (d), whether the footprint or ALS shows _anything_ separates sub-cases: omission versus wrong shape in (b), new construction versus rebuild in (d). That's where your presence table survives, as a second level.

**4. It tells you which network head handles which row.** Rows with an existing footprint come from the object head. The (d) new construction and the very unlikely row have no footprint, so only the map head can find them.