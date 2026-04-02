# A few ways we've thought about making small molecule binders:
* Pre-generate a diverse library of scaffolds > graft ("match") motif residues from PDB or BSFF > sequence design
* Generate pdb of binding motif residues from PDB or BSFF > motif conditioned structure generation > sequence design
* Motifless design like in Krishna et al. (2024) RFdiffusion All Atom yields high shape complementarity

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
How to calculate motif RMSD. This method involves extracting motif residues of the prediction into a new pose named "m" then comparing that pose to a "true" motif pose (also made of disembodied residues) called "motif_pose". You also need to know where in the protein the motif residues are
```
# First, load prediction as sample_pose
# Then, load motif pdb as motif_pose
motif_loc=[10,25,60,90] #example motif location. Load this however you want
m=Pose()
for idx,res in enumerate(sample_pose.sequence(),1):
    if idx in motif_loc:
        temp=sample_pose.residue(idx).clone()
        m.append_residue_by_jump(temp,1)
# Now, remove ligand residues so that inconsistent presence of ligand doesn't cause errors
# example:
pyrosetta.rosetta.protocols.grafting.delete_region(motif_pose,motif_pose.total_residue(),motif_pose.total_residue())
align(motif_pose,m, range(1,m.total_residue()+1)) 
rmsd_dict["motif_ha_RMSD"]=pyrosetta.rosetta.core.scoring.all_atom_rmsd(m,motif_pose)
rmsd_dict["motif_Ca_RMSD"]=pyrosetta.rosetta.core.scoring.CA_rmsd(m,motif_pose)
```
How to calculate ligand RMSD
```
def get_ligand_atoms_heavy(pose):
    ligand_res = pose.residue(pose.size())  # last residue
    atoms = []
    for j in range(1, ligand_res.natoms() + 1):
        name = ligand_res.atom_name(j).strip()
        if "H" not in name:
            xyz = ligand_res.xyz(j)
            atoms.append((name, (xyz.x, xyz.y, xyz.z)))
    return atoms

def rmsd(coords1, coords2):
    c1 = np.array(coords1, dtype=float)
    c2 = np.array(coords2, dtype=float)
    if c1.shape != c2.shape:
        raise ValueError("Coordinate arrays must have the same shape")
    diff = c1 - c2
    return np.sqrt((diff ** 2).sum() / c1.shape[0])

def ligand_RMSD_calc(ref_pose,des_pose,ligparams):
    res_set=list(range(1,des_pose.total_residue()-1))
    align(des_pose,ref_pose,res_set)
    #
    des_ligxyz=get_ligand_atoms_heavy(des_pose)
    des_ligxyz.sort()
    ref_ligxyz=get_ligand_atoms_heavy(ref_pose)
    ref_ligxyz.sort()
    lig_rmsd=rmsd([x[1] for x in des_ligxyz],[x[1] for x in ref_ligxyz])
    return lig_rmsd
```
Some of the above functions use this alignment function:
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


# Code snippets for the filters listed above:

Radius of gyration
```
from Bio.PDB.PDBParser import PDBParser
parser = PDBParser(QUIET=True)
def Rg(filename):
    # This function from Catherine Kuhn. Thanks Catherine!!
    #Calculates the Radius of Gyration (Rg) of a protein given its .pdb 
    #structure file. Returns the Rg integer value in Angstrom.
    coord = list()
    mass = list()
    Structure = open(filename, 'r')
    for line in Structure:
        try:
            line = line.split()
            x = float(line[6])
            y = float(line[7])
            z = float(line[8])
            coord.append([x, y, z])
            if 'C' in line[2]:
                mass.append(12.0107)
            elif line[2] == 'O':
                mass.append(15.9994)
            elif line[2] == 'N':
                mass.append(14.0067)
            elif line[2] == 'S':
                mass.append(32.065)
        except:
            pass
    xm = [(m*i, m*j, m*k) for (i, j, k), m in zip(coord, mass)]
    tmass = sum(mass)
    rr = sum(mi*i + mj*j + mk*k for (i, j, k), (mi, mj, mk) in zip(coord, xm))
    mm = sum((sum(i) / tmass)**2 for i in zip(*xm))
    rg = math.sqrt(rr / tmass-mm)
    return(round(rg, 3))
```

