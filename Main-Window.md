The Main Window is the starting point for using the MRexcite Software.

![MainWindow](https://github.com/user-attachments/assets/9b779ff6-af05-4f07-a06e-9da5a2064a43)

This window lets you access the main functions of the MRexcite System.

On the left you have toggle buttons to select:
- Transmission with the vendor system or the MRexcite system
- Local coil or body coil reception
- Triggering via OSC0 and OSC1
- Priming the amplifiers (Without priming, no signal will be transmitted!)
- Loading a shim file

On the right you get information on the current status and settings of the system.

In the menu bar you have several options:
* File
    * Load System State: Not implemented
    * Save System State: Not implemented
    * Quit: Will switch everything back to vendor system and end the program
* Shim
    * Load shim: Will load a [shim file](shim-file)
    * Set CP+ Mode: Geometric CP+ mode for the 32ch array.
    * Set simple TIAMO: Simple TIAMO with CP+ and CP2+
    * [Pulse Info](Pulse_Info): shows information on the pulse samples currently loaded into the modulators
* Trigger
    * Reset Trigger: Will reset the counters in all [Modulators](modulators) to the first set
    * Send Trigger: Will send a single trigger to all modulators (increments counters)
    * Go to position: Will reset the counters and then send the according number of triggers
* Configuration (Warning: Only for advanced users!)
    * Advanced User: Will ask for a password to allow access to advanced functions
    * Address Test: Several functions to test hardware addresses
    * General Settings: Full access to test functionality
    * Zero Offset Calibration: Calibrate the LO feedthrough of thr Modulators
    * Linearity Calibration: Calibrate for the non-linearities of the amplifiers and modulators in full modulation mode
    * Modulators Calibration: Calibrate for the inaccuracies of the modulators in hybrid modulation mode
* Help
    * Help: Opens your browser and leads you to this wiki
    * Info: Opens an info window

