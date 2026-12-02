# DC Motor

Armature-controlled DC motor modeled twice: once with Simscape physical blocks (R–L armature coupled to rotor inertia) and once as a Simulink signal-flow model built from gains and integrators. Both models receive the same step input, and their current and speed are subtracted to check the match.

**Model file:** `dc_motor.slx` (MATLAB R2025b, Simscape)

### Simscape model (left) and Simulink model (right)

![Simscape model (left) and Simulink model (right)](images/models.jpg)

### Armature current: Simscape (top) vs Simulink (bottom)

![Armature current: Simscape (top) vs Simulink (bottom)](images/current_comparison.jpg)

### Mechanical output: Simscape (top) vs Simulink (bottom)

![Mechanical output: Simscape (top) vs Simulink (bottom)](images/speed_comparison.jpg)

### Current error between models (order of 1e-16)

![Current error between models (order of 1e-16)](images/current_error.jpg)

### Mechanical error between models (order of 1e-15)

![Mechanical error between models (order of 1e-15)](images/mechanical_error.jpg)
