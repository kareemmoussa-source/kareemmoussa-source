# Kareem Moussa

**Seeking junior roles and internships in control systems, industrial automation and system testing across Italy and Europe, with a preference for Veneto.**

I study Information Engineering at the University of Padua. My projects follow a signal from a sensor to a controller, then to the measurements that show whether the system behaved as expected.

[LinkedIn](https://www.linkedin.com/in/kareem-ahmed-abdulhafez-mohamed-moussa-b5715a302/) · [Control models](#control-systems) · [Hardware trials](#esp32-automatic-antenna-tracker) · [Automation experience](#automation-and-verification)

## Control systems

### [Drone altitude control · MATLAB, Simulink and Python](https://github.com/kareemmoussa-source/altitude-control-lab)

For a 1 m climb, the archived Simulink traces show **1.09% overshoot** and **1.14 s settling time**. I compared nominal and negative gust responses and reviewed where the controller applies thrust limits.

[Simulink model and measured traces](https://github.com/kareemmoussa-source/altitude-control-lab/tree/main/simulink) · [Separate Python anti-windup experiment](https://github.com/kareemmoussa-source/altitude-control-lab/blob/main/altitude.py)

### [Glucose regulation simulation · MATLAB, Simulink](https://github.com/kareemmoussa-source/glucose-control-simulink)  
I implemented the Bergman model and a PI controller with anti-windup. The recorded test missed the peak and recovery targets. With integral gain set to zero, all 72 recorded commands matched a proportional gain of 0.003, three times the value stored in the workspace.

## [ESP32 automatic antenna tracker](https://github.com/kareemmoussa-source/esp32-antenna-tracker)

I worked on the search algorithm, testing and error analysis with Amr Shaarawy and Mohamed Farid. Our servo-driven reflector pointed within 10° in **15 of 20 stationary trials**. In a separate moving-source demonstration, median reacquisition time was **13 seconds** across ten trials.

[Firmware](https://github.com/kareemmoussa-source/esp32-antenna-tracker/tree/main/antenna_tracker) · [Trial data and analysis](https://github.com/kareemmoussa-source/esp32-antenna-tracker/tree/main/results)

![Measured pointing errors for stationary and moving sources](https://raw.githubusercontent.com/kareemmoussa-source/esp32-antenna-tracker/main/results/errors.png)

## Automation and verification

### Industry Run · Automation and IIoT Engineer Intern

I helped organise monitoring tags and HMI screens in Ignition SCADA. That work made me interested in what operators can infer from a signal and how to recognise missing or unreliable inputs.

### ICDET, Sofia · Technology, Engineering & Digital Innovation Trainee

My training connects software automation, prototype testing and technical documentation. My goals include making bilingual instructions usable without assistance, evaluating AI outputs, automating portfolio checks and testing the states of an accessible device.

- **Workflow automation.** I built an offline Python checker for sample evidence links. It matched all five expected outcomes on two runs and left the input unchanged. A valid format still needs a human check for accessibility and authenticity.
- **Model evaluation.** I compared logistic regression with a six-feature rule on 75 synthetic records. Both made the same decisions on the 15 held-out examples. Each classified 13 correctly and missed two review cases because the wording was unfamiliar.
- **Technical communication.** I supported teachers in comparing AI-generated answers and clarified instructions in Italian. The teachers completed follow-up tasks independently.

The same testing habit applies to my control projects. I define the expected response, compare it with recorded data and investigate the cases that fail. In the PI simulation above, that meant checking all 72 recorded commands against the saved parameters.

## Java projects

| Repository | What to look for |
| --- | --- |
| [Array-backed stacks](https://github.com/kareemmoussa-source/array-solutions) | Recursive search with exception recovery, stable merge sort and 2,944 comparisons with Java collections |
| [Binary formatter](https://github.com/kareemmoussa-source/Student) | Bit operations, exhaustive tests over the 128 supported inputs and command-line error handling |

## Experience

- **GTC** · Machine Learning Intern. I worked on data preparation, model evaluation and a mentored capstone.
- **Egypt Makers Electronics** · Fabrication, PCB Design & IoT Intern. I worked with sensor prototypes and electronics fabrication.
