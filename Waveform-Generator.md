
## Wavegen

The Waveform Generator abstraction layer is used in situations where complicated AC or DC profiles are not possible
with the PVSim or GridSim.  Communicating with this equipment enables the user the ability to control complex,
time-domain profiles.  One example, is changing the phase angle on a single phase of a three-phase system. 

Methods include: 

* `info(self)`
    * Return information string for the wavegen controller device.
* `open(self)`
    * Open communications resources associated with the wavegen device.
* `close(self)`
    * Close any open communications resources associated with the wavegen device.
* `load_config(self,sequence)`
    * Load configuration
* `start(self)`
    * Start sequence execution
* `stop(self)`
    * Start sequence execution
* `chan_state(self, chans)`
    * Enable channels
* `voltage(self, voltage, channel)`
    * Change the voltage value of individual channel
    * param voltage: The amplitude of the waveform
    * param channel: Channel to configure
* `frequency(self, frequency)`
    * Change the voltage value of individual channel
    * param frequency: The frequency of the waveform on all channels
* `phase(self, phase, channel)`
    * Change the voltage value of individual channel
    * param phase: This command sets the phase on selected channel
    * param channel: Channel(s) to configure
* `config_asymmetric_phase_angles(self, mag=None, angle=None)`
    * param mag: list of voltages for the imbalanced test, e.g., [277.2, 277.2, 277.2]
    * param angle: list of phase angles for the imbalanced test, e.g., [0, 120, -120]
    * returns: voltage list and phase list