Burial / % residues considered "core"
```
import numpy as np
from Bio.PDB.SASA import ShrakeRupley
from Bio.PDB.PDBParser import PDBParser
parser = PDBParser(QUIET=True)

probe_size=1.4 #1.4 if protein has sidechains. Around 3.0 if no sidechains
cutoff = 15 # If residue SASA is below 15, then it is considered "core"
fn="path/to/your/protein.pdb"
structure = parser.get_structure("stuct", fn)
model = structure[0]
sr = ShrakeRupley(probe_radius=probe_size)
sr.compute(structure[0], level="R")
my_list = []
    for chain in structure[0]:
         for res in chain:
             my_list.append((res.get_resname(),round(res.sasa,2)))
resi_exp = my_list
all_v=np.array([r[1] for r in resi_exp])
core_percent=len(np.where(all_v<cutoff)[0])/len(all_v)
```
Loop / helix / strand percent and longest loop
```
def get_longest_loop(SS_str):
    max_count = 0
    current_count = 0
    for char in SS_str:
        if char == 'L':
            current_count += 1
            max_count = max(max_count, current_count)
        else:
            current_count = 0
    return max_count
from pyrosetta import rosetta.protocols.moves.DSSPMover()
DSSP = DsspMover()
DSSP.apply(pose)
SS=[x for x in pose.secstruct()]
H=len([x for x in SS if x=="H"])/len(SS)
E=len([x for x in SS if x=="E"])/len(SS)
longest_loop=get_longest_loop(pose.secstruct())
```
Expected runtimes for prediction. All without MSA or template for a ~120 residue protein. Not precise! Is a rough average over the times the jobs have run on the Wynton GPU cluster. But can give you an order of magnitude estimate of how many GPUs or hours you need.
Model | Approx runtime
--|--
AF2 | 120 designs per hour (5 models)
Chai | 11.25 designs per hour (5 models)
AF3 | 30 designs per hour (5 models)
Boltz | 175 designs per hour on A40 (1 model)
RF3 | 17 designs per 24 hours on A40 (5 models)

Rosetta scoring:
An example script that calculates many rosetta scores

