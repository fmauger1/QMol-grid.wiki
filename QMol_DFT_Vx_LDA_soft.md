_**Warning: This page has not been fully converted yet. Links won't work and (some) equations won't show properly.**_



# `QMol_DFT_Vx_LDA_soft`

Local\-density approximation (LDA) Slater\-exchange potential and functional for soft\-Coulomb electron\-electron interaction potentials.

# Description

Use `QMol_DFT_Vx_LDA_soft` to describe the LDA Slater exchange potential and functional for soft\-Coulomb \[Javanainen 1988\] electron\-electron interaction potentials of the form


 $$ {\mathcal{V}}_{{\mathrm{e}\mathrm{e}}} (r)=\frac{Z}{\sqrt{r^2 +a_{\textrm{ee}}^2 }}~~~~~~(1) $$ 

 in [DFT models](./DFT.html). Following standard conventions, the LDA Slater exchange energy functional is


 $$ H_{{\mathrm{X}}}^{{\mathrm{L}\mathrm{D}\mathrm{A}}} \left\lbrack \rho^{\uparrow } ,\rho^{\downarrow } \right\rbrack =\frac{1}{2}\left(E_{{\mathrm{X}}}^{{\mathrm{L}\mathrm{D}\mathrm{A}}} \left\lbrack 2\rho^{\uparrow } \right\rbrack +E_{{\mathrm{X}}}^{{\mathrm{L}\mathrm{D}\mathrm{A}}} \left\lbrack 2\rho^{\downarrow } \right\rbrack \right)~~{\mathrm{a}\mathrm{n}\mathrm{d}~~{\mathrm{E}}_{{\mathrm{X}}}^{{\mathrm{L}\mathrm{D}\mathrm{A}}} [\rho ]=\int \rho (\mathrm{x})\varepsilon_{{\mathrm{X}}}^{{\mathrm{L}\mathrm{D}\mathrm{A}}} (\rho (\mathrm{x}))~\mathrm{d}\mathrm{x},~~~~~~(2)} $$ 

with the exchange\-energy per particle \[Mauger 2024\]


 $$ \varepsilon_{{\mathrm{X}}}^{{\mathrm{L}\mathrm{D}\mathrm{A}}} (\rho )=-\int_0^{\infty } \frac{\sin^2 u}{\pi u^2 }{\mathcal{V}}_{{\mathrm{e}\mathrm{e}}} \left(\frac{2u}{\pi \rho }\right)~du.~~~~~~(3) $$ 

This leads to the LDA Slater\-exchange potential


 $$ {\mathcal{V}}_{{\mathrm{X}}}^{{\mathrm{L}\mathrm{D}\mathrm{A},\uparrow }} [\rho^{\uparrow } ](x)=\varepsilon_{{\mathrm{X}}}^{{\mathrm{L}\mathrm{D}\mathrm{A}}} (2\rho^{\uparrow } (x))+2\rho^{\uparrow } (x)\times \partial_{\rho } \varepsilon_{{\mathrm{X}}}^{{\mathrm{L}\mathrm{D}\mathrm{A}}} (2\rho^{\uparrow } (x)),~~~~~~(4) $$ 

and likewise for the down\-spin potential ${\mathcal{V}}_{{\mathrm{X}}}^{{\mathrm{L}\mathrm{D}\mathrm{A},\downarrow }}$ . The integral of Eq. (3) does not have close\-form solution for soft\-Coulomb potentials of Eq. (1). Instead, we fit exchange\-energy per particle as


 $$ \varepsilon_{\textrm{x}} \left\lbrack a_{\textrm{ee}} \right\rbrack \left(\rho \right)=\frac{1}{a_{\textrm{ee}} }{\overline{\varepsilon} }_{\textrm{x}} \left(\frac{r_{\textrm{s}} }{a_{\textrm{ee}} }\right)~~{\mathrm{w}\mathrm{i}\mathrm{t}\mathrm{h}}~~r_{\textrm{s}} =\frac{1}{2\rho }~~{\mathrm{a}\mathrm{n}\mathrm{d}}~~{\overline{\varepsilon} }_{\textrm{x}} \left(r_{\textrm{s}} \right)=-\frac{1}{2}\frac{1+\alpha r_{\textrm{s}} }{\beta r_{\textrm{s}} +2\alpha mr_{\textrm{s}}^2 }\ln \left(1+\beta r_{\textrm{s}} +\gamma r_{\textrm{s}}^m \right),~~~~~~(5) $$ 

