Protocols on this page:

- [Expression and solubility test](#expression-and-solubility-test)
- [Chemical transformation and glycerol stocks](#chemical-transformation-and-glycerol-stocks)
- [Affinity protein purification](#affinity-protein-purification)
- [Ordering sequencing in Elim](#ordering-sequencing-in-elim)
- [Ordering from Twist](#ordering-from-twist)
- [Spotting yeast from liquid culture on a plate.](#spotting-yeast-from-liquid-culture-on-a-plate)
- [Yeast Transformation with LiAc](#yeast-transformation-with-liac)
- [Yeast Colony PCR](#yeast-colony-pcr)
- [Introducing insertions/deletions using Q5 master mix](#introducing-insertionsdeletions-using-q5-master-mix)
- [Gibson assembly mix prep](#gibson-assembly-mix-prep)
- [RbCl Competent Cell Prep](#rbcl-competent-cell-prep)

## [Expression and solubility test]
https://docs.google.com/document/d/15R-14rrS25R5wGI8xIB5GGtr7j11Io-RCvqFQIJrRjo/edit?usp=sharing
(please edit as needed)

Expression and Solubility Protocol
Goal of this experiment is to test whether or not a designed protein can 1. Be expressed and 2. Soluble in solution. This does not guarantee that a designed protein is functional and expression conditions are optimal. Further purification and characterization need to be done. 

Note: this experiment will express protein at 30 C. Proteins may prefer to be expressed at 37 C or 18C. If a protein or protein family member has been expressed before at those specified temperatures, then you can use those temperatures for the experiment, else the optimal temperature and time for expression can be determined in a future experiment. Just because you don’t see a desired band on the gel does not necessarily mean your design can not be expressed. 

Materials:
Plate that has colonies of BL21 cells with protein of interest
LB media (can be found in gel room)
(1000x stock) Appropriate antibiotics (can be found in big -20)
Culture tubes (can be found in the gel room) 
1.5 ml eppendorf tubes
Could also use PCR tubes
4x Leammli buffer with BME in it (Laemmli buffer is scattered around the lab)
We also have a 2x stock of Laemmli buffer 
Remember you have to add BME to your own stock. Following the directions on the Leammli bottle to make your own stock
IPTG (isopropyl β-D-1-thiogalactopyranoside) (1000x stock)
B-per (found on Amy/Eleanor/Lu’s bench)
4-20% gradient Precast SDS-PAGE gels (found in gel room)
Things to make the electrophoresis box to run gel (pieces should either be above the sink in the gel room or in a drawer in the gel room labeled as Protein gel Box)
1x SDS Running Buffer (gel room on a shelf shelf next to all the other buffers
Solutions for washing, staining, and destaining gels (all in the gel room. Coomassie is next to the microwave. Gel destaining solution is on a shelf text to all the other buffers in the gel room)

Procedure
Day 1
Set up a 5 ml LB overnight culture for every protein design that will be tested
Pick a single colony
Use appropriate antibiotics
Let the culture grow overnight in the shaker and to confluence at 37 C at an rpm around 250
Day 2 
Remove culter tubes from the shaker and inspect that the cells did grow up
If cells did not grow, re-do Day 1 and make sure that the proper antibiotics are used. If it continues to not grow, troubleshooting steps need to be taken and the plasmid needs to be checked (consider colony pcr)
Remove 100 ul from each culture tube and transfer into a 1.5 mL eppendorf tube. This will be your uninduced sample. 
LABEL THIS TUBE. I recommend date, design name, and then U.I. 
Pellet the cells at top speed either at any table top centrifuge for at least 30 sec.
Remove the liquid will trying not to disturb the cell pellet
Store this sample in the -20 or -80 until the next day
Depending on how the experiment will be done (i.e. which step 5 you do), this sample will either be your uninduced sample on the gel or a backup uninduced sample
(Optional) take some sample out and make a glycerol stock 
Remove 500 ul of cell culture into a cryo tube and add 500 ul of sterile 50% glycerol solution
Freeze stock in -80
Spin down the cell culture at 3000 g for 5 minutes and remove the liquid while trying not to disturb the cell pellet
Resuspend the cell culture pellets with fresh 5m LB media and make sure the appropriate antibiotics are added back in. 
Depending on how many designs you are testing, there are two ways you can precede. Use your best judgment on which method you want to use but just know the advantages and disadvantages of each.

5(a). (Proper way) For each resuspended culture tube, split the reaction into two culture tubes. Label one tube as the uninduced sample and the other tube as the induced sample. For the induced sample, add IPTG so the final concentration is 1x.

Example. You do step 4. You label the culture tube as uninduced. You take 2.5 ml of cell culture and place it in a new culture tube and you label that tube as induced. You add 2.5 ul of IPTG to the induced tube. You now have an uninduced tube that has 2.5 mls of cell culture with no IPTG and an induced tube that has 2.5 mls of cell culture that has IPTG
Pro: the uninduced sample will be a proper uninduced sample and will have the same OD as the induced sample
Con: This will require double the amount of tubes and will require special attention to which tube is which. Example: If you have 10 designs to test this will require 20 properly labeled tubes.

5(b). (Shortcut way) For each culture tube, add IPTG to a final concentration of 1x

Example: You do step 4. You add 5 ul of IPTG to each culture tube
Pro: less tubes to deal with. Also less chance of mixing up tubes
Con: Technically, the uninduced sample you collected in step 2  won’t have the same OD as the induced sample at the end 

6. Place culture tubes in the shaker at 30 C at 250 rpm and express for 8-16 hours (overnight is fine)

Day 3
Remove culture tubes from the shaker.
For each design grab 2 eppendorf tubes and label one tube as induced and the other tube as lysis
Example: date GFP I, date GFP lysis
For each eppendorf tube, add 100 ul of cell culture to the appropriate tube.
(Optional) Take your cell cultures, spin them down, remove the liquid, and store cell pellets in the -20 or -80. You can purify this pellet later to do a mini purification test
Spin down your eppendorf tube on a table top centrifuge. Max speed for about 30 secs. Enough to pellet the cells. Remove the liquid. For the lysis samples try your best to remove all the liquid without disturbing the cell pellet
Perform a quick cell lysis on the lysis samples using B-per.
B-pecr protocol can be found [here](https://assets.thermofisher.com/TFS-Assets/LSG/manuals/MAN0011343_BPER_Bacterial_Protein_Extract_Reag_UG.pdf) 
Resuspend cell pellet with 25ul of B-per solution to each sample
Incubate at room temperature for 10-15 minutes
After incubation, spin samples at ~17,000 g for 10 minutes
Collect the supernatant and place into a new well labeled eppendorf tube
Add Laemmli with BME sample buffer (the SDS dye buffer) to your uninduced, induced, and lysis samples
For the uninduced and induced samples, have the final concentration of the Laemmli buffer be 2X and the final volume be 100 ul
Reason we want a 2x buffer is because we are going to use the high concentration of SDS in the Laemmli buffer to help us lysis the cells for the induced and uninduced. In theory you could just use a 1x buffer but better  to be safe than sorry. 
Example: You have a x4 stock of Laemmli buffer. Resuspend the cell pellet with 50 ul of water. Add 50 ul of 4x Laemllie buffer for a final concentration of 2x with a final volume of 100 ul. Vortex solution
SEC suggestion: Resuspend the pellet in 16 uL water and 16 uL Laemmli buffer so that the volume/concentration is matched to the ‘lysis’ sample. If you load 10 uL of all samples on the gel (~30% of sample) you should be able to semi-quantitatively compare levels of your protein between samples. 
For the lysis buffer, have the final concentration of the Laemmli buffer be 1x and the final volume be ~32 ul. 
Example: You have a 4x stock of Laemmli buffer and the volume of the lysis sample is ~25 ul. Add 8 ul of Laemmli buffer to the lysis solution. Vortex solution. 
Place samples on a 95-98C heating block and let samples denature for about 15 minutes 
[Thermo](https://www.thermofisher.com/us/en/home/references/protocols/proteins-expression-isolation-and-analysis/sds-page-protocol/one-dimensional-sds-and-non-denaturing-gel-electrophoresis.html#:~:text=Heating%20Samples,5%20minutes%20for%20optimal%20results.) says you can denature for 5 minutes but since we want to lysis the cells I have found that 15 minutes works
During this time set up gel box for electrophoresis
Grab a Pre-casted 4-20% SDS-PAGE gel and assemble the electrophoresis box
[Here](https://www.bio-rad.com/sites/default/files/webroot/web/pdf/lsr/literature/10007296D.pdf) is a step by step guide to set up the box. Go to section 2.2 on page 9 
Key points are: Wash the precast gel, REMOVE GREEN TAPE AT BOTTOM OF GEL, remove the combs, wash the wells, and make sure that there are no leaks, and fill 
After samples have denatured, do a quick vortex and quick spin to collect any evaporated solution in the tube 
When samples are ready and gel box is set up, load Protein ladder and samples on the gel
5 ul of Precision Plus Protein Dual Standards (green top, and it is kept in the small fridge in gel room)
10 ul of your sample 
Suggested layout: Lane 1: Ladder, Lane 2: Design 1 uninduced, Lane 3: Design 1 induced, Lane 4: Design 1 lysate, Lane 4: Design 2 uninduced…
Run the gel at 125V for 1 hours or until  the dye front reaches the bottom of the gel
[Bio-Rad](https://www.bio-rad.com/sites/default/files/webroot/web/pdf/lsr/literature/10026447.pdf) says you can bump up the gels to 300V and run it for 20 minutes but please be careful if you are going to do this. THis may cause the gels to heat up and melt and may cause smearing of bands
Wash, Stain, and Destain gel
[Here](https://www.bio-rad.com/sites/default/files/webroot/web/pdf/lsr/literature/10026447.pdf) is how to break open the gel cassette (go to step 5)
[Here](https://www.bio-rad.com/webroot/web/pdf/lsr/literature/4307051.pdf) is a basic protocol of washing, staining, and destaining gel
Ask someone in the lab how they do things. There are more than one way to stain and destain gels. Choose your own adventure
FQA
How do I read this gel/how do I know things worked?
First you have to know the molecular weight of your protein design (remember that you will probably have an affinity tag and cut site and this adds weight). If you see a thick band in the induced lane that is about the right size as your protein and you don’t see a thick band in the uninduced lane, then this is evidence that your designed protein can be expressed. If you see the same thick band at the same size in the lysis lane then this is evidence that your protein is soluble. THIS IS GREAT! 
I see a band in the uninduced lane that is about the right size for my protein. Is this my protein?
!Yes! This is called [leaky expression](https://www.thermofisher.com/us/en/home/technical-resources/technical-reference-library/protein-expression-support-center/bacterial-expression-support/bacterial-expression-support-getting-started.html#:~:text=What%20does%20%E2%80%9Cleaky%20expression%E2%80%9D%20mean,expression%20of%20T7%20RNA%20polymerase.) and is common with BL21 DE3. As long as you see the same band in the induce and lysis sample, and those bands are thicker, you are all good
I am struggling to find a band that is the right size for my protein of interest/I think I see a band but it is not thick. Is my protein there?
Maybe. If you are struggling to determine if your protein is expressed then it could be three things. 1. Your protein can not be expressed 2. Your protein’s expression level is really low 3. You forgot to add IPTG. This experiment is not definitive if a protein can be expressed or not. To troubleshoot I would do a mini protein purification with the sample you saved in step 4 on day 3. You may find out that your protein did express just at low levels and you may need to optimize your expression. Consider expressing at different temperatures.
I see a band that is the right size for my protein in the induce sample but I don’t see the band in the lysis sample. Where did my protein go?
This result could be two things. 1. The protein aggregated and is in inclusion bodies 2. Something went wrong with the lysis step. I would take your sample from step 4 day 3 and redo the lysis step. Either consider adding more B-per or use sonication. After you lysis, spin, and collect the supernatant of  your sample, I would run a gel where one lane is the lysis pellet and the other lane is the lysis supernatant. If you only see your band in the lysis pellet lane then your protein has aggregated. Troubleshoot accordingly

TL:DR Procedure
Day 1
Start overnights in LB with appropriate antibiotics for all designs in culture tubes. Make sure designs are in BL21 DE cells
Place culture tube at 37 C 250 rpm

Day 2
Remove culture tubes from shaker and collect 100 ul of cell culture from each design and label tube as uninduced
Pellet cells, remove solution, and keep in -20
Pellet culture tubes at 3000 xg for 5 min
Remove solution, and add 5 ml of fresh LB and appropriate antibiotics
Add 5ul of 1000x IPTG to culture tubes
Place tubes in shaker set at 30 C 250 rpm and express for 8-16 hours

Day 3
Remove tubes from shaker
For each design collect two 100 ul cell culture samples. One tube will be your induce sample and other tube will be your lysis sample
Pellet both samples and remove liquid
Lyse the lysis samples
Resuspend cell pellet with 25 ul of B-per
Incubate at Room temp for 10-15 min
Spin at ~17,000 g for 15 minutes
Collect supernatant
Denature uninduced, induced, and lysis samples at 98C for 15 minutes
Uninduced and induced samples should have a final volume of 100 ul and 2x Leammli with BME buffer 
Lysis sample should have a final volume of 32 ul and a 1x Laemmli with BME buffer
Load samples on the gel
5 ul of Protein Ladder
10 ul of protein samples
Load samples on the gel and run at 125 V for about an hour or until dye front has reached the bottom of the gel 
Wash, Stain, and Destain gel

## [Chemical transformation and glycerol stocks]
https://docs.google.com/document/d/1yvBgWy5qZKOD9QvX9V2dHYkPLgI8CpZb00zXySUkbJk/edit?usp=sharing
(please edit as needed)
Chemical transformation and Glycerol Stocks/Overnights

This protocol is based off of this website (this all around a great website and should be looked at to learn more about the whole process of bacterial transformation): https://www.thermofisher.com/us/en/home/life-science/cloning/cloning-learning-center/invitrogen  -school-of-molecular-biology/molecular-cloning/transformation/bacterial-transformation-workflow.html#:~:text=With%20chemical%20transformation%2Cchemically%20competent,minutes%20in%20a%20polypropylene%20tube. 

Note: that most timing steps in the protocol can be flexible except for heat shocking!

Material:
Ice 
Chemically comp cells (can be made or purchased)
DNA (concentration 100 ng/ul or higher)
S.O.C media or LB media
Heat shock bath set @ 42C
Culture tubes
Appropriate antibiotics (for overnight cultures)
LB plate with appropriate antibiotics
Cryo tubes (for glycerol stock)
50% sterile glycerol solution (for glycerol stock)

Chemical Transformation Protocol
Grab chemically competent cells from the -80 freezer and thaw on ice
If doing a DNA mini prep later or making a glycerol stock grab Top10 cells
If expressing protein grab [BL21(DE3)](https://www.thermofisher.com/order/catalog/product/C601003) cells
You really only need about 25 ul of competent cells to do a transformation
If grabbing cells from the switch comp cells, each tube should be about 55 ul which is enough for two transformation so you can split the cells if doing more than 1 transformation
Add 1 ul of DNA to thawed cells and let it equilibrate for ~ 30 mins on ice
If DNA concentration is lower than 100 ng/ul considered higher volume of DNA
Do step 4 while equilibrating
Grab plates with appropriate antibiotics and warm them in the 37 incubator
Place cells with DNA in the heat bath set at 42C and let it sit for 45 sec.
Recover cells on ice for 2 min
Add 1 ml of S.O.C media to cells and tape it in the shaker set at 37 C at rpm 250 and let it recover between 30 min to 1 hour 
If you don’t have S.O.C media use LB media
Grab plates from incubator and place sterile glass beads on the plate
Min: 5 beads Max: 10-15 beads
Pipet up and down recovered media and plate 120 ul of solution
Place plate in the incubator @ 37 for overnight growth
Pull plate out the next day
Do not let plate grow longer than 24 hours

Making Glycerol Stocks
[This procedure is based of of this link](https://www.addgene.org/protocols/create-glycerol-stock/#:~:text=Most%20labs%20store%20bacteria%20in,begin%20your%20plasmid%20mini%2Dprep.)

After a transformation, it is always a good idea to make a glycerol stock. This can be used as a back up and also a place where you can go to make more plasmid (so you don’t have to transform again in the future). In this lab, we make glycerol stocks of top10 cells with your plasmid of interest. Reason being is that when you leave this lab and someone needs to re-make your plasmid, they can go to this glycerol stock, make more plasmid and then proceed with whatever. All this to say MAKE A GLYCEROL STOCK

Procedure:
Day 1
From the plate you transformed above, pick 1 colony and start a 5 ml overnight culture in LB media with the appropriate antibiotics
You can take a sterile pipette tip, scrap one colony and drop it in a culture tube
Set in the shaker at 37 C 200-250 rpm and let it grow overnight. DON'T LET IT GROW FOR MORE THAN 24 HOURS
Day 2
Grab the appropriate amount of cryo tubes and CLEARLY LABEL YOUR TUBE
I suggest, Initials, Date, name of design, plasmid vector, and cell line the plasmid is in
Ex. DWG, 2/2/22, LUCS 32, pet28a, Top10 
The [plasmid vector from TWIST](https://www.twistbioscience.com/sites/default/files/resources/2022-10/DOC-001048_ProductSheet_Genes_CatalogVectors_REV4_1-singles.pdf) tells people what antibiotic to use and an idea about the affinity tag, its location and if it has a cut site.
Cell line tells people if you should express protein or express plasmid
Top10 = plasmid 
BL21 = protein
Using sterile technique (i.e. next to a flame), add 500 ul of 50% of sterile glycerol to each cryo tube
People have used glycerol stocks ranging from 50%-25%. The key is that you want your final glycerol concentration to be around 15%-25%. So make the stock whatever you want. Just know that 100% glycerol is really viscus
Still using sterile technique (i.e. next to a flame), add 500 uL of your culture sample into the appropriate cryo tube making sure to pipette up and down
Store well labeled cryo tubes in the -80.
With the reset of the culture tube you can [mini prep](https://www.youtube.com/watch?v=We9_Ul8XQ6E) (also just google qiagen miniprep protocol and the first link is a pdf of the mini prep protocol), and then send the plasmids out for sequencing to check

## Affinity protein purification
https://docs.google.com/document/d/1_HHqOZmUGwI5xWMWUvjgHrf9rqVGrqivmdkO2dXWsFI/edit?usp=sharing
(please edit as needed)

TABLE OF CONTENTS

Affinity Protein Purification through immobilized metal affinity column (IMAC)	1
Background:	1
Lysing your sample and getting a Supernatant	2
Materials	2
General Procedure	3
General Tips people in the lab have found	5
Amy’s protocol for large batch His-tag purification:	5
Dominic’s protocol for purifying 5 mL culture tubes	6
Catherine’s protocol for Strep-tag purification	8


-------------------------------------------------------------------------------------------------------------------------------
Affinity Protein Purification through immobilized metal affinity column (IMAC)
The principle and general steps in this protocol can be applied to any affinity based purification. Your buffers will be different though.
 
Background:
This protocol is going through IMAC purification. In our lab this is typically done using Ni-NTA resin and assumes that your protein has a 6x-HIS tag. It is really important that your protein has a 6x-His tag because histidine will bind to nickel, so long as you are above Histidine’s pKa.  No neutral histidine, no binding.
 
There are four basic steps to any affinity-based purification.
Prepping and equilibrating the resin/column
Loading the resin/Column with supernatant
Washing the column to remove any unwanted protein and any nonspecific binding to the column
Eluting your protein off the column
 
For IMAC, the way we wash and elute our resin/column is to use different concentrations of imidazole (again at a certain pH). Imidazole looks like histidine, and therefore will compete to bind to nickel. A higher concentration of imidazole means it will out compete the His-tag and therefore your protein of interest will “elute” off the resin/column.
 
Why are you telling me all of this?
IMAC purification is a very useful protocol, but sometimes it does not work. The usual culprits of why it does not work are:
1. 	Your concentration of imidazole is off:
a. Too high and your protein is coming off too early.
b. Too low and your protein will stay on the resin.
2. 	Your buffers are not pH properly.
a. Both imidazole and histidine need to be above their pKa in order to bind to nickel
3. 	Mixed up the buffers, and eluted too early (this pretty much follows 1.)
a. If this is the case you can still recover! Just dilute your samples with wash buffer and throw it back on the column.
 

Lysing your sample and getting a Supernatant
This protocol is not going to go over how to lysis your protein. The reason being is that lysing is very dependent on the protein you have and how big your culture volume is. It is up to you to know how to lyse your protein. In our lab there are three main ways of lysing. 1. Chemical detergents 2. Sonication 3. Microfluidizer. However, there are many other ways to lysis your protein. Research on which protocol you should use. If using the sonicator or microfluidizer, please consult whoever is in charge of it to learn how to use these machines if it is your first time using it.
 
Once you have lysed your samples, you have to spin it down. ~18,000 x g for 30-45 min at 4 C should do the trick. Your supernatant must be clear before moving on! If it is not clear then transfer the liquid to a new tube and spin down again. You can either use the table top centrifuge to spin down samples. This takes the 1.5-2 ml tubes. We also have a floor centrifuge that is shared with the Krogan lab. The floor centrifuge uses 50 mL tubes. Please ask whose lab responsibility it is that oversees the floor centrifuge to see how to properly use it.
 
Materials
Ni-NTA resin
 This is kept in the refrigerator in the gel room
Remember that resin is kept in ETHANOL!! And that it is half the volume
 This means if you want 1 ml of resin you have to take up 2 ml slurry (resin + ethanol)
Also means you have to wash the resin with water first!
Gravity column or falcon tubes (or 1.5 ml tube)
 Gravity column = gravity column purification (explained below)
 Falcon tubes = Batch purification (explained below)
 Volumes of columns and tubes is dependent on how much resin you have
Equilibration Buffer
Low to none Imidazole + salt + Buffer
Example recipe: 50 mM Tris-HCl pH 7.5, 300 mM NaCl, 10 mM Imidazole pH 8
Your buffer can be different depending on what you want
Wash Buffer
Low Imidazole + salt + buffer (but higher than equilibration buffer)
Example recipe: 50 mM Tris-HCl pH 7.5, 300 mM NaCl, 25 mM Imidazole pH 8
Your buffer can be different depending on what you want
Elution Buffer
High Imidazole concentration + salt + buffer
Example recipe: 50 mM Tris-HCl pH 7.5, 300 mM NaCl, 300 mM Imidazole pH 8
Your buffer can be different depending on what you want
Tubes to collect each step
Ice
When your sample is not on the resin you should keep it on ice as much as possible
Cold prevents aggregation

General Procedure
This assumes you have lysed your samples, spun down the lysis, and have clear supernatant.
There are two ways to purify. One is to use a gravity column. The second is to do batch purification.[CLICK ON THIS PROCEDURE](https://assets.thermofisher.com/TFS-Assets/LSG/manuals/MAN0011700_HisPur_NiNTA_Resin_UG.pdf) by Thermo to look at the difference. Both ways have pros and cons and everyone has a preference. Read through the thermo protocol and talk with people in the lab to see which way will suit your needs. Regardless of which method you use, both gravity column and batch basically follow the same steps.
 
Another important note is that most purification protocols are based on bed volumes. A bed volume is how much volume of resin you have. For example, if I have 250 ul of resin that will equal 1 bed volume. When the protocol says to wash resin with 4 bed volumes that is equal to 1 ml (250 ul x 4 = 1 ml). The reason we do this is because the volume of the buffer you use is dependent on how much resin you use. How much resin you use is very dependent on how concentrated your sample is and how much sample you have. Ni-resin has a binding capacity of 60 mg/ml (this is a lot). There is no general rule on how much resin you need but here are some suggestions. THIS IS NOT PERFECT AND IS VERY VERY DEPENDENT ON YOUR SAMPLES!!!! Use your best judgment and past experiences.

5 ml culture volumes = ~125 ul resin
50 ml – 100 ml culture volumes = ~250 ul resin
100-500 ml culture volumes = ~ 500ul - 750 ml resin
1 L culture volumes = ~1 ml resin

RESIN CAN BE REUSED! Before throwing away resin, remember that you can reuse it! You can either wash it a lot with an elution buffer, then wash with water, and store it with 20% ethanol and keep it cold. This is really useful if you know you are going to do future purification of the same protein.  You can also strip and recharge resin. Look at the thermo protocol to learn how to do this. Don’t just throw away resin!


(do steps 1 and 2 while you are lysising and spinning your samples)
Wash resin with 2 bed volumes of water to remove ethanol
Discard liquid
Equilibrate resin with Equilibration Buffer for 2-3 bed volumes
Discard liquid
Add supernatant to resin
If you have a lot of sample add it to the resin in batches
Collect liquid if you would like to put on a gel
Add 5-6 bed volumes of equillibration buffer to the resin
Do this in batches. Don’t add all the liquid at once
Collect liquid if you would like to put on a gel
This step is optional but highly recommended. The main idea here is to essentially wash away all protein that will not bind to the column (i.e. equlibrate the column) leaving only specific and non-specific protein on the column. This just helps give you cleaner product in the end but you do run the risk of opentially losing some product. Use your best judgment.
Add 5-6 bed volumes of wash buffer to the resin
Do this in batches. Don’t add all the liquid at once
Collect liquid if you would like to put on a gel
Main idea is to remove non-specific binding
Add 3-5 bed volumes of elution buffer to resin
COLLECT LIQUID!!! This should have your protein of interest
Do this in batches, and keep samples separated at first until you have run a gel 
This will save you time later when you concentrate. For example, you did 5 bed volumes and collected each bed volume in a separate tube. The gel shows that only tubes 1-3 have protein. You can toss tubes 4 and 5 and that is less volume you have to concentrate
Run a gel of collected samples to see if you have protein, how clean it is, and qualitatively how concentrated it is.

General Tips people in the lab have found
If doing batch protocol, let the supernatant bind to the beads before spinning. Some people have let supernatant incubate overnight in the cold room
Some people also do this for gravity columns
If doing the batch protocol, remember to resuspend the resin once you have removed the supernatant and are adding a new buffer. 
If measuring the 280 signal, please be careful interpreting the 280 signal. [Imidazole can absorb around 280 nm](https://www.qiagen.com/us/resources/faq?id=6a331f4d-8716-4adf-992c-298fdddbb0be&lang=en) and since your elution buffer has a high concentration of imidazole this can throw off your 280 reading. Long story short if you see 0 absorbance THIS DOES NOT MEAN YOU HAVE NO PROTEIN. It might just mean your protein concentration is lower than the imidazole concentration and is getting washed out. ALWAYS RUN A GEL.




Amy’s protocol for large batch His-tag purification:

Materials
Equilibration buffer (50mM Tris pH=7.5, 300mM NaCl, 10 mM imidazole)
Wash buffer (50mM Tris pH=7.5, 300mM NaCl, 25mM imidazole)
Elution buffer (50mM Tris pH=7.5, 300mM NaCl, 250mM imidazole) - not needed if doing enzymatic cleavage
Enzyme cleavage buffer - depends on your enzyme
[Ni-NTA resin](https://www.thermofisher.com/document-connect/document-connect.html?url=https://assets.thermofisher.com/TFS-Assets%2FLSG%2Fmanuals%2FMAN0011700_HisPur_NiNTA_Resin_UG.pdf) 
[Enzyme capture kit](https://www.promega.com/products/protein-purification/protein-purification-kits/halotev-protease/?catNum=G6601) (ideal, but not needed if sample is only needed for the next few days)
Protein storage buffer - depends on downstream applications

Protocol 
Spin down cell pellet (8000g, 10min) and optionally freeze at -80C
Lyse the cells with sonication or detergent and add a protease inhibitor cocktail pill. Amy strongly prefers B-PER/Y-PER detergent-based lysis - sonication can result in a lot of denatured protein and higher MW impurities. 
Spin down lysate 18000rpm, 10min
While lysate is spinning down, prep your Ni-NTA resin. 
Add 2mL Ni-NTA resin slurry per 1L culture to a centrifuge-compatible tube
Add at least 2 resin bed volumes (aka half of the slurry volume) milliQ water and spin down 750 rpm 2-3min + decant to remove EtOH (decant either by carefully pouring out supernatant or pipetting)
Add at least 2 resin bed volumes of equilibration buffer, resuspend, and centrifuge + decant
Mix lysate supernatant with an equal volume of equilibration buffer (it’s ok to get some of the cloudy liquid - no amount of centrifuging will settle it) 
Pour supernatant onto beads and let proteins bind - 30 min-1 hour on a nutator at 4C ideally
Wash pellet 3X in 2 resin bed volumes of wash buffer (centrifuge 750g, 2-3min) 

For enzymatic cleavage:
Wash pellet 1X in 2 resin bed volumes of enzymatic cleavage buffer (centrifuge 750g, 2-3min)
Follow instructions from enzyme kit to cleave the His-tag off of your protein. Amy recommends doing a small scale test digest with 10ug of protein immobilized on the Ni-NTA beads in each condition (4x, 2x, 1x, 0.5x units of enzyme for 2h, 4h, 8h, 20h) because every protein is different. I have had to use up to 4x for 20h to get efficient cleavage. 
Prepare a fresh mL of Ni-NTA resin (wash with water, protein storage buffer)
Centrifuge cleaved protein solution and fresh resin separately
Repeat 3X:
Add supernatant from the cleavage reaction onto fresh Ni-NTA resin and invert to mix. Centrifuge and transfer to a fresh tube. 
Add 1 resin bed volume of protein storage buffer onto cleavage resin to increase yield 
Centrifuge “new” resin 2500 rpm, 5min and transfer the supernatant to a fresh tube
If using a cleavage capture kit, mix with cleavage enzyme immobilizing resin now. 

For eluting with the tag intact (not recommended unless you know for certain the tag does not interfere with protein structure/function):
Elute 3X with 1 resin bed volume of elution buffer.

Filter all of the collected supernatant from the fresh tube with a syringe into another clean tube
Concentrate/buffer exchange into your protein storage buffer with an appropriate MWCO Amicon column. Depending on how many spin downs you do, this may take a couple hours. 


Dominic’s protocol for purifying 5 mL culture tubes
Lysising samples:
This will depend on how many samples you have. I would recommend making the lysis buffer right before you have to lysis and to make extra. Below is an example of making a 20 ml lysis buffer for 18 samples. Adjust the volumes as needed.

20 ml Lysis buffer (1 ml per sample 18 samples)
    - (OPTIONAL) .2 ml of Lysozyme (100 mg/ml stock) final concentration 1 mg/ml. Please be careful when using lysozyme. Lysozyme has a MW of 15 kDa. So if your protein is around that size and you don’t wash the column that well then you can end up having lysozyme sticking around. Please use your best judgment. 
    - .2 ml of MgCl (1 M) final concentration 100 mM. This is needed for DNase
    - 2 ul of DNase (Could also use Benzenase which is a really really effective enzyme you only need a small amount of it. Please do not use a lot of it. 1U is defined as 37 ug DNA per min that is a lot. Use your best judgment.)
    - 19.6 ml of B-Per in Phosphate 
    - total Volume ~ 20 ml
Resuspended spun down culture tubes with 1 ml of lysis buffer and placed in a new eppendorf tube.
Incubated samples at 30 C for ~20 minutes occasionally agitate samples
Spin samples at max speed on table top for 30 minutes at 4 C
Collecture supernatant (super)
(optional but recommended) take 15 ul of super to be run on a gel 
Move on to purifying


Purifying sample:- 
Suggested MNC edits:
- Take pellet out of freezer, add protease inhibitor tablet, add ~500 uL (?) B-PER for 5 mL culture
- Resuspend and dissolve tablet/pellet by pipetting
- Transfer to 1.5 mL eppendorf
- Incubate 10-15 minutes RT
- Spin 10 minutes max speed
- prepared batch tubes with 150 ul of Ni-NTA resin (bed volume), washed with water and equilibrated with Equilibration buffer
	- Put resin in mct (microcentrifuge tube), add 2 bv water, spin 750 g 2-3 minutes, aspirate, add 2 bv equilibration buffer, spin 750g 2-3, aspirate
- Loaded lysate on resin, let them incubate on resin in cold room on a shaker for 15 minutes
- spin samples down at 800 g for 3 min (ANY TIME I SAY SPIN DOWN FROM NOW ON THIS IS THE PARAMS), removed super
- 1 ml of Equilibration Buffer to each tube and shake back and forth (6.6 bed volumes washed)
- spin samples and remove super
- 1 ml of Equilibration Buffer to each tube and shake back and forth (13.3 bed volumes washed)
- spin samples and remove super
- 1 ml of Equilibration Buffer to each tube and shake back and forth (20 bed volumes washed)
- spin samples and remove super
- 1 ml of Wash buffer to each tube and shake back and forth (6.6 bed volumes, 26.6 washed columns total)
- spin samples and remove super
- 1 ml of Wash buffer to each tube and shake back and forth (13.3 bed volumes, 33.2 washed columns total)
- spin samples and remove super
- 1 ml of Wash buffer to each tube and shake back and forth (20 bed volumes, 39.8 washed columns total)
- spin samples and remove super
- 500 ul of Elution buffer and shake back and forth (3.3 bed volumes)
- spin samples and collect super
- 500 ul of Elution buffer and shake back and forth (6.6 bed volumes)
- spin samples and collect super
- 500 ul of Elution buffer and shake back and forth (9.9 bed volumes)
- spin samples and collect super
- 500 ul of Elution buffer and shake back and forth (13.3 bed volumes)
- spin samples and collect super


Catherine’s protocol for Strep-tag purification
The general protocol from the strep-tactin resin manufacturer can be downloaded here: https://www.qiagen.com/us/resources/resourcedetail?id=0fadc040-86ad-4e31-bb58-7e83ceb77b72&lang=en
I generally follow the “Protocol: Batch Purification of Strep-tagged Proteins Using Strep-Tactin Superflow Plus”


Materials Needed:
Binding Buffer
Elution Buffer
Regeneration Buffer
Strep-tactin Resin
Gravity flow column

Buffers needed (store these in the cold room):
Binding Buffer: 
100mM Tris-HCl pH 8, 150mM NaCl, 1mM EDTA
To make 1 L of buffer:
30mL of NaCl of 5M NaCl
100mL 1M Tris-HCl, pH 8
2mL of 0.5M EDTA 
868mL water
Elution Buffer:
2.5mM desthiobiotin (DTB) in binding buffer (0.536mg DTB per 1mL of wash buffer)
this can be kept at room temp for ~ 1 day so should be made fresh for each purification
Regeneration Buffer:
1mM HABA (2-[4’-hydroxy-benzeneazo] benzoic acid) in binding buffer


Purification:
Prepare buffers.
I usually make the binding buffer ahead of time (and it can be stored for a while at 4C). 1 L should be sufficient.
To prepare elution buffer, add 0.536mg of desthiobiotin per 1 mL of buffer. This should be made fresh on the day of purification.
Lyse cells following whatever lysis method works for your cells (which can depend on things such as culture volume).
While spinning lysed cells, wash strep resin (if using new resin)
Add about ~125 uL resin for a 5mL expression or ~2mL of resin for larger scale expressions to a centrifuge-compatible tube.
Wash resin with 2 CV (1 CV = amount of resin you are using) of water to remove ethanol and spin down 750 rpm 2-3min. Discard liquid.
Equilibrate resin with 2 CVs binding buffer, spin down, and discard liquid.
Incubate the lysed sample with washed resin.
Ensure cellular debris in your lysed solution is FULLY spun out before adding it to the resin. The lysis should not be cloudy at all as this will make purification MUCH slower.
collect 15uL of liquid for a gel.
Add lysis to a tube with resin. 
Let proteins bind ~1 hour on a nutator at 4C.
After incubating, load the resin + lysis solution into a column with the bottom capped.
I do all my purification in the cold room as the resin manufacturer’s protocol suggests doing everything at 4C, though it may not be necessary. 
Remove the cap and collect flow-through.
Wash column with ~4x4 CVs binding buffer (to remove non-specific binding)
collect each wash fraction for gel (this will tell you if you are doing a sufficient number of wash steps to remove non-specific binding to the column/if you are losing a lot of your protein).
You can do more wash steps for cleaner protein.
Add 6x0.5 CVs elution buffer and collect fractions for each elution round.
Collect each elution fraction.
You can regenerate the strep column resin up to 5 times. To do so:
Make regeneration buffer:
1mM HABA (2-[4’-hydroxy-benzeneazo] benzoic acid) in binding buffer, which is ~24.2mg HABA per 100mL binding buffer.
Make pH 10.5 wash buffer (this helps remove the HABA).
Run 3x5CV regeneration buffer through column. The resin should go from an orange color when you first add the regeneration buffer to a deep red color (this means the HABA has replaced the DTB).
Run 2x5CV wash buffer.
Run 2x5CV wash buffer at pH 10.5.
This step should really help remove the color from the resin (the goal is to get the resin back to the initial white color. If it’s still pink, run a few more CV’s through it until it clears up. I also find pipetting in the column up and down a few times after adding the wash buffer helps).
Do not leave the resin in the pH 10.5 buffer for too long as it should not be left at a high pH.
Run 2x5CV wash buffer.
At this point, the resin should be white again.
Store resin in 2CV wash buffer at 4C. (It can also be stored in the regeneration buffer if you don’t have the time to do all of the regeneration steps).

## [Ordering sequencing in Elim]
https://docs.google.com/document/d/13P1Ic7cPaN3fHtChqDd_7kh_75eVxQmwQ_TVwXucj2g/edit?usp=sharing
Ordering Sequencing in Elim

General answers to questions can be found on this website: https://www.elimbio.com/services/dna-sequencing/ 

Go to https://www.elimbio.com/ 
If you do not have an account go to this link and fill out the form https://order.elimbio.com/onlineorder/registration.asp 
Click on Sequencing -> Fill out a New/Pending Order Form (where the red circle is)

Then click on “To create a new order form with a new order number. Please click here”
Fill out the two questions as needed 
WHen you click “Online ORder Form” It will ask you have many samples and if they are Premix or Non-Premix. If you are going to use Elims primers click on the “non-premix” tab
For the PO there is a table in the lab of which great you should be pulling from and there is a special PO number for Elim (and quintara). Use the appropriate PO.
If you do not have this table or have no idea what this is, ask someone in the lab and they can forward you the email
Fill out the form as needed
If using Elim’s primers click on the “Elim common primer” a new window should pop up and click on the primer you want to use. Go to this website to look at the primers that Elim. If you are going to use a specific primer a lot in the future you can contact Elim and they can have your primer in stock. We have some on file. If this interests you, reach out to Elim. 
There are these Green down arrows that will autofill a column to whatever the first row is. This is nice to have when you have a lot of samples
Once you are done filling out the form, click on submit, then there is an order verification page. If you are still happy with everything then click “Submit ORder Form now”
You will be given a confirmation page. YOU NEED TO PRINT OFF THIS PAGE!! I would print two copies. One copy for your records, other copy to be placed with your sample
Sample prep!!:
Place DNA samples in a PCR tube
Elim would like 50 ng/ul of 10 ul of DNA sample for plasmids. I give them 12- 15 ul just in case.
Number the PCR occurring to how you filled out the form. Ex. The 1st sample on the form is the first PCR tube so that PCR tube should be numbered 1 etc. 
Place samples and confirmation page from step 9 in a clear bag. Make sure the barcode is showing. 
Place the bag in the Elim folder outside of the wet label in 309.
YOU'RE DONE! YAY! Results should come in within 24 hours if you place your samples in before 3 pm (I think)


## Ordering from Twist
https://docs.google.com/document/d/1HGlJmbuJ454yYQbzGJEwpcF238NgIqk46xAlqrZPxJM/edit
How to order protein designs from Twist for bacterial expression
Input: the amino acid sequence of your design (and potentially your vector if you are not using one of Twist’s vectors) 

Make sure before ordering designs you have the following:
A folder with the PDBs of all your designs
A document describing in detail your design protocol and selection rationale
A spreadsheet with all of your design amino acid sequences 
(Generated by Twist - not needed beforehand but keep this with your other records) A folder of all your plasmid maps 
Upload all these documents to Box!

Create a Twist account and email our Twist representative ([emeschino@twistbioscience.com](mailto:emeschino@twistbioscience.com)) to be added to the Kortemme lab group 
Sign into your Twist account
Click “Genes” (if you are ordering designs on a small scale, i.e. not a library)

Name your project and click “Start New Project”

If you are ordering designs pre-cloned into an expression vector, select “clonal genes”. If you are ordering gene fragments to do the cloning yourself, select “gene fragments”. 

Select “amino acid sequence” and your import method of choice 

Choose E coli for the codon optimization table in the dropdown menu

Put an asterisk at the end of your sequence to signify a stop codon - they will NOT put one automatically
 
To change the vector or add flanking bases (if your design is too short) for all designs, select the box for all designs and click the Change Vector or + Flank 
For the flank sequence, I don’t think it matters too much what this is as long as there are not a lot of homologous repeats/secondary structure. Sometimes I will just take a portion of the non-coding plasmid backbone of a different vector. Add a cut site at the beginning of the flank (so you can still digest out your design if you need to) and put the flank after the stop codon (at the 3’ end).
For the vector, many of us have been using pET28a+ with an NdeI/XhoI cut site. It has the following structure: MET – 6X His tag – thrombin cleavage site – NdeI – [your design] – XhoI cut site – 6X His tag so you do not need to put the cut sites in manually. 


Download the genbank files of all your sequences
Double/triple check these in a plasmid viewer of your choice (e.g. Benchling) and keep them for lab records. 

Click “Continue” once you are sure the translation of your protein is correct (in frame, right sequence, all tags are present, etc.) and the complexity is “standard”. 
Select the “no additional fee” options. If you are just ordering a couple of designs, you can have them shipped in individual 2mL tubes for free. Otherwise I tend to use the 96-well PCR plate (I find it easier to pipette the samples from these). Typically I select “send everything” since the amount is usually varied regardless. 

Click “Request Quote”
Check out. Select the appropriate PO number for your project (check with Tanja if you are unsure) and use the following shipping address:

Agree to the terms/conditions and submit your order! DNA usually will be in the lab after 2 weeks.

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

## Yeast Colony PCR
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

## Introducing insertions/deletions using Q5 master mix

*Lu Hong*

*2021/02/05*

1. Design your primers using the [`NEBaseChanger`](http://nebasechanger.neb.com/#). Note the provided annealing temperature T<sub>a</sub> in particular.
   * For deletion, the program will design primers that linearize your plasmid, excluding the region to be deleted; for insertion, the insert will be attached to the 5' end of the forward primer (for ≤ 6 nt inserts) or split between the 5' ends of both primers (for > 6 nt inserts). The insertion length is limited by primer synthesis.
   * The basic idea is to generate a correct linear sequence using PCR, and then blunt-end ligate with a kinase and ligase.
   * More explanation is provided in the Q5 Site-Directed Mutagenesis Kit [product information page](https://www.neb.com/products/e0554-q5-site-directed-mutagenesis-kit#Product%20Information).

2. Set up the reaction mixture (see also [this page](https://www.neb.com/protocols/2013/01/26/q5-site-directed-mutagenesis-kit-quick-protocol-e0554) and [this page](https://www.neb.com/protocols/2012/08/30/protocol-for-q5-hot-start-high-fidelity-2x-master-mix-m0494)); bring the total volume to 25 &mu;L with nuclease-free water (ddH<sub>2</sub>O is sufficient in practice).
   * For a 4-5 kb plasmid, I usually use 10 ng of template. It may be necessary to setup a concentration gradient to optimize the condition for new plasmids.

Component | Target
--- | ---
Q5 2x master mix (NEB catalog # M0494S) | 1x
Forward primer | 0.5 &mu;M
Reverse primer | 0.5 &mu;M
Template DNA | 1-25 ng

3. Set up the PCR reaction

Seg. | # Cycles | Temp (&deg;C) | Duration | Note
--- | --- | --- | --- | ---
1 | 1  | 98 | 30 sec | Denature template
2 | 25 | 98 | 10 sec | 
2 | - | T<sub>a</sub> | 10-30 sec | 
2 | - | 72 | variable | 20-30 sec/kbp (< 6 kb) or 40-50 sec/kb (> 6 kb)
3 | 1 | 72 | 2 min | Final extension
4 | 1 | 4-10 | Hold |

4. Set up the KLD (kinase-ligase-DpnI) reaction; incubate at 37 &deg;C for 30 min.
    * NEB also sells premade KLD enzyme mix (catalog # M0554S), which claims to require only a 5 min incubation at room temperature.
    * Optionally, heat inactivate the reaction by incubating at 65 &deg;C for 20 minutes; not necessary for immediate transformation.

Component | Volume (&mu;L) | Note
--- | --- | ---
PCR product | 2 | No cleanup necessary
DpnI (20 U/&mu;L) | 2 | NEB catalog # R0176S
T4 PNK (10 U/&mu;L) | 1 | NEB catalog # M0201L (als see [this page](https://www.neb.com/protocols/0001/01/01/non-radioactive-phosphorylation-with-t4-pnk-or-pnk3-phosphatase-minus))
T4 DNA ligase (400 U/&mu;L) | 1 | NEB catalog # M0202L
10x T4 DNA ligase buffer | 1 | contains 10 mM ATP; NEB catalog # B0202S
ddH<sub>2</sub>O | 3 |

5. Transformation.
    * Because the PCR amplification is geometric, a successful PCR should results in relatively high transformation efficiency.
    * Following this protocol will still give you some colonies with the WT plasmid. As such I usually pick 4 colonies for sequencing.


## Gibson assembly mix prep

- Protocol for making homemade gibson assembly mix (AKA isothermal assebbly reaction mix). Ming previously prepared it, and for many years in the Kortemme Lab everyone was using it.
- Paper: Gibson, D. G., Young, L., Chuang, R. Y., Venter, J. C., Hutchison, C. A., & Smith, H. O. (2009). Enzymatic assembly of DNA molecules up to several hundred kilobases. Nature methods, 6(5), 343-345. https://www.nature.com/articles/nmeth.1318


### 5x isothermal assembly reaction buffer (assemble on ice):

- Reagents:
    
    From the paper | Actually used
    -------------- | -------------
    3 ml 1 M Tris-HCI pH 7.5 | 3 ml 1 M Tris-HCI pH 7.5 
    150 ul 2M MgCl2| 300 ul 1 M MgCl2
    60 ul 100 mM dGTP | 600 ul 10 mM each dNTP
    60 ul 100 mM dCTP |
    60 ul 100 mM dTTP |
    60 ul 100 mM dATP |
    300 ul 1M DTT 300 ul | 1M DTT
    1.5 g PEG-8000 | 1.5 g PEG-8000
    300 ul 100 mM NAD | 20 mg NAD 25
    ddH2O to 6 ml | ddH2O to 6 ml
    
- Prepare 320 ul aliquots (18), label these "5X isotherm buffer", and freeze (leave one to make assembly mix)

### isothermal assembly mix

- To one 320 ul aliquot of buffer, add:

    Volume | Reagent
    ------ | -------
    1.2 ul | T5 Exonuclease
    20 ul  | Phusion polymerase (NOT HOTSTART)
    160 ul | Taq ligase 
    700 ul | ddH2O

- Prepare 15 ul aliquots (-80) on ice in PCR tubes and store at -20C. 
- These should be good for up to a ~1 year. 

## RbCl Competent cell prep

Tina shared this [protocol](https://github.com/Kortemme-Lab/wiki/blob/main/resources/protocols/RbCl%20Chemically%20Competent%20Cells.pdf) for making competent Top10 E. coli cells for plasmid transformation (for cloning). Chris used it in May 2021 and got good transformation efficiency. It is very similar to the [McManus Lab Protocol](https://mcmanuslab.ucsf.edu/sites/mcmanuslab.ucsf.edu/files/Rubidium%20Chloride%20Competent%20Cell%20Protocol.pdf). 

## Materials

- TFB1:
  - 100 mM RbCl (MW = 120.92)
  - 50 mM MnCl2, 4xH~2~O (MW = 197.91)
  - 30 mM potassium acetate (KCH3CO2, MW = 98.14)
  - 10 mM CaCl2, 2xH2O (MW = 147.02)
  - 15% Glycerol
  - adjust to pH 5.8 with 1M acetic acid (0.2%, 1M CH3COOH), do NOT overshoot, filter sterilze, and store at RT but chill to 4C before use
  - **NOTE**: To avoid precipitation of MnO2 (brown colored solution or precipitate), dissolve everything except MnCl2 in 3/4 of the volume, adjust pH to 6.0 with acetic acid, add MnCl2 (dissolved in water), fill up with water nearly to the required total volume and then further adjust the pH to 5.8 if it is not already there. Avoid adding KOH (or any base) to a solution containing a Mn2+ salt!!
- TFB2:
  - 10 mM MOPS (MW = 209.3) or PIPES
  - 10 mM RbCl (MW = 120.92)
  - 75 mM CaCl2, 2xH2O (MW = 147.02)
  - 15% Glycerol
  - adjust to pH 6.5 with KOH, do NOT overshoot, filter sterilze, and store at RT but chill to 4C before use
- LB media and plates

## Steps

1. Culture bacteria
  - Streak/plate bacteria of choice on LB agar plate.
  - Inoculate single colony into 2.5 ml of LB + antibiotics (if used)
  - Incubate overnight in 37C shaker.
  - Subculture the overnight culture 1:100 by inoculating 1ml into 100ml of pre-warmed LB + antibiotics (if used) in a 250 mL erlenmeyer flask.
  - Grow at 37C until OD600 reaches 0.4 to 0.6 (~5h)
2. Collect and treat bacteria.
  - Cool the culture on ice for 5 min and transfer to a sterile, round-bottomed centrifuge tube
  - After this point, keep everything cold. Work in cold room and pre‐chill all supplies.
  - Pellet the cells by centrifugation 4000 x g, 4C, 5 mins.
  - Discard the supernatant, keep the tube with the pelleted cells on ice.
  - Gently resuspend the cell pellet in ice-cold TFB1 (30 mL for a 100 ml culture). Combine the resuspended cells in one bottle.
  - Incubate on ice 90 minutes at 4C.
  - Pellet the cells by centrifugation 4000 x g, 4C, 5 mins.
  - Discard the supernatant carefully, keep the tube with the pelleted cells on ice.
  - Gently resuspend the cell pellet in 4ml ice-cold TFB2.
  - Incubate on ice 15‐60 mins.
3. Storage
  - Aliquot 100 ul/tube for storage at -80C. Quick-freeze the tubes in LN2 or a dry ice/isopropanol bath
  - Store at ‐80C in freezer boxes without dividers.
