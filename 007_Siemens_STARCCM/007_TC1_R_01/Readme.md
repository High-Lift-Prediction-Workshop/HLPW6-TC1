# PARTICIPANT INFO:

# Name(s) and Organization(s):

Jeremy Hanke, Siemens Digital Industries Software
Chris Nelson, Siemens Digital Industries Software
Nicholas Amato, Siemens Digital Industries Software
Giorgio Giangaspero, Siemens Digital Industries Software

Haran Chithranjan, Siemens Digital Industries Software

Yushi Yanagita, Siemens Digital Industries Software

## Primary Email:

jeremy.hanke@siemens.com

## Primary Phone:

734-276-2863

## Address:

38695 Seven Mile Road Suite 300, Livonia, MI 48152-1467, USA

# SOLVER INFORMATION:

## Solver Name and Version:

Simcenter STAR-CCM+ 2606

## Basic Algorithm:

Preconditioned Coupled Flow Solver with automated CFL Control and Explicit Relaxation

## Turbulence Model:
Standard Spalart-Allmaras model with Rotational Correction with QCR on (SA-R-QCR2000)

## Transition Method:

None (fully turbulent)

## Convergence Criteria:

For each point, Continuity and X-, Y-, and Z-momentum residuals converged below 1.0e-5 AND Coefficients of Variation for CL, CD, and CM converged below 1.0e-4. 
Coefficient of Variation is defined as the standard deviation of the coefficient (computed over the last 100 iterations) divided by the absolute value of the mean of that coefficient (computed over the last 100 iterations). 
For CM, since the mean value is near zero and oscillations can be expected roughly to be on the same order as CL, the standard deviation is divided by (1.0+abs(CM)) instead. 
If a given AOA case did not achieve all convergence criteria in 5000 iterations, the sim moved on to the next AOA point. Such "unconverged" points typically showed CoV values just above the 1.0e-4 threshold (near convergence) or a steady mean with oscillations around that.
Due to more pronounced oscillatory behavior and convergence stall, the Mesh E results above 17.5 degrees used slightly modified cutoffs for the momentum residuals (5.0e-5) and CoV statistics (5.0e-4) to reduce overall computational time.

## Miscellaneous:

2nd-order for mean flow, 2nd-order for turbulence, Roe FDS Inviscid Flux scheme with Venkatakrishnan limiter, Ideal Gas with Sutherlands law for viscosity and thermal conductivity
ALL cases run in "warm-start" methodology, solving first at the lowest angle of attack (10 deg) and proceeding up the AOA range, starting each new AOA point from the converged solution at the previous AOA.
Because 5 degrees is a large AOA jump that can miss important behaviors, all runs used an AOA increment of 2.5 degrees (10.0, 12.5, 15.0, etc). 
Entire run procedure and post-processing automated within Simcenter STAR-CCM+ using Simulation Operations and Design Manager.

# Test Case 1 GRID & SOLUTION INFO (CRM-HLS)

## Name of committee-supplied grid used (if other, supply the info below):

Other - self-generated grids (see below)

For non-committee grids...

## Grid-Generator Name and Version:

Simcenter STAR-CCM+ 2606 

## Type (str, overset, unstr, etc):

Unstructured polyhedral with prism layers

## Number of Total Nodes:

Not reported (cell-centered solver)

## Number of Total Cells:
Level A: 5379407 cells  
Level B: 12099794 cells  
Level C: 30254840 cells  
Level D: 68926907 cells  
Level E: 173113339 cells

## Miscellaneous:

Grid family constructed to match Simcenter STAR-CCM+ best practices and lessons learned from HLPW4 and HLPW5 Case 1 and 2. See AIAA-2022-3520 and AIAA-2025-0277 for details.
The PPR1 mesh family uses the EQT (enhanced quality triangle) surface mesher mode, QPR1 mesh family uses the Quad-dominant surface mesher mode, and QEQPR1 mesh family uses the Quad-dominant surface mesher mode and the Enhanced Quality Prisms option introduced in Simcenter STAR-CCM+ 2602.
All mesh families are generated with the same input settings for each mesh level, with the same default and custom controls.

# "TYPICAL" SOLUTION PERFORMANCE INFORMATION

## Grid size:
30254840 cells (C mesh)

## Computer Platform:

