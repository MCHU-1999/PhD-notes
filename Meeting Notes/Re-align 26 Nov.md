---
notion-id: 4254d8a9-b221-8038-9272-ed5bc79ef5ce
---
The very principle of this project:
1. images are acquired more frequently but of lower geometric accuracy
2. Lidar is more accurate but more costly
3. CityJSON models are derived from lidar, but its fidelity is perhaps lower than DIM pointcloud

Therefore:
- When doing an update try only change the part where we are sure it has changed.
- We can also save time by reconstructing only the changed area.
- But we also want to identify those CityJSON models that doesnt represent the real geometry so well.

So she first step to such kind of update is CHANGE DETECTION, now this is true, but the type of change needs to be tailored to our needs. While the generic change detection methods can be useful, we still haven’t defined our types to be detected, and this is perhaps more important than detecting changes.
We are thinking a more detailed categorization, to keep as much of the original model as we can, therefore an object is divided into more components based on what specific method should be apply after a specific detected type:

| Change | Rule | Action |
| --- | --- | --- |
| New construction |   • New object without any previous reference | Full reconstruction |
| Demolition |   • Removal of an object | Removal |
| Footprint topology change |   • Geometry and/or topology changed | Removal + Full reconstruction |
| Footprint needs registration |   • Footprint topology unchanged<br>  • Footprint geometry changed | Full re-registration |
| Roof structure change |   • Footprint unchanged<br>  • Roof geometry and topology changed | Roof reconstruction<br>(within its original print) |
| Roof needs registration |   • Footprint unchanged<br>  • Roof topology unchanged<br>  • Roof geometry changed | Roof vertices re-registration |
| Unchanged |   • Object remains consistent  | Do nothing |

The original plan overlooked 2 small issues:
4. The reuse of a “topologically the same” footprint actually means nothing.
5. Correcting or matching footprint to roofprint can change the volume estimation (or building mass), which is an important downstream application of such 3D models. This can be ignored but it is definitely a limitation of our method.

| Change | Rule | Action |
| --- | --- | --- |
| New construction |   • New object without any previous reference | Full reconstruction |
| Demolition |   • Removal of an object | Removal |
| Footprint topology change |   • Geometry and/or topology changed | Removal + Full reconstruction |
| Roof structure change | **  • Footprint unchanged**<br>  • Roof geometry and topology changed | Roof reconstruction<br>(within its original print) |
| Roof needs registration | **  • Footprint unchanged**<br>**  • Roof topology unchanged<br>**  • Roof geometry changed | Roof vertices re-registration |
| Unchanged |   • Object remains consistent  | Do nothing |

Registration here means to modify the vertices without breaking the original topology

---
Below is a mapping to interpretation:

| Change | Interpretation | Note |
| --- | --- | --- |
| New construction | New construction  | Real-world 100% |
| Demolition | Demolition | Real-world 100% |
| Footprint topology change | Could be:<br>  • Demolition + New construction<br>  • Expansion<br>  • Contraction<br>  • Roof-remake | More likely to be Real-world change:<br>• If small difference → Correction<br>• If big difference → Real-world |
| Footprint needs registration | Could be:<br>• Demolition + New construction<br>• Expansion<br>• Contraction<br>• Roof-remake | More likely to be Correction:<br>• If small difference → Correction<br>• If big difference → Real-world |
| Roof structure change | Could be: <br>  • Roof-expansion<br>  • Roof-contraction<br>  • Roof-remake | More likely to be Real-world change:<br>• If small difference → Correction<br>• If big difference → Real-world |
| Roof needs registration | Could be:<br>• Expansion (vertical)<br>• Contraction (vertical)<br>• Roof-remake (vertical) | More likely to be Correction:<br>• If small difference → Correction<br>• If big difference → Real-world |
| Unchanged | Unchanged | Unchanged |

