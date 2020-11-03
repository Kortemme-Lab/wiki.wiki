## Spotting yeast from liquid culture on a plate.
- PCRs of yeast DNA (genomic or plasmid) work best from colonies. If your yeast is already on a plate, skip to (2).
- adapted from [Buratowski Lab Wiki](http://tfiib.med.harvard.edu/wiki/index.php/Spot_Testing_S._cerevisiae)

Steps:
1. Get some cells from exponentially growing culturesm say 5ml at OD600~0.8
2. Spin down (5 min, at least 2k rpm in tabletop centrifuge)
3. Re-suspend in 1ml ddH2O to wash, then re-suspend in 500 ul
4. Prepare serial dilutions if analyzing growth phenotypes
5. Spot 10 ul of each sample into a (labelled) spot on a grid.
6. Dry the plates 10-20 min at least. Can speed up by placing plates lid-off in a laminar flow or beside a lit flame.
7. Incubate

## Yeast Transformation with LiAc

### Prepping for Yeast Transformation 
1. Start a 5 ml cell culture by transferring 5 ml of yeast media (e.g. YPD) into glass conical tube(s) and inoculating the conical tube(s) with a single colony
    - Note: If yeast cells are grown in media without antibiotics, use careful sterile technique to not contaminate the cultures.
2. 	Grow the yeast cell cultures overnight at 30°C on the ferrous wheel incubator or shaker. 
3. 	The next morning, measure the O.D. of the cell culture(s) on the Simple Reads program at 600.00 nm and dilute the cell culture(s) down to a starting O.D. of 0.25. Dilute the cell culture(s) with the yeast media that was used to grow the cell cultures the night before.
4. 	Grow the diluted cell cultures back up to an O.D. of 0.7 (this usually takes about 4 hours). 

### The Transformation 
1. Transfer 50 ml of the cell cultures into conical tube(s) and centrifuge the tube(s) for 3 minutes at 3000 rpm. Be sure to use all of the cell cultures!
2. Pipette the supernatant out of the tube(s) and discard it. 
3. Re-suspend the pellet(s) in the conical tube(s) with 800 µl of H2O. 
4. Transfer the re-suspended pellet(s) into eppendorf tube(s) and centrifuge the tube(s) for 5 minutes at 3000 rpm.
5.Discard the supernatant and estimate the volume of pellet formed in a single tube. Match that pellet volume to the volume of H20 needed to re-suspend the pellet(s).
6. Pipette 50 µl of the re-suspended cells into new  tube(s). This transfer contains 25 µl of cells and 25 µl of water.
7. Spin the  tube(s) down again for 1 minute and 30 seconds at 3000 rcf. When centrifuge is complete, discard the liquid . 
8.Then, to each tube, add ingredients:
    - 36 uL of 1M LiAc
    - 10 uL ssDNA carrier (2 mg/ml), prepared by boiling for 5 min then placing on ice
    - 1 uL of plasmid (or 15 uL of PCR product)
    - 59 uL of H2O (or 44 uL if using PCR product)
    - NOTE: LiAc "loosens" the cells' membranes to allow the DNA into the cells. ssDNA aids the transforming DNA into the cells so transformation can take place within the cells
9. Next, re-suspend the pellet of cells gently
10. After, pipette 240 µl of 50% PEG 3350 in the tube(s) and VORTEX the tubes. Incubate 30 min at RT. 
11. Add 50 uL DMSO after incubation is complete.
12. Incubate the tubes in a 42C water bath for 40 minutes to heat shock.
    - Note: PEG is very viscous and thus, if it is added first, it becomes very difficult to re-suspend the cells evenly throughout the mixture, making transformation of the cells very difficult. PEG helps the cells stay in the mixture throughout, while minimizing gravity's affect. 
13. Once the last step is finished, spin the tubes down once more for 3 minutes at 3000 rpm. 
14. Dump the supernatant and re-suspend pellet(s) in 350 µl of yeast media.
15. Incubate cells at 30C for 4h to rescue from heat shock (this is critical)
16. Then, plate the cells on desired selective media and grow in a 30C incubator for approximately 3 days (or more). 
    - NOTE: Do not need to plate all of the cells, a quarter or a sixth is plenty.
17. After 3 days have elapsed, proceed to Yeast Colony PCR. 

## Colony PCR
- according to Tina, "the trick for good colony PCR with yeast is fresh yeast that is not overgrown and has never been in the fridge"

### Steps:
- Aliquot 40 ul of 20 mM NaOH into a tube
- Lightly touch a colony with a pipette tip, re-suspend in the NaOH. Solution should be slightly cloudy but still transparent. If it gets too opaque, you have too many cells and you'll have too much DNA for the PCR
- Incubate 20 min at 95C
- Spin down until you can see the cell pellet (can just use a small tabletop spinner, or a microcentrifuge)
- Use 1 ul of supernatant as a template in a PCR, 35 cycles
- Take 1 ul of PCR product, use as template for another PCR, 35 cycles
- Run gel to confirm band size

### PCR recipe:

Reagent          | Volume (uL) 
---------------- | ------
2x Master Mix    | 10
template         | 1
10 uM Rev primer | 1
10 uM Fwd primer | 1
H2O              | 7
**TOTAL**        | **20**

### PCR Protocol:
- 98C, 3 m
- Repeat 35x:
  - 98C, 30s
  - Ta, 30s
  - 72C, 60s
- 72C, 2m