Linux

## Number of Processors:

512

## Operating System:

Rocky Linux 9.7

## Compiler:

N/A (commercial binary)

## Run Time CPU:

327680 s

## Run Time Wall-Clock:

640 s 

## Memory Requirements:

Not computed

## Convergence Details
- Mesh A (level A): submitted AOA = 15, 30 deg did not converge to the desired tolerance (computation stopped after 5000 iterations); the reported values for these points are the mean of the last 100 iterations.
- Mesh B (level B): submitted AOA = 15, 20, 30, 32.5, 35 deg did not converge to the desired tolerance (computation stopped after 5000 iterations); the reported values for these points are the mean of the last 100 iterations.
- Mesh C (nominal grid): submitted AOA = 20, 22.5, 27.5, 30, 32.5 deg did not converge to the desired tolerance (computation stopped after 5000 iterations); the reported values for these points are the mean of the last 100 iterations.
- Mesh D (level D): submitted AOA = 15, 20, 30, 32.5, 35 deg did not converge to the desired tolerance (computation stopped after 5000 iterations); the reported values for these points are the mean of the last 100 iterations.
- Mesh E (level E): submitted AOA = 15, 32.5, 35 deg did not converge to the desired tolerance (computation stopped after 5000 iterations); the reported values for these points are the mean of the last 100 iterations.
- Mesh A iterative convergence (HLPW6 RANS TFG criteria, last 20/10/5% windows) not fully met at: AOA 35 deg: mean varies >1% between the last 20/10/5% windows (CM); mean still drifting (change over last 20% of iterations >1%) (CM); scatter not steady and oscillation not established (limit-cycle-like) (CM).
- Mesh B iterative convergence (HLPW6 RANS TFG criteria, last 20/10/5% windows) not fully met at: AOA 22.5 deg: mean varies >1% between the last 20/10/5% windows (CM); mean still drifting (change over last 20% of iterations >1%) (CM); scatter not steady and oscillation not established (limit-cycle-like) (CM) | AOA 30 deg: mean varies >1% between the last 20/10/5% windows (CM); mean still drifting (change over last 20% of iterations >1%) (CM); scatter not steady and oscillation not established (limit-cycle-like) (CM).
- Mesh C iterative convergence (HLPW6 RANS TFG criteria, last 20/10/5% windows) not fully met at: AOA 22.5 deg: scatter not steady and oscillation not established (limit-cycle-like) (CM) | AOA 27.5 deg: scatter not steady and oscillation not established (limit-cycle-like) (CM) | AOA 35 deg: mean still drifting (change over last 20% of iterations >1%) (CM); scatter not steady and oscillation not established (limit-cycle-like) (CM).
- Mesh D iterative convergence (HLPW6 RANS TFG criteria, last 20/10/5% windows) not fully met at: AOA 27.5 deg: mean varies >1% between the last 20/10/5% windows (CM); mean still drifting (change over last 20% of iterations >1%) (CM); scatter not steady and oscillation not established (limit-cycle-like) (CM) | AOA 30 deg: mean varies >1% between the last 20/10/5% windows (CM); mean still drifting (change over last 20% of iterations >1%) (CM); scatter not steady and oscillation not established (limit-cycle-like) (CM) | AOA 32.5 deg: mean varies >1% between the last 20/10/5% windows (CM); mean still drifting (change over last 20% of iterations >1%) (CM); scatter not steady and oscillation not established (limit-cycle-like) (CM) | AOA 35 deg: scatter not steady and oscillation not established (limit-cycle-like) (CM).
- Mesh E iterative convergence (HLPW6 RANS TFG criteria, last 20/10/5% windows) not fully met at: AOA 20 deg: scatter not steady and oscillation not established (limit-cycle-like) (CM) | AOA 27.5 deg: mean still drifting (change over last 20% of iterations >1%) (CM); scatter not steady and oscillation not established (limit-cycle-like) (CM) | AOA 32.5 deg: scatter not steady and oscillation not established (limit-cycle-like) (CM) | AOA 35 deg: mean varies >1% between the last 20/10/5% windows (CM); mean still drifting (change over last 20% of iterations >1%) (CM); scatter not steady and oscillation not established (limit-cycle-like) (CM).

## Miscellaneous:

n/a

# OTHER

n/a