Important notes:
* This script doesn't relax and will give bad values if your structure is not fastrelaxed. Figure out how to relax your protein before scoring
* This script calculates ligand-specific properties by looking for chain X, which is the ligand. You must figure out how to rename your ligand as chain X before running this script. An easy way is directly editing the pdb file as a text file and editing the ligand's atom lines.
* This script takes a long time because of these scores: DDG, contact_molsurf, boltz. If timing becomes limiting, you can separate these scripts out and only run them for certain designs.
* Many flags from Connor's small molecule scoring optimization at the end of the call command. I'm not totally sure what they do or what the difference is if i don't include them (--MNC)
* How to run this script:
run_score.sh
```
file_in=YOUR_PDB.pdb
file_out=UNIQUE_NAME.json
ligparams=ligname.params # See above for how to make this file from a .pdb of your ligand

/wynton/home/kortemme/xingjiepan/Softwares/Rosetta/Rosetta/main/source/bin/rosetta_scripts.default.linuxgccrelease -in:file:silent $file_in -parser:protocol WHERE_U_PUT_FILE/all_scores.xml -in:file::extra_res_fa $ligparams -ignore_unrecognized_res -load_PDB_components False -scorefile_format json -out:file:score_only $file_out -run:nblist_autoupdate -parser:view -jd2:ntrials=1 -packing:no_optH=false -packing:flip_HNQ -packing:extrachi_cutoff=1 -packing:use_input_sc -packing:linmem_ig=10 -packing:ex1 -packing:ex2 -corrections:score:no_his_his_pairE -corrections:score:lj_hbond_hdis=1.75 -corrections:score:lj_hbond_OH_donor_dis=2.6 -corrections:beta_nov16 -enzdes:bb_min_allowed_dev=0.05 -enzdes:detect_design_interface -enzdes:cut1=4 -enzdes:cut2=6 -enzdes:cut3=8 -enzdes:cut4=10
```
Below is the script all_scores.xml, which is referenced in the above bash script
```
<ROSETTASCRIPTS>
  <SCOREFXNS>
    <ScoreFunction name="beta" weights="beta_nov16"/>
  </SCOREFXNS>
  <RESIDUE_SELECTORS>
    <Chain name="chX" chains="X"/>
    <Neighborhood name="chX_neighbors" distance="8.0">
      <Chain chains="X"/>
    </Neighborhood>
    <Not name="all_but_chX">
        <Chain chains="X"/>
    </Not>
  </RESIDUE_SELECTORS>
  <TASKOPERATIONS>
    <DetectProteinLigandInterface name="enzto" cut1="4" cut2="6" cut3="8" cut4="10" design="1"/>
    <InitializeFromCommandline name="ifc"/>
  </TASKOPERATIONS>
  <FILTERS>
    <ResidueCount name="nres" />
    <ResidueCount name="nres_bs" residue_selector="chX_neighbors" />
    <ShapeComplementarity name="shape_comp" jump="1" confidence="0.0"/>
    <PackStat name="packstat" threshold="0.0" confidence="0.0"/>
    <HbondsToResidue name="hbtolig" scorefxn="beta" partners="0" backbone="true" residue="1X" confidence="0.0"/>
    <OversaturatedHbondAcceptorFilter name="oversat" scorefxn="beta" max_allowed_oversaturated="10" consider_mainchain_only="false" confidence="0.0"/>
    <OversaturatedHbondAcceptorFilter name="ligoversat" scorefxn="beta" acceptor_selector="chX" max_allowed_oversaturated="10" consider_mainchain_only="false" confidence="0.0"/>
    <CavityVolume name="cav" confidence="0.0"/>
    <ExposedHydrophobics name="exphyd" confidence="0.0"/>
    <BuriedUnsatHbonds name="buns_bb_heavy" report_bb_heavy_atom_unsats="true" scorefxn="beta" cutoff="10" residue_surface_cutoff="20.0" ignore_surface_res="true" confidence="0.0"/>
    <BuriedUnsatHbonds2 name="buns2interface" jump_number="1" generous_hbonds="1" scorefxn="beta" confidence="0.0"/>
    <BuriedUnsatHbonds name="buns_sc_heavy" report_sc_heavy_atom_unsats="true" scorefxn="beta" cutoff="10" residue_surface_cutoff="20.0" ignore_surface_res="true" confidence="0.0"/>
    <ContactMolecularSurface name="contact_molsurf" target_selector="chX" binder_selector="all_but_chX" />
    <Ddg name="ddg" confidence="0" repeats="3" jump="1"/>
    <RotamerBoltzmannWeight name="boltz" scorefxn="beta" ddG_threshold="0" task_operations="ifc,enzto" jump="1" unbound="1" temperature="0.8" skip_ala_scan="1" skip_report="1" no_modified_ddG="1"/>
    <EnergyPerResidue name="bs_farep_per_res" scorefxn="beta" score_type="fa_rep" whole_interface="1" jump_number="1" interface_distance_cutoff="8.0" confidence="0.0"/>
    <EnergyPerResidue name="bs_faatr_per_res" scorefxn="beta" score_type="fa_atr" whole_interface="1" jump_number="1" interface_distance_cutoff="8.0" confidence="0.0"/>
    <EnergyPerResidue name="bs_faelec_per_res" scorefxn="beta" score_type="fa_elec" whole_interface="1" jump_number="1" interface_distance_cutoff="8.0" confidence="0.0"/>
    <EnergyPerResidue name="bs_fasol_per_res" scorefxn="beta" score_type="fa_sol" whole_interface="1" jump_number="1" interface_distance_cutoff="8.0" confidence="0.0"/> -->
  </FILTERS>
  <SIMPLE_METRICS>
    <SasaMetric name="lig_hphobe_sasa" residue_selector="chX" sasa_metric_mode="hydrophobic_sasa" />
  </SIMPLE_METRICS>
  <MOVERS>
    <RunSimpleMetrics name="run_metrics1" metrics="lig_hphobe_sasa" prefix="lighphobe"/>
    </MinMover> -->
    <AddConstraintsToCurrentConformationMover name="c2sc" bb_only="1"/> -->
  </MOVERS>
  <PROTOCOLS>
    <!-- <Add mover_name="c2sc"/> -->
    <!-- <Add mover_name="fr"/> -->
    <Add mover_name="run_metrics1"/>
    <Add filter_name="nres"/>
    <Add filter_name="nres_bs"/>
    <Add filter_name="shape_comp"/>
    <!-- <Add filter_name="tsasaint"/> -->
    <!-- <Add filter_name="acc"/> -->
    <Add filter_name="cav"/>
    <Add filter_name="exphyd"/>
    <Add filter_name="buns_bb_heavy"/>
    <Add filter_name="buns_sc_heavy"/>
    <Add filter_name="buns2interface"/>
    <!-- <Add filter_name="dsasa"/> -->
    <Add filter_name="packstat"/>
    <Add filter_name="hbtolig"/>
    <Add filter_name="oversat"/>
    <Add filter_name="ligoversat"/>
    <Add filter_name="contact_molsurf"/>
    <Add filter_name="ddg"/>
    <Add filter_name="boltz"/>
    <!-- <Add filter_name="bsE_per_res"/>
    <Add filter_name="bs_farep_per_res"/>
    <Add filter_name="bs_faatr_per_res"/>
    <Add filter_name="bs_faelec_per_res"/>
    <Add filter_name="bs_fasol_per_res"/> -->
  </PROTOCOLS>
  <OUTPUT/>
</ROSETTASCRIPTS>

```
