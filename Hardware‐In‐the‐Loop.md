
## HIL

The Hardware-in-the-loop abstraction layer is used to configure, run, and stop HIL simulation envrionments. Note 
that this object should be passed to the PVSim, GridSim, DAS, LoadSim, and other objects to have access to 
functionality that is included in the HIL.  Those methods should be used to make changes to the environment and
collect data from the environment.  This enables that same test logic to be used in HIL tests as other lab 
experiments rely on a power simulation.

Methods included in the HIL abstraction layer include: 
* `config(self)`
    * Perform any configuration for the simulation based on the previously provided parameters.
* `open(self)`
    * Open the communications resources associated with the HIL.
* `close(self)`
    * Close any open communications resources associated with the HIL.
* `info(self)`
    * return: string with HIL device name
* `control_panel_info(self)`
	* return: string with infomation on the control panel if there is one
* `load_schematic(self)`
	* Load the model onto the real time system
* `compile_model(self)`
	* Compile the model to be added to the real-time system 
* `load_model_on_hil(self)`
	* Load the model on the real-time target
* `init_sim_settings(self)`
	* Configure the simulation settings
* `init_control_panel(self)`
	* Initialize the control panel, if one is being used
* `stop_simulation(self)`
	* Stop the simulation on the real-time environment/target
* `start_simulation(self)`
	* Start the simulation on the real-time environment/target
	