where we have introduced the 1D Wigner\-Seitz radius $r_{\textrm{s}}$ and the fitting constants are $a=10.18001817$ , $b=5.502143989$ , $\gamma =14.64700068$ , and $m=2.301803657$ . The form of the fit of Eq. (5) is chosen to enforce the two limits

 $$ {\overline{\varepsilon} }_{\textrm{x}} \left(r_{\textrm{s}} \right)\underset{r_{\textrm{s}} \to 0^+ }{\sim} -\frac{1}{2}~~\textrm{and}~~{\overline{\varepsilon} }_{\textrm{x}} \left(r_{\textrm{s}} \right)\underset{r_{\textrm{s}} \to +\infty }{\sim} -\frac{\ln r_{\textrm{s}} }{4r_{\textrm{s}} }.~~~~~~(6) $$ 

With these, the fitted exchange\-energy per particle and potential are within about or less than 0.1% of the integral value of Eq. (3)

<img src="https://github.com/fmauger1/QMol-grid/assets/116118430/8946d81a-2751-4acf-95d1-f647b4501292.png" alt="LDA exchange energy per particle for soft-Coulomb interaction" width="50%">

<img src="https://github.com/fmauger1/QMol-grid/assets/116118430/454a1e51-fce0-4aca-82a0-c41a0647ec0b.png" alt="LDA exchange potential for soft-Coulomb interaction" width="50%">

 $\varepsilon_{{\mathrm{t}\mathrm{h}}}$ is obtained for numerical integration of the integral of Eq. (3) while $\varepsilon_{{\mathrm{t}\mathrm{h}}}$ is the fit of Eq. (5), and $V_{{\mathrm{t}\mathrm{h}}}$ and $V_{{\mathrm{f}\mathrm{i}\mathrm{t}}}$ are the associated exhange potentials of Eq. (4), respectively; $\Delta \varepsilon =\varepsilon_{{\mathrm{t}\mathrm{h}}} -\varepsilon_{{\mathrm{f}\mathrm{i}\mathrm{t}}}$ and $\Delta V=V_{{\mathrm{t}\mathrm{h}}} -V_{{\mathrm{f}\mathrm{i}\mathrm{t}}}$ . All panels correspond are obtained with the (default) softening parameter $a_{\textrm{ee}}^2 =2$ . The oscillations at low density in the right panels only appear because of the relative error \-\- dividing two small numbers; also compare to the absolute results on the left panels \-\- and are not a concern for (TD)DFT simulations (*e.g.*, in this range of densities, the Kohn\-Sham potential would be dominated by the external and Hartree potentials). 


`QMol_DFT_Vx_LDA_soft` supports average\-density self\-interaction correction (ADSIC) \[Legrand 2002\].

# Class properties
## Electron\-interaction potential model

The `QMol_DFT_Vx_LDA_soft` class defines the following public get\-access properties; each can be changed using the `set` method:

### `charge (Z)`

Core charge $Z$ of Eq. (1) `[ nonnegative scalar (default 1) ]`

-  Physical electron\-electron interaction potentials have $Z=1$ (default) in Eq. (1), but a different value may be selected. 
### `softeningParameter (a)`

Soft\-Coulomb parameters $a$ of Eq. (1) `[ nonnegative scalar (default sqrt(2)) ]`

## Other properties

These properties cannot be edited with the `set` method.

### `isInitialized (isInit)`

