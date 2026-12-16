---
notion-id: 3f14d8a9-b221-8015-b409-d895d68873df
---
> [!note]+ Administrative stuff
> - Inria HR will contact to gimme access
> - Meetings on Wednesday morning
> - IGN account and also mail address

> [!note]+ Notes
> - Meet IGN production team to know more about change detection
> - I should look up other papers by myself
> - Neural networks are also possible

---
> [!note] 📌
> From what I understand, the main quest is to:
***Replace expensive LiDAR acquisition with more frequent aerial imagery as source of data to update the 3D building model***

---
Regarding the main quest:
- Can I see the data already? I mean the **point cloud**, the **textured mesh** and the **aerial/satellite images**
	- *LiDAR-HD don’t take images simultaneously
- Also, what is the data model that JUNN is using right now?
	- CityGML → CityJSON
	- Object-based and semantic
- Should I be focusing more on data model? or more on change detection/update part?
	- Decide a data model first, then put more time in the obj-based change detection part.
	- Someone will give me the geometry, and I will rebuild roof structure from a photogrammetry pointcloud.
- How much do we care about the building texture in this project?
	- Not so much
- Do we care about interpolation in between updates (key-timestamps)?
	- Not so much. But we’d like to know when something is added.
- Do we care more about the built environment? or also natural environment?
	- Buildings
- If we use the 2D-extrusion approach to reconstruct buildings, maybe there’s a chance that we don’t need to detect changes and update geometry in real-3D, but in 2.5D.

---
Some other questions:
- When we did the interview for this position, Florent said that I can potentially turn my MSc. thesis into a small application kind of paper. I did some sparse-view experiments and it did work to a certain extent. I think I can write it out using weekend time and submit it to a small venue.
- Will I have resources to buy some online courses? Can I count them in my training hours?

