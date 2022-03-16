## Open questions about LineTAP and VAMDCXSAMS Mapping
### _Hackathon 16 March 2022_

1 - Wavelength: Does the value returned by VAMDC is always Angstrom 
in Vacuum? Do we need to process the values in RadTransWavelengthAirToVac, 
Vacuum, Unit ? XSAMS file returned from VAMDC can also contain frequencies.

_Some VAMDC services only give frequencies; Markus' goal is to allow defining_
_views on top of tables that feed VAMDC services -- and getting from frequencies_
_is simple enough that we can ask data providers to do that._

_Some services give air wavelength.  VAMDC lets people declare that; we don't, 
because we want our services to be easily consumable._

2 - State Energy (upper/lower) Need a definition for the zero point of energy 
and relation to the state energy value to the zero point of energy. Do we really 
need  this energies for the use cases covered by LineTAP? 

_VAMDC counts state energies for atoms from the ground state, whereas for molecules_
_it can be arbitrary.  Some other sources count from unbound downwards._

_The use case for them is basically that at a given temperature the energy above_
_the ground state allows you to guess if the state is going to be populated in_
_the first place._

_For molecules, matters are a whole lot more complicated for reasons discussed in_
_https://vamdc.org/documents/cbc_v0.2.pdf._

_Conclusion: Let's encourage giving the energies in Joule above the ground state.  Let's see if that's really impossible for molecules._

3 - Global reference for a spectral line in VAMDC? RadTransID is a reference to 
a wavelength in a specific database. Is there a set of parameters that could 
uniquely identify a line?
_It seems there's no way to do that yet.  The best VAMDC can do at this point is a sufficiently narrow query._

_Conclusion: we can probably only do an xsams_uri._

4 - Title: human readable. Best Practice for automatic conversion (from VAMDC 
Databases for example)?

_Jean-Michel already has a few templates._

`lineIdentificationTemplate = "[[molNameValue]] [[quanticNumberValue]] [[tagLabel]] [[tagValue]]"`   
`      + "[[waveLabel]] [[waveValue]][[waveErrorLabelBegin]][[waveErrorValue]][[waveErrorLabelEnd]][[waveUnit]]\n"`   
`      + "[[elowLabel]] [[elowValue]] [[elowUnit]] [[eupLabel]] [[eupValue]] [[eupUnit]]"`       
`      + " [[aijLabel]] [[aijValue]]" `     
`      + " [[gupLabel]] [[gupValue]]\n"`      
`      + "[[shiftWaveLabel]] [[shiftWaveValue]] [[shiftWaveUnit]]" `     
`      + " [[commentLabel]] [[commentValue]]\n" `     
`      + "[[citationLabel]] [[citationValue]]\n"`      
`      + "[[otherWave]]";`   

5 - Wavelength error: example how to convert VAMDC error type to one value?
(Accuracy, AccuracyType, AccuracyConfidence,AccuracyRelative). Is the Accuracy
value enough?

_The current plan is to have a single measure for the integrated, symmetric error.  Given a DB's error model, it should be feasible to come up with a rough estimate (if all else fails, sqrt(stat^2+sys^2) or similar)._

6 - Oscillator Strength, Weighted Oscillator Strength, Einstein A: Do we need
all, or would just one value (Einstein A?) be enough?

_Use case: let a client do a rough collation of lines according to how strong they can be expected to be.  Jean-Michel is going to interview an expert on what minimal set we have to require._

7 - Are there sufficient use cases for upper_state_configuration and
lower_state_configuration?  It seems terribly tricky to write this, and
so I'd suspect most people would leave these null anyway?

_For Jean-Michel, these are essentially human-readable labels.  Would the miss them?  Perhaps they will, so in LineTAP we might tell data providers to use to bespoke column names that are not otherwise defined for now._

_Perhaps we'll have interoperable quantum number specs later._


8 - Method - Observation, Theory, Derived, Ritz... ? Can we simplify the 
list of possible methods from VAMDC?

_What about "experiment" and "theory"?  Carlo will ask around why there were so many more terms -- and how they should be mapped to our two terms._

