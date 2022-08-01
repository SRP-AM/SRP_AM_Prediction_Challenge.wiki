# What calibration data are provided?
The following types of calibration data are provided. 
Appendix \ref{App:File Tables} gives a complete index of files in the repository. 
\begin{enumerate}
\item Geometry
\begin{itemize}
    \item CAD files for: print object, base palte, mounting, build table, and locations of the thermocouples.
    \item Common origin location for the parts (center of the build plate)
\end{itemize}
\item Printing log file
\begin{itemize}
    \item Temperature from the thermocouples 
    \item Current and voltage (arc deposition).
\end{itemize}
\item Wire specifications
\item Process parameters: welding mode (MIG)
\item Deformation of the plate after the cooldown and release of the clamps.
\item Format of the challenge information to be produced. 
\end{enumerate}

In this section, we examine the data formats provided for temperature, deformation, and residual stress. 

# What are we looking to match in the calibration problem?
We first consider what we are looking to match in the calibration problem, recalling problem statement \ref{probstate: calibration}.
The calibration task seeks to find the following data:
\begin{enumerate}
\item \textbf{Temperature histories at the first 10 thermocouple locations at 1s resolution}.
\begin{itemize}
    \item In addition to the thermocouple temperature history, participants may also simulate specific additional locations in the build that are typically reported in literature (recall section \ref{Section:Literature}). This is recommended, but optional
    . 
\end{itemize}
\item \textbf{Overall edge displacements and curvature of the curl bar after clamp release}
\item \textbf{Residual Stress}
\end{enumerate}

Use the provided spreadsheets to report the results for the specific times and locations.
Returning the matched calibration data package is recommended but not required; we plan to use this matched data in the final publication of the results.
If returning this matched calibration data, please use \emph{exactly the same} data format as provided.
Returned data in a different format will not be considered. 

# Data Formats
## Temperature Data Format
Temperature data is provided as a .xlsx file.
The first 5 rows provide background statistics for the experiment data (operator, wire, gas, etc.)
Columns are then delineated as follows: 
\begin{itemize}
    \item \textbf{Column 1, Timestamp:} Timestamp data formatted as \texttt{<hour>:<minute>:<second>}
    \item \textbf{Columns 2-13, Thermocouple \texttt{<number>}:}. Continuous data, temperature measurements in celsius for each thermocouple (total of 12).
    A line graph for the thermocouple readings over time is visualized in Figure \ref{Figure:Thermo Temp}
    Recall the thermocouple numbers are visualized in figure \ref{Figure:Thermo Num}. 
    \item \textbf{Column 14, Weld Voltage:} Continuous data, measured in V
    \item \textbf{Column 15, Weld Current:} Continuous data, Measured in A
    \item \textbf{Column 16, Weld on;} Binary data, indicates whether the power is on or off, 1 for on and 0 for off. The off periods are modelled in figure \ref{Figure: Weld off}
    \item \textbf{Column 17-19, \texttt{<axis>} Position:} Continuous data, print head locations (X, Y, Z) in mm. Origin located in the center of the part, recall the visualization in figure \ref{Figure:System geometry}.
\end{itemize}

\begin{figure}[h!]
\centering
\includegraphics[width=.7\textwidth]{Pictures/Cal_Temp_Evol.jpg}
\caption{Thermocouple temperature measurements over time}
\label{Figure:Thermo Temp}
\end{figure}

\begin{figure}[h!]
\centering
\includegraphics[width=.8\textwidth]{Pictures/Cal_Temp_Weld.jpg}
\caption{Average build plate thermocouple temperature measurements over time against compared to weld off periods. }
\label{Figure: Weld off}
\end{figure}

This data is easily downloaded and manipulated in Python \cite{van1995python} via the \texttt{pandas} package \cite{mckinney-proc-scipy-2010}:
\begin{lstlisting}
import pandas as pd

Cal_temp = pd.read_excel('<filepath to data>\SRP-4_nospike_Temperature&SysData.xlsx', skiprows=5)
\end{lstlisting}


