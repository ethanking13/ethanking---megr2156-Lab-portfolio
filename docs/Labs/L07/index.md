# A7 – Linkage Mechanisms

## Research:

## 1. Retractable Space Manipulator (2023 Patent)

**Source:** U.S. Patent US20230182285A1, published June 15, 2023.

### How It Works
This mechanism uses multiple interconnected links and hinges based on origami folding structures. The hinges allow the robotic arm to fold into a compact configuration and extend when needed. Its modular design allows engineers to adjust its length, bending angle, and direction.

### Industry Applications
1. **Aerospace:** Deployable robotic arms and equipment used on satellites and spacecraft.
2. **Manufacturing:** Extendable robotic arms used to reach objects in confined or difficult-to-access areas.

<img width="359" height="559" alt="Screenshot 2026-12-08 225311" src="https://github.com/user-attachments/assets/9f9c6999-b668-4e20-bb26-f18c593baaf9" />

[View Patent and Technical Drawings](https://patents.google.com/patent/US20230182285A1/en)

---

## 2. Origami-Inspired Robotic Gripper (2025 Research)

**Source:** Reprogrammable Gripper Through Pneumatic Tunable Bistable Origami Actuators, International Journal of Mechanical Sciences, published January 2025.

### How It Works
This mechanism uses folded origami structures and air pressure to control the movement of its gripping fingers. The structure has multiple stable configurations, allowing it to switch between different gripping positions. It can achieve five different gripping modes.

### Industry Applications
1. **Manufacturing:** Picking up and handling objects with different shapes and sizes on assembly lines.
2. **Medical:** Developing flexible robotic instruments that can grasp objects while adapting to different shapes.

<img width="647" height="502" alt="image" src="https://github.com/user-attachments/assets/fe0862f9-6115-4e88-89e4-f9b07d33e608" />

[View Research Article](https://doi.org/10.1016/j.ijmecsci.2024.109889)

---

## References

1. Zhang, Z., et al. (2023). *Modular Multi-Hinge Retractable Rigid-Flexible Coupling Space Manipulator Based on Origami Structure.* U.S. Patent US20230182285A1.  
   https://patents.google.com/patent/US20230182285A1/en

2. Zhang, C., et al. (2025). *Reprogrammable Gripper Through Pneumatic Tunable Bistable Origami Actuators.* International Journal of Mechanical Sciences.  
   https://doi.org/10.1016/j.ijmecsci.2024.109889

3. Wang, W., et al. (2024). *Design of Self-Deployable Origami Utilizing Rigid-Elastic Coupling Spherical Mechanism.* Mechanism and Machine Theory.  
   https://doi.org/10.1016/j.mechmachtheory.2024.105749



## Design:

## 1. Purpose
- The purpose of my design is to create a functional 3D-printed drawer that slides in and out of a mounting bracket attached to a desk.
- I chose this design because it is a practical application of linear motion and demonstrates sliding fits and mechanical tolerances.

## 2. Components

| Component | Function | Printed or Purchased |
|---|---|---|
| Desk mounting bracket | Attaches to the desk and supports the drawer while allowing it to slide | 3D Printed |
| Drawer | Slides into and out of the mounting bracket and stores small objects | 3D Printed |

## 3. Tolerances
- **Drawer-to-mounting bracket clearance:** 0.25 mm per side (proposed).
- The clearance was selected to allow smooth sliding without excessive friction or binding.
- Test prints will help determine whether the clearance needs to be increased or decreased.
- *Machinery's Handbook*, 32nd edition, can be used as a reference for selecting appropriate sliding fits.

## 4. Design Decisions

### Decision 1: Sliding Mechanism
- **Alternatives:** Sliding rails or rollers.
- **Chosen:** Sliding rails integrated into the two printed components.
- **Reason:** Provides a simple design with fewer components and easier manufacturing.

### Decision 2: Two-Piece Design
- **Alternatives:** One-piece design or separate mounting bracket and drawer.
- **Chosen:** Two separate components.
- **Reason:** Allows the drawer to move independently while the mounting bracket stays attached to the desk.

### Decision 3: Integrated Mounting Bracket
- **Alternatives:** Purchased metal mounting hardware or a custom 3D-printed bracket.
- **Chosen:** Custom 3D-printed bracket.
- **Reason:** Allows the design to fit the desk and drawer dimensions without requiring additional structural components.

## 5. Captioned Images
<img width="1565" height="728" alt="Screenshot 2026-12-08 230018" src="https://github.com/user-attachments/assets/19f1cdde-cf89-49df-97af-f5b062295940" />
<img width="1097" height="745" alt="Screenshot 2026-12-08 230052" src="https://github.com/user-attachments/assets/e4d5263b-51a0-470e-833f-17efe078b323" />
<img width="1083" height="681" alt="Screenshot 2026-12-08 230034" src="https://github.com/user-attachments/assets/f3e34a18-a415-45b8-8899-73b86a6f2fe1" />
<img width="1237" height="670" alt="Screenshot 2026-12-08 230123" src="https://github.com/user-attachments/assets/9b1a50d9-d130-4064-980c-7361701c63fe" />
<img width="1261" height="638" alt="Screenshot 2026-12-08 230135" src="https://github.com/user-attachments/assets/4fc47819-fb0e-4e42-9725-7e3070350783" />
<img width="1193" height="615" alt="Screenshot 2026-12-08 230148" src="https://github.com/user-attachments/assets/13aeb273-5835-49b4-8322-3f5983345f8c" />


## 3D Print:
<img width="3024" height="4032" alt="IMG_6970" src="https://github.com/user-attachments/assets/4eea57a9-1d18-48de-9a49-2926eef619d1" />
<img width="3024" height="4032" alt="IMG_6972" src="https://github.com/user-attachments/assets/bbc0fbab-1ace-4fe2-9495-84bfd642757a" />
<img width="3024" height="4032" alt="IMG_6971" src="https://github.com/user-attachments/assets/4a99d624-82ae-4894-9c03-2ef6a7610764" />


## Lesson Learned:

## 1. Time
The project took approximately 5 hours from start to finish. I spent 1 hour on research, 2 hours designing the CAD model, 1 hour printing, and 1 hour on post-processing and assembly. Most of the design time was spent making sure the drawer and mounting bracket fit together properly. The total time was about what I expected.

## 2. Biggest Mistake
My biggest mistake was with the CAD model itself. I struggled to get the dimensions and geometry correct so that the drawer and mounting bracket would fit together properly. I found the issues by repeatedly checking the model and realizing that certain dimensions and features were interfering with each other. I fixed these problems by making adjustments to the geometry and dimensions until both components fit and functioned as intended.

## 3. Tolerances

## 3. Tolerances
The clearances on my first print worked as intended. The drawer fit properly inside the mounting bracket and was able to slide in and out without binding. I would keep the same clearances for future prints because the initial dimensions provided a successful fit. No additional tolerance adjustments were necessary.

