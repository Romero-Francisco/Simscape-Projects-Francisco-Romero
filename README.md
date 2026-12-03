# Simscape Projects

Simscape models developed during the Dynamic Systems course, Electronics and Control Systems Engineering, Universidad Aeronáutica en Querétaro (UNAQ).

AI use disclosure: Claude was used for organizing and pushing the updates to the repository. No generative AI was used in the development of the models.

Requirements: MATLAB R2025b with Simulink and Simscape (Foundation Library). Open any `.slx` file and run the simulation; results are shown in the model's Scope blocks. Each folder has its own README with screenshots of the model and its results.

## Featured project

| Domain | Model | Description |
|---|---|---|
| Electromechanical (electrical + translational) | [Active suspension with ADRC](https://github.com/Romero-Francisco/active-suspension-adrc) | Quarter-car active suspension with a linear electromagnetic actuator, validated against its state-space model and controlled with velocity feedback and ADRC on an ISO 8608 road |

## Course models

| Domain | Model | Description |
|---|---|---|
| Electrical | [Low-pass filter](electrical/low-pass-filter) | RC low-pass filter driven by the sum of two sinusoids; input and capacitor voltage compared. |
| Electrical | [Parallel RLC](electrical/parallel-rlc) | Parallel RLC circuit excited by a current step; inductor and resistor currents and capacitor voltage. |
| Electromechanical | [DC motor](electromechanical/dc-motor) | Armature-controlled DC motor modeled in Simscape and as a Simulink signal-flow model; both responses match to numerical precision (error ~1e-16). |
| Mechanical | [Mass–spring–damper](mechanical/mass-spring-damper) | Translational mass–spring–damper under sinusoidal and step force inputs. |
| Mechanical | [Translational, rotational and electrical analogs](mechanical/translational-rotational-analogs) | Mass–spring–damper and its rotational counterpart, alongside the analogous electrical circuit. |
| Hydraulic | [Hydraulic actuator](hydraulic/hydraulic-actuator) | Fixed-displacement pump with relief valve; a 4-way 2-position directional valve drives a double-acting cylinder back and forth. |
| Hydraulic | [Pressure-regulated valve](hydraulic/pressure-regulated-valve) | Pump feeding a nozzle through a custom pressure-regulating valve; the spring preload sets the regulated pressure. |
| Thermal | [Tank temperature regulation](thermal/tank-temperature-regulation) | Thermal-liquid tank heated by constant power and by a resistive electrical circuit (P = V·I); temperature rise over two hours. |

## Author

Francisco Romero
