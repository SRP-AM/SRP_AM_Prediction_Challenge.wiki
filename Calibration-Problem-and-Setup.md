# Problem Statement
*Given all the input and output data, create a model/simulation that would match the provided results. Data to be matched are:*

1. Temperature histories
2. Displacements and deformations
3. Residual Stress

This will serve as a calibration for the [challenge problem](https://github.com/SRP-AM/SRP_AM_Prediction_Challenge/wiki/Challenge-Problem).

# Geometry
## Calibration Geometry
The calibration problem geometry is known as a *curl bar*. It consists of a long sheet of material with one axis significantly longer than the others.
The purpose of this shape is to magnify the distortion in one direction and allow for direct measurements with classic shop tools. The shape printed on a base plate is shown in the figure below:

![Basic Curl Bar](https://user-images.githubusercontent.com/7451908/182220100-e88222d4-b667-4eb1-9f06-6c7521eaa78e.png)

The location of this printed zone is symmetric with respect to the build plate. The entire measurement data set is provided for the computational model calibration.

## Curl Bar Dimensions
<img src=https://user-images.githubusercontent.com/7451908/182220210-859b88ff-9372-4f32-9913-5cff81bfbe89.jpg width="800">

Approximate dimensions are shown in the figure above. The printed zone (red) size is approximately $10\times 48\times 503$ mm. The base plate is approximately $12.70 \times 101.60 \times 600.00$ mm.

## Curl Bar Coordinate System
### Origin
The origin for the system geometry is located on the top center of the base plate.

<img src=https://user-images.githubusercontent.com/7451908/182220299-552a2e0b-c802-41c9-bacd-81d938423179.jpg width=500>

### Coordinate System
This coordinate system is visualized below:

<img src=https://user-images.githubusercontent.com/7451908/182220317-a4993895-832e-40ff-b649-50ca9cc4599e.jpg width=500>

## System Geometry.
Below we present an overview of the system geometry.
Note that more detailed geometry information is provided in the [CAD models repository](https://github.com/SRP-AM/SRP_AM_Prediction_Challenge/tree/main/CAD/CalTask) (for example, the number of clamps is different).

![system geometry](https://user-images.githubusercontent.com/7451908/182220971-39a284d8-5de1-4aea-940d-1137f462ded6.jpg)


# Materials
##  Overview

- **Feedstock Material**:
  - Material: ER70S6 Lincoln electric wire (specifically - L59 by Lincoln nomenclature).
  - Diameter: 0.045”.

  The corresponding document is in the repository or available [here](http://www.lincolnelectric.com/assets/global/products/consumable_miggmawwires-superarc-superarcl-59/c4104.pdf).

- **Base Plate Material:** ASTM A108, note that additional tensile test data is available in the repository.
- **Table Material:** ASTM A36
- **Support Bars Material:** ASTM A108
- **Toe Clamping Material:** Steel
- **Welding Blanket Material:** Carbon fiber. Specific material files [in the repository](https://github.com/SRP-AM/SRP_AM_Prediction_Challenge/blob/main/Other/WeldBlanket.pdf).

##  Literature
Participants are encouraged to select the material properties best suited to their analysis method.
Here we include a non-exhaustive list of potential resources.
The first and second resources provide data for the machine used for challenge builds.

1. [“Towards an integrated experimental and computational framework for large-scale metal additive manufacturing”](https://www.sciencedirect.com/science/article/pii/S0921509319308433) by Hu, et. al. \cite{hu2019towards}
2. )[“Correlation of microstructure and mechanical properties of Metal Big Area Additive Manufacturing”](https://www.mdpi.com/2076-3417/9/4/787 by Shassere et. al. \cite{shassere2019correlation}
3. ["Simulation of tack welding procedures in butt joint welding of plates"](http://files.aws.org/wj/supplement/WJ_1985_10_s296.pdf) by Jonsson, Karlsson and Lindgren. \cite{jonsson1985simulation}
4. ["Numerical simulation to study the effect of tack welds and root gap on welding deformations and residual stresses of a pipe-flange joint"](https://www.sciencedirect.com/science/article/pii/S030801610500089X), by Abid and Siddique. \cite{abid2005numerical}
5. ["Three-Dimensional finite element analysis of temperatures and stresses in a single-pass butt-welded pipe"](https://asmedigitalcollection.asme.org/pressurevesseltech/article-abstract/112/1/76/419724/Three-Dimensional-Finite-Element-Analysis-of) by Karlsson and Josefson \cite{karlsson1990three}
6. ["Investigation on welding distortion of combined butt and T-joints with 9-mm thickness using FEM and experiment"](https://link.springer.com/content/pdf/10.1007/s00170-014-6268-7.pdf) by Manurun et. al. \cite{manurung2015investigation}
7. ["Metal big area additive manufacturing: Process modeling and validation."](https://www.researchgate.net/profile/V_Oancea/project/Additive-Manufacturing-Process-Simulation/attachment/5960063a4cde26a9e5d096e2/AS:513608737976320@1499465274001/download/mBAAM_atScienceInTheAgeOfExperience_ChicagoMay2017.pdf?context=projectUpdateDetail) by Simunovic et. al. \cite{simunovic2017metal}
8. ["Scaling Up Metal Additive Manufacturing Process to Fabricate Molds for Composite Manufacturing."](https://www.sciencedirect.com/science/article/pii/S2214860419303008) by Hassen, et al. \cite{hassen2020scaling}
9. ["Effective residual stress prediction validated with neutron diffraction method for metal large-scale additive manufacturing"](https://www.sciencedirect.com/science/article/pii/S026412752100304X) by Nycz et. al. \cite{Nycz2021}


##  Wire and as deposited properties essentials
The following table gives an overview of the wire and as-deposited properties.
Here we consider the following specific setting: SUPERARC&reg; L-59&reg; and AWS A5.18/A5.18M.

### Wire Properties
|**Property** | **Values** | **Notes**|
|------------|------------|------------|
| Yield Strength MPa (ksi) | 460(67) | 90\% Ar/10\% C02|
| Tensile Strength | 570(83) | 90\% Ar/10\% C02|
| Elongation \% |	25 | |
| Composition |	0.06-0.15\% C, 1.40-1.85\% Mn, 0.80-1.15\% Si, 0.035\% S max, 0.025\% P max, 0.50\% Cu max, 0.15\% Mo max, 0.03\% V max | |
| Density lb/in3 | 0.283 | |
### As-deposited properties
|**Property** | **Values** | **Notes**|
|------------|------------|------------|
| Yield Strength MPa | 360 ± 7 MPa	| Steady state, isotropic|
| Tensile Strength |	475 ± 4 MPa	| Steady state, isotropic|

Note that more details on "as-deposited" properties can be found in "Correlation of Microstructure and Mechanical Properties of Metal Big Area Additive Manufacturing" \cite{shassere2019correlation}.

##  Temperature-dependent mechanical properties
Temperature dependent true-stress/true-strain constitutive data was reported in a previously published simulation study on the same ORNL Big Area Additive Manufacturing process using the same L59 Lincoln Feed wire (ER70S7 by AWS) \cite{Nycz2021}.
However, in that sudy, the same temperature-dependent properties appear to have been used for the printed wall, the base plate, and the table.

For the current challenge, a limited number of tensile tests were performed at three temperatures on tensile bars extracted from the as-printed material.
The tensile axis of the specimens was aligned along the long-axis of the printed calibration structure, perpendicular to the build direction.
Here we provide limited data for tensile bars extracted from both the Calibration weldment and from the Challenge weldment.
Since the deposition conditions (specifically the scan path) were different for the two geometries, we note in the following table the differences in tensile behavior.

### Limited Tensile Bar Data

|**Sample name** | **Area (mm^2)**| **Temp (C)** |	**UTS (MPa)** | **Gauge Width (mm)**	| **Gauge Thickness (mm)** | **Extensometer Length (mm)**|
|--|--|--|--|--|--|--|
| Calibration RT | 11.83 | 27 | 636.58 | 5.97 | 1.98 | 30.22|
|Challenge RT | 11.83 | 27 | 532.47 | 5.95 | 1.99 | 30.97|
 |Calibration 200C | 11.78 | 200 | 604.32 | 5.94 | 1.98 | 31.68|
 |Challenge 200C | 11.83 | 200 | 527.32 | 5.97 | 1.98 | 31.81|
 |Calibration 400C | 11.99 | 400 | 520.38 | 5.96 | 2.01 | 26.94|
 |Challenge 400C | 11.63 | 400 | 463.68 | 5.97 | 1.95 | 32.30|
 |Challenge 550C | 11.77 | 550 | 257.26 | 5.99 | 1.96 | 32.02|

### Strain-Stress Curves
Corresponding strain-stress curves are visualized below. The original data is included in [WAAM Results revBLB.xlsx](https://github.com/SRP-AM/SRP_AM_Prediction_Challenge/blob/main/ResidualStress/CalTask/WAAM%20Results%20revBLB.xlsx).

<img src=https://user-images.githubusercontent.com/7451908/182223331-0481b244-5184-48db-b634-2bac83fa7bee.jpg width=600>

The team thanks Dr. Jay Caroll and Todd Huber for providing this experimental data.


# Printing System MBAAM

##  Overview:

- **Equipment:** The samples were printed using ORNL’s MBAAM (Metal Big Area Additive Manufacturing)  prototype machine. MBAAM is a GMAW (MIG) based deposition process using a 6 degree of freedom robotic arm, a modified welder, and advanced software to create parts.
- **Linear Deposition Rate (arm speed):** 16”/min
- **Wire feed speed:** 200”/min
- **Shielding gas:** Ar/CO2 (98/2\%)
- **Welding mode:** STT (Surface Tension Transfer) synergic. Exact settings in the repository.

- **Slicing Software:** MBAAM uses in house  created software for path creation (ORNL Slicer). It accepts STL geometry  and outputs G-Code–based deposition path.
- **Units:** This project uses units native to the hardware/software. Any conversions should be done by the participants on their own.


##  System control modes:
The system can operate in **constant deposition rate** (open loop) or **compensation mode** (closed loop).
For the latter, it adjusts its deposition rate in real time to compensate for material flow, slicing inaccuracies, temperature expansion or deformations to deliver the required geometry.
During this project the *open loop* mode was used.


##  Hardware:
- **Power Source:** Lincoln Electric Power Wave R450
- **Torch:** Swanneck WH652T STD 22D S22645 523
- **Torch orientation:** Vertical (see image below).
- **Wire stickout:** 12mm (distance from the torch tip to the end  of the wire). This value is maintained constant throughout the process.
- **Robot:** ABB 2600
- **DAQ system:** NI CRIO 9035


<img src=https://user-images.githubusercontent.com/7451908/182223925-952f0e06-1f14-4b4b-aa53-fe20b3c75cb9.jpg width="600">

# Clamping and base plate
A visual of the clamping and base plate set up is included here.
Note that this figure is not exact, and precise clamping geometry is provided in the CAD repository.

<img src=https://user-images.githubusercontent.com/7451908/182253918-3ddf008d-07b4-4ecb-917c-d492f21916e0.png width=600>

The base plate dimensions are: 0.5” thick, 24” long, 4” wide.
Recall our [previous visualization](https://github.com/SRP-AM/SRP_AM_Prediction_Challenge/wiki/Calibration-Problem-and-Setup#curl-bar-dimensions) of the dimensions of the base plate and curl bar (in mm).
A blanket was used to insulate the plate from the table, with specifications  provided.
The clamping was done all around the base plate, with the bolts tightened to 30ft*lb of torque.
The repository includes the following relevant files: [the models for the clamps ("CLAMP.SLDPRT")](https://github.com/SRP-AM/SRP_AM_Prediction_Challenge/blob/main/CAD/CalTask/ModelledAfterPrinting/Accessories/CLAMP.SLDPRT), a [model of the underlying table](https://github.com/SRP-AM/SRP_AM_Prediction_Challenge/tree/main/CAD/CalTask/ModelledAfterPrinting/Table%20Assembly), and [camera pictures of the actual setup](https://github.com/SRP-AM/SRP_AM_Prediction_Challenge/tree/main/Pictures).


# Instrumentation
##  Temperature
For temperature data, the setup had 10 thermocouples: 4 thermocouples on each long side and 1 on each short side as pictured below.

<img src=https://user-images.githubusercontent.com/7451908/182222817-4f3d5125-0389-4bd8-b2ae-1483627fd309.png width=600>

Two additional thermocouples were included: one for the table and one for the ambient air.
This results in a total of 12 thermocouples, numbered as in the figure below.
These thermocouples were firmly mounted with a screw. 
A [CAD file](https://github.com/SRP-AM/SRP_AM_Prediction_Challenge/blob/main/CAD/CalTask/ModelledAfterPrinting/Accessories/Thermocouple.SLDPRT) with the exact thermocouple locations is included in the repository.

<img src=https://user-images.githubusercontent.com/7451908/182222942-db5e4284-e918-4703-a115-d0c62823e811.jpg width=600>

The temperatures, deposition starts, and stops were recorded at 1s resolution.
Thermal blankets cover the wires and the support plates and extend to the edge of the build plate as visualized below.

<img src=https://user-images.githubusercontent.com/7451908/182223028-c4bbe1b4-2bb7-454e-bf4f-a90ce4e7ec25.jpg width=600>

##  Power
For this setup, one can assume constant power as it does not fluctuate significantly.
For the temperature data, power was logged indirectly (via the current and voltage) at one second intervals.


##  Deformation
Deformations/warping were recorded after clamp release.
A graph of the resulting curvature is provided in the repository.
Below is an example of a deformed plate.

<img src=https://user-images.githubusercontent.com/7451908/182222199-0e1df5ed-a64a-44d2-a7ec-26043ecf3a22.jpg width="600">

# Slicing/Toolpath
For the calibration problem, the printed curl bar has four layers of even thickness.
Each layer is approximately 2.3mm of nominal thickness (recall [the approximate dimensions of the completed curl bar](https://github.com/SRP-AM/SRP_AM_Prediction_Challenge/wiki/Calibration-Problem-and-Setup#curl-bar-dimensions) above).
Each layer has 1 path of continuous deposition, called a *bead*.
Here, the distance from bead center to bead center is 4.5mm, as below.
We also give the approximate bead dimensions on a cold plate.

<img src=https://user-images.githubusercontent.com/7451908/182221933-a451e269-51de-4d37-bb14-aa38d4463141.jpg width="300">
<img src=https://user-images.githubusercontent.com/7451908/182221962-b939eb53-cc25-49f0-966d-ffd7e39cc01f.png width="300">


The figure below outlines the planned material deposition patterns, or bead patterns, for each layer.
The yellow bead indicates the starting bead for the layer.
Note that the path direction changes from layer to layer.
The bead deposition pattern is called *infill*--this term is used in the remaining discussion.
For the calibration case, each layer has 10 *long* segments (the deposition pattern fills the length of the curl bar).
This is an important distinction between the calibration problem and the challenge problem, since the challenge problem deposition pattern fills the width of the curl bar in short segments (see section \ref{Section: Challenge Overview}).
[The G-code](https://github.com/SRP-AM/SRP_AM_Prediction_Challenge/tree/main/CAD/CalTask/ModelledForSlicing/STL_GCode) (XYZ coordinate description) is included in [CAD/CalTask/ModelledForSlicing](https://github.com/SRP-AM/SRP_AM_Prediction_Challenge/tree/main/CAD/CalTask/ModelledForSlicing)

<img src=https://user-images.githubusercontent.com/7451908/182221830-602f8e2a-db8e-4dce-a23b-2f554b9d4361.jpg width="800">

# References
[1] M Abid and M Siddique. Numerical simulation to study the effect of tack welds and root gap on welding deformations and residual stresses of a pipe-flange joint. *International Journal of Pressure Vessels and Piping*, 82(11):860–871, 2005.

[2] Ahmed Arabi Hassen, Mark Noakes, Peeyush Nandwana, Seokpum Kim, Vlastimil Kunc, Uday Vaidya, Lonnie Love, and Andrzej Nycz. Scaling up metal additive manufacturing process to fabricate molds for composite manufacturing. *Additive Manufacturing*, 32:101093, 2020.

[3] Xiaohua Hu, Andrzej Nycz, Yousub Lee, Benjamin Shassere, Srdjan Simunovic, Mark
Noakes, Yang Ren, and Xin Sun. Towards an integrated experimental and computational
framework for large-scale metal additive manufacturing. *Materials Science and
Engineering: A*, 761:138057, 2019.

[4] Mikael Jonsson, Lennart Karlsson, and Lars-Erik Lindgren. Simulation of tack welding
procedures in butt joint welding of plates. *Welding Journal*, 64(10):296–301, 1985.

[5] RI Karlsson and BL Josefson. Three-dimensional finite element analysis of temperatures
and stresses in a single-pass butt-welded pipe. 1990.

[6] Yupiter HP Manurung, Mohd Shahar Sulaiman, Sunhaji Kiyai Abas, Ghalib Tham,
and Esa Haruman. Investigation on welding distortion of combined butt and t-joints
with 9-mm thickness using fem and experiment. *The International Journal of Advanced
Manufacturing Technology*, 77(5-8):775–782, 2015.

[7] Andrzej Nycz, Yousub Lee, Mark Noakes, Deo Ankit, Christopher Masuo, Srdjan
Simunovic, Jeff Bunn, Lonnie Love, Victor Oancea, Andrew Payzant, and Chris M.
Fancher. Effective residual stress prediction validated with neutron diffraction method
for metal large-scale additive manufacturing. *Materials and Design*, 205:109751, 2021.

[8] Benjamin Shassere, Andrzej Nycz, Mark W Noakes, Christopher Masuo, and Niyanth
Sridharan. Correlation of microstructure and mechanical properties of metal big area
additive manufacturing. *Applied Sciences*, 9(4):787, 2019.

[9] Srdjan Simunovic, Andrzej Nycz, M Noakes, Charlie Chin, and Victor Oancea. Metal
big area additive manufacturing: Process modeling and validation. In NAFEMS World
Congress, volume 2017, 2017.

