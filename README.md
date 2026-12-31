# Kareem Moussa

I study **Information Engineering at the University of Padua**. I work on embedded sensing and feedback control, with a particular interest in how systems respond to noisy measurements and actuator limits.

[LinkedIn](https://www.linkedin.com/in/kareem-ahmed-abdulhafez-mohamed-moussa-b5715a302/) · Open to internships and research collaborations in embedded systems, control and applied machine learning.

## [ESP32 automatic antenna tracker](https://github.com/kareemmoussa-source/esp32-antenna-tracker)

I worked on the search algorithm, testing and error analysis with Amr Shaarawy and Mohamed Farid. Our servo-driven reflector pointed within 10° in **15 of 20 stationary trials**. In a separate moving-source demonstration, median reacquisition time was **13 seconds** across ten trials.

[Firmware](https://github.com/kareemmoussa-source/esp32-antenna-tracker/tree/main/antenna_tracker) · [Trial data and analysis](https://github.com/kareemmoussa-source/esp32-antenna-tracker/tree/main/results)

![Measured pointing errors for stationary and moving sources](https://raw.githubusercontent.com/kareemmoussa-source/esp32-antenna-tracker/main/results/errors.png)

## Control systems

### [Drone altitude control under thrust limits](https://github.com/kareemmoussa-source/altitude-control-lab)

When a simulated drone runs out of thrust, does pausing the PID integrator help? In this Python experiment, initial overshoot fell from **2.18 m to 0.57 m**. The peak error after a sustained downward force barely changed. The repository includes the model, five tests and a reproducible chart.

![Simulated response of two PID controllers to a climb command and downward force](https://raw.githubusercontent.com/kareemmoussa-source/altitude-control-lab/main/response.svg)

### [Glucose regulation simulation · MATLAB, Simulink](https://github.com/kareemmoussa-source/glucose-control-simulink)  
I implemented the Bergman model and a PI controller with anti-windup. The recorded test missed the peak and recovery targets. With integral gain set to zero, all 72 recorded commands matched a proportional gain of 0.003, three times the value stored in the workspace.

## Java projects

| Repository | What to look for |
| --- | --- |
| [Array-backed stacks](https://github.com/kareemmoussa-source/array-solutions) | Recursive search with exception recovery, stable merge sort and 2,944 comparisons with Java collections |
| [Binary formatter](https://github.com/kareemmoussa-source/Student) | Bit operations, exhaustive tests over the 128 supported inputs and command-line error handling |

## Experience

- **ICDET, Sofia** · Education, AI & Digital Innovation Trainee. I support teachers using AI tools and explore how to evaluate automated review systems.
- **GTC** · Machine Learning Intern. I worked on data preparation, model evaluation and a mentored capstone.
- **Egypt Makers Electronics** · Fabrication, PCB Design & IoT Intern. I worked with sensor prototypes and electronics fabrication.
