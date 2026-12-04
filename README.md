# 2D FEM Solver

A lightweight 2D linear-static finite element solver in Python with an
ANSYS APDL-style command language. Planned to grow into a wing structural
design tool for student UAV teams.

## Elements
- **ROD** – 2-node axial bar (truss)
- **BEAM** – 2-node Euler-Bernoulli beam
- **CST** – 3-node constant-strain triangle (plane stress)
- **Q4** – 4-node isoparametric quadrilateral (plane stress)

## Features
- Nodal forces/moments, distributed beam loads, edge pressure, gravity (ACEL)
- Named supports: FIXED, PIN, ROLLER, SLIDER, INCLINED, SPRING
- Rectangular mesher and node selection (NSEL)
- Model checker that catches mechanisms, missing supports and bad elements
- Result tables and Matplotlib plots (deformed shape, stress contours)

## Install
```
pip install -r requirements.txt
```

## Run
From this folder:
```
python -m fem.main                                   # interactive prompt
python -m fem.main fem/examples/three_bar_truss.inp  # load an example
```
Type `HELP` at the prompt for the command list.

## Example
```
ET,1,ROD
MP,EX,1,200e9
R,1,2e-4
N,1,0,0
N,2,0,1
E,1,2
SUPPORT,1,PIN
D,2,UX,0
F,2,FY,1000
SOLVE
PRDISP
```

## Tests
```
python -m pytest
```
Results are checked against hand calculations and closed-form solutions.
