More general details here

Important code snippets for small molecule binder design: \n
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