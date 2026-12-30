# MeshLevel_B Submission Files (QPR1 mesh level B, N=12099794)

- PID: 007
- Organization: Siemens Digital Industries Software
- Mesher/Mesh Family: Simcenter STAR-CCM+ (version 2606) Quad-dominant surface, Polyhedral volume mesh with Prism Layer Mesher, Rev 1 (QPR1)
- Mesh Level: B
- Solver: Simcenter STAR-CCM+ (version: 2606)
- Submission date: December 23rd, 2026
- Contact: Jeremy Hanke / jeremy.hanke@siemens.com

This folder contains 2 data files and a FlowVis folder for an alternate grid level (Mesh B) for Test Case 1:

1. **grid\_cpcf.dat** = Surface pressure and skin friction distributions at locations corresponding to experimental pressure belts. 
2. **grid\_iterative.dat** = Solver iterative convergence with respect to iteration, or if time-dependent, with respect to convective time

Notes on convergence:

Results for AOA = 15, 20, 30, 32.5, 35 deg did not converge to desired tolerance. Computations stopped after 5000 iterations. Mean data was stable. Reported values for these points are the mean of the last 100 iterations.

Iterative convergence criteria (HLPW6 RANS TFG, last 20/10/5% windows) not fully met: AOA 22.5 deg: mean varies >1% between the last 20/10/5% windows (CM); mean still drifting (change over last 20% of iterations >1%) (CM); scatter not steady and oscillation not established (limit-cycle-like) (CM) | AOA 30 deg: mean varies >1% between the last 20/10/5% windows (CM); mean still drifting (change over last 20% of iterations >1%) (CM); scatter not steady and oscillation not established (limit-cycle-like) (CM).
