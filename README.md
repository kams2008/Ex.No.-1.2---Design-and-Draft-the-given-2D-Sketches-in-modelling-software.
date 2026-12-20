# Ex.No.-1.2-Design and Draft the given 2D Sketches in modelling software.

## DATE: 28/09/2026

## AIM
 To sketch the given drawing with dimensions using fusion 360 tool.
 
## REQUIREMENTS
 1. Autodesk fusion 360
 2. Windows 10
 3. 16 GB of RAM (integrated graphics recommend 1 GB or more)
 4. 2.5 Mbps or faster download; 500 Kbps or faster upload 
 
 ## PROCEDURE
 1.	Start the sketch: Create a new sketch on the XY plane (Create Sketch, then select the XY plane). The origin is the center of the part.

 <img width="313" height="502" alt="image" src="https://github.com/user-attachments/assets/6a069ce6-2998-46e4-83de-e49f5ead4b08" />

 2. Add construction lines: Draw a horizontal and a vertical construction line through the origin (press X to toggle construction). These are your mirror axes.
 3. Draw the left side hole: Place a circle on the horizontal axis, 70 mm left of the origin. Dimension it Ø30. Add a concentric Ø40 circle around it for the boss.
 4. Draw the top-left hole: Place a circle 20 mm to the right of the side hole's center (horizontal dimension 20). Set its vertical distance above the horizontal axis to 50 mm, as in your drawing. By scale
 the image looks closer to 60, so check this against your source. Dimension it Ø30.
 5.Add the top-left boss: Draw a concentric Ø42 circle around that hole.
 6.Draw the bottom-left hole: Place it directly below the top-left hole, using the same 20 mm horizontal offset and an equal vertical distance. Add its Ø30 hole and Ø42 boss, or use the Mirror command (Sketch, then Mirror) about the horizontal axis.
 7. Draw the central rings: At the origin, draw the concentric circles: the large outer circle (about Ø80), the mid ring, and the inner Ø40 and Ø30 circles. Dimension each one.
 8. Draw the first slot: Between the two middle rings, draw a 6 mm wide gap using two lines from the center and the Trim command. This creates one curved slot segment (6.00 mm is the gap width).

<img width="302" height="455" alt="image" src="https://github.com/user-attachments/assets/cd233a16-b6cb-4b60-a34c-d755f511ea9b" />

9. Pattern the slots: Use Circular Pattern (Create, then Circular Pattern) on the slot geometry. Set the quantity to 6 and the angle to 360° to get the six segments around the center.
10. Draw the outer outline of the left side: Use the Line tool to connect the tangent points of the side boss (Ø40) up to the top boss (Ø42) and down to the bottom boss. Add tangent constraints so the lines touch the circles tangentially.
11. Add the concave notch: Between the top-left boss and the large central circle, draw an arc (Ø40 radius reference) tangent to both. Use the 3-Point Arc or the Fillet tool, then dimension it.
12. Repeat the notch at the bottom: Draw the matching tangent arc between the bottom-left boss and the central circle, or mirror it from the top.
13. Mirror to the right: Select all the left-side geometry (bosses, holes, outline, notches) and use Mirror about the vertical axis. This gives the right side, including the Ø40 side hole.
14. Clean up and fully constrain: Trim the extra circle segments where the outline meets the bosses. Check that the sketch lines turn black (fully defined) and add any missing dimensions or tangent constraints.
15. Finish and extrude: Click Finish Sketch. Select the outer profile, then use Extrude (E) to give the plate its thickness. Extrude the holes and slots as cuts if you want them through.

<img width="472" height="272" alt="Screenshot (105)" src="https://github.com/user-attachments/assets/104f6df3-768a-462c-a70d-f4edd649c8c8" />

 ## SKETCH
 
<img width="482" height="372" alt="image" src="https://github.com/user-attachments/assets/7dd6b132-8648-44de-9640-1c5c35d6a2f1" />


 ## OUTPUT

 <img width="557" height="392" alt="image" src="https://github.com/user-attachments/assets/581f51a0-14ce-4066-ba26-f43b0480f477" />

 
 ## RESULT
 Thus the given sketch is drawn and drafted using fusion 360 tool.
