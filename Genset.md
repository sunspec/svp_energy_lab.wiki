
## Genset

Some genset functionality could/should be provided via the DER abstraction layer, but this abstraction layer was used for microgrid experiments. 

Methods: 

* `config(self)`
    * Perform any configuration for the simulation based on the previously provided parameters. 
* `open(self)`
    * Open the communications resources associated with the genset. """
* `close(self)`
    * Close any open communications resources associated with the genset. """
* `info(self)`
    * Return infomation string
* `measurements(self)`
    * Get measurement data dict.
* `settings(self, params=None)`
    * Get genset settings as dict.
* `conn_status(self, params=None)`
    * Get status of controls (binary True if active).
    * return: Dictionary of active controls.
* `controls_status(self, params=None)`
    * Get status of controls (binary True if active).
    * return: Dictionary of active controls.
* `connect(self, params=None)`
	*  Get/set connect/disconnect function settings.
	
	