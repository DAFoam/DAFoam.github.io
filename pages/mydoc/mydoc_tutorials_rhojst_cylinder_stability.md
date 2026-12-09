---
title: Cylinder stability analysis
keywords: tutorial, global stability, eigenvalue, DARhoJSTFoam
summary: 
sidebar: mydoc_sidebar
permalink: tutorials-rhojst-cylinder-stability.html
folder: mydoc
---

The following is a global linear stability analysis of the laminar flow over a 2D cylinder using DARhoJSTFoam. We first converge the steady flow, then compute the eigenvalues and eigenvectors of the flow Jacobian at this steady solution. Above a critical Reynolds number of about 47, the steady flow becomes unstable and the cylinder starts shedding vortices. The eigenvalue with a positive real part predicts this instability: its real part is the growth rate and its imaginary part is the shedding frequency.

We compare the results with the global stability analysis of Fabre et al. (2018) [1], who solved the incompressible linearized Navier-Stokes equations with a finite-element method (StabFem). We use the same domain and lateral boundary conditions as their mesh M8, and Mach 0.05 so that the flow is nearly incompressible.

<pre>
Case: Cylinder global stability analysis
Geometry: 2D cylinder (D = 1 m)
Reynolds number: 40 (stable) and 60 (unstable)
Mach number: 0.05 (17.4 m/s)
Domain: [-40, 80] x [-40, 40] m with slip (symmetry) lateral boundaries
Mesh cells: 23,924
Solver: DARhoJSTFoam
Reference: Fabre et al. (2018) [1], Table 3 (mesh M8), Fig. 5, and Fig. 6(a)
</pre>

**What is computed**

The unsteady flow equations are M dW/dt + R(W) = 0, where W is the flow state (rho, rhoU, rhoE, and the turbulence variables in all cells), R is the flow residual, and M is the mass matrix (the cell volumes). Linearizing them about the steady solution W0 gives the evolution of a small perturbation W' = W - W0:

<pre>
dW'/dt = L W',   L = -M^-1 J,   J = dR/dW
</pre>

The perturbation evolves as W'(x, t) = Re[v(x) exp(lambda t)], where lambda = sigma + i omega is an eigenvalue of L and v is its eigenvector (mode). The flow is unstable if any eigenvalue has a positive growth rate sigma, and omega is the angular frequency of the mode, i.e., St = omega D / (2 pi U).

The eigenvalues are computed by the SLEPc Krylov-Schur solver with a shift-invert transformation. Each Krylov vector requires one solve of (J + shift M) y = -M x, which uses the same matrix-free Jacobian and ASM/ILU-preconditioned GMRES as the NK solver, so J is never assembled. The shift-invert transformation finds the eigenvalues nearest a real shift, so we set the shift to the expected shedding angular frequency (0.74 U/D). With "oscillatory": True, the solver targets oscillating modes.

**Running the case**

To run this case, first download [tutorials](https://github.com/DAFoam/tutorials/archive/main.tar.gz) and untar it. Then go to tutorials-main/DARhoJSTFoam/Cylinder_Stability and run the following commands:

<pre>
./preProcessing.sh
mpirun -np 4 python runScript.py -Re 60 2>&1 | tee log_Re60.txt
</pre>

In runScript.py, the eigenvalues are computed by:

<pre>
eigenvalues = DASolver.computeEigenvalues(nModes, shift=eigenShift, oscillatory=True, maxIters=20)
</pre>

where nModes is the number of eigenvalues, shift is the real shift in 1/s, and maxIters is the maximal number of Krylov-Schur iterations. The eigenvalues (in 1/s) and their residuals are written to eigenvalues.csv, and the eigenvectors are written as OpenFOAM fields (e.g., UMode1Real, UMode1Imag, pMode1Real, and pMode1Imag) for visualization in ParaView. Refer to the docstring of computeEigenvalues in [pyDAFoam.py](https://github.com/mdolab/dafoam/blob/main/dafoam/pyDAFoam.py) for all options.

The domain has slip lateral boundaries, so the spectrum also contains weakly damped acoustic modes with growth rates close to zero. We request 8 modes and pick the wake mode as the one whose velocity perturbation is concentrated in the wake. After the run, "compareRef.py" picks the wake mode, compares its eigenvalue with Fabre et al. (2018) [1], and plots its streamwise velocity on the window of their Fig. 6(a). "plotModes.py" plots the velocity and pressure of all modes. Here -time is the solution time, i.e., the last time folder in processor0:

<pre>
python compareRef.py -Re 60 -time 194
python plotModes.py -Re 60 -time 194
</pre>

To run the stable case, repeat the above with -Re 40.

**Results**

With 4 CPU cores, the Re = 60 case took about 9 minutes: 2.7 minutes for the steady flow and 6.1 minutes for the eigenvalues (7 Krylov-Schur iterations and 248 GMRES solves). The Re = 40 case took about 8.5 minutes.

The following table compares the eigenvalue of the wake mode, normalized by U/D, with Fabre et al. (2018) [1]. The Re = 60 reference is from their Table 3 (mesh M8, which has the same domain and slip lateral boundaries as this case), and the Re = 40 reference is from their Fig. 5.

<pre>
Re   DAFoam lambda*D/U     Fabre et al. (2018) lambda*D/U   Growth rate error   Frequency error
40   -0.03651 + 0.7137i    -0.03059 + 0.7203i (Fig. 5)           19%                -0.9%
60    0.03692 + 0.7347i     0.04702 + 0.7479i (Table 3, M8)     -21%                -1.8%
</pre>

DAFoam predicts the stable flow at Re = 40 and the unstable flow at Re = 60. The shedding frequencies agree with Fabre et al. (2018) [1] within 2%. The growth rates are about 0.006 to 0.01 U/D lower than theirs at both Reynolds numbers, likely due to the numerical dissipation of the JST scheme on this mesh.

Fig. 1 compares the streamwise velocity of the unstable mode at Re = 60 with Fig. 6(a) of Fabre et al. (2018) [1]. The phase and amplitude of an eigenvector are arbitrary, so we rotate and scale the DAFoam mode such that u'x is real and equals 5 at the peak of their figure, (x, y) = (6, 0.6). The positions, shapes, and spacing of the lobes agree with the reference.

<img src="{{ site.url }}{{ site.baseurl }}/images/tutorials/RhoJST_Cylinder_Stability_Ux_Re60.png" width="1000" />

Fig. 1. Streamwise velocity of the unstable mode at Re = 60. Left: Fig. 6(a) of Fabre et al. (2018) [1]. Right: DAFoam.

<img src="{{ site.url }}{{ site.baseurl }}/images/tutorials/RhoJST_Cylinder_Stability_Mode_Re60.png" width="800" />

Fig. 2. Real and imaginary parts of the unstable mode at Re = 60 (DAFoam): streamwise velocity, cross-stream velocity, and pressure

<img src="{{ site.url }}{{ site.baseurl }}/images/tutorials/RhoJST_Cylinder_Stability_Mode_Re40.png" width="800" />

Fig. 3. Real and imaginary parts of the stable mode at Re = 40 (DAFoam): streamwise velocity, cross-stream velocity, and pressure

**References**

[1] Fabre, D., Citro, V., Ferreira Sabino, D., Bonnefis, P., Sierra, J., Giannetti, F., and Pigou, M., "A practical review on linear and nonlinear global approaches to flow instabilities," Applied Mechanics Reviews, 70(6), 060802, 2018. [https://doi.org/10.1115/1.4042737](https://doi.org/10.1115/1.4042737)

{% include links.html %}
