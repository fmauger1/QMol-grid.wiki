# `QMol_TDCI_abs_mask`

Mask type damping matrix for TDCI calculations.

# Description

Use `QMol_TDCI_abs_mask` to define the damping matrix modeling mask\-type absorbing\-boundary conditions in TDCI calculations. The damping matrix shoud be specified in the configuration\-state basis associated with the (TD)CI model to be propagated. Physical damping matrices are symmetric real, but the class does not check or enforce this.


After each time step in the TDCI propagation, the CI wave function is multiplied by the damping matrix. The damping strength should be set between 0 and 1, with 0 corresponding to full damping and 1 to no damping.

# Class properties
## Mask function

The `QMol_TDCI_abs_mask` class defines the following public get\-access properties; each can be changed using the `set` method:

### `dampingMatrix (M)`

Damping matrix `[ matrix (default []) ]`

-  The damping matrix must be square with its size matching the number of configuration states in the TDCI propagation. 
## Other properties

These properties cannot be edited with the `set` method.

### `isInitialized (isInit)`

Whether the absorbing\-boundary mask object is properly initialized. This is used throughout the QMol\-grid package to check that the absorber object holds meaningful information and is ready for use.

# Class methods
## Creation
### constructor

Create an absorbing\-boundary mask object with empty class properties.

```matlab
obj = QMol_TDCI_abs_mask;
```

Create an absorbing\-boundary mask object with the `name` properties set to the specified `value`. Several `name-value` pairs can be specified consecutively. Suitable `name` is any of the mask function properties and is case insensitive.

```matlab
obj = QMol_TDCI_abs_mask(name1,value1);
obj = QMol_TDCI_abs_mask(name1,value1,name2,value2,___);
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

Clear all class properties.

```matlab
obj.clear;
```

Clear a specific set of the class properties. Suitable `name` is any of the mask function properties and is case insensitive.

```matlab
obj.clear(name1,name2,___);
```

This is the common `clear` method available to all classes throughout the QMol\-grid package. The `clear` method also `reset` the class. The `clear` method can be used to delete specific properties before saving an instance of the `QMol_TDCI_abs_mask` class.

## Initializing the object
### `initialize`

Initialize a `QMol_TDCI_abs_mask` object and set the `isInitialized` flag to `true`.

```matlab
obj.initialize();
obj.initialize(SE);
```

-  Optionally pass the CI object for which the mask should be initialized. 
## Using the CAP damping matrix
### `getDampingMatrix`

Get the CAP damping matrix with

```matlab
M = obj.getDampingMatrix()
```
## `Run-time documentation`
### `getMemoryProfile`

Get an estimate of the memory held by a `QMol_TDCI_abs_mask` object with either

```matlab
mem = obj.getMemoryProfile;
mem = obj.getMemoryProfile(false);
```

-  The output `mem` is the estimated size in bytes. 

Additionally display the detail of the memory footprint with

```matlab
mem = obj.getMemoryProfile(true);
```

### `showDocumentation`

Display the run\-time documentation for the specific configuration of a `QMol_TDCI_abs_mask` object

```matlab
ref = obj.showDocumentation;
```

-  The output `ref` is a cell vector containing the list of references to be included in the bibliography. 
# Test suite

Run the test suite for the class in normal or [summary mode](https://github.com/fmauger1/QMol-grid/wiki/Test_suite) respectively with

```matlab
QMol_test.test('TDCI_abs_mask');
QMol_test.test('-summary','TDCI_abs_mask');
```
# Notes
-  `QMol_TDCI_abs_mask` was introduced in version 01.23. 
