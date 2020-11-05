This assay is based on the method described in Rocklin et al., Science, 2017. The protocol is adapted for 96-well-plate format and does not use deep sequencing as described in the paper.

# Materials

- Glycerol stocks / SD-CAA plates of EBY100 yeast cells transformed with plasmid of interest
- SD-CAA medium (pH 6.5)
- SG-CAA medium (pH 6.5)
- 1x PBS : 20 mM NaPi 150 mM NaCl pH 7.4 for trypsin reactions
- 1x TBS: 20 mM Tris,100 mM NaCl pH 8.0 for chymotrypsin reactions 
- 1x PBSF / TBSF: same as PBS/TBS, but additionally with 1 % BSA (Note: I used protease-free BSA)
- Myc-Tag (9B11) Mouse mAb (Alexa Fluor(R) 647 Conjugate) [Cell Signaling Technology]
- Trypsin-EDTA (0.25%) solution [Life Technologies], stored at stock concentration (2.5 mg/mL) at -20°C 
- α-Chymotrypsin from bovine pancreas as lyophilized powder [Sigma-Aldrich], stored at 1 mg/mL in TBS +100 mM CaCl2 at -20°C

# Yeast culturing and induction of display

1. Streak out EBY100 cells transformed with display vector (pETconV3 containing gene-of-interest) from glycerol stocks on SD-CAA plates
2. Incubate plates at 30 °C. Single colonies can usually be observed after 2-3 days
3. Start liquid cultures by inoculating 5 mL SD-CAA with one single colony from the plates. Incubate o.n. at 30 °C in a shaking incubator.
4. The next day, dilute 200 µL of the o.n. culture in 4.8 mL fresh SD-CAA
5. The next day, measure the OD600 at the NanoDrop and subculture cells at a starting OD600 = 1 in SG-CAA for inducing protein display and SD-CAA for non-induction controls

# Protease susceptibility assay

1. Measure OD600 of the induced/non-induced cultures at the NanoDrop.
2. Transfer culture volume corresponding to 50 µL of cells with OD600 = 1 to the well of a 96-well plate (For measurements at the Cytoflex cytometer in the Wells lab, round- or V-bottom bottom plates are suitable). This volume is equivalent to ca. 500,000 cells.
3. Pellet cells by centrifugation of plate (incl. lid) at 3270 g for 20 min at 4 °C.
4. Wash cells twice in 200 µL PBS for Trypsin / 200 µL TBS for Chymotrypsin by resuspending the pellet in buffer by pipetting, re-pelleting and pipetting out the supernatant. Use of a multichannel pipette and buffer reservoir is recommended. From here on, all centrifugation steps are done at 3270 g for 5 min at 4 °C.
5. Resuspend cells in 30 µL PBS for Trypsin / 30 µL TBS for Chymotrypsin reactions.
6. Initiate proteolysis by adding 30 μL of room temperature protease in buffer (PBS for Trypsin/ TBS + 100 mM CaCl2 for Chymotrypsin) and incubate the reaction at room temperature for 5 min.
7. Quench proteolysis by adding 140 µL of chilled buffer containing 1% BSA (referred to as PBSF or TBSF). Then, pellet cells as soon as possible.
8. Wash cells immediately in chilled PBSF / TBSF, repeat 3 times. In last step, resuspend with 100 µL PBSF (regardless if Trypsin or Chymotrypsin digestion was done beforehand)
9. Add 0.75 µL antibody (Myc-Tag (9B11) Mouse mAb (Alexa Fluor(R) 647 Conjugate) [Cell Signaling Technology]) to the 100 µL cells (1/133 antibody/cell suspension). Use a normal pipette for antibody addition, but mix samples by pipetting with multichannel pipette.
10. Allow staining of cells to process by incubating at room temperature for 20 min with mild shaking
11. Wash twice with 200 µL chilled PBSF. In last step resuspend with 200 µL PBSF
12. Proceed to cytometry measurements.

# Cytometry measurements

Note: For using the Cytoflex cytometer in the Wells lab, get in touch with Jeff Glasgow for instrument booking and introduction.

## Preparation

