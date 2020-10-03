Last updated 08 Jul 2016

This document will introduce you to the essentials of reproducible experiments:

# Inventory
If future you or colleagues can't find the plasmids and cells you used, it may be impossible to repeat your experiment and arrive at the same result. Therefore, biological materials should be carefully stored in a physical location that is described in a written document for future reference. The written record should describe all samples in the physical inventory, and all samples in the physical inventory should be included in the written record.

### Physical inventory
- These are boxes in the freezer.
- Duplicate samples. You should have two boxes: "Use Stock" and "Back Stock". The back stock is never touched, unless there is a problem or you need to create more of the use stock.

### Written record
- This is an excel spreadsheet or lab-maintained database (Would like a standard MySQL database with web front-end, but this doesn't currently exist)
- Describe the item and its location. Fill out as many fields as you can.

### What should be inventoried?
- Plasmids - Plasmids should be sequenced before placing in inventory.
- Cell strain glycerol stocks
- Primers - Due to the inexpensive nature of primers, a physical inventory is ''not'' required, and electronic inventory is optional.

### What happens when we publish a paper?
All plasmids and cell lines in the paper should be submitted to Addgene. The inventory document should be updated to include Addgene IDs.

### Plasmid inventory fields
- ID ("p" + your initials + number)
- Backbone name
- Genes
- Inducer
- Resistance (bacterial, yeast, mammalian, etc)
- From whom you got the plasmid
- Physical location
- Notes (for example, excitation/emission for fluorescent proteins)
- Sequencing data (ab1 file)
- Full sequence file
- Paper reference
- Date sample prepared
- Who deposited into inventory
- Our lab publication

### Cell line inventory fields
- ID (your initials + "c" + number)
- Parent strain
- Genotype (chromosomal modifications)
- Plasmids carried (plasmid description, plasmid IDs from plasmid inventory)
- From whom you got the cell line
- Notes (e.g. special growth conditions such as temperature sensitivity, auxotrophy, antibiotic resistance)
- Paper reference
- Physical location
- Date sample prepared

# Protocols
This has been said a million times, but we're all guilty, so: **WRITE DOWN YOUR PROTOCOL.**

### There are two kinds of experiments
- Custom: Write down the entire protocol in full, before starting. Carefully record any changes at the time they occur.
- Standard: Repeating a standard protocol, such as a transformation. Write down the type of experiment.

### What kind of information should a protocol include?
Tanja often notices that methods sections do not include essential information because it seemed obvious at the time. Therefore, it is useful to have someone else who does similar experiments read your protocol and tell you what critical information is missing for replication. Here are some things that might not seem obvious when doing the experiment, but are essential for reproducibility:
- Date everything - protocol, materials, results files.
- Sequence plasmids before using them. In some cases, sequence plasmids at the end of the experiment.
- For materials used, record the following:
  - Chemicals: Chemical name, manufacturer/product number, lot#/date
    - Example: Matt Eames once repeated 3 months of experiments because he discovered that his results were dependent on the lot# of the mineral oil used to cover cells during growth.
  - Biological materials: Inventory id (see above), date sample prepared (fresh transformation, inventory tube date), etc
- Instrument parameters (in many cases you can copy/paste)
Even if a journal doesn't want the entire protocols/methods, our lab should store a copy of full supplemental materials on the lab website.

### Tracking protocol evolution
Protocols change over time. Unless you're doing the exact same thing every time, make a new copy of the protocol for each instance of the experiment, and update it with all changes. Due to the number of details required for an accurate protocol, and the tendency for protocols to evolve, many experimentalists maintain a digital lab notebook. If you'd like to maintain a paper notebook as well, you can easily print digital files and tape them into your notebook. 
- **Make a new copy of the protocol for each instance of the experiment and connect the data to the protocol.**
- **Have a digital system for protocols.**
- When someone asks you for a copy of your protocol, give them the current version, not the original from five years ago for which you've changed half the steps.

# Replicates
For an experiment to be reproducible, it must have enough data to be reasonably confident of the result. We recommend planning experiments to include both biological and technical replicates to achieve confidence for each individual experiment. 

- **Biological replicates**: Grow separate instances of the same organism, under the same conditions. For example, picking 3 colonies from a plate and culturing them separately would constitute 3 biological replicates. 

- **Technical replicates**: Analyze a single sample multiple times at the end of the experiment. For example, a fluorescent sample could be split into 3 cuvets, each measured once, to constitute a technical replicate.
