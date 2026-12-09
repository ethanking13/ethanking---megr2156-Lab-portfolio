# A11 – Snap Fit Design for SLA

## Snap Fit Research and Modeling Principles:

## Snap Fit CAD Design:
### Design Intent

### Clip
<img width="795" height="815" alt="Screenshot 2026-12-09 114310" src="https://github.com/user-attachments/assets/82cddf07-c3ab-4e4c-b65c-78a255c0444c" />
<img width="703" height="860" alt="Screenshot 2026-12-09 114350" src="https://github.com/user-attachments/assets/eb0a1089-64a3-4b47-9def-3c27421438af" />

### Buckle
<img width="1083" height="602" alt="Screenshot 2026-12-09 114410" src="https://github.com/user-attachments/assets/3e3fb08c-4608-401e-ae02-9b7504466264" />
<img width="820" height="550" alt="Screenshot 2026-12-09 114418" src="https://github.com/user-attachments/assets/f838c439-ce74-4581-887a-cb4eb4aa9256" />
<img width="667" height="607" alt="Screenshot 2026-12-09 114429" src="https://github.com/user-attachments/assets/9c22785d-ecb2-4daf-833f-eed2561f0f1d" />
<img width="1767" height="723" alt="Screenshot 2026-12-09 114443" src="https://github.com/user-attachments/assets/e38b7b3d-319f-478a-9d5b-173d6d36a885" />
<img width="1191" height="497" alt="Screenshot 2026-12-09 114450" src="https://github.com/user-attachments/assets/3c9a00d1-afc8-41f0-8a97-11cb6c30bbd8" />
<img width="443" height="522" alt="Screenshot 2026-12-09 114507" src="https://github.com/user-attachments/assets/99c3ccbf-5d40-40c0-8228-d459e6bd0169" />

## Preprocessing and 3D Printing:
### Machine and Material
- **Printer:** Formlabs Form 4 (Mature Impala)
- **Resin:** Clear Resin

### Build Orientation
The parts were positioned at approximately a 30-degree angle on the build plate. This orientation was selected to reduce large flat contact areas and allow supports to hold the parts during printing.

### Build Plate Layout
Only my snap-fit components were placed on the build plate. No other student parts were included in the print.

### Support Strategy
Automatic supports were generated using PreForm. These supports helped hold the parts in place during printing and prevent movement or printing failures.

### Wall Thickness and Clearance
Wall thickness and snap-fit clearance were not recorded separately for this section.

### Isotropic vs. Anisotropic
SLA resin is generally considered more isotropic than FDM-printed parts because it does not have the same pronounced differences in strength between print directions. The parts were printed at an angle of approximately 30 degrees.

### Slicer Settings
- **Slicer:** Formlabs PreForm
- **Layer Height:** 0.050 mm (50 microns)
- **Support Generation:** Automatic
- **Build Orientation:** Approximately 30 degrees

### Print Time and Build Volume
- **Print Time:** 1 hour and 18 minutes
- **Build Volume:** 18.84 mL

<img width="935" height="438" alt="Screenshot 2026-11-09 185207" src="https://github.com/user-attachments/assets/a6a75c23-90a2-4669-9b68-fb47fa62b779" />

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
### Design Challenges
The biggest challenge I faced was determining the correct dimensions and clearances for the snap-fit. I had to make sure there was enough clearance for the two components to fit together while still being tight enough to stay connected. Too little clearance could prevent assembly, while too much clearance could make the connection loose. Finding the right balance was important to making the mechanism work properly.

### SLA Tolerances and Print Orientation
I learned that SLA printing produces parts that are very close to their intended CAD dimensions. However, proper tolerances are still necessary when designing moving components. Having enough clearance between parts is important to prevent binding and allow smooth movement. This project showed me how important accurate dimensions are when designing functional mechanical components.

### SLA vs. FDM Snap-Fits
I noticed that FDM snap-fits were easier to design and manufacture compared to SLA resin snap-fits. Resin was more difficult to work with because it is generally more brittle and does not handle repeated bending as well as FDM materials. This meant I had to be more careful with the geometry and clearances when designing the resin snap-fit to avoid cracking or damaging the part.

## Cost, Time, and Resources
The project took approximately 4 hours from start to finish. I used the Formlabs Form 4 printer with clear resin, and the overall material cost was very inexpensive. One issue I experienced was that the printer stopped halfway through the print even though there was still sufficient resin in the machine. Because of this, I technically had to reprint the model. This added some time to the project but gave me additional experience troubleshooting SLA printing.
