Open questions about LineTAP and VAMDCXSAMS Mapping


1 - Wavelength: Does the value returned by VAMDC is always Angstrom 
in Vacuum? Do we need to process the values in RadTransWavelengthAirToVac, 
Vacuum, Unit ? XSAMS file returned from VAMDC can also contain frequencies.

2 - State Energy (upper/lower) Need a definition for the zero point of energy 
and relation to the state energy value to the zero point of energy. Do we really 
need  this energies for the use cases covered by LineTAP? 

3 - Global reference for a spectral line in VAMDC? RadTransID is a reference to 
a wavelength in a specific database. Is there a set of parameters that could 
uniquely identify a line?

4 - Title: human readable. Best Practice for automatic conversion (from VAMDC 
Databases for example)?

5 - Wavelength error: example how to convert VAMDC error type to one value?
(Accuracy, AccuracyType, AccuracyConfidence,AccuracyRelative). Is the Accuracy
value enough?

6 - Oscillator Strength, Weighted Oscillator Strength, Einstein A: Do we need
all, or would just one value (Einstein A?) be enough?

7 - Are there sufficient use cases for upper_state_configuration and
lower_state_configuration?  It seems terribly tricky to write this, and
so I'd suspect most people would leave these null anyway?

8 - Method - Observation, Theory, Derived, Ritz... ? Can we simplify the 
list of possible methods from VAMDC?