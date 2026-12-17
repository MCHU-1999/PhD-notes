---
title: TBD
publish: true
---
## Results since last meeting
- [x] Try running Pix2Poly
- [x] Run MVS reconstruction
- [x] Test roofer on type (c)
- [x] Reporting/answering questions from the last meeting [Table](Change%20mapped%20to%20modalities)
- [x] Research reconstruction methods
## Testing Roofer on DIM point cloud
- Point clouds were created by running **MicMac** within a given extent
![[Pasted image 20261216085834.png]]
## Testing Pix2Poly on ALS point cloud (pretrained)
- only point clouds are used
![[Pasted image 20261216090707.png]]
## Answering questions from last week
- **Preserve roof topology for higher quality models?**
	- Currently the trustworthy ranking is like:
		1. ALS point cloud
		2. Footprint
		3. 3D Model
		If we add in the `hand-made 3D model` then I think it will be top 1 and according to this ranking we should never change it
	- ==In my opinion==: I will not be worrying about this until I see them.
- **If type (b) has a good roof structure, do we reuse it?**
	![[Pasted image 20261215134120.png|457]]
	- From what I can see now, if ALS points are good, running Roofer again will not make us lose that good geometry.
	- ==In my opinion==: Reusing the roof planes is unnecessary, but we could use the already identified planes to help with Points2Prints algorithm. It is a known limitation that the method sometimes struggles to find good roof points hypothesis.
- **Split change type (a) into 2?**
	- It makes sense, it means all is good but the model is still bad.
	- Splitting this case is like adding one more column `"Roof"` in the [Table](Change%20mapped%20to%20modalities), it will not add as many categories, as it's meaning is strongly correlated to the ALS column
	- ==In my opinion==: Skip this for now.
- **What if a subpart in a BuildingPart is re-usable?**
	- ==In my opinion==: I want to put this question in type (b) change, i.e., how to do better registration if we see a re-usable part in it?
	- Also how to add vertices when doing this registration?
- **What to do for case `0000000347580793` and `0000000347580798`?**
	![[Pasted image 20261215111713.png|481]]
	- If we say it's a new BuildingPart
		- Meaning that we have to put it in the `New` category, however, later when updating this new geometry we will have to tag "correction" because this is something that we missed earlier instead of a real change.
		- And we have to find a way to put the 2 parts together in the same parent Building.
		- How big of a difference do we call a new BuildingPart is ambiguous. A lot of type (b) change have ALS points extended outside the footprint as well.
	- Modification of footprint
		- It's a known limitation of Points2Prints, so will need to modify this method
		- ==In my opinion==: This is easier to understand because it now puts this change in the same class in *operation* and *interpretation*. 
		- Otherwise it will be "a new BuildingPart" but not a real change (because this building was presented in ALS).
## Discussion
- Pix2Poly/FFL on oriented images?
- Another dataset?
	- NO, part of this dataset will come from the CD dataset
- Do we distinguish planes when rendering models in image space?
- If ALS is in input how to run this in the second coming year?
- We can greatly enhance the amount of data by introducing false data
- Filtering the unchanged
## To-Do
- [ ] Feasibility test with hand-crafted scores (e.g., ZNCC, DSM-diff) on the 22 buildings
- [ ] Make instructions for dataset annotation, make dataset by myself
- [ ] Pix2Poly/FFL on oriented images