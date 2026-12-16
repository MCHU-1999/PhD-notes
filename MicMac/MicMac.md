---
notion-id: 4144d8a9-b221-80a3-8f23-e0080b3a4c26
---
```bash
cd ~/Documents/projects/Toulouse_EO

# 1. Work out which images overlap using existing orientation  ->  overlap.xml
mm3d GrapheHom ./ "20FE.*\.tif" Compense-Figee5 Out=overlap.xml

# 2. Tie points for those pairs only, at 2000 px  ->  Homol/
mm3d Tapioca File overlap.xml 2000

# 3. Dense cloud  ->  C3DC_MicMac.ply + PIMs-MicMac/
mm3d C3DC MicMac "20FE.*\.tif" Compense-Figee5 OffsetPly=[574000,6276000,0]

# 4. DSM + orthos (only if you want them)
mm3d PIMs2Mnt MicMac DoOrtho=1

# 5. Merge orthophoto
mm3d Tawny PIMs-ORTHO/
```
[[C3DC_PIMs2Mnt_outputs]]