# Standards-Based Valve Design and Static Structural FEA Using ANSYS

This project demonstrates a basic Finite Element Analysis (FEA) workflow for a mechanically designed valve. The valve geometry was created based on applicable engineering design standards and subsequently imported into ANSYS Mechanical for static structural analysis.
The workflow also incorporates Python automation using PyMechanical to streamline model setup, mesh generation, boundary condition application, and result extraction.

## Engineering Workflow

1. **CAD Design**
   - Designed the valve geometry based on applicable engineering standards.
   - Exported the geometry in STEP format.
<img width="752" height="631" alt="GLOBE-VALVE" src="https://github.com/user-attachments/assets/d76a1313-186f-48c1-83db-7634dca4ff3f" />

2. **Geometry Import**
   - Imported the STEP geometry into ANSYS Mechanical.
   - Verified the geometry for subsequent FEA operations.
<img width="1600" height="1200" alt="01_imported_geometry" src="https://github.com/user-attachments/assets/15af3856-cc19-49ce-8478-1de0a1de3436" />

3. **Mesh Generation**
   - Generated a finite element mesh using a target element size of 5 mm.
   - Prepared the discretized geometry for structural calculations.
<img width="800" height="600" alt="02_imported_mesh" src="https://github.com/user-attachments/assets/dc3c5065-d17e-447a-98db-bc78327793ea" />

4. **Boundary Conditions**
   - Created Named Selections for the relevant geometric faces.
   - Applied Fixed Support to the designated faces.
   - Applied internal pressure of **1.635 MPa** to the selected pressure faces.
<img width="800" height="600" alt="03_imported_Boundary_conditions" src="https://github.com/user-attachments/assets/67e2065f-8ede-4d50-a817-dcd22f6df748" />

5. **Static Structural Analysis**
   - Defined the static structural analysis.
   - Evaluated the structural response under the applied loading conditions.

6. **Post-Processing**
   - Evaluated Equivalent (von Mises) Stress.
   - Evaluated Total Deformation.
   - Extracted and exported result visualizations.
<img width="800" height="600" alt="04_imported_Equivalent_Stress" src="https://github.com/user-attachments/assets/04aff045-35b3-4906-a173-1883d233681d" />
<img width="800" height="600" alt="05_imported_Total_Deformation" src="https://github.com/user-attachments/assets/acc8ea5a-dc04-4c60-a301-f926a89146da" />

## Tools and Technologies

- Python
- ANSYS Mechanical
- PyMechanical
- CAD Software
- STEP Geometry Format
- Finite Element Analysis (FEA)

## Analysis Results

The primary outputs generated from this project include:

- Finite Element Mesh Visualization
- Boundary Condition Visualization
- Equivalent (von Mises) Stress Contour
- Total Deformation Contour

## Disclaimer

This is an educational engineering simulation project. The analysis results should not be considered proof of design-code compliance or certification without appropriate verification, validation, and assessment against the applicable design standards.

## Acknowledgements

Special thanks to the **PyAnsys community and Ansys developers** for their excellent open-source tools, documentation, and support. Their contributions made it possible to explore Python-driven simulation workflows and learn more about engineering automation. Grateful for the community's continued efforts in making simulation more accessible to engineers and developers.
