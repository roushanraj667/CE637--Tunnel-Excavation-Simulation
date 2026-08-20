Actual Task to implement:
A circular tunnel of diameter 5 m is excavated at a depth of 10 m (measured to the center) in a
homogeneous soil mass. The soil domain should be modelled sufficiently large to represent a
semi-infinite medium. Simulate the initial geostatic stress condition followed by staged
excavation of the tunnel in Abaqus under plane strain conditions. Determine the displacement
field around the tunnel and the surface settlement profile. Use material parameters from a
relevant research paper and validate the results.

Paper for calibrating data for Ersak sand has been uploaded.

The objective of this assignment is to implement, validate, and compare a constitutive model using both numerical simulation and a custom stress integration routine.

1. Model Calibration
   Calibrate the model parameters using the values provided in Table 3 of the reference research paper. Ensure that all parameters are consistently interpreted and implemented.

2. Finite Element Modelling in Abaqus
    Develop a numerical model of the problem in Abaqus using the calibrated parameters. Perform the simulation and extract the following results:
    1. Load–displacement response at the boundary
    2. Deviatoric stress–strain response at a representative internal element
    3. Volumetric stress–strain response at the same element
    4. Contour plots of von Mises stress
    5. Contour plots of equivalent plastic strain

3. Stress Integration Routine Development
    Using the constitutive relations provided in Table 2 of the paper, develop a stress integration algorithm in either MATLAB or Python.
    The implementation should use the same set of calibrated parameters as in the Abaqus model.

5. Data Extraction and Validation
    Extract the strain history of a selected element from the Abaqus simulation and use it as input to the developed stress integration code. Compute the corresponding stress response.

6. Results Comparison
    1. Plot the stress–strain response obtained from the custom code
    2. Compare these results with those obtained from Abaqus
    3. Analyze any discrepancies in terms of numerical implementation, integration scheme, or model assumptions
       
7. Discussion
    Provide critical comments on:
      1. The accuracy and consistency of Abaqus results
      2. The performance of the stress integration algorithm
      3. The agreement (or lack thereof) between the two approaches
