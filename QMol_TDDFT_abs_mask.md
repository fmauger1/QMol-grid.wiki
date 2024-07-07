_**Warning: This page has not been fully converted yet. Links won't work and (some) equations won't show properly.**_



# `QMol_TDDFT_abs_mask`

Absorbing boundaries using a mask function at the edges of the discretization domain. 

# Description

Use `QMol_TDDFT_abs_mask` to describe absorbing boundaries with a mask function. After each [TDDFT](./TDDFT.html) propagation time step the Kohn\-Sham orbitals in the attached [DFT model](./DFT.html) are multiplied by the mask function. 

# Class properties
## Mask function

The `QMol_TDDFT_abs_mask` class defines the following public get\-access properties; each can be changed using the `set` method:

### `length (L)`

Length of the absorbing region at the edges of the domain discretization `[ positive scalar (default 10) | positive two-vector ]`

-  Scalar `length` defines a mask function with the same length on both sides of the discretization domain. 
-  `length = [L_left, L_right]` independently specifies the mask function length on each side of the domain. 
-  Note: The mask function is defined inward from the two ends of the [DFT model](./DFT.html) discretization domain, which should therefore budget for this. 
### `shape`

Shape of the mask function `[ 'cos^1/8' (default) | 'cos^2' | function handle ]`

-  `'cos^1/8'` uses a $\cos^{1/8}$ \-shaped mask function 
-  `'cos^2'` uses a $\cos^2$ \-shaped mask function 
-  A function handle enables user\-defined mask function, with the signature `@(x) fun(x)`. where `fun(0)=1` and `fun(1)=0` return the values for the mask function at the beginning and end of the absorbing domain, respectively (the absorbing domain at the two ends of the discretization domain are linearly mapped to the segment `[0 1]` when calling the mask function). 
## Other properties

These properties cannot be edited with the `set` method.

### `isCAP (=false)`

This constant property can be used to distinguist CAP (`isCAP = true`) from mask absorbing boundary conditions at run time.

### `isInitialized (isInit)`

Whether the absorbing\-boundary mask object is properly initialized. This is used throughout the QMol\-grid package to check that the absorber object holds meaningful information and is ready for use. Changing its `isSpinPol` may cause simulations to fail or produce erroneous results.

# Class methods
## Creation
### constructor

Create an absorbing\-boundary mask object with empty class properties.

```matlab
obj = QMol_TDDFT_abs_mask;
```

Create an absorbing\-boundary mask object with the `name` properties set to the specified `value`. Several `name-value` pairs can be specified consecutively. Suitable `name` is any of the mask function properties and is case insensitive.

```matlab
obj = QMol_TDDFT_abs_mask(name1,value1);
obj = QMol_TDDFT_abs_mask(name1,value1,name2,value2,___);
```
## Changing class properties
### `set`

Update the `name` properties of an absorbing\-boundary mask object to the specified `value`. Several `name-value` pairs can be specified consecutively. Suitable `name` is any of the mask function properties and is case insensitive.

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

Clear all class properties

```matlab
obj.clear;
```

Clear a specific set of the class properties. Suitable `name` is any of the mask function properties and is case insensitive.

```matlab
obj.clear(name1,name2,___);
```

This is the common `clear` method available to all classes throughout the QMol\-grid package. The `clear` method also `reset` the class. The `clear` method can be used to delete specific properties before saving an instance of the `QMol_TDDFT_abs_mask` class.

## Initializing the object
### `initialize`

Initialize a `QMol_TDDFT_abs_mask` object and set the `isInitialized` flag to `true.`

```matlab
obj.initialize(DFT);
```

-  `DFT` is the [DFT\-model](./DFT.html) handle object, *i.e.*, [`QMol_DFT_spinPol`](./QMol_DFT_spinPol.html) or [`QMol_DFT_spinRes`](./QMol_DFT_spinRes.html), being propagated in the [TDDFT](./TDDFT.html) simulation. 
-  To avoid any mismatch in internal properties, `initialize` first `reset` the object before performing the initialization. 
-  For developers: For compatibility with complex\-absorbing\-potential absorbers, the method also supports `obj.initialize(DFT,isFwd)`, where `isFwd` specifies forward vs backward time propagation but is ignored. 
## `Run-time documentation`
### `getMemoryProfile`

