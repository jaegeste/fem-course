# Exercises

The following exercises serve to **deepen the knowledge acquired in the modules**. All FE analyses must produce results whose magnitude is as independent as possible from the mesh influence, every numerical value used in Excel calculations must include its unit, and all analytical solutions must be created in Excel with regard to the exam.

<!--
TODO: To be revised by the lecturer. Display only after explicit approval.

## Pressure Sensor – Draft Exercise

!!! warning "Draft – not yet approved as an examination task"
    Geometry import, the connection between diaphragm and frame, and reference results must be checked before use in an exercise or examination. The task consolidates familiar FEM methods; knowledge of electrical sensor readout is not required.

### Task Definition

The geometry of a pressure sensor is provided in [drucksensor.stp](media/uebungen/drucksensor.stp). A square diaphragm with a free side length of **10 mm** and a thickness of **0.1 mm** is supported by a surrounding frame. The frame has external dimensions of **14 mm × 14 mm** and a height of **1 mm**.

For this task, silicon is modelled as homogeneous, isotropic and linearly elastic as a simplification. Use **E = 163,000 N/mm²** and **ν = 0.27**. The underside of the surrounding frame is fixed. A continuous mechanical connection without relative movement is assumed between diaphragm and frame. A uniform pressure of **p = 1 kPa = 0.001 N/mm²** acts vertically downwards, normal to the free upper diaphragm surface. Use small deformations.

### Pressure sensor task a)

Use two mutually perpendicular symmetry planes through the diaphragm centre and create a quarter model. Explain in Excel why geometry, material, supports and loading permit this reduction. Which displacement components must be constrained on the cut faces? Which pressure must be applied to the quarter model?

### Pressure sensor task b)

Calculate the displacement of the diaphragm centre normal to the diaphragm in ANSYS. Document the evaluation direction and use the magnitude of this displacement for the following comparisons. Perform a mesh study and demonstrate that the evaluated displacement changes by less than **5 %** with further refinement. Document mesh sizes, element counts and results in Excel.

### Pressure sensor task c)

For a thin square plate ideally clamped along all four edges under uniform pressure, the following approximation applies [@TimoshenkoPlates1959]:

\[
D=\frac{Et^3}{12(1-\nu^2)},\qquad
w_\mathrm{max}=0.00126\,\frac{pa^4}{D}
\]

Here, \(a\) is the **full free side length** of the plate, \(t\) is its thickness and \(D\) is the plate flexural rigidity in \(\mathrm{N\,mm}\) when using N and mm. The formula assumes small deflections and ideal edge clamping.

Calculate the analytical centre deflection in Excel and determine the relative deviation of your FE result from the analytical value. Also assess the ratio \(w_\mathrm{max}/t\). Explain why an explicitly modelled frame may differ from ideal clamping directly at the diaphragm edge, even when its underside is fixed. Assess mesh convergence separately from agreement with the analytical idealisation.

### Pressure sensor task d)

The pressure is increased to **2 kPa** without changing the geometry. Predict the centre deflection using your linear-elastic FE result and check the prediction in ANSYS. Document in Excel which modelling assumptions this scaling relies on.

---
-->

## Steel ruler

The geometry of a steel ruler is provided in the file [lineal.stp](media/uebungen/lineal.stp). It is subjected to a tensile force \(F\) acting along its longitudinal direction. The material is structural steel according to the ANSYS database, but with a **Young’s modulus of 210,000 N/mm²** and a **yield strength of 300 MPa**.

### Steel ruler task a)

Use Excel to calculate the tensile force at which no plastic deformation occurs yet. What is the resulting change in length at this force? Hooke’s law \(\sigma = \varepsilon \cdot E\) applies.

### Steel ruler task b)

Verify your results for force or stress and deformation with an ANSYS calculation. Choose boundary conditions such that lateral contraction of the component is not constrained at any location.

---

## Hold-down device

The illustrated hold-down device is provided in the file [niederhalter.stp](media/uebungen/niederhalter.stp). It is subjected to compression and fixed according to the figure. Its cross-sectional area in the small cross-section is 300 mm².

[![Boundary conditions for the static structural analysis of the hold-down device](media/uebungen/niederhalter.png){width=350px}](media/uebungen/niederhalter.png "Boundary conditions for the static structural analysis of the hold-down device"){.glightbox}

Determine the notch stress factor for the transition between the small and large cross-section. Use ANSYS and Excel for this purpose. The relation \(\sigma_k = \sigma_n \cdot \alpha_k\) applies.

---

## Notched Shaft

The shaft shown in the figure is given in the file [gekerbte_welle.stp](media/uebungen/gekerbte_welle.stp). It is fully fixed at its right end (location B) and loaded by a bending moment **M = 250 Nm** at the left end (location A), see figure.

<!-- markdownlint-disable MD033 --> <br> <!-- markdownlint-enable MD033 -->

[![Shaft with critical cross section](media/uebungen/gekerbte_welle.png){width=500px}](media/uebungen/gekerbte_welle.png "Shaft with critical cross section"){.glightbox}

### Notched Shaft Task a)

Identify the critical cross section in ANSYS and evaluate the equivalent stress at this location as accurately as possible. Use a convergence criterion. Any locations with diverging results are to be excluded from the result evaluation.

### Notched Shaft Task b)

The nominal stress at the notch root of the central notch is **14.50 MPa**. What is the notch factor? Document your procedure in Excel. The following relation applies:

\[
\sigma_{\text{max}} = \sigma_N \cdot \alpha_k
\]

---

## Base Plate, Bending

The base plate shown in the figure is given in the file [grundplatte.stp](media/uebungen/grundplatte.stp). The material is structural steel according to the ANSYS material database.

<!-- markdownlint-disable MD033 --> <br> <!-- markdownlint-enable MD033 -->

