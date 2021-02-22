# Introduction
The CAD model of a robot is too complex to directly obtain a URDF from it and is divided into sub-assemblies following the assemblies logic and sequence, so does not respect the division into "links". It's necessary to obtain a model that is:

- geometrically simplified
- differently assembled
- with the correct masses and inertial matrix values of the sub-parts
- with additional frames (datum, axes, frames) to assemble the sub-parts

## Main steps and tools
The main workflow to obtain a URDF file starting from a CAD model is as follows:
`CAD (Creo) → SimMechanics (MathWorks) → URDF`

Hereafter a quick overview of the process main concepts, with reference links to the official documentation:

- [datums and frames](http://support.ptc.com/help/creo/creo_pma/usascii/index.html#page/detail%2FAbout_Using_Reference_Datums.html%23)
- [simplified representations](http://support.ptc.com/help/creo/creo_pma/usascii/index.html#page/assembly/asm/asm_two_sub/About_Creating_Simplified_Representations.html)
- [shrinkwraps](http://support.ptc.com/help/creo/creo_pma/usascii/index.html#page/assembly%2Fasm%2Fasm_three_sub%2FAbout_Shrinkwrap_Features.html%23)
- [mechanism](http://support.ptc.com/help/creo/creo_pma/usascii/index.html#page/simulate%2Fmech_des%2Foverview%2FMechanism_Design_and_Mechanism_Dynamics_Overview.html%23)
- [SimMechanics XML](https://it.mathworks.com/products/simmechanics/download_smxmlschema.html)
- [SimMechanics-to-urdf ](https://github.com/robotology/simmechanics-to-urdf)

## Assumptions regarding the base CAD model
The workflow described in this page is based on several assumptions regarding the source CAD model that is used to generate the simulation model. The main one is that the robot subassembly tree reflects the assembly structure. This, in turn, often results in sub-assemblies that comprise parts of different links.

## Differences between sub-assemblies and link geometries
A Creo assembly is not assembled with "mechanism" constraints because it would be too complex to manage and would require too much hardware resources. Moreover, the CAD model has to respect the robot's sub-assemblies mounting sequence and logic, and this implies that the subdivision in sub-assemblies does not correspond to the subdivision in link geometries.

# Preliminary concepts
In the following sections, we define the guidelines to generate a Mechanism model compliant with the iCub Tech Facility standards.

## Simplified Representations
The first part of the process consists of generating link geometries. This is done by **grouping together parts that move together** into single geometries.

![](http://wiki.icub.org/images/2/24/RobotAsmsVsLins.png)

To do this, the Creo Parametric feature of simplified representations is employed. In particular, every link will be represented by a corresponding simplified representation.

In selecting components, pay attention to not forget any part belonging to the link. As detailed in the following procedure, a best practice is to **include all the assemblies** containing at least one link part, and subsequently **exclude all the parts** not belonging to the link.

There are some components whose corresponding parts contain a joint within. As for example, the bearings and the harmonic drives.
<p align="center">
<img height="300" src="https://user-images.githubusercontent.com/15085666/77440664-d9ac2800-6de8-11ea-8779-9cf96196d9fd.JPG">
</p>

In this particular case, we decided **as a standard** that
- the whole bearing must be included in the link containing the outer ring.
- the harmonic drive has to be included in the link where it's main part belongs. Nevertheless, if it is possible to differentiate between its components, it is better to make the wave generator jointed to the motor shaft.

Finally, it is of fundamental importance that the mass of the Simplified Representation is equivalent to the mass of the real link.

## Additional datums
The CAD model shall be updated to contain also a series of datum geometries (axis, planes, frames) that will be used to generate the URDF model. Specifically, we have to create geometries that will be used to assemble the Mechanism model and define the corresponding joints and geometries that will be used to define the location of specific sensors of the robot.

These datums has to be created in the smallest assembly that "represent" the joint:

* a joint axis `joint_name_AXIS`
* a joint translation plane `joint_name_TR_PLANE` (perpendicular to the axis, it indicates in wich point of the axis the two links has to be)
* a joint reference plane `joint_name_RF_PLANE`  (trough the axis, moving with the joint it indicates how many degrees the joint rotates)
* a link frame `SCSYS_link_name` defined as follow:

    - X axis pointing forward
    - Z axis pointing up
    - Y axis to complete the right-handed triplet
    - one of the axes has to be coincident with the parent joint axis

when it's not applicable:

    - Z axis is the one pointing upwards at the most
    - X axis pointing forward at the most
    - Y axis to complete the right-handed triplet
    - one of the axes has to be coincident with the parent joint axis

N.B.

link frames could be created at e "local top level" (i.e. upperbody, right arm, legs....)

### Mechanism Assembling Geometries (MAG)
The geometries used to assemble the Mechanism model are of particular importance because of the unpredictability of the Shrinkwrap's mesh (see the Shrinkwrap section for more details), which makes not possible to rely on the resulting part geometries to define the joints.

Depending on the joint type, we employ mainly **planes**, **axis**, and **coordinate systems**. Each MAG is strictly related to a single robot joint. Furthermore, in order to avoid replicating the same geometries in all the robots top-level assemblies, we decided to add the MAG at the _joint lowest possible level_ in the robot model tree. Specifically, the _joint lowest possible level_ is so defined:
>Is the smallest assembly containing both a part of the "father" link (previous link in the kinematic chain) and a part of the "son" link (following link in the kinematic chain). It has to be unique, and this must be always verified.

NOTE: the _joint lowest possible level_ can not be a part because a part is often used in different subassemblies of the robot and would not be possible to assign unique labels/names to the MAG.

Eventually, it is really important to define a proper nomenclature for these frames, in order to easily retrieve them during the Shrinkwrap generation (see below in "How To Generate a Shrinkwrap" section).

### Sensors frames (SF)
Concerning the frames used to define the sensors position and orientation we can have:
   - The measurement frame of the accelerometers.
   - The measurement frame of the gyroscopes.
   - The measurement frame of the IMUs.
   - The measurement frame of the 6-axis Force Torque sensors.
   - The measurement frame of the center of the skin triangles.

These SF must be created at the _sensor lowest possible level_ to avoid duplicated names. This is fundamental because when we'll generate the SimMechanics model Creo needs to know which frame to export. The _sensor lowest possible level_ is defined as follows:
> it is the lowest possible level that allows avoiding to have duplicated values.

Eventually, it is really important to define a proper nomenclature for the SF, in order to easily retrieve them during the Shrinkwrap generation step (see below in "How To Generate a Shrinkwrap" section).

# Procedure
Let's see from an operative point of view all necessary steps to create the Creo Mechanism model and to generate the SimMechanics model.

## Preliminary Operations
Before proceeding, it is necessary to perform some preliminary operations:

1. Check the robot mass, verify the correctness of density and material parameters of all the sub-components and possibly main sub-assemblies;
1. Prepare a document that describes link and joints naming. As an example, these are the standards already defined for the iCub robot in [iCub_Model_naming_conventions](http://wiki.icub.org/wiki/ICub_Model_naming_conventions).
1. Identify all the links that contain six-axis force-torque sensors. These links shall be split at the sensor measurement frame in two parts and shall be assembled in the Creo Mechanism model using a fixed joint. As an example, the following picture shows the location of the sensor measurement frame and the resulting link division.
<p align="center">
<img height="350" src="https://user-images.githubusercontent.com/8970230/79969936-78807e80-8492-11ea-9da5-b8aaa9f1591e.jpg">
</p>
4. Prepare a document that describes the name and location of all the additional sensors.

## Define the Simplified Representations
1. Open the **top-level assembly** and create a new simplified representation (Simp Rep) to group parts. Name the simplified representation as: `SIM` _ `robot name` _ `name of the link that it represents`.

<p align="center">
<img height="350" src="https://user-images.githubusercontent.com/15085666/79769880-f62a7a00-832c-11ea-91b8-c09e7c3ec0ff.JPG">
</p>

2. Set the main assembly in "master rep" state, to ensure not to forget any of the parts.

<p align="center">
<img height="350" src="https://user-images.githubusercontent.com/15085666/79768968-cd55b500-832b-11ea-9584-3883e05289cf.JPG">
</p>

3. In the `Model Graphics` window set as "visible" all components in the "active" state.
4. Select all the components that belong to the link, and exclude all the parts that do not belong to the link.
Pay attention to include all the parts, including screws!
5. Name the obtained simple representation as to the interested link, adding the "SIM_" prefix to keep things tidy (refer to the subtree wiki page above) and save. 

### Add datums
1. Open the main assembly.
1. Open the proper simplified representation to add datums. Remember, they are related to **joints**.
1. Add datums we created [here](https://github.com/icub-tech-iit/cad-mechanics-public/wiki/Creo-mechanism-to-URDF#additional-datums) related to parent joint, child(ren) joint(s) and the link frame

### Add Sensor Frames
1. Open the main assembly.
1. Open the proper simplified representation to add frames. Remember, they are related to **links**.
1. Add frames with the proper nomenclature by adding a prefix related to the frame.
For the electronic boards and sensors frames, we decided the following standard:
  `SCSYS _ link name _ sensor name`.  
Possible `sensor name`s:
- `FT` - Force Torque sensor (either 45 or 58)
- `IMU` - Inertial Measurement Unit
- `DEPTH` - depth sensor
- `RGB` - classical RGB camera
- `ACC` - accelerometer
- `SKIN` - skin triangle center. In this case, each coordinate frame shall be oriented with the z axis normal to the skin surface (pointing outward) and x oriented along the main dimension of the skin-covered link (direction is arbitrary, but shall be consistent);

<p align="center">
<img height="210" src="https://user-images.githubusercontent.com/15085666/79837617-05074000-83b2-11ea-86fa-44320997dad6.JPG">
</p>

## Generate the ShrinkWrap
Here below the steps that are necessary to complete the task:
1. Open the main assembly.
1. Open the proper simplified representation that must be shrinkwrapped.
1. Save As - Type [ShrinkWrap](http://support.ptc.com/help/creo/creo_pma/usascii/index.html#page/assembly%2Fasm%2Fasm_three_sub%2FAbout_Shrinkwrap_Models.html%23)
1. Select the creation method (Faceted Solid).
1. Select the **quality** (6-9) (if the meshes are not well generated, try to decrease the quality)
1. Select the **references** (e.g. axis, planes, ...) (see [the rules](https://github.com/dic-iit/element_ironcub-design/wiki/ShrinkWrap-&-Creo-Mechanism-Rules) in the joints that have been decided and defined in the aforementioned passages with the "Include Datum References" > "Select Datum" option to assemble the robot mechanism afterwards.
1. Give it the same name of the SimpRep

<p align="center">
<img height="600" src="https://user-images.githubusercontent.com/15085666/77480275-ad60cd80-6e21-11ea-9a43-643b4153130c.jpg">
</p>

8. To include the correct datum references is really useful the "find" tool, after having properly named frames and references as previously described.
Hereafter we can see an example

<p align="center">
<img height="300" src="https://user-images.githubusercontent.com/15085666/78881720-7c0a1380-7a57-11ea-83a1-25dfc9873e49.JPG">
</p>

We want to include in the shrinkwrap the frames of the MTB boards.
   - select "Datum references" [1]
   - Click the "find" tool [2]
   - define a query and what kind of references you are searching for if necessary use asterisks [3]
   - select the references and include them in your shrinkwrap. [4]

<p align="center">
<img height="350" src="https://user-images.githubusercontent.com/15085666/81268811-b8299780-9048-11ea-8c54-e7bd9caf91ef.jpg">
</p>

9. Check the "Assign mass properties" checkbox
10. Uncheck the "Use default template" checkbox and select the correct **template**

<p align="center">
  <img height="600" src="https://user-images.githubusercontent.com/38210073/59039791-c2aa4280-8875-11e9-8a85-b7e2fa106e9f.png">
</p>

11. Browse the **sim_start_part.prt** file
<p align="center">
  <img height="600" src="https://user-images.githubusercontent.com/38210073/63421406-d2fba380-c408-11e9-8b43-bbd1e86fab55.png">
</p>

12. Select the **accuracy** (suggested value is fine).
13. For each link in the link list, we have to repeat the aforementioned procedure.
14. Avoid using mirror geometry but double-check that symmetric assemblies (left forearm and right forearm as for example) have same masses and inertial values!

## Create the Creo  Mechanism model
Create a new simulation mechanism and assemble the robot using the shrunk parts. Pay attention to assemble it as the original one.
* root link has to be the first part in the assembly
* link sholud be assembled using the datums we created (axis, transition plane, reference plane)
* joints has to be set in zero position

# From CREO Mechanism to URDF
After having obtained the CAD assembly file, we need to follow these steps:

1. Generate the XML SimMechanics model
1. Decrease the size of the meshes (if necessary, namely less than ~ 1 Mb in size)
1. Create the URDF

## Generate the XML
- Input: CAD assembly files (the Creo Mechanism model created in the previous section)
- Output: XML model description file and .stl mesh files

### Dependencies
- Matlab [version <= 2017a]
The version is important because from version 2017b the first generation CAD exportation has been deprecated
- Simscape Multibody Link Plug-In [version <= 5.0]
Follow [this guide](https://it.mathworks.com/help/physmod/smlink/ug/installing-and-linking-simmechanics-link-software.html) for the installation

### Steps to follow to Generate the xml file
1. Open the **CREO Mechanism**

1. Go to Tools\Simscape Multibody link\Settings
<p align="center">
  <img src="https://user-images.githubusercontent.com/38210073/63421866-9bd9c200-c409-11e9-9c66-92d04db2f469.png">
</p>

3. Select the **settings**
<p align="center">
  <img height="400" src="https://user-images.githubusercontent.com/38210073/61544296-71c96480-aa45-11e9-8863-0b68da2d4ffd.png">
</p>

4. **Export** the model selecting Tools\Simscape Multibody link\Export\Simscape Multibody First Generation (1G)
<p align="center">
  <img src="https://user-images.githubusercontent.com/38210073/63422090-04c13a00-c40a-11e9-9d1f-70f2546a18d1.png">
</p>

## Decrease the size of the meshes
If the weight of the meshes is relevant, it's possible to reduce their size using [MeshLab](http://www.meshlab.net/). [Here](http://www.meshlab.net/)\
[Here](https://www.youtube.com/watch?v=PWM6EGVVNQU) a YouTube Tutorial.
1. Import the single mesh
1. Select Remeshing, Simplification and Reconstruction\Simplification: Quadratic Edge Collapse Decimation

<p align="center">
  <img height="400" src="https://user-images.githubusercontent.com/38210073/63425160-3937f480-c410-11e9-9483-0e8e3e5b425d.png">
</p>

1. Press apply and the number of faces will be reduced to one half

<p align="center">
  <img height="400" src="https://user-images.githubusercontent.com/38210073/63425357-9d5ab880-c410-11e9-8f9b-d366766fecef.png">
</p>

1. When the desired reduction is achieved, save the new mesh

## Generate the URDF
To convert from the SimMechanics XML model to the URDF model we exploit the tool [simmechanics-to-urdf](https://github.com/robotology-playground/simmechanics-to-urdf), authored by Silvio Traversaro.

Input: SimMechanics XML model.
Optional inputs: .csv file with joint and actuator specifications, yaml configuration file.
Output: URDF XML file.
