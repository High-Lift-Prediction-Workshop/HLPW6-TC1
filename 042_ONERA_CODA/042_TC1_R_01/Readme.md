# High Lift Prediction Workshop 6 - ONERA CODA participant - ID 042

This folder contains the following files submitted for Test Case 1:

1. **042_TC1_FM.dat** = Converged Force and Moment data vs. angle of attack for 5 grid levels 
2. **042_TC1_gridconvergence_FM.dat** =  Converged Force and Moment data vs. grid level for multiple angles of attack (this is a transpose of #1)
3. **042_TC1_nominalgrid_cpcf.tgz** = Compressed archive containing the file 042_TC1_nominalgrid_cpcf.dat with surface pressure and skin friction distributions at locations corresponding to experimental pressure belts. These are defined [here](https://aiaa-hlpw.org/assets/HLPW6/tc1/TC1_Pressure_Rows.xlsx)
4. **042_TC1_nominalgrid_iterative.dat** = Solver iterative convergence with respect to iteration
5. **FlowViz** = Folder with flow visualization pictures from nominal grid for multiple angles of attack
6. **BLdata** = Folder with boundary layer flow velocity/pressure/temperature profiles from nominal grid for multiple angles of attack at probe locations defined [here](https://aiaa-hlpw.org/HLPW6/TC1_Post) 


# PARTICIPANT INFO:

# Name(s) and Organization(s):
Thomas Renaud, Aerodynamics, Aeroelasticity and Acoustics Dept., Civil Aircraft Unit, ONERA<br>
Marco Carini, Aerodynamics, Aeroelasticity and Acoustics Dept., Civil Aircraft Unit, ONERA<br>

## Primary Email:  
thomas.renaud@onera.fr<br>
marco.carini@onera.fr<br>

## Primary Phone:  
+33 1 46 73 42 30<br>
+33 1 46 73 51 12<br>

## Address:  
8 Rue des Vertugadins, 92190 Meudon, France
 
# SOLVER INFORMATION:

## Solver Name and Version:
CODA 2026.02

## Basic Algorithm:  
Cell-centred FV decoupled steady solver<br> 
Roe-scheme for convective fluxes<br>
GMRES for time-integration

## Turbulence Model:  
SA-neg

## Transition Method:
None

## Convergence Criteria:
CFL-weighted Cauchy criterion on lift and drag coefficients with threshold at 5e-3 and 1e-4, respectively. 

# Test Case 1 GRID & SOLUTION INFO (CRM-HLS)

## Name of committee-supplied grid used (if other, supply the info below):
In-house generated unstructured grids; five levels tested to assess grid convergence

## Grid-Generator Name and Version:  
Pointwise 2025.1.1 & 2026.1.1

## Type (str, overset, unstr, etc):  
Unstructured using TRex for prismatic layer generation and voxel elsewhere. 

## Number of Total Nodes:  
9378774  COARSE<br>
16832559 MIDCOARSE<br>
25307511 MEDIUM<br>
46223742 MIDFINE (NOMINAL)<br>
72069833 FINE<br>

## Number of Total Cells:
21175779 COARSE<br>
38181719 MIDCOARSE<br>
57078289 MEDIUM<br>
104952941 MIDFINE (NOMINAL)<br>
162989295 FINE<br>

## Miscellaneous:  
Grid refinement only affects unstructured surface mesh without modyfing near-wall mesh size

# "TYPICAL" SOLUTION PERFORMANCE INFORMATION 
## Grid size:
Insert the grid size here that was used for providing the subsequent statistics

## Computer Platform:  
Insert computer platform here

## Number of Processors:  
Insert number of processors here

## Operating System:  
Insert operating system here

## Compiler:  
Insert compiler here

## Run Time CPU:  
Insert CPU run time here

## Run Time Wall-Clock:  
Insert wall-clock time here

## Memory Requirements:  
Insert memory requirements here

## Convergence Details
Insert convergence information here (if applicable)

## Miscellaneous:
Insert miscellaneous information here regarding solution performance

# OTHER
Provide any other information desired here
