# Module 07 – Frequency Response

!!! warning "Draft – not yet approved for the course"
    This module is prepared for a future extension and has not yet been added to the navigation. The application example, its load data and the ANSYS screenshots still need to be selected and checked. The following steps describe the intended workflow; numerical reference results are not yet available.

## Learning Objectives

This module develops the following knowledge and skills:

* Difference between modal analysis and harmonic analysis
* Steady-state response of a linear structure to a harmonic load
* Meaning of amplitude, phase and frequency response function
* Effect of damping on resonance amplification
* Implementation of a harmonic analysis using mode superposition
* Assessment of mesh, frequency resolution and number of retained modes

## Motivation and Key Questions

[Modal analysis](08_modalanalyse.en.md) determines natural frequencies and mode shapes. However, it does not provide a physical vibration amplitude under a specified external load. Harmonic analysis extends this investigation: How strongly does a structure vibrate at a particular excitation frequency? What is the phase difference between load and response?

The steady-state response after the initial transient is considered. A single impact or the initial transient requires a transient analysis. A harmonic stress analysis alone does not constitute a fatigue assessment either.

## Theoretical Background

### Equation of Motion and Steady-State Response

For the linear FE model with viscous damping:

\[
M\ddot{u}(t)+C\dot{u}(t)+Ku(t)=p(t)
\]

Here, \(M\), \(C\) and \(K\) are the mass, damping and stiffness matrices. Using the complex load amplitude \(\hat p\) and \(\omega=2\pi f\), the load is written as

\[
p(t)=\operatorname{Re}\left(\hat p\,\mathrm{e}^{\mathrm{i}\omega t}\right)
\]

The corresponding assumption for the steady-state displacement is \(u(t)=\operatorname{Re}(\hat u\,\mathrm{e}^{\mathrm{i}\omega t})\). This gives:

\[
\underbrace{\left(K-\omega^2M+\mathrm{i}\omega C\right)}_{K_\mathrm{dyn}(\omega)}\hat u=\hat p
\]

The dynamic stiffness \(K_\mathrm{dyn}\) depends on the excitation frequency. For an individual displacement degree of freedom, \(\lvert\hat u_j\rvert\) is the amplitude and \(\arg(\hat u_j)\) is the phase relative to the chosen time reference. A sinusoidal excitation can be represented in the same notation by an appropriate load phase [@AnsysHarmonicTheory].

### Frequency Response Function

For a single harmonic force at degree of freedom \(k\) and the displacement response at degree of freedom \(j\):

\[
H_{jk}(\omega)=\frac{\hat u_j(\omega)}{\hat F_k(\omega)}
\]

This displacement frequency response function has the unit \(\mathrm{m/N}\). Magnitude and phase depend on excitation location, measurement location and direction. For several simultaneous loads, their spatial distribution, including relative phases, must be specified.

A natural frequency does not necessarily produce a visible peak in every frequency response function. The load must excite the corresponding mode, and the selected response quantity must capture it. A fixed evaluation point with a specified direction is therefore more informative than a displacement maximum whose location changes across the structure.

### Damping and Dynamic Amplification

For the viscously damped single-degree-of-freedom oscillator with mass \(m\), damping coefficient \(d\), spring stiffness \(c\) and constant force amplitude \(F_0\):

\[
m\ddot{x}+d\dot{x}+cx=F_0\cos(\omega t),\qquad
\omega_0=\sqrt{\frac{c}{m}},\qquad
\zeta=\frac{d}{2\sqrt{mc}},\qquad r=\frac{\omega}{\omega_0}
\]

The amplitude relative to the static displacement \(x_\mathrm{stat}=F_0/c\) is:

\[
V(r)=\frac{X}{x_\mathrm{stat}}
=\frac{1}{\sqrt{(1-r^2)^2+(2\zeta r)^2}}
\]

The phase lag is calculated with the correct quadrant using \(\varphi=\operatorname{atan2}(2\zeta r,1-r^2)\); the response is \(x(t)=X\cos(\omega t-\varphi)\). At \(r=1\) and \(\zeta>0\), \(V=1/(2\zeta)\). For \(0<\zeta<1/\sqrt{2}\), the amplitude maximum occurs at \(r=\sqrt{1-2\zeta^2}\), slightly below the undamped natural frequency.

Increasing damping reduces and broadens the resonance peak of this model. However, it does not bring the motion to rest while harmonic excitation continues: the free component decays, but the forced response persists. Without damping, there is no finite steady-state solution when a coupled mode is excited at resonance.

!!! note "Scope"
    This amplification function applies to a single-degree-of-freedom oscillator with constant force amplitude. For unbalance excitation, the force amplitude increases with the square of rotational speed. The curves must therefore not be equated directly.

### Mode Superposition

The displacement is approximated using a limited number of mode shapes:

\[
u(t)\approx\Phi q(t)=\sum_{r=1}^{n}\phi_r q_r(t)
\]

For decoupled modal equations, each retained mode satisfies:

\[
\left(k_r-\omega^2m_r+\mathrm{i}\omega c_r\right)\hat q_r=\hat p_r
\]

The reduction can considerably decrease computational effort. Its accuracy depends on the suitability of the modal basis. The number of retained modes must therefore be checked through comparison calculations; the first six modes are not a general accuracy criterion. A direct harmonic solution does not require a preceding modal analysis [@AnsysHarmonicGuide].

### Modelling Assumptions and Damping Models

The analysis assumes linear behaviour, small deformations and unchanged support and contact conditions. Young’s modulus and geometry determine stiffness; density is additionally required for inertia.