[![Base plate component, bending.](media/uebungen/grundplatte.png){width=450px}](media/uebungen/grundplatte.png "Base plate component, bending."){.glightbox}

### Base Plate, Bending Subtask a)

The base plate is fully fixed on its underside (in the figure, this is the non visible surface at the bottom). In addition, a force **F = 100 kN** acts on the surface marked in red in the figure.

Where is the most highly stressed location in the component? To answer this, implement a model in ANSYS that serves purely to determine the critical cross section in a global analysis. Document your result in Excel (for example by means of a screenshot).

### Base Plate, Bending Subtask b)

For the region of the component identified in a), generate a focused result for the equivalent stress and determine a solution that is as well approximated as possible using adaptive meshing (change < 10 %).

---

## Base Plate, Tension

The base plate shown in the figure is given in the file [grundplatte.stp](media/uebungen/grundplatte.stp). The material is structural steel according to the ANSYS material database. In this case, the base plate is subjected to tensile loading by the force **F = 750 kN**, see the figure on the left. The base plate is fully fixed on its underside (in the figure, this is the non visible surface at the bottom).

[![Base plate component, tension.](media/uebungen/grundplatte_2_3.png){width=700px}](media/uebungen/grundplatte_2_3.png "Base plate component, bending."){.glightbox}

### Base Plate, Tension Subtask a)

Estimate in Excel the change in length of the cylindrical cross section (marked in the Figure on the right). Hooke’s law applies:

\[
\sigma = \varepsilon \cdot E
\]

The data of the cylindrical cross section are:

* Length: 30 mm  
* Diameter: 100 mm
* Bore diameter: 20 mm

### Base Plate, Tension Subtask b)

Implement the base plate under tensile loading in ANSYS. The force acts on the surfaces marked in red as shown in the figure.

Generate a result that shows the deformation of the surface marked in green, see the figure on the right.

### Base Plate, Tension Subtask c)

Between the deformation obtained in subtask a) and that obtained in subtask b), a difference of a few 1/1000 mm can be observed. Explain the reasons for this deviation in Excel.

---

## Rectangular Flange

The rectangular flange shown in the figure is given in the file [rechteckflansch.prt](media/uebungen/rechteckflansch_schnitt.stp). Its material is structural steel (according to the ANSYS material database).

[![Rectangular flange](media/uebungen/rechteckflansch.png){width=400px}](media/uebungen/rechteckflansch.png "Rectangular flange"){.glightbox}

### Rectangular Flange Task Part a)

Use the symmetry of the rectangular flange by means of a *cyclic region*. Calculate the maximum equivalent stress and the maximum deformation in ANSYS.

* The rectangular flange is fully fixed at the outer bores (marked in blue in the figure).  
* A pressure **P = 200 bar** acts on the inner bore.
* Manually refine the mesh at the locations of highest equivalent stress.

### Rectangular Flange Task Part b)

**In addition** to the pressure implemented in a), a tensile force **F = 25 kN** acts on the end face of the rectangular flange, as shown in the figure:

[![Rectangular flange, surface for tensile force application](media/uebungen/rechteckflansch_2.png){width=400px}](media/uebungen/rechteckflansch_2.png " Surface for tensile force application"){.glightbox}

Extend the model by adding the force and use ANSYS to calculate the maximum equivalent stress and the maximum deformation.

---

## Table

Given is the video of a table shown below as well as the associated geometry [tisch.stp](media/uebungen/tisch.stp). The video shows a table that, after a short excitation, oscillates with large amplitude and over a long duration. Such behaviour is undesirable for use in a dining room.

<!-- markdownlint-disable MD033 -->
<video controls width="700">
  <source src="/fem-course/media/08_modalanalyse/tisch.mp4" type="video/mp4">
  Your browser does not support this video.
</video>
<!-- markdownlint-enable MD033 -->

### Table task a)

Which two parameters could be modified to mitigate this problem? The question is to be answered from a machine dynamics perspective. The two options are to be stated in Excel.

**Note:** No calculations are required.  

### Table task b)

Perform a modal analysis of the table in ANSYS that allows the phenomenon shown in the video to be captured numerically. Choose the boundary conditions (e.g. constraints, contacts) appropriately and calculate the first **eight** eigenmodes. For the entire assembly, initially use the material *Structural Steel* from the ANSYS material database.

### Table task c)

Subsequently extend the implemented model by applying differentiated material assignments. The materials are to be defined as follows:

* Frame: Aluminium  
  Density 2.7 kg/dm³, Young’s modulus 70 GPa, Poisson’s ratio ν = 0.35

* Table top: Oak  
  Density 0.94 kg/dm³, Young’s modulus 23 GPa, Poisson’s ratio ν = 0.4

What influence does the choice of material have on the eigenfrequencies? Document the results in Excel.

### Table task d)

Under real operating conditions, the table is not always empty. Therefore, extend the model by an additional mass that loads the table through an extensive selection of food and drinks. The type of implementation and the chosen parameters are to be selected appropriately.

---

## Street lamp

Given is the video of a street lamp.

<!-- markdownlint-disable MD033 -->
<video controls width="700">
  <source src="/fem-course/media/08_modalanalyse/lampe.mp4" type="video/mp4">
  Your browser does not support this video.
</video>
<!-- markdownlint-enable MD033 -->

### Street lamp task a)

Briefly describe, in bullet points, which phenomenon can be observed. Use Excel for this.  

### Street lamp task b)

Using the geometry [lampe.stp](media/uebungen/lampe.stp), create an analysis in ANSYS that at least reproduces the phenomenon in a basic manner. Material: *Structural Steel* (from the ANSYS database).  

### Street lamp task c)

Which of the eigenfrequencies you calculated can be observed in the video? State the mode in Excel.  