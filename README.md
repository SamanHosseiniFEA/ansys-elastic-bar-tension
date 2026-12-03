# Elastic steel bar in tension with Ansys

This benchmark applies uniform axial traction to a rectangular steel bar and checks the result against linear elasticity.

| Input | Value |
| --- | --- |
| Length, width, height | 100 mm, 20 mm, 10 mm |
| Young's modulus | 200,000 MPa |
| Poisson's ratio | 0.30 |
| Tensile traction at x = 100 mm | 100 MPa |
| Mapped SOLID185 element size | 5 mm |

The model constrains only the normal displacement on each of the x = 0, y = 0 and z = 0 planes. These constraints remove rigid-body motion while allowing lateral contraction. The APDL input uses negative pressure to apply an outward traction.

## Validation

The cross-sectional area is 200 mm². For uniform axial traction p, the expected axial stress is p, the elongation is pL/E and the axial support reaction is −pA.

| Check | Analytical | Ansys |
| --- | ---: | ---: |
| Axial displacement across the loaded face | 0.050 mm | 0.050 mm |
| Axial stress across the bar | 100.000 MPa | 100.000 MPa |
| Axial support reaction | −20,000 N | −20,000 N |

The minimum and maximum axial displacement at the loaded face, the minimum and maximum axial stress, and the total axial reaction all passed the preset 5% tolerance and agreed with the analytical values to the displayed precision. These checks cover one small-strain load case on one mesh.

![Ansys axial displacement contour showing 0 mm at the support and 0.05 mm at the loaded end](axial-displacement.png)

Axial displacement in mm at the final load, with true-scale deformation.

## Open and run

Open **elastic_bar.wbpz** in Workbench and restore it to a writable folder. The Static Structural system carries the geometry. The Mechanical APDL system runs the benchmark input, including materials, mesh, supports and load. Update the Mechanical APDL system to generate solver results.

For a standalone run, read **elastic_bar.dat** into Mechanical APDL in a clean working directory. In POST1, read the final result set to check axial displacement, axial stress and the support reaction.
