This page describes the model setup, initial conditions, and basic output processing for the rotating_gravity_current test case within MOM6-examples.
***
# Overview
There are four simulation directories in this test case: Layersetup_2D, Layersetup_3D, Zsetup_2D, and Zsetup_3D. All cases are identical with the exception of the coordinate system (layer coordinates in the first two and Z* ALE coordinates in the second two) and dimension (2-dimensional or 3-dimensional). Within each simulation directory there are three Jupyter notebooks for generating the initial conditions. For example, within Zsetup_2D: "Initial conditions - 2D Z.ipynb" generates initial temperature and salinity conditions, "Initial conditions - forcing.ipynb" generates the surface forcing initial conditions, and "Initial conditions - topography.ipynb" generates the topography. (Likewise for the other directories.) There is also a notebook for basic plotting of the output data, titled "Analysis --xz fields.ipynb".

Below, we will examine how to create initial conditions for both Z* and layer coordinates (slightly more complicated in the latter), how to modify MOM_input and other runtime features, and how to handle output and restarts. 
***

# Initial Conditions
## Z* Coordinates
## Layer Coordinates
