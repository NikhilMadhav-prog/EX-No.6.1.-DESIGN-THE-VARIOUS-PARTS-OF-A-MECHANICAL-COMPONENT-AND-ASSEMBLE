# EX-No.6.1. DESIGN THE VARIOUS PARTS OF A MECHANICAL COMPONENT AND ASSEMBLE

## AIM: 

To design and draft the given orthographic engineering drawing with accurate dimensions using Autodesk Fusion 360 and convert it into a three- dimensional solid model.

## REQUIREMENTS: 

→Autodesk Fusion 360 (Education License). 
→Windows 10 or a compatible Windows operating system. 
→Computer system capable of running 3D CAD modelling software. 
→Stable internet connection for accessing Autodesk Fusion services.

## PROCEDURE

**1. Creating a New Design**

Open Autodesk Fusion 360 and create a new Hybrid design. Start a new component-based design for modelling the robotic gripper. Save the project with a suitable file name.

<img width="1056" height="682" alt="Screenshot 2026-12-08 184506" src="https://github.com/user-attachments/assets/4f6e92a5-fa1d-4806-88d6-b1da6ec9e84d" />

<img width="1061" height="567" alt="Save" src="https://github.com/user-attachments/assets/aef3edfe-b78b-4140-8528-74007565ace0" />

**2. Creating the Base Plate Sketch**

Select the required plane and choose Create Sketch. Draw the outline of the base plate using the Line and other required sketch tools. Create the necessary mounting holes and the central circular opening using the Circle command. Apply the required dimensions using Sketch Dimension.

<img width="318" height="396" alt="Sketch Plane" src="https://github.com/user-attachments/assets/ab54badb-d365-41a6-9904-908f436c2f15" />

<img width="750" height="713" alt="Screenshot 2026-12-08 201934" src="https://github.com/user-attachments/assets/fd5912ab-fa58-455c-8f57-eafb3e041b99" />

**3. Extruding the Base Plate**

After completing the base plate sketch, click Finish Sketch. Select the closed profile and use the Extrude command. Set the extrusion distance to 3 mm to create the 3D base plate.

<img width="688" height="477" alt="Screenshot 2026-12-08 185240" src="https://github.com/user-attachments/assets/a5a468b1-12b9-454c-858d-e23c9793943f" />

<img width="772" height="433" alt="Screenshot 2026-12-08 192905" src="https://github.com/user-attachments/assets/d467ce86-fdfa-4662-9667-cf7950c88aaf" />

**4. Creating the Claw Sketch**

Create a new component and start a sketch on a suitable plane. Draw the claw profile using the Line, Circle and Arc tools. Include the circular portions and holes required for connecting the claw to the gear hinge and other components. Apply the necessary dimensions and constraints.

<img width="912" height="495" alt="Screenshot 2026-12-08 202049" src="https://github.com/user-attachments/assets/22de40ff-19d0-4926-a8a5-37ffc931a251" />

**5. Extruding the Claw Component**

Finish the sketch and select the closed claw profile. Use the Extrude command and provide an extrusion distance of 3 mm to convert the 2D sketch into a 3D solid component.

<img width="1040" height="597" alt="Screenshot 2026-12-08 192828" src="https://github.com/user-attachments/assets/c2c7cca3-2080-4b69-87b2-6e2ca47a1828" />

**6. Creating the Gear Hinge Sketch**

Create another new component and start a sketch. Draw the gear hinge profile using suitable sketching tools such as Line, Circle and Arc. Include the required circular holes for the joint connections. Apply the dimensions according to the given reference design.

<img width="757" height="458" alt="Screenshot 2026-12-08 202002" src="https://github.com/user-attachments/assets/26a838e1-1d97-4312-854f-a7c93947e414" />

**7. Extruding the Gear Hinge**

Finish the sketch and use the Extrude command to convert the gear hinge profile into a 3D component. Set the extrusion distance to 3 mm. Save the component for the assembly process.

<img width="621" height="468" alt="Screenshot 2026-12-08 192838" src="https://github.com/user-attachments/assets/c2f7a15c-4414-44cf-a1e8-92d26f51fae5" />

**8. Creating the Spur Gear**

Select the Utilities command > Add Ins > Script & Add-Ins in it run Spur Gear option from the available Fusion 360 tools. Enter the required gear parameters, including the module, number of teeth, pressure angle and other necessary specifications. Generate the spur gear with the required dimensions.

<img width="1327" height="852" alt="Screenshot 2026-12-08 212721" src="https://github.com/user-attachments/assets/dc03f3db-434b-42f1-8cdd-e41c0f6e3dd6" />

**9. Applying Dimensions to the Spur Gear**

Configure the gear parameters according to the reference design. The gear specifications include:
- Gear Module: 1.125
- Number of Teeth: 24
- Root Fillet Radius: 0.1 mm
- Gear Thickness: 3 mm
- Hole Diameter: 3 mm
Complete the gear creation process and verify the generated gear profile.

<img width="312" height="592" alt="Screenshot 2026-12-08 191630" src="https://github.com/user-attachments/assets/24e2b43c-224b-420c-9a38-3d1356c3432d" />

<img width="850" height="600" alt="Screenshot 2026-12-08 191832" src="https://github.com/user-attachments/assets/a9dc5ea9-af1e-42a5-a3b1-2e69fa4029e0" />

**10. Creating a handle for the spur gear**

Select line command and draw a 31 mm line away from the centre of the spur gear and draw two circles of diameter 3 mm and 8 mm connect the circles perpendicularly to the spur gear using line command .

<img width="730" height="526" alt="Screenshot 2026-12-08 202245" src="https://github.com/user-attachments/assets/458b7417-a939-43d6-9c91-03272a50a95e" />