Whether the potential object is properly initialized. This is used throughout the QMol\-grid package to check that the potential object holds meaningful information and is ready for use. Changing its `isSpinPol` may cause simulations to fail or produce erroneous results.

### `type`

Flavor of DFT functional `[ 'LDA_X' ]`

-  This is a constant property, which can be used by other components of the QMol\-grid package to determine the flavor/type of functional a given object belongs to. 
# Class methods
## Creation
### constructor

Create a LDA Slater exchange object with empty class properties.

```matlab
obj = QMol_DFT_Vx_LDA_soft;
```

Create a LDA Slater exchange object with the `name` properties set to the specified `value`. Several `name-value` pairs can be specified consecutively. Suitable `name` is any of the electron\-interaction potential model and is case insensitive.

```matlab
obj = QMol_DFT_Vx_LDA_soft(name1,value1);
obj = QMol_DFT_Vx_LDA_soft(name1,value1,name2,value2,___);
```
## Changing class properties
### `set`

Update the `name` properties of a LDA Slater echange object to the specified `value`. Several `name-value` pairs can be specified consecutively. Suitable `name` is any of the electron\-interaction potential model and is case insensitive.

```matlab
obj.set(name1,value1);
obj.set(name1,value1,name2,value2,___);
```

This is the common name\-value pair assignment method used throughout the QMol\-grid package. The `set` method also `reset` the class. After running, the `set` property updates the `isInitialized` flag to a `false` value.

### `reset`

Reset the object by deleting/re\-initializing all run\-time properties of the class and updating the `isInitialized` flag to `false`.

```matlab
obj.reset;
```

-  This is the common `reset` method available to all classes throughout the QMol\-grid package. 

### `clear`

Clear all class properties.

```matlab
obj.clear;
```

Clear a specific set of the class properties. Suitable `name` is any of the electron\-interaction potential model and is case insensitive.

```matlab
obj.clear(name1,name2,___);
```

This is the common `clear` method available to all classes throughout the QMol\-grid package. The `clear` method also `reset` the class. The `clear` method can be used to delete specific properties before saving an instance of the `QMol_DFT_Vx_LDA_exp` class.

## Initializing the object
### `initialize`

Initialize a `QMol_DFT_Vx_LDA_soft` object and set the `isInitialized` flag to `true.`

```matlab
obj.initialize(DFT);
```

-  `DFT` is the [DFT\-model](./DFT.html) handle object, *i.e.*, [`QMol_DFT_spinPol`](./QMol_DFT_spinPol.html) or [`QMol_DFT_spinRes`](./QMol_DFT_spinRes.html), to which the LDA Slater exchange functional is attached 
-  To avoid any mismatch in internal properties, `initialize` first `reset` the object before performing the initialization. 

Initialize a `QMol_DFT_Vx_LDA_soft` object for a specific flavor of self\-interaction correction (SIC) and set the `isInitialized` flag to `true.`

```matlab
obj.initialize(DFT,SIC);
```

-  Omitted, `[]` or `'none'` input `SIC` disable SIC. 
-  `'ADSIC'` input `SIC` uses ADSIC \[Legrand 2002\]. 
## `Run-time documentation`
### `getMemoryProfile`

Get an estimate of the memory held by a `QMol_DFT_Vx_LDA_soft` object with either

```matlab
mem = obj.getMemoryProfile;
mem = obj.getMemoryProfile(false);
```

-  The object must be properly `initialize`d with a domain discretization. 
-  The estimate only includes the discretization of member components on the domain grid and ignores other (small) properties. 
-  The output `mem` is the estimated size in bytes. 

Additionally display the detail of the memory footprint with

```matlab
mem = obj.getMemoryProfile(true);
```

### `showDocumentation`

Display the run\-time documentation for the specific configuration of a `QMol_DFT_Vx_LDA_soft` object

```matlab
ref = obj.showDocumentation;
```

-  The output `ref` is a cell vector containing the list of references to be included in the bibliography. 
## LDA Slater exchange functional

