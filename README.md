# MSE 123 —  Electrical Characterization of Semiconductors and Rutherford Backscattering Spectrometry (RBS)

**Electronic Materials Processing · Fall 2026 · November 2, 2026**  
The lecture acknowledges Dr. Kin Man Yu of National Sun Yat-sen University, formerly at Lawrence Berkeley National Laboratory. Slide numbers below refer to the lecture PDF.
# MSE 123 — Electrical Characterization of Semiconductors

**Electronic Materials Processing · Fall 2026**

## 1. What electrical characterization measures

| Property | Notation or interpretation |
| --- | --- |
| Conductivity type | $n$-type or $p$-type |
| Free-carrier concentrations | Electron density $n$ and hole density $p$ |
| Carrier mobilities | Electron mobility $\mu_n$ and hole mobility $\mu_p$, also written $\mu_e$ and $\mu_h$ |
| Electrically active impurity concentrations | Donor density $N_D$ and acceptor density $N_A$ |
| Impurity or defect energy levels | Electronic states associated with impurities or defects |
| Carrier lifetime | The notes emphasize minority-carrier lifetime |
| Capture cross-section | A measure of how readily an impurity or defect captures a carrier |

A hot probe uses the sign of the thermoelectric voltage to identify conductivity type. A four-point probe measures resistivity or sheet resistance with the appropriate geometry factor. Spreading-resistance measurements can profile electrical properties with depth. The notes pair the Hall effect with resistivity to obtain carrier type, concentration, and mobility when a single carrier type dominates.

Let $q>0$ denote the magnitude of the elementary charge. The zero-field conductivity and resistivity are related by

$$
\sigma=\frac{1}{\rho}=q(n\mu_n+p\mu_p).
$$

A single resistivity measurement gives the sum of the electron and hole contributions. The Hall measurement supplies information about the carrier sign and density.

## 2. Hall effect in a sample with one dominant carrier type

The sketch shows a rectangular $p$-type sample. Current $I_x$ flows along $+\hat{x}$ through a cross-section of width $w$ and thickness $d$. The magnetic field is $\mathbf B=B_z\hat{z}$, and the Hall voltage is measured across the width in the $y$ direction. Use the voltage polarity for which $V_H=wE_y$.

The Lorentz force on a carrier of signed charge $q_c$ is

$$
\mathbf F=q_c(\mathbf E+\mathbf v\times\mathbf B).
$$

With $\mathbf v=v_x\hat{x}$, the cross product is $-v_xB_z\hat{y}$. The transverse circuit is open, so charge redistributes until the magnetic force is balanced by the Hall electric field. A relaxation-time drag term has no transverse component in steady state because $v_y=0$.

$$
q_c(E_y-v_xB_z)=0
\quad\Rightarrow\quad
E_y=v_xB_z.
$$

For holes, $q_c=q$. The relations $J_x=qpv_x$ and $I_x=J_xwd$ give

$$
v_x=\frac{I_x}{qpwd},
\qquad
V_H=wE_y=\frac{I_xB_z}{qpd}.
$$

The width cancels because a wider sample lowers the current density but increases the distance over which the Hall field is measured.

$$
R_H=\frac{E_y}{J_xB_z}=\frac{dV_H}{I_xB_z}.
$$

| Dominant carrier | Hall coefficient in the ideal single-carrier model | Carrier density |
| --- | --- | --- |
| Holes | $R_H=+1/(qp)$ | $p=1/(qR_H)$ |
| Electrons | $R_H=-1/(qn)$ | $n=-1/(qR_H)$ |

The Hall mobility is $\mu_H=\lvert R_H\rvert/\rho=\lvert R_H\rvert\sigma$. It equals the single-carrier drift mobility when the Hall scattering factor is one.

## 3. Two-carrier Hall effect and the Hall scattering factor

When both electrons and holes conduct, set $b=\mu_n/\mu_p$ and take $R_H(B)$ to mean the transverse resistivity divided by $B$, with the polarity used above. In the classical two-carrier model,

$$
R_H(B)=
\frac{(p-b^2n)+(\mu_nB)^2(p-n)}
{q\left[(p+bn)^2+(\mu_nB)^2(p-n)^2\right]}.
$$

### Low-field limit

If $\mu_nB\ll1$ and $\mu_pB\ll1$, the small-$B$ expression is

$$
R_H(0)=\frac{p-b^2n}{q(p+bn)^2}
=\frac{p\mu_p^2-n\mu_n^2}{q(p\mu_p+n\mu_n)^2}.
$$

The denominator is squared, as follows from the full equation and as written on the next page of the notes. The standalone low-field line on page 3 omits that square. The sign of the low-field Hall coefficient reflects the mobility-squared-weighted carrier populations.

Because $\mu B$ is dimensionless in SI, convert mobility to m²/(V·s) when $B$ is in tesla.

| Mobility | Field for which $\mu B=1$ | Low-field condition for that mobility |
| --- | ---: | --- |
| $10^3\,\mathrm{cm^2/(V\,s)}$ | 10 T | $B\ll10\,\mathrm T$ |
| $10^5\,\mathrm{cm^2/(V\,s)}$ | 0.1 T | $B\ll0.1\,\mathrm T$ |

### High-field limit

For $p\ne n$, when the field-dependent terms dominate,

$$
R_H(\infty)=\frac{1}{q(p-n)}.
$$

The notes give mobility above $100\,\mathrm{cm^2/(V\,s)}$ and $3<b<10$ as practical context for using this limit. The actual crossover depends on the applied field and the degree of electron–hole compensation. Near $p=n$, the exact expression is important because the field-dependent terms are proportional to $p-n$ and $(p-n)^2$.

### Hall scattering factor

The Hall scattering factor $r$ accounts for the energy dependence of the momentum-relaxation time $\tau$. In the single-carrier relaxation-time model, the low-field factor is expressed as

$$
r=\frac{\langle\tau^2\rangle}{\langle\tau\rangle^2}.
$$

