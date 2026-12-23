# MeshLevel_A Submission Files (QPR1 mesh level A, N=5379407)

- PID: 007
- Organization: Siemens Digital Industries Software
- Mesher/Mesh Family: Simcenter STAR-CCM+ (version 2606) Quad-dominant surface, Polyhedral volume mesh with Prism Layer Mesher, Rev 1 (QPR1)
- Mesh Level: A
- Solver: Simcenter STAR-CCM+ (version: 2606)
- Submission date: December 23rd, 2026
- Contact: Jeremy Hanke / jeremy.hanke@siemens.com

This folder contains 2 data files and a FlowVis folder for an alternate grid level (Mesh A) for Test Case 1:

1. **grid\_cpcf.dat** = Surface pressure and skin friction distributions at locations corresponding to experimental pressure belts. 
2. **grid\_iterative.dat** = Solver iterative convergence with respect to iteration, or if time-dependent, with respect to convective time

Notes on convergence:

Results for AOA = 15, 30 deg did not converge to desired tolerance. Computations stopped after 5000 iterations. Mean data was stable. Reported values for these points are the mean of the last 100 iterations.

Iterative convergence criteria (HLPW6 RANS TFG, last 20/10/5% windows) not fully met: AOA 35 deg: mean varies >1% between the last 20/10/5% windows (CM); mean still drifting (change over last 20% of iterations >1%) (CM); scatter not steady and oscillation not established (limit-cycle-like) (CM).