Before using any of its LDA Slater\-exchange functional methods, the `QMol_DFT_Vx_LDA_soft` object must be properly `initialize`d.

### `getEnergy`

Get the LDA Slater exchange energy for the parent DFT object

```matlab
E = obj.getEnergy;
```

-  This computes the exchange energy associated with the Kohn\-Sham orbitals in the parent [DFT model](./DFT.html). To do so, it first compute the one\-body density associated with the Kohn\-Sham orbitals and their occupation parameters. 
-  The output scalar `E` contains the numerical evaluation of the exchange energy of Eq. (2).  
-  This is equivalent to, but more efficient than, `obj.getEnergy(DFT.getDensity)` with `DFT` being the same [DFT\-model](./DFT.html) handle object used to `initialize` the external\-potential object. 

Get the LDA Slater exchange energy for a specific one\-body density

```matlab
E = obj.getEnergy(rho);
```

-  Same as above but with using the input [one\-body\-density object](./QMol_DFT_density.html) `rho` in the numerical computation of the energy. 
-  `rho` should be a `QMol_DFT_density` object defined over the same [domain discretization](./QMol_disc.html) as the parent [DFT model](./DFT.html). 

### `getPotential`

Get the LDA Slater exchange potential for the parent DFT object with either

```matlab
V = obj.getPotential;
V = obj.getPotential([]);
```

-  This computes the exchange potential associated with the Kohn\-Sham orbitals in the parent [DFT model](./DFT.html). To do so, it first compute the one\-body density $\rho$ associated with the Kohn\-Sham orbitals and their occupation parameters. 
-  The output Kohn\-Sham potential object contains the numerical evaluation of the exchange potential of Eq. (4).  
-  This creates a new Kohn\-Sham potential object `V` in which the exchange potential is stored. 
-  For spin\-restricted models, access the discretization of the exchange potential with `V.potential`. 
-  For spin\-restricted models, access the discretization of the up\- and down\-spin exchange potentials with `V.potentialUp` and `V.potentialDown`, respectively. 
-  Note that `getPotential` does not `initialize` the output potential object `V`. 

Get the LDA Slater exchange potential for a specific one\-body density

```matlab
V = obj.getPotential(rho);
```

-  Same as above but with using the input [one\-body\-density object](./QMol_DFT_density.html) `rho` in the numerical computation of the potential. 
-  `rho` should be a `QMol_DFT_density` object defined over the same [domain discretization](./QMol_disc.html) as the parent [DFT model](./DFT.html). 

Overwrite the LDA Slater exchange potential in an existing Kohn\-Sham potential object with any of

```matlab
obj.getPotential([],V);         % use parent DFT density
obj.getPotential([],V,false);
obj.getPotential(rho,V);        % supply the density
obj.getPotential(rho,V,false);
```

-  This is similar to above without creating a new Kohn\-Sham potential object. 
-  Any content in the input object `V` is erased before assigning the exchange potential to it. 

Add the LDA Slater exchange potential to an existing Kohn\-Sham potential object

```matlab
obj.getPotential([],V,true);    % use parent DFT density
obj.getPotential(rho,V,true);   % supply the density
```

-  This is formally equivalent to the in\-place addition $\mathcal{V}\gets \mathcal{V}+{\mathcal{V}}_{{\mathrm{X}}}^{{\mathrm{L}\mathrm{D}\mathrm{A}}}$ . 

### `getPotentialDerivative`

Get the LDA Slater exchange potential gradient for the parent DFT object  with either

```matlab
DV = obj.getPotentialDerivative(1);
DV = obj.getPotentialDerivative(1,[]);
```

