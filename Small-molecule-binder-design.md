# A few ways we've thought about making small molecule binders:
* Pre-generate a diverse library of scaffolds > graft ("match") motif residues from PDB or BSFF > sequence design
* Generate pdb of binding motif residues from PDB or BSFF > motif conditioned structure generation > sequence design
* Motifless design like in Krishna et al. (2024) RFdiffusion All Atom yields high shape complementarity

# Some important filters
filter | stage | example cutoff
---|---|---
radius of gyration | after backbone generation | 13-17
secondary structure content | after bb gen | 0.75
helical ratio | after bb gen | none 
ligand SASA | after bb gen | 50-100
pLDDT | AF2 | 90
Motif Calpha RMSD | AF2 | 1 A
Motif heavy atom RMSD | AF2 | 1.5-2 A (strict)
Motif backbone+Cb RMSD | AF2 | 1-1.5A (lenient)
BUNS2interface | after AF2 | 0-3
hbonds to ligand | | 3+
shape complementarity |  | > 0.6
packing | | > 0.6
ligand hydrophobic SASA | |<40
boltzmann rotamer score | | < -0.3
contact molecular surface | |>150
ddG | |< -20




# Important code snippets for small molecule binder design:

How to load a small molecule-containing protein into pyrosetta
```
ligparams=[ligname.params]
my_pose=Pose()
generate_nonstandard_residue_set(my_pose, ligparams)
pose_from_file(my_pose,pdb_path)
```
How to make params file from .sdf file of small molecule. You can get .sdf from PubChem

```
<PATH/TO/ROSETTA/INSTALL/main/source/scripts/python/public/molfile_to_params.py -n {ligandname} -p {ligandname} {ligandname.sdf}
```