1. Make sure instrument is connected (lower left green light in the software); If not connected, switch on Power at back of instrument.
2. Confirm that there is sufficient sheath fluid (autoclaved Milli-Q H2O) in reservoir
3. Confirm waste reservoir has sufficient room left. If not, empty waste and add Bleach to ca. 10 % of the canister's height for 10% V/V when full.
4. Prepare for measurement by a) File/New_Experiment_from_template, or b) File/New_Experiment
5. If necessary, run system startup program after pipetting 250 µL deionized H20 into 3 clean wells of a plate and appropriate wells in software. IMPORTANT: Select correct plate type. THIS IS CRITICAL, AS THE WRONG TYPE COULD DAMAGE THE INSTRUMENT. Click Start. This will flush water through the instrument to get it ready.

## Measurement

Note: The following assumes that you set up a new experiment without a template

1. Click dotplot in horizontal panel on the top twice for two empty dotplots and histogram once for an empty histogram
2. In first dotplot, plot forward scatter FSC-A [A = Area under peak] (information on cell size) on x-axis vs. side-scatter SSC-A (information on shape/granularity of cells) on y-axis to gate intact cells away from debris
3. In second dotplate, plot forward scatter FSC-A on x-axis vs. FSC-H [height of peak] on y-axis to differentiate single cells from clumps of cells (A doublet of cells will have ca. double the area but the same height compared to a singlet)
4. In histogram, select APC-A on x-axis
5. Set acquisition settings, by clicking “Acquisition Settings” in left panel. Gains are set arbitrarily as default. Click “Recommended” as a starting place. However, as these are for mammalian cells, adjust them as appropriate. For new cell types, you would do this experimentally, but here are gain values that worked well for Jeff Glasgow: FSC: 241, SSC: 406, APC: 1590
6. Click Eject, put plate in holder, click Load
7. Click Plate, add your plate type (e.g. U-bottom 96-well plate), click OK. Select wells to measure. Set these as sample wells. Default settings are mixing for 3 s and back-flushing for 8 s. Uncheck boxes except FITC and APC. Set 10,000 events and time limit to 100 s, to avoid pumping air through the system. Start with flow rate of 100 µL/min. Click OK.
8. Run control samples to adjust gates. You can right-click on x-axis of histogram and then scale with Auto or custom settings. Draw polygon gates, optionally rename gates. The scatter gates are set to select live and single cells (see points 2 & 3). The gate for the stained population is set such that ca. 1 % of unstained pass it, i.e. just on the right side of the histogram for the negative control. Check the abort rate, which is usually between 1 and 2 % for yeast cells, although it depends on cell density.
9. After setting the gates, transfer the settings to the new samples to-be-measured in the plate menu. Click Acquisition settings and set 10,000 singlets.
10. Click Auto-Record to measure data for all samples

## Post-Measurement

1. Clean the instrument by selecting Cytometer/Daily-Clean and loading 250 µL of ddH20 each into five wells and 250 µL of cleaning solution each into three wells and running the instrument cleaning program, again taking care that the correct plate type is selected.
2. If necessary empty waste/add bleach to 10 % final V/V and/or refill sheath fluid

## Quick Analysis

1. Click the analysis tab in the vertical bar on the left.
2. In the panel on the top, select, select desired plots, e.g. overlay histogram and drag (multiple) samples of interests into the plots. Select desired quantity in the x-axis.
3. By copy/pasting the FSC/SSC plots and  APC-A histogram with set gates from the measurement to the analysis page and selecting the desired gated population in the header/title of the plots for the samples generated in step 2, the gates will automatically be applied to the new plots
4. Select the single cell population in the header of the overlay histogram. The axis can be adjusted, by right-click/property. The file can exported in emf format for presentation in PowerPoint or editing in Illustrator
5. To get a list of the median APC fluorescence and % of cells that pass the fluorescence gate, select the statistics icon from the header, then drag a sample into the rim of this panel. Then right click/statistics settings and select median APC in the middle panel and single cells as well as Myc+ cells in right panel. Click Apply to all tubes in both cases, then click OK. Finally, right click on the statistics box and select “export for csv file for all samples”.