-  This computes the exchange potential gradient associated with the Kohn\-Sham orbitals in the parent [DFT model](./DFT.html). To do so, it first compute the one\-body density $\rho$ associated with the Kohn\-Sham orbitals and their occupation parameters. 
-  The output Kohn\-Sham potential gradient object contains the numerical evaluation of the exchange potential gradient. 
-  In practice, `getPotentialDerivative` computes the exchange potential \-\- like in `getPotential` \-\- from which it determines the gradient via fast\-Fourier transforms. This is made possible by the local nature of the LDA Slater exchange potential which sould therefore have periodic or vanishing boundary conditions over the domain, like the one\-body density and Kohn\-Sham orbitals do. 
-  This creates a new Kohn\-Sham potential gradient object `DV` in which the exchange potential gradient is stored. 
-  For spin\-restricted models, access the discretization of the exchange potential gradient with `DV.potentialGradient`. 
-  For spin\-restricted models, access the discretization of the up\- and down\-spin exchange potential gradients with `DV.potentialGradientUp` and `DV.potentialGradientDown`, respectively. 
-  Note that `getPotentialDerivative` does not `initialize` the output potential gradient object `DV`. 
-  Note that the first input `1` is required. This is to provide a uniform signature with higher dimension where the dimension along which the gradient component is applied must be specified. 

Get the LDA Slater exchange potential gradient for a specific one\-body density

```matlab
DV = obj.getPotentialDerivative(1,rho);
```

-  Same as above but with using the input [one\-body\-density object](./QMol_DFT_density.html) `rho` in the numerical computation of the potential gradient. 
-  `rho` should be a `QMol_DFT_density` object defined over the same [domain discretization](./QMol_disc.html) as the parent [DFT model](./DFT.html). 

Overwrite the LDA Slater exchage potential gradient in an existing Kohn\-Sham potential gradient object with any of

```matlab
obj.getPotentialDerivative(1,[],DV);        % use parent DFT density
obj.getPotentialDerivative(1,[],DV,false);
obj.getPotentialDerivative(1,rho,DV);       % supply the density
obj.getPotentialDerivative(1,rho,DV,false);
```

-  This is similar to above without creating a new Kohn\-Sham potential gradient object. 
-  Any content in the input object `DV` is erased before assigning the exchange potential gradient to it. 

Add the LDA Slater exchange potential gradient to an existing Kohn\-Sham potential gradient object with either

```matlab
obj.getPotentialDerivative(1,[],DV,true);   % use parent DFT density
obj.getPotentialDerivative(1,rho,DV,true);  % supply the density
```

-  This is formally equivalent to the in\-place addition $\nabla \mathcal{V}\gets \nabla \mathcal{V}+\nabla {\mathcal{V}}_{{\mathrm{X}}}^{{\mathrm{L}\mathrm{D}\mathrm{A}}}$ . 
# Examples

Create a discretization domain

```matlab
disc = QMol_disc('xspan',-20:.1:25);
```

Create a LDA Slater exchange functional object with default parameters

```matlab
V_X = QMol_DFT_Vx_LDA_soft;
```

Create a minimal [`DFT`\-model](./DFT.html) object required to `initialize` the exchange functional class and display the run\-time documentation

```matlab
DFT = QMol_DFT_spinRes('discretization',disc);
disc.initialize(DFT);
V_X.initialize(DFT);
V_X.showDocumentation;
```

yielding

```
  * Slater-exchange functional           local-density approximation (LDA)
    for a one-dimensional (1D) soft-Coulomb electron-electron interation
    potential, of the form
        Vee(x) = -1 / sqrt( x^2 + 1.41^2 )
    The LDA Slater exchange is approximated by the scaled energy-per-
    particle, parameterized as [Mauger 2024]
        eps_x(r_s) = -1/2 * (1+alpa*r_s) / (beta*r+2*alpa*m*r_s^2)
                          * log(1+beta*r+gamma*r.^m),
    where r_s = 1/(2*rho) is the 1D Wigner-Seitz radius, and the
    parameters alpha, beta, gamma and m are obtained by fit against the
    exact LDA exchange potential.
    V-01.21.000 (06/17/2024)                                     F. Mauger
```

Display the estimated memory footprint for the object

```matlab
V_X.getMemoryProfile(true);
```
```
  * Exchange functional (LDA soft Coulomb)
```

