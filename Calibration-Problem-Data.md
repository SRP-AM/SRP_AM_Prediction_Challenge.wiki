# What calibration data are provided?
The following types of calibration data are provided.
Appendix A of the [challenge information packet](https://github.com/SRP-AM/SRP_AM_Prediction_Challenge/blob/main/challenge_info_packet.pdf) gives a complete index of files in the repository.
1. Geometry
    - CAD files for: print object, base plate, mounting, build table, and locations of the thermocouples.
    - Common origin location for the parts (center of the build plate)
2. Printing log file
    - Temperature from the thermocouples
    - Current and voltage (arc deposition).
3. Wire specifications
4. Process parameters: welding mode (MIG)
5. Deformation of the plate after the cooldown and release of the clamps.
6. Format of the challenge information to be produced.


In this section, we examine the data formats provided for temperature, deformation, and residual stress.

# What are we looking to match in the calibration problem?
We first consider what we are looking to match in the calibration problem, recalling [problem statement](https://github.com/SRP-AM/SRP_AM_Prediction_Challenge/wiki/Calibration-Problem-and-Setup#problem-statement).
The calibration task seeks to find the following data:

1. **Temperature histories at the first 10 thermocouple locations at 1s resolution**.
    - In addition to the thermocouple temperature history, participants may also simulate specific additional locations in the build that are typically reported in [literature](https://github.com/SRP-AM/SRP_AM_Prediction_Challenge/wiki/Calibration-Problem-and-Setup#literature). This is recommended, but optional.
2. **Overall edge displacements and curvature of the curl bar after clamp release**
3. **Residual Stress**


Use the provided spreadsheets to report the results for the specific times and locations.
Returning the matched calibration data package is recommended but not required; we plan to use this matched data in the final publication of the results.
If returning this matched calibration data, please use *exactly the same* data format as provided.
Returned data in a different format will not be considered.

# Data Formats
## Temperature Data Format
Temperature data is provided as a .xlsx file.
The first 5 rows provide background statistics for the experiment data (operator, wire, gas, etc.)
Columns are then delineated as follows:

- **Column 1, Timestamp:** Timestamp data formatted as <hour>:<minute>:<second>
- **Columns 2-13, Thermocouple <number>:**. Continuous data, temperature measurements in celsius for each thermocouple (total of 12).
    A line graph for the thermocouple readings over time is visualized [below](https://github.com/SRP-AM/SRP_AM_Prediction_Challenge/wiki/Calibration-Problem-Data#thermocouple-readings-over-time).
    Thermocouple numbers are visualized [here](https://github.com/SRP-AM/SRP_AM_Prediction_Challenge/wiki/Calibration-Problem-and-Setup#temperature).
- **Column 14, Weld Voltage:** Continuous data, measured in V
- **Column 15, Weld Current:** Continuous data, Measured in A
- **Column 16, Weld on:** Binary data, indicates whether the power is on or off, 1 for on and 0 for off. The off periods are modelled [below](https://github.com/SRP-AM/SRP_AM_Prediction_Challenge/wiki/Calibration-Problem-Data#weld-onoff-periods-over-time)
- **Column 17-19, <axis> Position:** Continuous data, print head locations (X, Y, Z) in mm. Origin located in the center of the part, recall the [curl bar coordinate system](https://github.com/SRP-AM/SRP_AM_Prediction_Challenge/wiki/Calibration-Problem-and-Setup#curl-bar-coordinate-system) and [system geometry](https://github.com/SRP-AM/SRP_AM_Prediction_Challenge/wiki/Calibration-Problem-and-Setup#system-geometry).

### Thermocouple readings over time
<img src=https://user-images.githubusercontent.com/7451908/182230718-6dc0b44c-cc21-4c62-bf22-8f64835ce425.jpg width="600">

### Weld on/off periods over time
<img src=https://user-images.githubusercontent.com/7451908/182230737-363fbbb8-b4df-497a-a703-8bfa985e56c6.jpg width="650">

## Optional/Additional Temperature Data Point Request Calibration Sample
Participants are not required---but are strongly encouraged---to submit predicted temperature history  corresponding to the approximate center of the weld passes, through the sample thickness.
These predictions should be reported at one second intervals at the locations and times given in the spreadsheet provided: [\Temperature\CalTask\Temperature_Calibration_Sample_Model_Locations.xlsx](https://github.com/SRP-AM/SRP_AM_Prediction_Challenge/blob/main/Temperature/CalTask/Temperature_Calibration_Sample_Model_Locations.xlsx).
The prediction point locations are visualized as the red circles in the image below.

<img src=https://user-images.githubusercontent.com/7451908/182230834-c4c667de-a3e8-49ed-a69b-883dfd176949.jpg width="1000">

These calibration predictions are extremely useful for cross-model behavior comparison.
Temperatures tend to be considerably higher at the center of the weld pass, as opposed to the exterior thermocouple locations.
This means that temperature changes are also wider, which is informative for comparing models with different residual stress predictions.
Though these additional samples will not be evaluated against a ground truth, they will be used in this final cross-model comparison and evaluation.

## Deformation Data Format
For the deformation data, we measure the deformation of the build plate measurement scheme.
Measurements were taken from the flat surface to the bottom of the (deformed) build plat, as below:

<img src=https://user-images.githubusercontent.com/7451908/182230977-63f29f8e-3145-4df8-a960-19b156939921.jpg width="600">

The calibration deformation data is included in [DeformationMapsCal.xlsx](https://github.com/SRP-AM/SRP_AM_Prediction_Challenge/blob/main/Deformation/CalTask/DeformationMapsCal.xlsx).
Column 1 gives the X value, and Column 2 gives the deformation value.
An example of the line tracing used to calculate these deformations is included below.

<img src=https://user-images.githubusercontent.com/7451908/182231051-9872be65-3565-468d-8d6d-27b1fcafa561.jpg width="600">

When reporting your deformation calibration results, please use the copy of the original file found in the [File Return Folder/Optional Calibration Return Files](https://github.com/SRP-AM/SRP_AM_Prediction_Challenge/tree/main/File%20Return%20Folder/Optional%20Calibration%20Return%20Files).
Predictions should be returned as the third column of [DeformationMapsCal.xlsx](https://github.com/SRP-AM/SRP_AM_Prediction_Challenge/blob/main/File%20Return%20Folder/Optional%20Calibration%20Return%20Files/DeformationMapsCal.xlsx).  

### Deformation Matching Example

## Residual Stress Data

Residual stress data were obtained using two key methods: [Neutron diffraction](https://neutrons.ornl.gov/sns) (SNS, Vulcan beam) [1] and the [Contour method](https://www.lanl.gov/contour/) [2].
The residual stress data for the calibration task is contained in [Residual Stress _calibration sample.xlsx](https://github.com/SRP-AM/SRP_AM_Prediction_Challenge/blob/main/ResidualStress/CalTask/Residual%20Stress%20_calibration%20sample.xlsx).

This dataset is split into multiple spreadsheet tabs as follows:
- Calibration Central (Y=0)_ND
- Calibration Central (Y=0)_Cont
- Calibration left (Y=-125)_ND
- Calibration left(Y=-125)_Cont
- Calibration right(Y=125)_ND
- Calibration RS Locations

Here ND indicates data extracted via neutron diffraction and Cont indicates data extracted via the contour method.
The final tab in the file--Calibration RS Locations--provides a template for reporting the calculated residual stress problem for the calibration problem.

### Neutron Diffraction
For neutron diffraction, data were taken over three $X-Z$ planes, located at $Y={-125, 0, 125}$ in mm as shown below.

<img src=https://user-images.githubusercontent.com/7451908/182231168-969ee513-874c-4c7c-abdd-fbea2bba40a8.jpg width="800">

The neutron diffraction method covers data in all three directions, but the measurements were taken through the build *and* 2mm below (Z=-2).
SNS data was obtained using 2mm collimator with Sigma XX and ZZ measurement cube of $2 \times 5 \times 2$ mm and Sigma YY $2 \times 3 \times 2$ mm.
The stresses are volume averaged over this volume.

<img src=https://user-images.githubusercontent.com/7451908/182231213-bdc9e352-951e-4a85-84a6-de21df526826.jpg width="400">
<img src=https://user-images.githubusercontent.com/7451908/182231219-1a571ca9-274b-4844-86aa-2aad7f0fecab.jpg width="400">
<img src=https://user-images.githubusercontent.com/7451908/182231225-42c9c64f-9f62-473f-a554-6172fcff12d2.jpg width="400">


The figures about visualize the Neutron Diffraction derived residual stresses in the $Y=0$ plane.
This highlights the grid measurements and rigid structure of the neutron diffraction derived data, and gives a clear comparison between the stresses in each direction.

For the neutron diffraction data, we have the following column structure:

- **Column 1, X(mm)**: Integer data, the X position in mm. Measurements were taken in intervals of 5 mm between -20 and 20mm.
- **Column 2, Y(mm)**: Integer data, the Y position in mm. This value is constant, since each page in the document corresponds to a single Y plane.
- **Column 3, Z(mm)**: Integer data, the Z position in mm. Measurements were taken at the following points: $Z \in \{-2, 1, 3, 5, 7\}$.
- **Column 4, Sigma XX (MPA)**: Continuous data, the measured residual stress in the X direction, taken in megapascals.
- **Column 5, Sigma YY (MPA)**: Continuous data, the measured residual stress in the Y direction, taken in megapascals.
- **Column 6, Sigma ZZ (MPA)**: Continuous data, the measured residual stress in the Z direction, taken in megapascals.

### Contour Method
The contour method covers data through the entire thickness of the plate and provides stress measurement in the YY direction, as below.

<img src=https://user-images.githubusercontent.com/7451908/182231282-70abfa98-8f0a-47e3-a7ea-b60dde525f4b.jpg width="1000">

Below is an example of visualizing residual stress measurements taken via the contour method.

<img src=https://user-images.githubusercontent.com/7451908/182477742-626103d4-0920-45d5-8a17-bf97bfa0d746.png width="600">



For the contour method data, we have the following column structure:

- **Column 1, X(mm)**: Continuous data, the X position in mm. Not limited to a few integer measurements, taken through the entire thickness of the plate.
- **Column 2, Y(mm)**: Continuous data, the Y position in mm. This value is constant, as in the neutron diffraction data.
- **Column 3, Z(mm)**: Continuous data, the Z position in mm. Not limited to a few integer measurements, taken through the entire thickness of the plate.
- **Column 4, Sigma YY (MPA)**: Continuous data, the measured residual stress in the Y direction, taken in megapascals.


## Simulation Support (Optional)
### File line format
The format of the file line is as follows:

1. Time (sec) of the event.
2. X-coordinate (mm) of the event
3. Y-coordinate (mm) of the event
4. Z-coordinate (mm) of the event
5. Power (currently, the value is given as _POWER_). This value has to be replaced by the actual value used in the simulation.

For the time between the events, the location is linearly interpolated. The Power field is not interpolated and presents the value at the specified time.
Value from the previous time event is assumed until is changed by a new event.
The file can be used to simplify the simulation process.
Power greater than zero indicates deposition and heat source, while power equal to zero indicates printing pause and tool re-position.

The following files are available for visualization of the wire deposition.

- Curlbar500Final_speed_nowipe_withpause_AB.obj: Wavefront OBJ format
- Curlbar500Final_speed_nowipe_withpause_AB.mesh: Medit mesh format

The path from the GCODE files is extruded using ellipsoidal cross section.
These files *are not* supposed to be used for the modeling.

The repository also includes visualizations of the above files in PNG format.

- Curlbar500Final_speed_nowipe_withpause_AB.000.png
- Curlbar500Final_speed_nowipe_withpause_AB.001.png
- Curlbar500Final_speed_nowipe_withpause_AB.002.png

# References

[1] Spallation Neutron Source. Neutron Sciences Directorate, Oak Ridge National Laboratory, https://neutrons.ornl.gov/sns. 

[2] Prime, Michael B., and Adrian T. DeWald. The contour method. *Practical residual stress measurement methods* 109-138, 2013.