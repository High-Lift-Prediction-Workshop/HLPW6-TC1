# MeshLevel_A Submission Files (QEQPR1 mesh level A, N=5157752)

- PID: 007
- Organization: Siemens Digital Industries Software
- Mesher/Mesh Family: Simcenter STAR-CCM+ (version 2606) Quad-dominant surface, Polyhedral volume mesh with Enhanced Quality Prisms, Rev 1 (QEQPR1)
- Mesh Level: A
- Solver: Simcenter STAR-CCM+ (version: 2606)
- Submission date: December 17th, 2026
- Contact: Jeremy Hanke / jeremy.hanke@siemens.com

This folder contains 2 data files and a FlowVis folder for an alternate grid level (Mesh A) for Test Case 1:

1. **grid\_cpcf.dat** = Surface pressure and skin friction distributions at locations corresponding to experimental pressure belts. 
2. **grid\_iterative.dat** = Solver iterative convergence with respect to iteration, or if time-dependent, with respect to convective time

Notes on convergence:

Results for AOA = 30, 32.5, 35 deg did not converge to desired tolerance. Computations stopped after 5000 iterations. Mean data was stable. Reported values for these points are the mean of the last 100 iterations.
