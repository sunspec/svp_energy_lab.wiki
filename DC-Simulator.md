
## DCSim

The DC Simulator was created to be more generetic than the BattSim and PVSim abstraction layers.  It was created to be used in IEEE 1547.1 testing.  It is still relatively new and not fully tested. 

The methods in the object include: 

* `info(self)`
	* Return information string for the device.
* `config(self)`
	* Perform any configuration for the simulation based on the previously provided parameters.
* `open(self)`
	* Open the communications resources associated with the dc simulator.
* `close(self)`
	* Close any open communications resources associated with the dc simulator.
* `output(self, start=None)`
	* Start/stop power supply output
	* start: if False stop output, if True start output
* `output_mode(self, mode=None)`
	* Start/stop power supply output
* `current(self, current=None)`
    * Set the value for current if provided. If none provided, obtains the value for current.
* `current_max(self, current=None)`
	* Set the value for max current if provided. If none provided, obtains the value for max current.
* `voltage(self, voltage=None)`
    * Set the value for voltage if provided. If none provided, obtains the value for voltage.
* `voltage_max(self, voltage=None)`
	* Set the value for max voltage if provided. If none provided, obtains the value for max voltage.
* `voltage_min(self, voltage=None)`
	* Set the value for min voltage if provided. If none provided, obtains the value for min voltage.
* `relay(self, state=None)`
    * Set the state of the relay if provided. Valid states are: RELAY_OPEN, RELAY_CLOSED. If none is provided, obtains the state of the relay.


