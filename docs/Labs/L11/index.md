# A11 – Snap Fit Design for SLA

## Snap Fit Research and Modeling Principles:

## Snap Fit CAD Design:

## Preprocessing and 3D Printing:

# SLA Printing Documentation

## 1. Machine and Material
- **Printer:** Formlabs Form 4 (Mature Impala)
- **Resin:** Clear Resin

## 2. Build Orientation
The parts were positioned at approximately a 30-degree angle on the build plate. This orientation was selected to reduce large flat contact areas and allow supports to hold the parts during printing.

## 3. Build Plate Layout
Only my snap-fit components were placed on the build plate. No other student parts were included in the print.

## 4. Support Strategy
Automatic supports were generated using PreForm. These supports helped hold the parts in place during printing and prevent movement or printing failures.

## 5. Wall Thickness and Clearance
Wall thickness and snap-fit clearance were not recorded separately for this section.

## 6. Isotropic vs. Anisotropic
SLA resin is generally considered more isotropic than FDM-printed parts because it does not have the same pronounced differences in strength between print directions. The parts were printed at an angle of approximately 30 degrees.

## 7. Slicer Settings
- **Slicer:** Formlabs PreForm
- **Layer Height:** 0.050 mm (50 microns)
- **Support Generation:** Automatic
- **Build Orientation:** Approximately 30 degrees

## 8. Print Time and Build Volume
- **Print Time:** 1 hour and 18 minutes
- **Build Volume:** 18.84 mL

## 9. Print Setup Images
- **Figure 1:** PreForm screenshot showing the build orientation.
- **Figure 2:** PreForm screenshot showing automatic support placement.
- **Figure 3:** PreForm screenshot showing layer height, estimated print time, and material usage.
- **Figure 4:** Photograph of the completed SLA-printed snap-fit components.

## Post-Processing:
<img width="3024" height="4032" alt="IMG_6873" src="https://github.com/user-attachments/assets/cd8f3e17-fbcb-4e0b-b170-e0b359b942d5" />
<img width="4284" height="5712" alt="IMG_6875" src="https://github.com/user-attachments/assets/db3ae788-eb7a-4ac0-8805-f24ed2c67f59" />
<img width="679" height="520" alt="Screenshot 2026-12-09 121920" src="https://github.com/user-attachments/assets/92277682-24e4-4584-89bd-098cc4261146" />

### Curing Process
After the curing process, I noticed that the resin became less sticky and noticeably stiffer. The curing process helped the part fully harden and improved its overall surface feel. However, the increased stiffness also meant the snap-fit had less flexibility, making proper tolerances important.

### SLA vs. PLA Mechanical Differences
Compared to PLA, the clear SLA resin felt more brittle and less flexible. I was more cautious when assembling the snap-fit because I was worried that applying too much force would cause it to crack or break. PLA felt more forgiving because it could handle more bending during assembly.

### Surface Finish and Dimensional Accuracy
The final surface finish was very smooth, and the dimensions were close to the original CAD model. There were no major rough areas except around the locations where the supports were attached. Overall, I was impressed with the dimensional accuracy and surface quality of the SLA print.

## Validation:

<img width="3024" height="4032" alt="IMG_6994" src="https://github.com/user-attachments/assets/6e405f56-a2b3-4ec2-923b-c93927c2dd06" />


## Lessons Learned:
## Design Challenges
The biggest challenge I faced was determining the correct dimensions and clearances for the snap-fit. I had to make sure there was enough clearance for the two components to fit together while still being tight enough to stay connected. Too little clearance could prevent assembly, while too much clearance could make the connection loose. Finding the right balance was important to making the mechanism work properly.

## SLA Tolerances and Print Orientation
I learned that SLA printing produces parts that are very close to their intended CAD dimensions. However, proper tolerances are still necessary when designing moving components. Having enough clearance between parts is important to prevent binding and allow smooth movement. This project showed me how important accurate dimensions are when designing functional mechanical components.

## SLA vs. FDM Snap-Fits
I noticed that FDM snap-fits were easier to design and manufacture compared to SLA resin snap-fits. Resin was more difficult to work with because it is generally more brittle and does not handle repeated bending as well as FDM materials. This meant I had to be more careful with the geometry and clearances when designing the resin snap-fit to avoid cracking or damaging the part.

## Cost, Time, and Resources
The project took approximately 4 hours from start to finish. I used the Formlabs Form 4 printer with clear resin, and the overall material cost was very inexpensive. One issue I experienced was that the printer stopped halfway through the print even though there was still sufficient resin in the machine. Because of this, I technically had to reprint the model. This added some time to the project but gave me additional experience troubleshooting SLA printing.