The notes also express the field-dependent single-carrier factor as $r(B)=R_H(B)/R_H(\infty)$. The single-carrier coefficients are $r/(qp)$ for holes and $-r/(qn)$ for electrons. With a common $r$ for both carrier types, the low-field two-carrier coefficient is $r(p-b^2n)/[q(p+bn)^2]$.

| Scattering mechanism | Representative $r$ in the notes |
| --- | ---: |
| Lattice scattering | 1.18 |
| Ionized impurity scattering | 1.93 |
| Neutral impurity scattering | 1.00 |

The notes give $n$-type GaAs as an example, with $r=1.17$ at 0.01 T and $r=1.006$ at 8.3 T. In the high-field single-carrier limit, $r\to1$. In the single-carrier case, the measured Hall mobility is

$$
\mu_H=\frac{\lvert R_H\rvert}{\rho}
=\begin{cases}
r\mu_p & \text{for holes},\\
r\mu_n & \text{for electrons}.
\end{cases}
$$

## 4. Hall bar and van der Pauw measurement geometries

### Six-contact Hall bar

| Measurement | Contacts in the sketch |
| --- | --- |
| Drive current down the bar | Inject between 1 and 4 |
| Measure transverse Hall voltage $V_H$ | Read between 2 and 6 |
| Measure longitudinal voltage $V_\rho$ | Read between 2 and 3 |

The longitudinal voltage gives the bar resistance over the voltage-contact spacing $L_{23}$. For a uniform rectangular cross-section, $\rho=(V_\rho/I_x)wd/L_{23}$ using positive longitudinal resistance.

### Four-contact van der Pauw sample

The van der Pauw sketch shows four small contacts around the perimeter of a thin sheet with thickness $\delta$. The standard resistivity relation applies to a uniform, isotropic, simply connected sheet with small perimeter contacts. Define $V_{kl}=V_k-V_l$ and $R_{ij,kl}=V_{kl}/I_{ij}$, where current is driven from $i$ to $j$. Choose the signed contact polarity consistently for the Hall measurement and use positive longitudinal readings for the resistivity calculation.

Drive current between 2 and 4 and measure voltage between 1 and 3 for the Hall configuration.

$$
\begin{aligned}
\Delta R_{24,13}&=R_{24,13}(B)-R_{24,13}(0),\\
R_H&=\frac{\delta\,\Delta R_{24,13}}{B},\\
\rho&=\frac{\pi\delta}{\ln2}
\frac{R_{12,34}+R_{23,41}}{2}\,f.
\end{aligned}
$$

The geometry correction $f$ depends on the ratio $R_{12,34}/R_{23,41}$ and equals one when the two longitudinal readings coincide. The notes sketch a range from about 0.2 to 1 for the correction factor. Equivalently, solve directly for the sheet resistance $R_s=\rho/\delta$ using

$$
\exp\!\left(-\frac{\pi R_{12,34}}{R_s}\right)
+\exp\!\left(-\frac{\pi R_{23,41}}{R_s}\right)=1.
$$

The carrier-density magnitude $n_{\mathrm{dom}}$ in the single-carrier model with $r=1$ and the Hall mobility follow as

$$
\begin{aligned}
n_{\mathrm{dom}}
&=\frac{\lvert B\rvert}{q\delta\lvert\Delta R_{24,13}\rvert},\\
\mu_H
&=\frac{2\ln2}{\pi}
\frac{\lvert\Delta R_{24,13}/B\rvert}
{(R_{12,34}+R_{23,41})f}.
\end{aligned}
$$

