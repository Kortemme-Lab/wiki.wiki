---
title: Splitting PDB files into chains
permalink: /Splitting_PDB_files_into_chains/
---

    # Split pdb files into files containing each chain separately. E.g. 1HZ5.pdb creates 1HZ5A.pdb & 1HZ5B.pdb.
    # NOTE: only prints the ATOM records. ignores NMR structs. creates files in current dir.

    # Usage: splitchains.py <list of pdb files>

    # Added by Greg on 7/14/06