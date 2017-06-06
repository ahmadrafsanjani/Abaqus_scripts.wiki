Welcome to the **ABAQUS Scripts** wiki!

Here, you can find exemplary Python scripts for finite element simulation of solid mechanics problems in ABAQUS.

# Periodic Boundary Condition
In this example, we study the uniform deformation of a square frame with periodic boundary conditions (PBC).
You can run the code in windows command line (CMD) as:

    abaqus cae nogui=square_pbc.py



# Strain Energy in Shell Elements
ABAQUS outputs the _total strain energy_ (ALLSE) and does not provide the contributions of _membrane strain energy_ (MSE) and _bending strain energy_ (BSE) separately. In this example, we calculate MSE and BSE from _section forces_ (SF), _section moments_ (SM), _section strains_ (SE) and _section curvatures_ (SK).

    abaqus cae nogui=shell_strain_energy.py
Results are written in `shell_strain_energy.csv` file in the following format:

    time, ALLSE(ABAQUS), ALLSE=BSE+MSE, BSE, MSE