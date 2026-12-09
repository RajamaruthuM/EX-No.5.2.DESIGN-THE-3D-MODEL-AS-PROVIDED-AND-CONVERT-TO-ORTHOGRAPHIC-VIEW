# EX No.5.2.DESIGN THE 3D MODEL AS PROVIDED AND CONVERT TO ORTHOGRAPHIC VIEW
## DATE: 17/11/2026

## AIM: 
To create orthographic view of given 3D model

## REQUIREMENTS: 
1. Autodesk fusion 360
2. Windows 10
3. 16 GB of RAM (integrated graphics recommend 1 GB or more)
4. 2.5 Mbps or faster download; 500 Kbps or faster upload 

## PROCEDURE:
1. Open a new file: Launch Autodesk Fusion 360 and sign in. Click File and select New Design, set the unit system to millimeter, gram and click Create New. Save the file at once using Ctrl+S with the name Table_Orthographic.

<img width="1036" height="588" alt="Fig01_Step1_New_Design" src="https://github.com/user-attachments/assets/cfb2f1b4-ca10-4962-a0fb-219ce3739835" />

2. Start a sketch: In the Solid tab, click Create and select Create Sketch. This opens the Sketch mode, where the 2D profiles of the model are drawn. Select the XY plane (top plane) as the sketch plane so that the table top is drawn in the top view.

<img width="678" height="696" alt="Fig02_Step2_Create_Sketch" src="https://github.com/user-attachments/assets/db876833-23c7-4290-b73b-1567de4c40fd" />

3. Draw the sketch and finish it: Draw the profile using the Line (L) or 2-Point Rectangle (R) tool and remove extra lines with Trim (T) so that all profiles are closed. Give the sizes using Sketch Dimension (D): the top is 30 x 30 and each leg is 2 x 2. Click Finish Sketch.

<img width="707" height="511" alt="Fig03_Step3_Line_Tool" src="https://github.com/user-attachments/assets/02ae6b5e-c74a-4360-b6e6-85844bcb75fd" />
<img width="1055" height="475" alt="Fig04_Step3_2Point_Rectangle" src="https://github.com/user-attachments/assets/8b0ef7e4-f217-44a2-b90a-9954fbea114a" />
<img width="212" height="293" alt="Fig05_Step3_Trim" src="https://github.com/user-attachments/assets/b314a465-d67d-46ce-b53d-d524fbf17c04" />
<img width="254" height="105" alt="Fig06_Step3_Finish_Sketch" src="https://github.com/user-attachments/assets/f11323b3-b1e0-44c1-9c13-41584cc5a2e6" />


4. Convert the 2D sketch into a 3D model: Click Create > Extrude (E), extrude the table top by 4 and each leg by 30 with the legs below the top, set the operation to Join and click OK. Check the shape using the ViewCube. If the parts are separate components, assemble them using Assemble > Joint (J).

<img width="646" height="686" alt="Fig07_Step4_Extrude" src="https://github.com/user-attachments/assets/fd6f7614-3d99-4b84-a4a7-0f55f1d9dd38" />
<img width="701" height="762" alt="Fig08_Step4_Joint" src="https://github.com/user-attachments/assets/4f4a2166-a61f-476b-a9f2-d42a0ac9de7c" />

5. Change from Design mode to Drawing mode: Save the 3D model, then select Drawing > From Design from the workspace drop-down. In the Create Drawing dialog box, select the table design, set the standard (ISO/ANSI), units, sheet size and scale, and click OK. A new drawing sheet opens.

6. Get the orthographic views: Place the Base View with Front orientation, then use Projected View to place the right side view and the top view. Add the isometric view if required. Add the centre lines and the dimensions (30, 30, 4, 30 and 2) using the Dimension tool, save the drawing and export it as a PDF.

## INPUT
![image](https://user-images.githubusercontent.com/113594316/199412055-fa1f658d-65f4-42c2-9c3c-78c93512e905.png)

## OUTPUT

<img width="1748" height="866" alt="Fig10_Output_3D_Model" src="https://github.com/user-attachments/assets/856c7f59-5a5a-4c05-a58e-ed49aadbd819" />

<img width="1112" height="785" alt="Fig09_Output_Orthographic_Drawing" src="https://github.com/user-attachments/assets/fd163892-78ce-459a-a5ac-fef1967784c7" />


## RESULT:
Thus, the given 3D model is converted into orthographic view.
