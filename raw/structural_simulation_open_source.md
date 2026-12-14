# Open-Source Structural Simulation & Finite Element Analysis (FEA) Tools

Source: Ingested query and ecosystem overview from Google AI Mode (`https://share.google/aimode/or3Z2AM3XyTx84Fba` / query `structural simulation open source`).

## 1. Dedicated Structural FEA Solvers
- **CalculiX**: Full-featured 3D structural finite element solver (CrunchiX solver + GraphiX). Syntax closely mirrors Abaqus. Capabilities: static/dynamic linear and non-linear mechanics, contact formulations, thermal expansion, thermal-structural coupling. Lightweight CLI binary (`ccx`), highly scriptable via automated `.inp` file generation.
- **Code_Aster**: Industrial-grade FEA solver developed by Électricité de France (EDF). Advanced non-linear mechanics, seismic dynamics, fatigue, fracture mechanics, civil engineering concrete models. Scriptable via Python commands (`aster`).

## 2. Python-Native & Mathematical FEA Frameworks
- **SfePy (Simple Finite Element in Python)**: Pure Python/C extension framework for solving coupled PDEs using finite element methods. Extremely modular, directly importable into Python scripts, fast for 1D/2D/3D frame, truss, and solid continuum formulations.
- **FEniCS / FEniCSx**: Modern PDE solver where variational / weak forms are stated in symbolic Python syntax (UFL - Unified Form Language). Highly accurate for elastic deformation, stress tensors, eigenvalue buckling analysis.
- **anaStruct / pyfeast**: Lightweight 2D/3D structural frame and truss analysis in Python, instantly verifiable via numpy/scipy.

## 3. Multiphysics & CFD
- **Elmer**: CSC Finland multiphysics solver (coupled thermal-fluid-structural, electromagnetic). Scriptable through ElmerSolver command line and `.sif` files.
- **OpenFOAM**: Premier open-source CFD solver (finite volume method). Useful for wind load generation, fluid-structure interaction (FSI) when paired with CalculiX.

## 4. Meshing & CAD Pre/Post-Processors
- **Gmsh**: Lightweight 3D finite element mesh generator with built-in parametric CAD engine and rich Python API (`gmsh`). Ideal for headless procedural mesh generation.
- **FreeCAD FEM Workbench**: Headless Python module (`import FreeCAD`) allowing parametric CAD modeling and export to CalculiX input decks.
