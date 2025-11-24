Assignment: Mesh Normalization, Quantization, and Error Analysis
----------------------------------------------------------------

Project Overview
----------------
This project implements a pipeline for preprocessing 3D mesh data. It covers:
1. Loading and inspecting raw .obj mesh files.
2. Normalizing geometry using Min-Max and Unit Sphere methods.
3. Quantizing coordinates into discrete bins (1024 bins).
4. Reconstructing the mesh and calculating Mean Squared Error (MSE).

Prerequisites
-------------
To run the scripts, please install the required dependencies:

    pip install open3d numpy matplotlib

Folder Structure
----------------
```plaintext
.
├── 8samples                    # Original .obj files for testing
├── output_meshes               # Normalized and quantized .obj files
├── plots                       # Screenshots and graphs generated
├── main.ipynb                  # Jupyter notebook with code and results
├── Report.pdf                  # Final analysis and observations
└── README.txt                  # This file
```

How to Run the Code
-------------------
Note: Please update the 'FILE_PATH' variable at the top of each script if 
the input .obj file is in a different location.

1. Open `main.ipynb` in Jupyter Notebook or JupyterLab.
2. Execute all cells sequentially to perform normalization, quantization,
   reconstruction, and error analysis.

Summary of Results
------------------
* Min-Max Normalization achieved the lowest reconstruction error (~1e-7) because it 
  maximizes bin utilization across all axes. However, it distorts the aspect ratio.
* Unit Sphere Normalization preserves the object's shape/proportions but yields 
  slightly higher error on the X-axis due to lower resolution utilization for 
  narrow dimensions.

For detailed analysis and graphs, please refer to 'Report.pdf'.