**11. Extrude the spur gear handle**

Finish the sketch and select extrude command to make the spur gear handle into a 3D with a extrusion distance of 3 mm.

<img width="815" height="617" alt="Screenshot 2026-12-08 192809" src="https://github.com/user-attachments/assets/ccefd5a0-876d-427b-a1d7-412351a2c9bd" />

**12. Grounding the Base Plate**

Begin the assembly process by positioning the base plate in the required location. Right-click the base plate component in the Browser and select the Ground option. This fixes the base plate in position and prevents unwanted movement during assembly.

**13. Assembling the Spur Gears and Gear Hinges**

Use the Joint command from the Assemble toolbar to connect the spur gears and gear hinges to the base plate. Select the appropriate joint locations on the components. Choose the Revolute joint type to allow rotational movement around the selected axis.

<img width="665" height="515" alt="Screenshot 2026-12-08 182240" src="https://github.com/user-attachments/assets/88bc07a7-d028-4901-b8e6-a994c0ff5f69" />

**14. Connecting the Claws to the Gear Hinges**

Use the Joint command to connect the claw components to their respective gear hinges. Select the appropriate circular joint locations and choose the Revolute option. This allows the claws to rotate around their joint axes during the gripping operation.

**15. Completing the Revolute Joint Connections**

Continue the assembly process by connecting the remaining components using the Revolute joint option. Ensure that all the required components are properly positioned and connected. The revolute joints allow the gears, hinges and claws to rotate around their respective axes.

<img width="470" height="608" alt="Screenshot 2026-12-08 204002" src="https://github.com/user-attachments/assets/0127987b-9cdc-4ef2-a121-83c5e94be40c" />

**16. Creating a Motion Link Between the Spur Gears**

Initially, both spur gears can rotate independently because their revolute joints are not mechanically linked. To synchronize their movement, navigate to Assemble → Motion Link. Select the two revolute joints corresponding to the spur gears and confirm the motion link by clicking OK. This establishes a relationship between the rotational movements of both gears, allowing them to rotate together in a coordinated manner.

<img width="668" height="595" alt="Screenshot 2026-12-08 204141" src="https://github.com/user-attachments/assets/f97574eb-5818-4712-9b2e-c44405288528" />

**17. Applying Motion Limits to the Gear Rotation**

By default, the revolute joints may allow continuous 360-degree rotation. However, the robotic gripper requires a limited range of movement. Right-click the first revolute joint (Revolute 1) in the Browser and select Edit Motion Limits. Enable the motion limits and set the minimum angle to 90° and the maximum angle to 150°. Confirm the settings and verify that the gears and claws move within the specified angular range.

<img width="375" height="378" alt="Screenshot 2026-12-08 204221" src="https://github.com/user-attachments/assets/918ebeb7-053d-42f8-b34f-cd77ffff43fc" />

**18. Create a drawing file**

Choose Drawing > From Design, select a suitable sheet size, and place the front, top, and right 
views. Add an isometric view if needed to show the 3D shape clearly. 

<img width="1056" height="682" alt="New Drawing" src="https://github.com/user-attachments/assets/ba6141cb-9b8b-4328-8000-aa70a4adfd37" />

The Drawing was set to Manual for further processing.

<img width="493" height="541" alt="Drawing pop" src="https://github.com/user-attachments/assets/089246ee-5290-4323-971f-fd5518707ec1" />

**19. Add dimensions and save**

Add the required lengths, width and overall dimensions. Arrange the annotations so they are readable and do not overlap the part or one another. Check the drawing against the reference before saving the drawing file.

<img width="250" height="557" alt="Drawing Dimensions" src="https://github.com/user-attachments/assets/3b043a5d-74ce-4939-b4b5-39bf632d8504" />

#### INPUT

#### GEAR HINGE

<img width="1170" height="647" alt="Screenshot 2026-12-08 210547" src="https://github.com/user-attachments/assets/01ca6e25-28a9-4c46-a5c1-e94e851108fd" />

#### BASE PLATE  

<img width="1127" height="891" alt="Screenshot 2026-12-08 210514" src="https://github.com/user-attachments/assets/6b46e986-2754-463b-b04c-e42c5bf02976" />

#### SPUR GEAR

<img width="1255" height="712" alt="Screenshot 2026-12-08 210533" src="https://github.com/user-attachments/assets/dda8c2ec-d182-4190-9d7d-7670c5d8b5d4" />

#### CLAW

<img width="1321" height="750" alt="Screenshot 2026-12-08 210604" src="https://github.com/user-attachments/assets/d9a4174d-a3a4-44a0-a750-e007f783b767" />

#### ASSEMBLED VIEW

<img width="1367" height="812" alt="Screenshot 2026-12-08 192937" src="https://github.com/user-attachments/assets/985e9b93-ec5f-4572-b571-faddbe7795fa" />

## OUTPUT:

<img width="1920" height="1020" alt="Screenshot 2026-12-08 201748" src="https://github.com/user-attachments/assets/ed161cbe-89b1-47ad-bab3-b0da6eaec39b" />

<img width="1010" height="718" alt="Screenshot 2026-12-08 211345" src="https://github.com/user-attachments/assets/7f3eca8f-d530-4ede-b2bd-25d0a216fe54" />

## RESULT:

Thus, the 3D robotic gripper mechanism was successfully designed and assembled using Autodesk Fusion 360. Individual components were created using sketching and extrusion operations and assembled using Revolute joints. A Motion Link was applied to synchronize the movement of both spur gears, and motion limits were configured between 90° and 150° to achieve the required controlled gripping movement.