### Optional/Additional Temperature Data Point Request Calibration Sample
Participants are not required---but are strongly encouraged---to submit predicted temperature history  corresponding to the approximate center of the weld passes, through the sample thickness. 
These predictions should be reported at one second intervals at the locations and times given in the spreadsheet provided: \href{https://github.com/SRP-AM/SRP_AM_Prediction_Challenge/blob/main/Temperature/CalTask/Temperature_Calibration_Sample_Model_Locations.xlsx}{\path{\Temperature\CalTask\Temperature_Calibration_Sample_Model_Locations.xlsx}}.
A visualization of these prediction point locations is given in figure \ref{Figure:Optional Locations}. 

\begin{figure}[h!]
\centering
\includegraphics[width=\textwidth]{Pictures/contour method.jpg}
\caption{Weld pass locations for optional predictions.}
\label{Figure:Optional Locations}
\end{figure}

These calibration predictions are extremely useful for cross-model behavior comparison.
Temperatures tend to be considerably higher at the center of the weld pass, as opposed to the exterior thermocouple locations. 
This means that temperature changes are also wider, which is informative for comparing models with different residual stress predictions.
Though these additional samples will not be evaluated against a ground truth, they will be used in this final cross-model comparison and evaluation. 


### Temperature Matching Example

## Deformation Data Format
For the deformation data, we measure the deformation of the build plate measurement scheme. 
Measurements were taken from the flat surface to the bottom of the (deformed) build plate, as in figure 
\ref{Figure: deformation graph}
\begin{figure}[h!]
\centering
\includegraphics[width=.6\textwidth]{Pictures/deformation measurement.jpg}
\caption{Deformation measurement (taken from the flat surface to the bottom of the plate}
\label{Figure: deformation graph}
\end{figure}

The calibration deformation data is included in \href{https://github.com/SRP-AM/SRP_AM_Prediction_Challenge/blob/main/Deformation/CalTask/DeformationMapsCal.xlsx}{DeformationMapsCal.xlsx}. 
Column 1 gives the X value, and Column 2 gives the deformation value. 
An example of the line tracing used to calculate these deformations is included in figure \ref{Figure: line tracing}

\begin{figure}[h!]
\centering
\includegraphics[width=.8\textwidth]{Pictures/printed part outline.jpg}
\caption{Printed part outline (plate included)}
\label{Figure: line tracing}
\end{figure}

When reporting your deformation calibration results, please use the original file and add a column with simulated results (Column 3 of the \href{https://github.com/SRP-AM/SRP_AM_Prediction_Challenge/blob/main/Deformation/CalTask/DeformationMapsCal.xlsx}{DeformationMapsCal.xlsx} file). 

### Deformation Matching Example

## Residual Stress Data
### Methods

Residual stress data were obtained using two key methods: \href{https://neutrons.ornl.gov/sns}{Neutron diffraction} (SNS, Vulcan beam) \cite{NDornl} and the \href{https://www.lanl.gov/contour/}{Contour method} 
\cite{Contref}. 
 
For neutron diffraction, data were taken over three $X-Z$ planes, located at $Y={-125, 0, 125}$ in mm. 
Figure \ref{Figure:NeutDiff} illustrates these data locations. 

\begin{figure}[h!]
\centering
\includegraphics[width=\textwidth]{Pictures/Neutron diffraction data location.jpg}
\caption{Neutron diffraction data locations}
\label{Figure:NeutDiff}
\end{figure}

The neutron diffraction method covers data in all three directions, but the measurements were taken through the build \emph{and} 2mm below (Z=-2). 
SNS data was obtained using 2mm collimator with Sigma XX and ZZ measurement cube of $2 \times 5 \times 2$ mm and Sigma YY $2 \times 3 \times 2$ mm. 
The stresses are volume averaged over this volume.
\begin{figure}[h!]
\centering
\includegraphics[width=.49\textwidth]{Pictures/Cal_NDY0XX.jpg}
\includegraphics[width=.49\textwidth]{Pictures/Cal_NDY0YY.jpg}
\includegraphics[width=.49\textwidth]{Pictures/Cal_NDY0ZZ.jpg}
\caption{Visualization of Neutron Diffraction Residual Stress data in the Y=0 plane}
\label{Figure: NDY0}
\end{figure}
Figure \ref{Figure: NDY0} shows the Neutron Diffraction derived residual stresses in the $Y=0$ plane.
This highlights the grid measurements and rigid structure of the neutron diffraction derived data, and gives a clear comparison between the stresses in each direction.

The contour method covers data through the entire thickness of the plate and provides stress measurement in the YY direction (see figure \ref{Figure:Contour method})
\begin{figure}[h!]
\centering
\includegraphics[width=\textwidth]{Pictures/contour method.jpg}
\caption{Contour method data location}
\label{Figure:Contour method}
\end{figure}

This type of data is visualized in figure \ref{Figure: ContY0}

\begin{figure}[h!]
\centering
\includegraphics[width=.49\textwidth]{Pictures/Cal_ContY0YY.jpg}
\caption{Visualization of Contour Method Residual Stress data in the Y=0 plane}
\label{Figure: ContY0}
\end{figure}




 

\subsubsection{Format}
The residual stress data for the calibration task is contained in Residual Stress $\_$calibration sample.xlsx.

This dataset is split into multiple spreadsheet tabs as follows:
\begin{itemize}
    \item \path{Calibration Central (Y=0)_ND}
    \item \path{Calibration Central (Y=0)_Cont}
    \item \path{Calibration left (Y=-125)_ND}
    \item \path{Calibration left(Y=-125)_Cont}
    \item \path{Calibration right(Y=125)_ND}
    \item \path{Calibration RS Locations}
\end{itemize}
Here \path{ND} indicates data extracted via neutron diffraction and \path{Cont} indicates data extracted via the contour method.
For the neutron diffraction data, we have the following column structure:
\begin{itemize}
    \item \textbf{Column 1, X(mm)}: Integer data, the X position in mm. Measurements were taken in intervals of 5 mm between -20 and 20mm. 
    \item \textbf{Column 2, Y(mm)}: Integer data, the Y position in mm. This value is constant, since each page in the document corresponds to a single Y plane. 
    \item \textbf{Column 3, Z(mm)}: Integer data, the Z position in mm. Measurements were taken at the following points: $Z \in \{-2, 1, 3, 5, 7\}$.
    \item \textbf{Column 4, Sigma XX (MPA)}: Continuous data, the measured residual stress in the X direction, taken in megapascals.  
    \item \textbf{Column 5, Sigma YY (MPA)}: Continuous data, the measured residual stress in the Y direction, taken in megapascals.  
    \item \textbf{Column 6, Sigma ZZ (MPA)}: Continuous data, the measured residual stress in the Z direction, taken in megapascals.  
\end{itemize}

For the contour method data, we have the following column structure:
\begin{itemize}
    \item \textbf{Column 1, X(mm)}: Continuous data, the X position in mm. Not limited to a few integer measurements, taken through the entire thickness of the plate. 
    \item \textbf{Column 2, Y(mm)}: Continuous data, the Y position in mm. This value is constant, as in the neutron diffraction data. 
    \item \textbf{Column 3, Z(mm)}: Continuous data, the Z position in mm. Not limited to a few integer measurements, taken through the entire thickness of the plate. 
    \item \textbf{Column 4, Sigma YY (MPA)}: Continuous data, the measured residual stress in the Y direction, taken in megapascals.  
\end{itemize}

The final tab in the file--\path{Calibration RS Locations}--provides a template for reporting the calculated residual stress problem for the calibration problem.



\subsection{Simulation Support (Optional)}
\subsubsection{File line format}
The format of the file line is as follows: 
\begin{enumerate}
    \item Time (sec) of the event.
    \item X-coordinate (mm) of the event
    \item Y-coordinate (mm) of the event
    \item Z-coordinate (mm) of the event
    \item Power (currently, the value is given as $\_$POWER$\_$). This value has to be replaced by the actual value used in the simulation.
\end{enumerate}
For the time between the events, the location is linearly interpolated. The Power field is not interpolated and presents the value at the specified time. 
Value from the previous time event is assumed until is changed by a new event. 
The file can be used to simplify the simulation process. 
Power greater than zero indicates deposition and heat source, while power equal to zero indicates printing pause and tool re-position. 

The following files are available for visualization of the wire deposition. 
\begin{itemize}
    \item Curlbar500Final$\_$speed$\_$nowipe$\_$withpause$\_$AB.obj: Wavefront OBJ format 
    \item Curlbar500Final$\_$speed$\_$nowipe$\_$withpause$\_$AB.mesh: Medit mesh format
\end{itemize}
The path from the GCODE files is extruded using ellipsoidal cross section. 
These files \emph{are not} supposed to be used for the modeling. 

The repository also includes visualizations of the above files in PNG format. 
\begin{itemize}
    \item Curlbar500Final$\_$speed$\_$nowipe$\_$withpause$\_$AB.000.png
    \item Curlbar500Final$\_$speed$\_$nowipe$\_$withpause$\_$AB.001.png
    \item Curlbar500Final$\_$speed$\_$nowipe$\_$withpause$\_$AB.002.png
\end{itemize}
