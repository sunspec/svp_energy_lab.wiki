
### DER1547

This abstraction layer object was created because the functionality defined in IEEE 1547-2018 is very specific for DER 
equipment in North America.  It includes specialized functionality.  This abstraction layer was designed to align to the 
standard.  The functionality in the methods uses a different naming convention than other standards.  For instance, 
volt-var uses the `qv` name because it is reactive power as a function of voltage, `Q(V)`. 

The methods include: 
* `config(self)`
    * Perform any configuration for the simulation based on the previously provided parameters.
* `open(self)`
    * Open the communications resources associated with the DER. """
* `close(self)`
    * Close any open communications resources associated with the DER. """
* `info(self)`
    * return: string with information on the IEEE 1547 DER type.
* `get_nameplate(self)`
    * Get Nameplate information - See IEEE 1547-2018 Table 28
* `get_configuration(self)`
    * Get configuration information in the 1547 DER. Each rating in Table 28 may have an associated configuration 
    setting that represents the as-configured value. If a configuration setting value is different from the 
    corresponding nameplate value, the configuration setting value shall be used as the rating within the DER.
    * return: params dict with keys shown in nameplate.
* `set_configuration(self, params=None)`
    * Set configuration information. params are those in get_nameplate().
* `configuration(self, params=None)`
* `get_settings(self)`
    * Get configuration information in the 1547 DER. Each rating in Table 28 may have an associated configuration
    setting that represents the as-configured value. If a configuration setting value is different from the
    corresponding nameplate value, the configuration setting value shall be used as the rating within the DER.
    * return: params dict with keys shown in nameplate.
* `set_settings(self, params=None)`
    * Set configuration information. params are those in get_nameplate().
* `settings(self, params=None)`
* `get_monitoring(self)`
    * This information is indicative of the present operating conditions of the DER. This information may be read.
* `get_const_pf(self)`
    * Get Constant Power Factor Mode control settings. IEEE 1547-2018 Table 30.
* `set_const_pf(self, params=None)`
    * Set Constant Power Factor Mode control settings.
* `get_volt_var(self)`
* `set_volt_var(self, params=None)`
* `volt_var(self, params=None)`
* `get_qv(self)`
    * Get Q(V) parameters. [Volt-Var]
* `set_qv(self, params=None)`
    * Set Q(V) parameters. [Volt-Var]
* `get_watt_var(self)`
* `set_watt_var(self, params=None)`
* `watt_var(self, params=None)`
* `get_qp(self)`
    * Get Q(P) parameters. [Watt-Var] - IEEE 1547 Table 32
* `set_qp(self, params=None)`
    * Set Q(P) parameters. [Watt-Var]
* `get_volt_watt(self)`
* `set_volt_watt(self, params=None)`
* `volt_watt(self, params=None)`
* `get_pv(self)`
    * Get P(V), Voltage-Active Power (Volt-Watt), Parameters
* `set_pv(self, params=None)`
    * Set P(V), Voltage-Active Power (Volt-Watt), Parameters
* `get_const_q(self)`
    * Get Constant Reactive Power Mode
* `set_const_q(self, params=None)`
    * Set Constant Reactive Power Mode
* `get_p_lim(self)`
    * Get Limit maximum active power - IEEE 1547 Table 40
* `set_p_lim(self, params=None)`
    * Get Limit maximum active power.
* `get_freq_watt(self)`
* `set_freq_watt(self, params=None)`
* `freq_watt(self, params=None)`
* `get_pf(self)`
    * Get P(f), Frequency-Active Power Mode Parameters - IEEE 1547 Table 38
* `set_pf(self, params=None)`
    * Set P(f), Frequency-Active Power Mode Parameters
* `get_es_permit_service(self)`
    * Get Permit Service Mode Parameters - IEEE 1547 Table 39
* `set_es_permit_service(self, params=None)`
    * Set Permit Service Mode Parameters
* `get_ui(self)`
    * Get Unintentional Islanding Parameters
* `set_ui(self)`
    * Get Unintentional Islanding Parameters
* `get_ov(self, params=None)`
    * Get Overvoltage Trip Parameters - IEEE 1547 Table 35
* `set_ov(self, params=None)`
    * Set Overvoltage Trip Parameters - IEEE 1547 Table 35
* `get_uv(self, params=None)`
    * Get Overvoltage Trip Parameters - IEEE 1547 Table 35
* `set_uv(self, params=None)`
    * Set Undervoltage Trip Parameters - IEEE 1547 Table 35
* `get_of(self, params=None)`
   * Get Overfrequency Trip Parameters - IEEE 1547 Table 37
* `set_of(self, params=None)`
    * Set Overfrequency Trip Parameters - IEEE 1547 Table 37
* `get_uf(self, params=None)`
    * Get Underfrequency Trip Parameters - IEEE 1547 Table 37
* `set_uf(self, params=None)`
    * Set Underfrequency Trip Parameters - IEEE 1547 Table 37
* `get_ov_mc(self, params=None)`
    * Get Overvoltage Momentary Cessation (MC) Parameters - IEEE 1547 Table 36
* `set_ov_mc(self, params=None)`
    * Set Overvoltage Momentary Cessation (MC) Parameters - IEEE 1547 Table 36
* `get_uv_mc(self, params=None)`
    * Get Overvoltage Momentary Cessation (MC) Parameters - IEEE 1547 Table 36
* `set_uv_mc(self, params=None)`
    * Set Undervoltage Momentary Cessation (MC) Parameters - IEEE 1547 Table 36
* `set_cease_to_energize(self, params=None)`
    * A DER can be directed to cease to energize and trip by changing the Permit service setting to “disabled” as described in IEEE 1574 Section 4.10.3.
* `get_conn(self)`
    * Get Connection - DER Connect/Disconnect Switch
* `set_conn(self, params=None)`
    * Set Connection
* `set_error(self, params=None)`
    * Set Error, for testing Monitoring Data in DER
