## Software list
### Chai
1. Get .sif file (9GB). The .sif file is also in our group folder
apptainer pull oras://docker.io/nicholasfreitas/chai-1:latest

2. Make environment according to chai-lab github details
- Make sure conda has the latest stable version of pytorch + cuda

3. Make a python script that will tell the model where your .fasta is and where to put outputs
```from pathlib import Path
import numpy as np
import torch
from chai_lab.chai1 import run_inference

fasta_path = Path("./my_system.fasta")

output_dir = Path("./outputs1")
output_cif_paths = run_inference(
    fasta_file=fasta_path,
    output_dir=output_dir,
    # 'default' setup
    num_trunk_recycles=3,
    num_diffn_timesteps=200,
    seed=42,
    device=torch.device("cuda:0"),
    use_esm_embeddings=True,
)
```
4. Make a shell script with the following command:
`apptainer run --nv chai-1_latest.sif python predict_structure.py`



## Make your own apptainers
add info here