Viscous damping, modal damping ratios and structural damping are different models. For Rayleigh damping, for example, \(C=\alpha M+\beta K\), with \(\alpha\) in \(\mathrm{s^{-1}}\) and \(\beta\) in \(\mathrm{s}\). A modal damping ratio \(\zeta\) is dimensionless. A structural loss factor must not be entered as the same numerical value without checking its definition.

## Task Definition – Intended Follow-on Example

!!! note "Example to be selected"
    The aim is a harmonic analysis of a structure already known from modal analysis. Whether to use the beam from that module or develop a new example remains open. Geometry, material, support faces, load amplitude, load direction, evaluation point and frequency range must be specified before the analysis is carried out.

The following investigations are intended for the future example:

1. Determine natural frequencies and mode shapes of the supported model.
2. Apply a harmonic load with specified amplitude and phase.
3. Evaluate magnitude and phase of directional displacement at a fixed point over frequency.
4. Investigate the effect of damping. The value \(\zeta=0.02\) from the source material may serve as an illustrative calculation case; it is not an experimentally determined material property.
5. Vary mesh, frequency resolution and number of retained modes separately.
6. Investigate stresses at selected response peaks and check the assumption of linear behaviour.

## Implementation in ANSYS – Intended Workflow

### 1. Project Management and Geometry Import

Create a Modal analysis system and import the selected geometry. Document the project and units as in the previous modules.

### 2. Material and Mesh

Assign Young’s modulus, Poisson’s ratio and density. Adapt the mesh and element order to the geometry and assess them using the relevant natural frequencies and subsequently the response quantities. A uniform-looking mesh alone does not demonstrate accuracy.

An Euler–Bernoulli beam solution can serve as an analytical comparison for sufficiently slender beams. It must not be equated with the actual element formulation: BEAM188 and BEAM189 include shear deformation according to Timoshenko theory; see [Element Types](05_elementtypen_ansatzf.en.md). For a solid model, the solid element formulation used is relevant.

### 3. Modal Analysis and Linking

Apply the intended support conditions and calculate suitable modes. Then link a Harmonic Response analysis to the modal solution. Check which geometry, mesh and support data have been transferred. A mode shape plot does not provide a load amplitude.

### 4. Harmonic Load and Damping

Specify load face or location, direction, amplitude and phase. Pressure acts normal to the selected face; a global direction can only be inferred if the face orientation is known. Explicitly document the damping model and its parameters [@AnsysHarmonicGuide].

### 5. Frequency Range and Resolution

Choose the frequency range from the investigation objective and relevant modes. Use additional frequency points near narrow peaks. A fixed number of 50 intervals is insufficient as evidence of accuracy. Increase resolution until the location and magnitude of the evaluated peak change sufficiently little.

### 6. Evaluation

Evaluate directional displacement amplitude and phase at the specified point. Document frequency in Hz, displacement with its unit and phase in degrees. If a phase jump occurs, first check the chosen angle representation and very small response amplitudes.

Investigate stresses at the frequencies governing those stresses. A displacement peak at one point need not coincide with the greatest local stress. For complex multicomponent stress states, consider the definition of the reported equivalent stress, including its phase evaluation.

## Discussion of Results

* Do prominent response frequencies correspond to mode shapes that can be excited?
* How do amplitude and phase change with damping?
* Does the result remain stable with a finer mesh, higher frequency resolution and a larger modal basis?
* Are stresses and displacements consistent with the linear modelling assumptions?
* Does the response at low frequencies approach the corresponding static solution, provided there is no rigid-body motion?

Numerical results are to be added only after these checks have been carried out. Comparison with an analytical solution checks the computational model; experimental validation requires measurement data.

## Example Development Status

The geometry [Hbeam.stp](media/09_frequenzantwort/Hbeam.stp) and the ten original English screenshots are retained as working material in this module’s media folder. They document the origin of the H-section example and are not yet embedded as course instructions.

The source material uses an H-section fixed at both end faces, a global element size of 15 mm and a pressure amplitude of 2,000 MPa. Material data and loading are insufficiently documented or checked for a reliable reference example. These settings and the results shown are therefore not adopted as reference data. Future use requires a suitable load, a reproducible mesh study and new DE/EN screenshots.

## Self-assessment Quiz

<!-- markdownlint-disable MD033 -->

<?quiz?>
question: Which response does a harmonic analysis calculate?
answer: The complete initial transient after a load is switched on
answer-correct: The steady-state response to harmonic excitation
answer: Only natural frequencies without an external load
content:
Amplitude and phase are determined for the specified excitation frequency.
<?/quiz?>

<?quiz?>
question: What happens with damping present while harmonic excitation continues?
answer-correct: The free component decays; the steady-state forced response persists.
answer: All motion eventually comes to rest.
answer: The force amplitude automatically becomes zero.
content:
Damping does not mean that the structure comes to rest while excitation continues.
<?/quiz?>

<?quiz?>
question: How is a narrow resonance peak resolved reliably?
answer: By using the largest possible load amplitude
answer: By retaining exactly six modes in every model
answer-correct: By checking with additional frequency points around the peak
content:
Mesh, modal basis and frequency resolution must be assessed separately.
<?/quiz?>

<?quiz?>
question: Why may a natural frequency be barely visible in the chosen frequency response function?
answer: Every natural frequency must appear equally strongly in every frequency response function.
answer-correct: The load barely excites the mode, or the evaluation point barely captures it.
answer: Material density has no role in dynamics.
content:
The locations and directions of excitation and response determine how visible a mode is.
<?/quiz?>

<!-- markdownlint-enable MD033 -->
