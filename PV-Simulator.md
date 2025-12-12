
## PVSim

The PV Simulation abstraction layer is used to configure and run PV simulator tools.  A communication link with the
equipment is assumed during the `__init__()`. 

* `close(self)`
    * Close the communication connection to the PVSim
* `info(self)`
    * Get the type of PVSim.  Typically this is done with a `*IDN?` command.
* `irradiance_set(self, irradiance=1000)`
    * Set irradiance level for the PVSim channels (individual power supplies that produce the I-V curves)
* `iv_curve_config(self, pmp, vmp)`
    * Configure the I-V curves on the channels (individual power supplies that produce the I-V curves)
      Typically this is done using the EN50530 standard.  Pointwise EN50530 curves can be created using
     `pv_curve_generation.py` if the PV simulator cannot generate the EN50530 curve directly
* `power_set(self, power)`
    * Set the maximum power of the I-V curve by adjusting the irradiance on the PVSim channels (or some other means)
* `profile_load(self, profile_name)`
    * Rarely used function to load an irradiance vs time profile
* `power_on(self)`
    * Energizes the output of the PVSimulator
* `profile_start(self)`
    * Starts the profile that was loaded in profile_load()

