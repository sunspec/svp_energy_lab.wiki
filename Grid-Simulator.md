
## GridSim

The Grid Simulator abstraction layer is used to interact with grid simulators and AC simulators. They are typically
used for voltage and frequency ride-through experiments, tripping, and other grid-support function tests that 
require the voltage or frequency of the power system to be adjusted.  

In many cases these devices also include an analog input capability (e.g., through 1 or 3 BNC inputs) which 
can be used in conjunction with a HIL system to present DER equipment the same grid conditions that exist in 
the power simulation environment. 

Often these are regenerative devices, allowing bi-directional power flows, but others can only produce power.  
In those cases, the LoadSim abstraction layer can help to configure that lab to prevent reverse current 
flows in the grid simulator. 

The methods included in this abstraction layer includes: 

* `info(self)`
	* Get the information from the GridSim object - typically using *IDN?
    * return: string with GridSim information
* `config(self)`
    * Perform any configuration for the simulation based on the previously provided parameters.
* `open(self)`
    * Open the communications resources associated with the grid simulator.
* `close(self)`
    * Close any open communications resources associated with the grid simulator.
* `current_max(self, current=None)`
    * Set the value for max current if provided. If none provided, obtains the value for max current.
* `freq(self, freq=None)`
    * Set the value for frequency if provided. If none provided, obtains the value for frequency.
* `rocof(self, rocof=None)`
    * Set the rate of change of frequency (ROCOF) if provided. If none provided, obtains the ROCOF.
* `rocom(self, rocom=None)`
    * Set the rate of change of magnitude (ROCOM) if provided. If none provided, obtains the ROCOM.
* `profile_load(self, profile_name=None, v_step=100, f_step=100, t_step=None, profile=None)`
    * Load the profile either in list format or from a file.
    * Each entry in the profile contains:
		* `time offset in seconds, voltage 1, voltage 2, voltage 3, frequency`
    * The voltage is applied to all phases.
    * The profile param specifies the profile as a list of tuples in the form:
        * `(time, v1, v2, v3, frequency)`
    * The filename param specifies the profile as a csv file with the first
      line specifying the elements order of the elements and subsequent lines
      containing each profile entry:
		* `time, voltage 1, voltage 2, voltage 3, frequency`
        * `t0, v1, v2, v3, f`
        * `t1, v1, v2, v3, f`
* `profile_start(self)`
    * Start the loaded profile.
* `profile_stop(self)`
    * Stop the running profile.
* `regen(self, state=None)`
    * Set the state of the regen mode if provided. Valid states are: REGEN_ON,
     REGEN_OFF. If none is provided, obtains the state of the regen mode.
* `relay(self, state=None)`
    * Set the state of the relay if provided. Valid states are: RELAY_OPEN,
      RELAY_CLOSED. If none is provided, obtains the state of the relay.
* voltage(self, voltage=None)`
    * Set the value for voltage 1, 2, 3 if provided. If none provided, obtains
      the value for voltage. Voltage is a tuple containing a voltage value for
      each phase.
* `voltage_max(self, voltage=None)`
    * Set the value for max voltage if provided. If none provided, obtains
      the value for max voltage.
* `voltage_min(self, voltage=None)`
    * Set the value for min voltage if provided. If none provided, obtains
      the value for min voltage.
* `frequency_max(self, frequency=None)`
    * Set the value for max frequency if provided. If none provided, obtains
      the value for max frequency.
* `frequency_min(self, frequency=None)`
    * Set the value for min frequency if provided. If none provided, obtains
      the value for min frequency.
* `config_asymmetric_phase_angles(self, mag=None, angle=None)`
    * Configure grid simulator to have imbalanced phases
* `meas_power(self, ph_list=(1,2,3))`
    * Measure power
    * return: power on each phase in W
* `meas_va(self, ph_list=(1,2,3))`
    * Measure apparent power
    * return: apparent power on each phase in VA
* `meas_current(self, ph_list=(1,2,3))`
    * Measure current
    * return: current on each phase in amps
* `meas_voltage(self, ph_list=(1,2,3))`
    * Measure RMS voltage on each phase
    * return: voltage in V on each phase
* `meas_freq(self)`
    * Measure frequency
    * return: frequency in Hz on each phase
* `meas_pf(self, ph_list=(1,2,3))`
    * Measure power factors
    * return: power factor on each phase



