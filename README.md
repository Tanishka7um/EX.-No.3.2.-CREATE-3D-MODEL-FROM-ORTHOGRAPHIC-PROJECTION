# EX No.3.2. CREATE 3D MODEL FROM ORTHOGRAPHIC PROJECTION
## DATE:05.11.2026
## AIM:
To create a 3D model from given orthographic projection.

## REQUIREMENTS:
1. Autodesk fusion 360
2. Windows 10
3. 16 GB of RAM (integrated graphics recommend 1 GB or more)
4. 2.5 Mbps or faster download; 500 Kbps or faster upload 

## PROCEDURE:
Step 1:Create Central Arch
Setup Units: Open Autodesk Fusion 360, create a new design file, and verify
under Document Settings that units are set to Millimeters (mm).
Select Sketch Plane: Click Create Sketch and select the Front
Plane (XY plane).
Draw Arch Profile: Sketch  the central arch profile with an outer radius of
R110mm along with the bottom internal rectangular undercut slot measuring
120mm wide and 60mm high.

<img width="708" height="502" alt="Screenshot 2026-11-06 163951" src="https://github.com/user-attachments/assets/5ac82289-981a-4091-81ba-ee62e302cac0" />

Extrude Profile: Finish the sketch, select Extrude (E), pick the profile, set it to
extrude symmetrically to a total width of 150mm, and set Operation = New
body

<img width="280" height="401" alt="Screenshot 2026-11-06 164035" src="https://github.com/user-attachments/assets/bca1348a-66e4-4b36-b4ca-eaadb8423169" />

<img width="850" height="687" alt="Screenshot 2026-11-06 164057" src="https://github.com/user-attachments/assets/45ea14b2-b4f0-4eb5-a09c-66ee75ac13e3" />

Step 2:Create Base-Flange Using Offset Plane
Create Offset Plane: Go to Construct > Offset Plane, select the
Top Plane (XZ plane) or the bottom reference plane of the arch, and input the
required offset distance to position it at the bottom base level. Click OK.
Sketch on Offset Plane: Select the newly created offset construction plane and
click Create Sketch.

<img width="310" height="421" alt="Screenshot 2026-11-06 164125" src="https://github.com/user-attachments/assets/ba877f35-bf03-41b6-a97a-bfd5c398a369" />

Draw Base Profile: Draw the outer footprint of the base plate: an overall
length of 420mm with rounded ends of radius R60mm and a total width of
150mm.
Extrude Base: Finish the sketch, select Extrude (E), pick the base profile,
extrude it upward to a thickness of 30mm, and set
Operation = Join.

Step 3:Create End Holes in the Base Flange
Select Sketch Plane: Select the top flat surface of the left or right base flange
extension and click Create Sketch.
Draw Circles: Draw circles of diameter $\emptyset 40\text{ mm}$
concentrically aligned with the R60 rounded arc centers on both ends of the
flange.

<img width="1017" height="512" alt="Screenshot 2026-11-06 165633" src="https://github.com/user-attachments/assets/1228ca98-720d-41e0-9753-61a9e19728d9" />

Cut Extrusion: Finish the sketch, launch Extrude (E), select both circle
profiles, set Operation = Cut, and set Extent = All to bore clean through the
30mm base flange.

<img width="280" height="427" alt="Screenshot 2026-11-06 170009" src="https://github.com/user-attachments/assets/dc89b5cc-c461-4293-baeb-62baba43a8fe" />

Step 4: Create Central Hole
Select Sketch Plane: Select the top curved apex face of the central arch
dome as your sketch plane and click Create Sketch.
Draw Circle: Draw a circle with a diameter of 20 mm centered precisely at the
midpoint of the arch

<img width="898" height="453" alt="Screenshot 2026-11-06 165930" src="https://github.com/user-attachments/assets/2be2ca08-7e84-4374-a416-2442440df44b" />

Cut Extrusion: Finish the sketch, select Extrude (E), pick the circle profile, set
Operation = Cut, and set Extent = All (or through the arch wall down into the
internal cavity)

<img width="280" height="427" alt="Screenshot 2026-11-06 170009" src="https://github.com/user-attachments/assets/5d071193-f328-4574-bcf3-563bc0a1ff35" />

<img width="803" height="627" alt="Screenshot 2026-11-06 170113" src="https://github.com/user-attachments/assets/412313a4-48f1-4e2e-9330-6b478bc17dba" />


## OUTPUT:

<img width="1058" height="742" alt="Screenshot 2026-11-05 134521" src="https://github.com/user-attachments/assets/ffb4de1e-9e85-4bab-be6a-2b987ee9871e" />


## RESULT:
Thus, 3D model is created from orthographic projection.