The inferred density depends on thickness. The mobility can be calculated from resistance ratios because thickness cancels. Reversing the magnetic field and taking the odd-in-field part, $[R_{24,13}(+B)-R_{24,13}(-B)]/2$, helps reject a longitudinal offset. The notes also mention averaging repeated configurations and sketch a contact-placement example with error below 10% for $\ell/L<0.1$, where $\ell$ is the indicated corner-contact dimension and $L$ is the sample side length. That figure describes a particular geometry. [NIST Hall-effect measurement link as written in the notes](https://www.nist.gov/pml/div683/hall.cfm)

## 5. Nonuniform layers and parallel conduction

### A nonuniform p-type layer

Let the hole concentration and mobility vary with depth $x$ from 0 to $d$. The sheet concentration is the number of carriers per unit area, $P_s=\int_0^d p(x)\,dx$. In the low-field limit with $r=1$, define the sheet Hall coefficient $R_{H,s}=R_H/d$ and the sheet resistance $R_s=\rho/d$. The parallel depth slices give

$$
\begin{aligned}
R_s&=\frac{1}{q\int_0^d p(x)\mu_p(x)\,dx},\\
R_{H,s}&=
\frac{\int_0^d p(x)\mu_p^2(x)\,dx}
{q\left[\int_0^d p(x)\mu_p(x)\,dx\right]^2},\\
\langle\mu_H\rangle&=\frac{R_{H,s}}{R_s}
=\frac{\int_0^d p(x)\mu_p^2(x)\,dx}
{\int_0^d p(x)\mu_p(x)\,dx}.
\end{aligned}
$$

The Hall mobility is an average weighted by the local sheet-conductance contribution. If mobility is uniform, $R_{H,s}=1/(qP_s)$.

### Two p-type layers

For conducting layers in parallel, let $d=d_1+d_2$, $P_{s,i}=p_i d_i$, and $\mu_i$ be the hole mobility in layer $i$. Their low-field apparent Hall sheet concentration and Hall mobility are

$$
\begin{aligned}
P_{s,\mathrm{Hall}}
&=\frac{(P_{s,1}\mu_1+P_{s,2}\mu_2)^2}
{P_{s,1}\mu_1^2+P_{s,2}\mu_2^2},\\
\mu_H&=\frac{P_{s,1}\mu_1^2+P_{s,2}\mu_2^2}
{P_{s,1}\mu_1+P_{s,2}\mu_2}.
\end{aligned}
$$

The notes illustrate layers of equal thickness. Using sheet concentrations incorporates each layer’s thickness directly. Equal mobilities give $P_{s,\mathrm{Hall}}=P_{s,1}+P_{s,2}$. When the mobilities differ, the Hall sheet concentration is weighted by the two mobilities.

For strips of equal length $L$ and width $w$, $R_i=\rho_i L/(wd_i)$ and $1/R=1/R_1+1/R_2$. The zero-field conductivity therefore satisfies

$$
\frac{d}{\rho}=\frac{d_1}{\rho_1}+\frac{d_2}{\rho_2},
\qquad
\sigma=\frac{\sigma_1 d_1+\sigma_2 d_2}{d}.
$$

### General two-layer result at finite field

Let $R_{H1}$ and $R_{H2}$ be the signed bulk Hall coefficients of the individual layers. For the classical parallel-channel model written in the notes, set $D=R_{H1}d_2+R_{H2}d_1$. The effective bulk coefficient is

$$
R_H(B)=d\,
\frac{R_{H1}\sigma_1^2d_1+R_{H2}\sigma_2^2d_2
+R_{H1}R_{H2}\sigma_1^2\sigma_2^2DB^2}
{(\sigma_1d_1+\sigma_2d_2)^2+\sigma_1^2\sigma_2^2D^2B^2}.
$$

The two limits are

$$
\begin{aligned}
R_H(0)&=
R_{H1}\frac{d_1}{d}\left(\frac{\sigma_1}{\sigma}\right)^2+
R_{H2}\frac{d_2}{d}\left(\frac{\sigma_2}{\sigma}\right)^2,\\
R_H(\infty)&=\frac{R_{H1}R_{H2}d}{R_{H1}d_2+R_{H2}d_1}
\quad\text{for } D\ne0.
\end{aligned}
$$

At low field the more conductive layer can dominate the result. At high field, two one-carrier $p$-type layers give $R_H(\infty)=d/[q(P_{s,1}+P_{s,2})]$.

## 6. Capacitance–voltage measurement of a p–n junction

### Depletion width and junction capacitance

The band sketch shows the $p$ and $n$ materials joining to form a junction. At equilibrium the Fermi level is constant, the bands bend across the depletion width $W=x_p+x_n$, and the built-in energy barrier is $qV_{\mathrm{bi}}$.

For an abrupt (step) junction in the depletion approximation,

$$
W=\left[
\frac{2\epsilon_s(V_{\mathrm{bi}}-V_a)}{q}
\left(\frac{1}{N_A}+\frac{1}{N_D}\right)
\right]^{1/2},
$$

where $\epsilon_s$ is semiconductor permittivity and $V_a$ is the applied DC voltage taken positive for forward bias. Reverse bias increases $W$. Under the usual nondegenerate, fully ionized homojunction assumptions,

$$
V_{\mathrm{bi}}=\frac{k_{\mathrm B}T}{q}\ln\!\left(\frac{N_A N_D}{n_i^2}\right).
$$

Charge neutrality across the depletion region gives the depletion charge magnitude $Q_s$ per unit area.

$$
Q_s=qN_Dx_n=qN_Ax_p
=q\frac{N_A N_D}{N_A+N_D}W.
$$

The depletion capacitance per unit area is the small-signal derivative at the selected bias.

$$
C'=\left|\frac{dQ_s}{dV_a}\right|
=q\frac{N_A N_D}{N_A+N_D}\left|\frac{dW}{dV_a}\right|
=\frac{\epsilon_s}{W}.
$$

The charge is nonlinear in applied voltage because $W$ changes with bias. For area $A$, $C_{\mathrm{tot}}=AC'$.

### Extracting doping and built-in voltage from a C–V plot

For an $n^+p$ junction, $N_D\gg N_A$ and depletion extends mainly into the $p$ side. The one-sided expression becomes

$$
C'\simeq\epsilon_s\left[\frac{2\epsilon_s(V_{\mathrm{bi}}-V_a)}{qN_A}\right]^{-1/2},
\qquad
\frac{1}{C_{\mathrm{tot}}^2}
\simeq\frac{2(V_{\mathrm{bi}}-V_a)}{q\epsilon_sN_AA^2}.
$$

| Feature of the linear fit of $1/C_{\mathrm{tot}}^2$ versus $V_a$ | Extracted quantity |
| --- | --- |
| Horizontal intercept | $V_{\mathrm{bi}}$ |
| Slope $m=-2/(q\epsilon_sN_AA^2)$ | $N_A=2/(q\epsilon_s A^2\lvert m\rvert)$ |

The slope is positive if the horizontal axis is reverse-bias magnitude $V_R=-V_a$. A $p^+n$ junction similarly gives the lightly doped $n$ side’s $N_D$. The notes point out that a Schottky diode gives a similar one-sided depletion C–V relationship.

### Measuring capacitance with a small AC signal

Superimpose a small AC voltage on the DC bias and record the current response. For an ideal capacitive response, the impedance magnitude is $1/(\omega C_{\mathrm{tot}})$, with $\omega=2\pi f_{\mathrm{AC}}$. The waveform sketch labels the difference between the peak and the valley as the peak-to-peak amplitude.

$$
V_{\mathrm{pp}}=\frac{I_{\mathrm{pp}}}{\omega C_{\mathrm{tot}}},
\qquad
C_{\mathrm{tot}}=\frac{I_{\mathrm{pp}}}{2\pi f_{\mathrm{AC}}V_{\mathrm{pp}}}.
$$

Repeating this measurement at different DC biases gives the capacitance data used in the linear fit.

# RBS

<img width="1344" height="756" alt="image" src="https://github.com/user-attachments/assets/23ed7646-0ad6-456a-988f-68bcc8733360" />

## 1. What RBS measures

RBS directs a beam of energetic ions, commonly MeV helium ions, at a sample and records the energy of ions scattered back toward a detector. An RBS spectrum plots **counts per channel** against **detected energy** or calibrated channel number.

| Spectrum feature | Physical origin | Information obtained |
| --- | --- | --- |
| High-energy edge for an element | Mass-dependent energy transfer in an elastic collision at the surface | Target mass and elemental assignment |
| Integrated counts from an element | Scattering cross-section, incident ion count, detector solid angle, and the amount of material | Areal density, implant dose, or composition |
| Energy shift or width | Stopping on the way to and from the scattering site | Depth, film thickness, or the spread of an implant |
| Change from random to aligned incidence | Ion channeling in an ordered lattice | Crystalline quality, defects, and impurity lattice sites |

**Applications** include thin-film thickness, composition and depth uniformity, interdiffusion, solid-state reactions, impurity and defect distributions, surface relaxation, and crystalline quality of homoepitaxial and heteroepitaxial films.

**Strengths.** RBS is direct, can be quantitative without a composition standard given a known geometry and cross-section, and profiles depth without sectioning. It generally needs little specimen preparation, can analyze crystalline or amorphous samples, is commonly treated as nondestructive, and can be combined with techniques such as PIXE, PIGE, and channeling.

**Limitations.** The lecture gives representative lateral resolution of about 1 mm and depth resolution of about 100 Å (10 nm). It notes impaired mass discrimination above roughly 70 u and moderate sensitivity to light impurities, with a representative threshold above $10^{18}\,\mathrm{cm^{-3}}$. Conventional RBS does not directly identify microstructure or crystal phases. Channeling adds information about lattice order, and elemental depth profiles can test proposed reaction products.

### Instrument, history, and related techniques (slides 1–9)

- **Geiger–Marsden experiment.** Alpha particles were scattered from thin gold foil in 1909. Rutherford’s 1911 interpretation treated the central charge and alpha-particle charge as localized for the close encounters considered.
- **Compact instrument.** The NEC MAS1000 example shows an ion source, accelerator, focusing and bending elements, and an experimental chamber. The chamber contains beam collimators, fixed and movable particle detectors, and a PIXE detector.
- **Surveyor V.** The spacecraft landed in Mare Tranquillitatis on September 11, 1967. The lunar surface instrument used alpha sources and measured backscattered alpha particles and emitted protons to infer elemental composition.
- **Method-selection charts.** The Eurofins EAG charts compare analytical spot size against detection limit and summarize sampling depths. Their ranges depend on technique and specimen. SIMS can profile trace species, and ellipsometry uses an optical response to infer film properties such as thickness.

| Technique | Signal or role in the lecture |
| --- | --- |
| SIMS | Secondary ion mass spectrometry |
| LEIS and MEIS | Low- and medium-energy ion scattering |
| RBS and CH | Backscattered projectiles and their yield under crystal alignment |
| ERA and HFS | Elastic recoil analysis/detection and hydrogen forward scattering, useful for lighter recoil species |
| PIXE and PIGE | Particle-induced X-ray and gamma-ray emission |
| NRA | Nuclear reaction analysis |

The ion-beam chart places SIMS and LEIS in the low-energy range, MEIS in the intermediate range, and RBS, channeling, and several complementary techniques in the MeV regime.

## 2. Kinematic factor and element identification (slides 12–17)

Let $m_1$ be the incident ion mass, $m_2$ the initially stationary target mass, $v_0$ the incident speed, $v_1$ the scattered speed, and $v_2$ the recoil speed. The lab-frame projectile scattering angle is $\theta$ and the target recoil angle is $\phi$.

$$
\begin{aligned}
\tfrac12m_1v_0^2&=\tfrac12m_1v_1^2+\tfrac12m_2v_2^2,\\
m_1v_0&=m_1v_1\cos\theta+m_2v_2\cos\phi,\\
m_1v_1\sin\theta&=m_2v_2\sin\phi.
\end{aligned}
$$

Eliminating the recoil velocity gives the fraction of incident kinetic energy retained by the projectile. For the backscattering case with $m_2>m_1$,

$$
K=\frac{E_1}{E_0}
=\left[
\frac{\sqrt{m_2^2-m_1^2\sin^2\theta}+m_1\cos\theta}{m_2+m_1}
\right]^2.
$$

$$
K(180^\circ)=\left(\frac{m_2-m_1}{m_2+m_1}\right)^2,
\qquad
K(90^\circ)=\frac{m_2-m_1}{m_2+m_1}.
$$

For fixed projectile and angle, heavier targets give higher surface backscatter energies. A projectile cannot scatter through angles above $90^\circ$ from a lighter stationary target in this two-body model. Forward recoil techniques provide a complementary signal for light atoms.

### Example — Cu, Ag, and Au

For 2.5 MeV He at $170^\circ$, the lecture lists the following rounded factors. Energies in the last column are calculated from those rounded factors.

| Target | $K$ | Surface energy $KE_0$ (MeV) |
| --- | ---: | ---: |
| ¹⁹⁷Au | 0.923 | 2.308 |
| ¹⁰⁹Ag | 0.864 | 2.160 |
| ¹⁰⁷Ag | 0.862 | 2.155 |
| ⁶⁵Cu | 0.783 | 1.958 |
| ⁶³Cu | 0.777 | 1.943 |

The measured spectrum labels the Cu isotope separation at about 17 keV and the Au peak FWHM at 14.8 keV. The rounded Cu factors give a 15 keV difference, and the Ag isotope separation inferred from the listed factors is only about 5 keV.

### Mass resolution

At $180^\circ$, the smallest target mass interval corresponding to a system energy interval $\delta E_1$ is approximated by differentiating $E_1=E_0K$.

$$
\delta m_2 \simeq
\frac{(m_2+m_1)^3}{4m_1(m_2-m_1)}
\,\frac{\delta E_1}{E_0}.
$$

For $m_1=4\,\mathrm{u}$, $E_0=2000\,\mathrm{keV}$, and $\delta E_1=20\,\mathrm{keV}$, the estimates are **1.48 u** at $m_2=40\,\mathrm{u}$ and **3.84 u** at $m_2=70\,\mathrm{u}$. The two Ga isotopes, near 68.9 u and 70.9 u, are about 2 u apart and cannot be resolved under these conditions. The lecture compares He, C, and O projectiles and shows Ga/As spectra at 1–4 MeV. Heavier projectiles can improve the kinematic separation at fixed fractional energy resolution, but their actual energy broadening can be greater.

## 3. Scattering cross-section, yield, and composition (slides 18–19, 26, 28)

Use $\sigma_i=d\sigma_i/d\Omega$ for the differential scattering cross-section at the measurement angle. The integrated counts $A_i$ from species $i$ in a sufficiently thin layer are

$$
A_i=\sigma_i\,\Omega\,Q\,(Nt)_i,
\qquad
(Nt)_i=\frac{A_i}{\sigma_i\Omega Q}.
$$

Here $\Omega$ is detector solid angle in steradians, $Q$ counts incident ions, and $(Nt)_i$ is areal density in atoms/cm². For a uniform layer, $(Nt)_i=N_it$. For an implant, the areal density is the dose integrated through depth.

### Rutherford cross-section

For unscreened Coulomb scattering, define $C=Z_1Z_2e^2/(4\pi\varepsilon_{\mathrm{vac}})$ in SI notation, $a=m_1/m_2$, and $D=\sqrt{1-a^2\sin^2\theta}$. In the lab frame for $m_2>m_1$,

$$
\sigma(\theta)
=\left(\frac{C}{2E}\right)^2
\frac{(D+\cos\theta)^2}{D\,\sin^4\theta}.
$$

Here $E$ is the projectile energy immediately before the collision. At exactly $180^\circ$ the angular expression is evaluated by its limit. For a very heavy target this reduces to

$$
\sigma(\theta)\simeq
\left(\frac{Z_1Z_2e^2}{16\pi\varepsilon_{\mathrm{vac}}E}\right)^2
\frac{1}{\sin^4(\theta/2)}.
$$

At fixed geometry, yield scales approximately as $(Z_1Z_2/E)^2$, with a target-mass correction when needed. Slide 19 appears to mix the heavy-target $\sin^4(\theta/2)$ term with the finite-mass angular factors and repeats $Z_1$ in the proportionality. The equations above use consistent lab-frame and heavy-target forms.

### Example — Si and W

Slide 19 uses 2 MeV He, $\theta=165^\circ$, $Q=1.5\times10^{14}$ ions, and $\Omega=1.8\times10^{-3}\,\mathrm{sr}$.

| Species | Cross-section (cm²/sr) | Integrated counts | Calculated areal density (atoms/cm²) |
| --- | ---: | ---: | ---: |
| Si | $2.5\times10^{-25}$ | 200 | $2.96\times10^{15}$ |
| W | $7.4\times10^{-24}$ | 6000 | $3.00\times10^{15}$ |

W gives about 30 times as many counts as Si because of its larger cross-section. The two areal densities are nearly equal.

### Stoichiometry and counts per channel

For a uniform $\mathrm{A}_m\mathrm{B}_n$ film, write the integrated areas as $A_{\mathrm A}$ and $A_{\mathrm B}$. The common ion count and detector solid angle cancel.

$$
\frac{m}{n}
=\frac{A_{\mathrm A}}{A_{\mathrm B}}
 \frac{\sigma_{\mathrm B}}{\sigma_{\mathrm A}}
\approx\frac{A_{\mathrm A}}{A_{\mathrm B}}
 \left(\frac{Z_{\mathrm B}}{Z_{\mathrm A}}\right)^2.
$$

The $Z^2$ form is the lecture’s approximation for comparable scattering geometry and energies. The cross-section ratio is the form to use when those corrections matter.

An energy channel of width $\delta E$ corresponds locally to a depth interval $\delta t=\delta E/[S_0]$. With total atomic density $N$, atomic fraction $c_i$, and effective stopping cross-section $[\epsilon_0]$, the ideal single-channel count for species $i$ is

$$
H_i(E)\simeq \sigma_i\Omega Q\,Nc_i\,\delta t
=\sigma_i\Omega Q\frac{c_i\,\delta E}{[\epsilon_0]}.
$$

For the implanted As example, use the integrated As area and the Si counts per channel as a reference. For the Si reference $c_{\mathrm{Si}}\simeq1$.

$$
\frac{A_{\mathrm{As}}}{H_{\mathrm{Si}}}\simeq
\frac{\sigma_{\mathrm{As}}}{\sigma_{\mathrm{Si}}}
\frac{(Nt)_{\mathrm{As}}}{\delta E/[\epsilon_0]_{\mathrm{Si\ in\ Si}}}.
$$

Using the $Z^2$ approximation replaces the cross-section ratio with $(Z_{\mathrm{As}}/Z_{\mathrm{Si}})^2$. Normalizing to the host signal cancels $Q$ and $\Omega$.

## 4. Energy loss, depth, and film thickness (slides 20–25)

Define the positive stopping power $S(E)=-dE/d\ell$ along the ion path. Electronic stopping comes from excitation and ionization. Nuclear stopping comes from energy transferred to nuclei in collisions. In the MeV regime illustrated here, the continuous energy-loss estimate is dominated by electronic stopping.

$$
S(E)=S_{\mathrm{elec}}(E)+S_{\mathrm{nucl}}(E)\approx S_{\mathrm{elec}}(E).
$$

The individual large-angle collision still determines the kinematic energy shift. On a trajectory from a buried scattering site, loss occurs before the collision and again as the ion exits. The same element therefore appears at lower detected energy when the scattering site is deeper. In the illustrated thin heavy film on a lighter substrate, the film gives a finite high-energy band and the substrate gives a lower-energy continuum.

### Thin-film approximation

Let $t$ be the normal depth, $\alpha$ the incident angle to the inward normal, and $\beta$ the exit angle to the outward normal. Assuming approximately constant stopping powers on each leg,

$$
E_{\mathrm{det}}(t)
&\simeq K\left(E_0-\frac{S_{\mathrm{in}}t}{\cos\alpha}\right)-\frac{S_{\mathrm{out}}t}{\cos\beta},\\
\Delta E&=KE_0-E_{\mathrm{det}}(t)\simeq\left(\frac{KS_{\mathrm{in}}}{\cos\alpha}+\frac{S_{\mathrm{out}}}{\cos\beta}\right)t=[S_0]t.
$$

For normal incidence, $\alpha=0$ and $\beta=180^\circ-\theta$. This gives a positive exit path length, as in the slide 24 example with $\cos10^\circ$. Slides 22–23 display a cosine of the scattering angle in the exit term even though the drawing labels the acute supplementary angle. $S_{\mathrm{in}}$ is evaluated near $E_0$ and $S_{\mathrm{out}}$ near $KE_0$ or a representative exit-leg energy. In a multilayer fit, both path integrals may have to be evaluated with energy-dependent stopping.

With atomic density $N$ and stopping cross-section $\epsilon=S/N$, in eV·cm² per atom,

$$
t = \frac{\Delta E}{[S_0]} = \frac{\Delta E}{N[\epsilon_0]}.
$$

For a compound film, thickness estimates from either elemental band should agree when each width is divided by its own effective stopping power **in the compound**. Scattering from different atoms has a different $K$ and therefore different outgoing energy and effective stopping.

### Example — Al thickness from Au markers and the Al band

A nominal 4000 Å Al film has Au markers at the front and back. The 3 MeV ⁴He spectrum shows an Au marker separation of 175 keV and Al band width of 165 keV. The slide gives $K_{\mathrm{Au}}=0.9225$ and $K_{\mathrm{Al}}=0.5525$.

| Al stopping input for the Au calculation | Value |
| --- | ---: |
| Atomic density $N_{\mathrm{Al}}$ | $6.02\times10^{22}\,\mathrm{cm^{-3}}$ |
| $\epsilon_{\mathrm{Al}}$ at 3 MeV | $36.56\times10^{-15}\,\mathrm{eV\,cm^2/atom}$ |
| $\epsilon_{\mathrm{Al}}$ at 2.57 MeV on the back-marker exit leg | $39.34\times10^{-15}\,\mathrm{eV\,cm^2/atom}$ |
| Corresponding stopping powers | $2.20\times10^9$ and $2.37\times10^9\,\mathrm{eV/cm}$ |

Divide the Au energy difference by $K_{\mathrm{Au}}S_{\mathrm{in}}+S_{\mathrm{out}}/\cos10^\circ$ to obtain about 395 nm, consistent with the slide’s **3945 Å**. Applying the same geometry with the Al kinematic factor and the appropriate Al exit stopping power gives the slide’s **3937 Å**.

### Bragg’s additivity rule

For $\mathrm{A}_m\mathrm{B}_n$, the approximate stopping cross-section **per formula unit** and **per atom** are, respectively,

$$
\epsilon_{\mathrm{formula}}\simeq m\epsilon_{\mathrm A}+n\epsilon_{\mathrm B},
\qquad
\epsilon_{\mathrm{atom}}\simeq
\frac{m\epsilon_{\mathrm A}+n\epsilon_{\mathrm B}}{m+n}.
$$

With the lecture values $\epsilon_{\mathrm{Al}}=44\times10^{-15}$ and $\epsilon_{\mathrm O}=35\times10^{-15}\,\mathrm{eV\,cm^2/atom}$, $\mathrm{Al}_2\mathrm{O}_3$ gives $193\times10^{-15}\,\mathrm{eV\,cm^2/formula\ unit}$ or $38.6\times10^{-15}\,\mathrm{eV\,cm^2/atom}$. Slide 25’s worked example adds the terms even though the general line prints an equals sign between them. Its value of 193 uses formula-unit normalization.

## 5. Implantation, simulation, and interfacial reactions (slides 27–30)

### Arsenic implanted into silicon

For the 2 MeV He example, the lecture gives $K_{\mathrm{As}}=0.809$, $K_{\mathrm{Si}}=0.566$, $[\epsilon_0]_{\mathrm{Si\ in\ Si}}=92.6\times10^{-15}$, and $[\epsilon_0]_{\mathrm{As\ in\ Si}}=95.3\times10^{-15}\,\mathrm{eV\,cm^2/atom}$. The As peak center lies 68 keV below the expected As surface energy, and the peak FWHM is 60 keV. Using the Si atomic density of about $5.0\times10^{22}\,\mathrm{cm^{-3}}$ and a Gaussian approximation for the implant profile gives

$$
\begin{aligned}
R_p &\simeq
\frac{68\,\mathrm{keV}}{N_{\mathrm{Si}}[\epsilon_0]_{\mathrm{As\ in\ Si}}}
\approx 1420\,\mathrm{\mathring A},\\
\Delta R_p &\simeq
\frac{60\,\mathrm{keV}}{2.355\,N_{\mathrm{Si}}[\epsilon_0]_{\mathrm{As\ in\ Si}}}
\approx 540\,\mathrm{\mathring A},\\
(Nt)_{\mathrm{As}}&=\frac{A_{\mathrm{As}}}{\sigma_{\mathrm{As}}\Omega Q}.
\end{aligned}
$$

$R_p$ is the projected range and $\Delta R_p$ is the Gaussian standard deviation in depth. The slide calculation uses the measured FWHM directly. Instrumental broadening and energy straggling can contribute when extracting an intrinsic implant spread.

### RBS simulation and silicide formation

| Lecture figure | How to read it |
| --- | --- |
| La–Sr–Mn–O on Si | A layered-film calculation is overlaid on the He backscatter data. The figure labels O near the low-energy Si background, followed by distinct Mn, Sr, and La features at progressively higher energies. Peak position, width, and yield constrain an assumed film composition and thickness. |
| Ni on Si before and after reaction | The schematic starts with a 1000 Å Ni film. After reaction to form Ni₂Si, the Ni signal broadens and decreases in height as Ni is distributed through a thicker reacted layer. A Si contribution from within the silicide appears above the buried substrate edge. |
| Pd on Si, 2 MeV ⁴He | The figure compares the as-deposited film, Pd₂Si, and PdSi. As Si is incorporated into the reacted layer, the Pd band is lower and extends farther to low energy, and the Si edge and near-surface contribution change. The curve labels identify the compositions modeled in the slide. |

## 6. Ion channeling (slides 31–39)

### Random, planar, and axial incidence

| Geometry | Beam direction and yield |
| --- | --- |
| Random incidence | The beam is deliberately misaligned from major crystal directions. The resulting yield serves as a reference. |
| Planar channeling | The beam travels nearly parallel to a family of crystal planes through the spaces between them. |
| Axial channeling | The beam is aligned with an open direction along atomic rows. Near-surface atoms shadow atoms farther along those rows, suppressing close collisions and backscatter. |

The channeling sketch illustrates shadow cones and trajectories bending within channels between atomic rows. The lecture defines the **minimum yield** using aligned and random counts over the same spectral window:

$$
\chi_{\min}=\frac{Y_{\mathrm{channeled}}}{Y_{\mathrm{random}}}
\sim 0.02\text{–}0.06
$$

for representative well-channeled spectra. The **critical half-angle** $\psi_{1/2}$ is half the angular dip width measured halfway between the minimum and random yield levels. The measured minimum, width, and shape can change with lattice disorder and dechanneling, and also depend on the ion energy and crystallographic direction.

### Defects, epitaxy, and amorphous layers

| Case | Channeling spectrum signature |
| --- | --- |
| Well-ordered crystal or coherent homoepitaxy | Low aligned yield through the film and substrate, with a near-surface peak from atoms encountered before full shadowing develops. |
| Line defects | Small-angle scattering redirects ions out of channels, raising the yield at greater depth. |
| Point defects | Atoms displaced into accessible positions can directly backscatter ions, adding a localized signal. |
| Interface disorder or misoriented epitaxy | An interface feature or elevated film yield can appear, depending on where alignment is disrupted. The lecture compares random and $\langle111\rangle$ spectra of a ~720 Å NiSi₂ epitaxial film on Si(111). |
| Amorphous or strongly disordered surface layer | The aligned near-surface yield approaches the random curve. Its energy width can be converted to depth. Slide 36 compares different degrees of disorder and shows time-series spectra along $\langle100\rangle$ and $\langle111\rangle$, tracking recovery of channeling with treatment. |

### Locating an impurity in the lattice

The ion flux is suppressed near atomic rows and can be enhanced toward the center of an axial channel. Plotting the impurity yield against beam tilt and comparing it with the host yield helps distinguish sites.

| Site | Expected angular pattern in the lecture sketches |
| --- | --- |
| Substitutional | Impurity follows the host channeling dip. |
| Small or large displacement from a row | Impurity dip depth or shape departs from the host curve. Large displacement can add structure inside the host dip. |
| Interstitial at the channel center | Flux enhancement can produce a peak near exact alignment. |
| Random site occupancy | Impurity yield stays roughly flat as the host yield dips. |
| Mixed substitutional and interstitial occupancy | A central peak or shoulder can be superimposed on a broader dip. |

**Simultaneous channeling RBS and PIXE.** The $\mathrm{Ga}_{0.95}\mathrm{Mn}_{0.05}\mathrm{As}$ example uses 2 MeV ⁴He. Channeling RBS compares random and $\langle100\rangle$-aligned host backscatter to assess crystalline quality. Channeling PIXE measures the Mn $K_\alpha$ and $K_\beta$ lines to probe whether Mn follows the host lattice.

In $\mathrm{Ga}_{1-x-y}\mathrm{Be}_y\mathrm{Mn}_x\mathrm{As}$, the lecture compares Mn PIXE and host RBS angular scans along $\langle110\rangle$ and $\langle111\rangle$ at several Be contents. The $\langle100\rangle$, $\langle110\rangle$, and $\langle111\rangle$ lattice projections show how cation, anion, tetrahedral interstitial, and hexagonal interstitial sites overlap or separate along different axes. The study reports that interstitial Mn increases with Be doping and reduces the Curie temperature $T_C$. The slide shows $T_C=61$ K at $y=0$ and $19$ K at $y=0.03$, and also includes scans at $y=0.11$ (K. M. Yu et al., 2003).

## References listed in the lecture (slide 41)

### Books

- W. K. Chu, J. W. Mayer, and M. A. Nicolet, *Backscattering Spectrometry*, Academic Press, 1978.
- J. R. Tesmer and M. Nastasi, eds., *Handbook of Modern Ion Beam Materials Analysis*, MRS, 1995.
- L. C. Feldman, J. W. Mayer, and S. T. Picraux, *Materials Analysis by Ion Channeling*, Academic Press, 1982.
- J. R. Bird and J. S. Williams, eds., *Ion Beam Materials Analysis*, Academic Press, 1989.
- L. C. Feldman and J. W. Mayer, *Fundamentals of Surface and Thin Film Analysis*, Elsevier, 1986.
- C. R. Brundle, C. A. Evans Jr., and S. Wilson, eds., *Encyclopedia of Materials Characterization*, Butterworth-Heinemann, 1992.

### Reviews and course links

- W. K. Chu et al., “Principles and applications of ion beam techniques for the analysis of solids and thin films,” *Thin Solid Films* **17**, 1 (1973).
- L. C. Feldman, “MeV ion scattering for surface structure determination,” *Crit. Rev. Solid State Mater. Sci.* **10**, 143 (1981).
- D. David, “New trends in ion-beam analysis,” *Surf. Sci. Rep.* **16**, 333 (1992).
- W. K. Chu and J. R. Liu, “Rutherford backscattering spectrometry: reminiscences and progresses,” *Mater. Chem. Phys.* **46**, 183 (1996).
- [Eurofins EAG SIMS tutorial](https://www.eag.com/app-note/sims-tutorial/)
- [J. A. Woollam ellipsometry tutorial](https://www.jawoollam.com/resources/ellipsometry-tutorial)
- [CEA RBS theory link as listed in the lecture](http://www.cea.com/cai/rbstheo/cairtheo.htm)
## Concetpts:  In RBS,  turning a spectrum into **element, amount, and depth**. In electrical characterization,  turning Hall and C–V measurements into **carrier type, density, mobility, and doping**.



| Priority | Topic | Be able to do this without notes |
| --- | --- | --- |
| 1 | **RBS spectrum** | Label the surface edge \(KE_0\), identify which side corresponds to deeper atoms, use integrated peak area to find areal density, and convert an energy width to thickness. |
| 1 | **Single-carrier Hall effect** | Given signed \(V_H\), current, field, thickness, and resistivity, calculate \(R_H\), identify \(n\)- or \(p\)-type, and find carrier density and Hall mobility. |
| 1 | **Junction C–V** | Sketch \(1/C_{\mathrm{tot}}^2\) versus bias. Use the slope to get the lightly doped side’s concentration and the extrapolated intercept to get \(V_{\mathrm{bi}}\). |
| 2 | **RBS implants and channeling** | Find implant range from the peak shift, estimate straggle from its FWHM, and explain why an aligned crystal gives a lower yield than a randomly oriented crystal. |
| 2 | **Hall geometry and mixed conduction** | Identify the current and voltage contacts in the Hall bar and van der Pauw sketches. Explain why a faster carrier or a more conductive layer can dominate the low-field Hall signal. |
| 3 | **Longer derivations** | Review RBS mass resolution and Bragg’s rule, then the two-carrier and parallel-layer Hall limits. Practice recovering the limits from the full equations. |

## 2. Equations

**RBS**

- **Element** — $$E_{\mathrm{surface}} = K E_0$$. For the same incident ion and angle, heavier target atoms give a higher surface-edge energy. For the **same element**, deeper atoms give lower detected energy because the ion loses energy on both legs of the trip.
- **Amount** — $$(Nt)_i = \frac{A_i}{\sigma_i \Omega Q}$$. Use the **integrated counts** $$A_i$$. Different elements can give very different counts at the same areal density because their cross-sections differ.
- **Depth or thickness** — $$t = \frac{\Delta E}{[S_0]}$$. At normal incidence, $$[S_0] = K S_{\mathrm{in}} + \frac{S_{\mathrm{out}}}{\cos\beta}$$, where $$\beta = 180^\circ - \theta$$ is the exit angle from the outward normal. For an implant, $$R_p = \frac{\Delta E_{\mathrm{peak}}}{[S_0]}$$ and $$\Delta R_p \approx \frac{\mathrm{FWHM}}{2.355[S_0]}$$ under the lecture’s Gaussian approximation.

**Electrical characterization**

- **Hall** — $$R_H = \frac{d V_H}{I B}$$. With the lecture’s voltage convention, $$R_H < 0$$ indicates electrons and $$R_H > 0$$ indicates holes in the single-carrier model. With Hall factor $$r = 1$$, density is $$\frac{1}{q|R_H|}$$ and mobility is $$\mu_H = \frac{|R_H|}{\rho}$$.
- **Two carriers** — At low field, the Hall sign follows $$p\mu_p^2 - n\mu_n^2$$. A smaller population of high-mobility electrons can therefore give a negative Hall coefficient. If asked to write the full **low-field** equation, remember the denominator is $$q(p\mu_p + n\mu_n)^2$$.
- **C–V** — Start from $$C_{\mathrm{tot}} = \frac{\epsilon_s A}{W}$$. For a one-sided abrupt junction, plotting $$\frac{1}{C_{\mathrm{tot}}^2}$$ against reverse-bias magnitude $$V_R$$ gives a positive slope $$m = \frac{2}{q\epsilon_s N_{\mathrm{light}} A^2}$$. The extrapolated intercept is at $$V_R = -V_{\mathrm{bi}}$$. If the axis is applied voltage $$V_a = -V_R$$, the slope is negative and the intercept is $$+V_{\mathrm{bi}}$$.

## 3. Questions

1. **RBS thickness.** A film’s surface edge is at $$1.80\text{ MeV}$$ and its buried edge is at $$1.68\text{ MeV}$$. The effective stopping power is $$3.0 \times 10^9\text{ eV/cm}$$. Find the thickness and explain why the buried edge is lower in energy.
2. **Hall calculation.** A $$500\text{ nm}$$ film gives $$V_H = -2.0\text{ mV}$$ at $$I = 1.0\text{ mA}$$ and $$B = 0.50\text{ T}$$. Its resistivity is $$0.020\ \Omega\cdot\mathrm{cm}$$. Find carrier type, density, and Hall mobility. Assume one carrier type and $$r = 1$$.
3. **C–V extraction.** An $$n^+p$$ junction has $$A = 10^{-4}\ \mathrm{cm^2}$$, $$\epsilon_s = 1.04 \times 10^{-12}\ \mathrm{F/cm}$$, and the fit $$\frac{1}{C_{\mathrm{tot}}^2} = (2.4 \times 10^{22})(V_R + 0.70)$$, with $$V_R$$ in volts and $$C_{\mathrm{tot}}$$ in farads. Find $$N_A$$ and $$V_{\mathrm{bi}}$$.
4. **Channeling.** The same energy window gives $$120$$ aligned counts and $$3,000$$ random counts. Find $$\chi_{\min}$$. What could an increase in the aligned yield near the surface indicate if the alignment is held fixed?

**Answers**

1. **$$400\text{ nm}$$.** The same element has the same kinematic factor, but ions scattered at the buried interface lose more energy entering and exiting the film.
2. **$$n$$-type**, $$R_H = -2.0\ \mathrm{cm^3/C}$$, $$n \approx 3.1 \times 10^{18}\ \mathrm{cm^{-3}}$$, and $$\mu_H = 100\ \mathrm{cm^2/(V\cdot s)}$$.
3. **$$N_A \approx 5.0 \times 10^{16}\ \mathrm{cm^{-3}}$$** and **$$V_{\mathrm{bi}} = 0.70\text{ V}$$**. The fitted line crosses zero at $$V_R = -0.70\text{ V}$$.
4. **$$\chi_{\min} = 0.040$$**, or $$4\%$$. Higher aligned yield near the surface could indicate disorder or an amorphous layer that disrupts channeling.

**Au-marker thickness, Si/W yield, and As implant** examples, on **Hall and C–V**.