`QMol_DFT_Vx_LDA_soft` objects do not store any large data and their memory footprint is approximated to 0 (which is why the previous command does not display any number). 


Since we do not define a full DFT system, we need to generate the one\-body density 

```matlab
% Create one-body density
rho = DFT.discretization.DFT_allocateDensity;
rho.set('density',3*exp(-(disc.x(:)+5).^2/4)+2*exp(-(disc.x(:)-5).^2/6));
rho.initialize(disc);
```

Plot the exchange potential and its gradient

```matlab
% Get potential and gradient
V  = V_X.getPotential(rho);
DV = V_X.getPotentialDerivative(1,rho);

% Plot the results
figure; hold on
plot(disc.xspan,V.potential,'-','LineWidth',2,'DisplayName','V_{X}^{LDA}')
plot(disc.xspan,DV.potentialGradient,'-','LineWidth',2','DisplayName','{\nabla}V_{X}^{LDA}')
xlabel('position (a.u.)'); xlim(disc.xspan([1 end]));
ylabel('potential/gradient')
legend show
```

<img src="https://github.com/fmauger1/QMol-grid/assets/116118430/12fc77a5-a45c-45b8-bbd3-6fb08a56b073.png" alt="LDA exchange potential and gradient" width="50%">

# Test suite

Run the test suite for the class in normal or [summary mode](./Test_suite.html) respectively with

```matlab
QMol_test.test('DFT_Vx_LDA_soft');
QMol_test.test('-summary','DFT_Vx_LDA_soft');
```

# For developers
## Other hidden class properties

`QMol_DFT_Vx_LDA_soft` defines a handful of additional transient/constant and hidden properties to facilitate and speed up computations. These properties cannot be edited with the `set` method, nor by any function outisde of the object (`SetAccess=private` attribute).

### `DFT`

DFT\-model object  `[ [] (default) |` [`QMol_DFT_spinPol`](./QMol_DFT_spinPol.html) `handle object |` [`QMol_DFT_spinRes`](./QMol_DFT_spinRes.html) `handle object ]` 

-  This is a copy of the [DFT\-model](./DFT.html) handle object passed to `initialize`.  
-  Un\-initialized `QMol_DFT_Vx_LDA_soft` objects, *i.e.*, `isInitialized` `== false` , have hempty `DFT.` 
-  For practical reasons, `DFT` is editable by [`QMol_DFT`](./QMol_DFT.html) classes. 
### `SIC`

Flavor of self\-interaction correction (SIC) `[ [] (default) | 0 | 1 ]`

-  `SIC == 0` corresponds to no SIC. 
-  `SIC == 1` corresponds to ADSIC \[Legrand 2002\]. 
### `tol`

Density threshold `[ nonnegative scalar (default 1e-10) ]`

-  Wherever the density falls below `tol`, the exchange\-energy per particle and potential are forced to zero values. This is to avoid numerical artefacts associated with dividing with very small numbers in Eqs. (5). 
# References

\[Javanainen 1988\] J. Javanainen, J.H. Eberly, and Q. Su, "Numerical simulations of multiphoton ionization and above\-threshold electron spectra," Physical Review A 38, 3430 (1988).


\[Legrand 2002\] C. Legrand, E. Suraud, and P.\-G. Reinhard, "Comparison of self\-interaction\-corrections for metal clusters," Journal of Physics B: Atomic, Molecular and Optical Physics 35, 1115 (2002).


\[Mauger 2024\] F. Mauger, C. Chandre, M.B. Gaarde, K. Lopata, and K.J. Schafer, "Hamiltonian formulation and symplectic split\-operator schemes for time\-dependent density\-functional\-theory equations of electron dynamics in molecules," Communications in Nonlinear Science and Numerical Simulation 129, 107685 (2024).

# Notes

The results displayed in this documentation page were generated using version 01.21 of the QMol\-grid package.

-  `QMol_DFT_Vx_LDA_soft` was introduced in version 01.00 
-  `getMemoryProfile` was introduced in version 01.10. 
