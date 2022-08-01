\chapter{Challenge Problem}

# Overview

## Geometry and Setup
The setup for the challenge problem is *almost* identical to the calibration problem, with two key differences.
First, the shape for the challenge problem includes a center channel (a hole) in the curl bar (see Figure \ref{Figure:Challenge shape}).
\begin{figure}[h!]
\centering
\includegraphics[width=.8\textwidth]{Pictures/challenge shape.jpg}
\caption{Shape of the challenge geometry. Key shape difference is middle hole}
\label{Figure:Challenge shape}
\end{figure}

Second, the deposition pattern/toolpath for the challenge problem differs from the calibration problem.
Here, the direction changes from layer to layer and the deposition has more than one bead.
Note also that the deposition pattern fills along the width rather than the length of the shape, shown in Figure \ref{Figure:Challenge toolpath}.

\begin{figure}[h!]
\centering
\includegraphics[width=\textwidth]{Pictures/challenge toolpath.jpg}
\caption{The four layers of the print geometry for the challenge problem, with the toolpath for each layer. Layer 1 is the top, layer 4 is the bottom.  Yellow indicates the starting point of the toolpath for each layer.}
\label{Figure:Challenge toolpath}
\end{figure}

The external dimensions, origin, welding parameters are all exactly the same as in the calibration setting.
The exact details for the challenge problem setup are provided in the [CAD files in the repository](https://github.com/SRP-AM/SRP_AM_Prediction_Challenge/tree/main/CAD/ChallTask).


## Data Provided

The following data are provided for the challenge problem:
-  Geometry: This includes CAD files for the print object, base plate, mounting, build table, and locations of the thermocouples.
-  Time log for power torch locations
-  Temperature of the table and ambient air
-  Wire specifications
-  Process parameters: welding mode (MIG)

## Data not provided
The following data will *not* be provided before the end of the challenge.
Recall that after all predictions are submitted, they will then be compiled and compared against the true measurements for an archivable journal.
-  Temperature histories at the 10 thermocouple locations. Use the template file.
    -  Additional/optional different 10 locations through the thickness (will not be evaluated but compared).
-  Overall edge displacements and curvature of the curl bar after clamp release at given resolution.
-  Residual stress.

Use the [template files](https://github.com/SRP-AM/SRP_AM_Prediction_Challenge/tree/main/File%20Return%20Folder) for all predictions for these data points.

# Challenge Tasks

## Temperature Request
As with the calibration problem, challenge participants will compute temperature histories at the 10 thermocouple locations.
Again, the optional temperature request is to calculate the temperature history (at 1 second intervals) corresponding to the approximate center of the weld pass through the sample thickness.
The figure below serves as a visual for this additional request for the challenge problem.
As always, use the provided [template files](https://github.com/SRP-AM/SRP_AM_Prediction_Challenge/blob/main/File%20Return%20Folder/CHAL-4_TempRemoved_nodate_nospikeTemperature%26SysData.xlsx) to submit your predictions.
\begin{figure}[h!]
\centering
\includegraphics[width=\textwidth]{Pictures/challenge mid plane.jpg}
\caption{Visualization of the model result locations for the optional temperature task}
\label{Figure: Challenge additional values}
\end{figure}

## Residual Stress Modelling
The measurements for the challenge problems were taken in three planes of interest as in the calibration problem.
Residual stress points lay on mid (Y= 0mm) and quarter (Y=-125mm and Y=+125mm) planes.
For the challenge task evaluation, only certain points will be compared and evaluated.
Participants should use the [provided spreadsheet template](https://github.com/SRP-AM/SRP_AM_Prediction_Challenge/blob/main/File%20Return%20Folder/Residual%20Stress%20_challenge%20sample_template.xlsx) to submit their results.

### Locations of residual stress for evaluation
For the residual stress task, the goal is to compare measurements along seven section lines in the measured Y-planes (Y=0, Y=125).
The vertical lines in the Y-plane are given at $X=0, X=10, X=20$ and the horizontal lines in the Y-plane are given at $Z=7, Z=1, Z=-2, Z=-12$.
These lines go through the entire width and thickness, as in the visualizations below.
In these figures the seven section lines are numbered as follows: Line 1: X=0, Line 2: X=10, Line 3: X=20, Line 4: Z=7, Line 5: Z=1, Line 6: Z=-2, Line 7: Z=-12.
\begin{figure}[h!]
\centering
\includegraphics[width=.8\textwidth]{Pictures/Y0 Stress Lines}
\includegraphics[width=.8\textwidth]{Pictures/Y125 Stress Lines}
\caption{Locations of the seven section lines for evaluating residual stress. Line 1: X=0, Line 2: X=10, Line 3: X=20, Line 4: Z=7, Line 5: Z=1, Line 6: Z=-2, Line 7: Z=-12.}
\label{Fig: Section lines}
\end{figure}


For this challenge task, the resolution (number of reported points through the width or thickness) is up to the participant.
A complete data matrix may be submitted, however, only these specific lines in the $Y=0, Y=125$ planes, in three stress directions (XX, YY, ZZ) will be evaluated.
A [template](https://github.com/SRP-AM/SRP_AM_Prediction_Challenge/blob/main/File%20Return%20Folder/Residual%20Stress%20_challenge%20sample_template.xlsx) is provided in the repository, please return your data in the requested format.


# What to turn in?
The following files need to be turned in:

1. [Questionaire document](https://github.com/SRP-AM/SRP_AM_Prediction_Challenge/blob/main/File%20Return%20Folder/Participant_Questionaire.docx) for basic information about the approach used.
Either [.docx](https://github.com/SRP-AM/SRP_AM_Prediction_Challenge/blob/main/File%20Return%20Folder/Participant_Questionaire.docx) or [.tex](https://github.com/SRP-AM/SRP_AM_Prediction_Challenge/blob/main/File%20Return%20Folder/Participant_Questionaire.tex) formats may be returned.
2. [Spreadsheet file](https://github.com/SRP-AM/SRP_AM_Prediction_Challenge/blob/main/File%20Return%20Folder/CHAL-4_TempRemoved_nodate_nospikeTemperature%26SysData.xlsx) with temperatures T1-T10 in the Main data format structure  using the template provided for all the time rows.
  - Optional additional 10 locations (separate spreadsheet).
3. Predicted deformation data file in deformation data format using the [template file](https://github.com/SRP-AM/SRP_AM_Prediction_Challenge/blob/main/File%20Return%20Folder/DeformationMapsChallDataRemoved.xlsx).
4. [Predicted residual stress data file](https://github.com/SRP-AM/SRP_AM_Prediction_Challenge/blob/main/File%20Return%20Folder/Residual%20Stress%20_challenge%20sample_template.xlsx) in residual stress format.

The template files for each of these tasks have been compiled in the [File Return Folder](https://github.com/SRP-AM/SRP_AM_Prediction_Challenge/tree/main/File%20Return%20Folder) for convenience.
Submissions should be returned in a .zip folder titled "<principal contact last name>_srpam_challenge.zip".
This should be emailed to nycza@ornl.gov with the subject line "SRP AM Challenge."


## Frequently asked questions
-  Are there tolerances on the dimensions?
  -  No.

-  Where is the origin located?
  -  In the middle of the base plate.

-  Does the printing process modify the settings dynamically?
  -  Not during this exercise.

-  Do modelers need more information, such as flow curves, hardening rule, thermophysical data all vs temperature and over a useful range of temperature?
  -  Participants need to model this themselves. The way such factors are incorporated should be reported in the [participant questionaire](https://github.com/SRP-AM/SRP_AM_Prediction_Challenge/blob/main/File%20Return%20Folder/Participant_Questionaire.docx).
