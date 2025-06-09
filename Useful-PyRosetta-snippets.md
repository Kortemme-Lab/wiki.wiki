## Please add your own!!

to get residue numbers from a pose:
```
res.chain()   # chain NUMBER
res.seqpos()  # sequence NUMBER (of pose, NOT pdb)
pose.pdb_info().chain(125)          # chain LETTER using sequence NUMBER
pose.pdb_info().pdb2pose('A', 125)  # sequence (pdb) NUMBER and chain LETTER
```

function to extract one chain from a pose
```
def pose_from_chain(pose, chain):
    r = [] # residues to keep
    for res in pose.residues:
        num = res.seqpos()
        chainletter = pose.pdb_info().chain(num)
        if chainletter == chain:
            r.append(num)
    return (Pose(pose, r[0], r[-1]))
```
Compute distance between two CAs

`dist = pose.residue( i ).atom( "CA" ).xyz().distance( pose.residue( j ).atom( "CA" ).xyz() )`

Align two poses using a list of residues to align over
```

def align(pose, reference_pose, res_set):
    '''
    Superimpose pose onto reference_pose
    '''
    superimpose_residues = rosetta.utility.vector1_unsigned_long() # need this type
    for residue in res_set:
        superimpose_residues.append(residue)
    rosetta.protocols.toolbox.pose_manipulation.superimpose_pose_on_subset_CA(pose, reference_pose, superimpose_residues)
```







