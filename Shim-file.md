Shim files are used to programm the MRexcite system.
There are two possible file formats, that can be read by the Software: Matlab files (.mat) and Numpy Files (.npz).

The files can contain certain variables, with only one mandatory and several optional ones:

### Mandatory variable

* "shim" (float): is an array of size (Number of channels x 3 x Number of Samples). This contains the amplitude (:,1,:), phase (:,2,:) and [amplifier state](amplifier) (:,3,:). Depending on the [type of modulation](modulators) the amplitude is either relative (hybrid mode) or in Volts (full modulation). The phase is provided in degree. The amplifier state is 0 for low power / high duty cycle and 1 for high power / low duty cycle.

### Optional variables

The following are optional. If not provided, the software will revert to a preset:
* "gain" (integer or string): "high" is for full modulation, "low" is for hybrid modulation. If an integer between -31 and +22 is provided, this will be the gain for the RF preparation. The integer option should only be used by experienced users and will also cause the system to treat the amplitudes in the shim array as relative.
* "OSCbit" (integer): 0 for OSCbit0 and 1 for OSCbit1
* "Trigger" (interger): a tuple of integers. The first entry is the desired sampling frequency in Hz, the second is the number of samples for a burst. If this is not provided, the system will revert to feedthrough, meaning that for each OSCbit, the modulators will increment by 1.