Get an estimate of the memory held by a `QMol_TDDFT_abs_mask` object with either

```matlab
mem = obj.getMemoryProfile;
mem = obj.getMemoryProfile(false);
```

-  The object must be properly `initialize`d. 
-  The estimate only includes the discretization of the mask function on the domain grid and ignores other (small) properties. 
-  The output `mem` is the estimated size in bytes. 

Additionally display the detail of the memory footprint with

```matlab
mem = obj.getMemoryProfile(true);
```

### `showDocumentation`

Display the run\-time documentation for the specific configuration of a `QMol_TDDFT_abs_mask` object

```matlab
ref = obj.showDocumentation;
```

-  The output `ref` is a cell vector containing the list of references to be included in the bibliography. 
## Mask function

To use the mask function, the `QMol_TDDFT_abs_mask` object must be properly `initialize`d.

### `applyMask`

Apply the mask function to a set of Kohn\-Sham orbitals

```matlab
obj.applyMask(KSO);
```

-  This multiplies each Kohn\-Sham orbital in the orbital\-object `KSO` by the mask function (formally equivalent to in place $\phi (x)\gets \mathcal{W}(x)\times \phi (x)$ , where $\mathcal{W}$ is the mask function). 
# Examples

Create a discretization domain and minimal [`DFT`\-model](./DFT.html) object.

```matlab
disc = QMol_disc('xspan',-20:.1:25);
DFT  = QMol_DFT_spinRes('discretization',disc);
```

Create the mask\-function absorber and display the run\-time documentation.

```matlab
ABC  = QMol_TDDFT_abs_mask('length',5);
ABC.initialize(DFT);
ABC.showDocumentation;
```

yielding

```
  * Absorbing boundaries                                     mask function
    Length = 5 a.u. on both ends
    Shape  = cos^1/8
    V-01.21.000 (06/17/2024)                                     F. Mauger
```

Display the estimated memory footprint for the object.

```matlab
ABC.getMemoryProfile(true);
```
```
  * Absorbing boundaries (mask)                                     3.5 KB
```
# Test suite

Run the test suite for the class in normal or [summary mode](./Test_suite.html) respectively with

```matlab
QMol_test.test('TDDFT_abs_mask');
QMol_test.test('-summary','TDDFT_abs_mask');
```
# For developers
## Other hidden class properties

`QMol_TDDFT_abs_mask` defines a handful of additional transient/constant and hidden properties to facilitate and speed up computations. These properties cannot be edited with the `set` method, nor by any function outisde of the object (`SetAccess=private` attribute).

### `DFT`

DFT\-model object  `[ [] (default) |` [`QMol_DFT_spinPol`](./QMol_DFT_spinPol.html) `handle object |` [`QMol_DFT_spinRes`](./QMol_DFT_spinRes.html) `handle object ]` 

-  This is a copy of the [DFT\-model](./DFT.html) handle object passed to `initialize`.  
-  Un\-initialized `QMol_TDDFT_abs_mask` objects, *i.e.*, `isInitialized` `== false` , have hempty `DFT.` 
-  For practical reasons, `DFT` is editable by [`QMol_DFT`](./QMol_DFT.html) classes. 
### `W`

Discretization of the mask on the domain grid `[ [] (default) | vector ]`

-  Un\-initialized `QMol_TDDFT_abs_mask` objects, *i.e.*, `isInitialized` `== false` , have hempty `W.` 
### `nKSO`

Number of Kohn\-Sham orbitals in the [DFT model](./DFT.html) `[ [] (default) | integer | two-integer vector ]`

-  For spin\-polarized models, `nKSO = [N_up, N_down]` specifies the number of up\- and down\-spin Kohn\-Sham orbitals, respectively. 
# Notes

The results displayed in this documentation page were generated using version 01.21 of the QMol\-grid package.

-  `QMol_TDDFT_abs_mask` was introduced in version 01.00. 
-  `getMemoryProfile` was introduced in version 01.10. 
