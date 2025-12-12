
## DER

The DER abstraction layer is designed to read/write information to a DER device either directly or through a gateway device/system. This abstraction layer is the one that was chosen to be heavily commented. Please take a look if if you want to learn more about the different part of an abstraction layer **([der.py] insert link)**. The following methods are included in the abstraction layer: 

* `config(self)`
	* Perform any configuration for the simulation based on the previously provided parameters. """
* `open(self)`
	* Open the communications resources associated with the grid simulator. """
* `close(self)`
	* Close any open communications resources associated with the grid simulator. """
* `nameplate(self)`
	* returns a dict with the following keys:
        * WRtg
        * VARtg
        * VArRtgQ1
        * VArRtgQ2
        * VArRtgQ3
        * VArRtgQ4
        * ARtg
        * PFRtgQ1
        * PFRtgQ2
        * PFRtgQ3
        * PFRtgQ4
        * WHRtg
        * AhrRtg
        * MaxChaRte
        * MaxDisChaRte
* `measurements(self)`
	* Return measurement dict with keys:
        * A - Current
        * AphA - Current on Phase A
        * AphB - Current on Phase B
        * AphC - Current on Phase C
        * PPVphAB - Phase-phase voltage between A and B phases
        * PPVphBC - Phase-phase voltage between B and C phases
        * PPVphCA - Phase-phase voltage between C and A phases
        * PhVphA - Phase A voltage
        * PhVphB - Phase B voltage
        * PhVphC - Phase C voltage
        * W - Power
        * Hz - Frequency
        * VA - Apparent Power
        * VAr - Reactive Power
        * PF - Power factor (displacement power factor)
        * WH - Energy (watt-hours)
        * DCA - DC current
        * DCV - DC voltage
        * DCW - DC power
        * TmpCab - Cabinet temperature
        * TmpSnk - Heatsink temperature
        * TmpTrns -
        * TmpOt -
        * St -
        * StVnd -
        * Evt1 -
        * Evt2 -
        * EvtVnd1 -
        * EvtVnd2 -
        * EvtVnd3 -
        * EvtVnd4 -
* `settings(self, params=None)`
    * Get/set DER settings. Dictionary of parameters to be updated.
        * WMax - Active power maximum
        * VRef - Reference voltage
        * VRefOfs - Reference voltage offset
        * VMax - Voltage maximum
        * VMin - Voltage minimum
        * VAMax - Apparent power maximum
        * VArMaxQ1, VArMaxQ2, VArMaxQ3, VArMaxQ4 - VAr maximum for each quadrant
        * WGra - Default active power ramp rate
        * PFMinQ1, PFMinQ2, PFMinQ3, PFMinQ4
        * VArAct
* `conn_status(self, params=None)`
    * Get status of controls (binary True if active).
* `controls_status(self, params=None)`
    * Get status of controls (binary True if active).
    * return: Dictionary of active controls.
* `connect(self, params=None)`
    * Get/set connect/disconnect function settings.
    * params: Dictionary of parameters to be updated.
        * Conn - Connected (True/False)
        * WinTms - Randomized start time delay in seconds
        * RvrtTms - Reversion time in seconds
    * return: Dictionary of active settings for connect.
* `fixed_pf(self, params=None)`
    * Get/set fixed power factor control settings.
    * params: Dictionary of parameters. Following keys are supported:
        * 'Ena': True/False
        * 'PF': 1.0
        * 'WinTms': 0
        * 'RmpTms': 0
        * 'RvrtTms': 0
    * return: Dictionary of active settings for fixed factor.
* `limit_max_power(self, params=None)`
    * Get/set max active power control settings.
    * params: Dictionary of parameters to be updated.
        * Ena - Enabled (True/False)
        * WMaxPct - Active power maximum as percentage of WMax
        * WinTms - Randomized start time delay in seconds
        * RmpTms - Ramp time in seconds to updated output level
        * RvrtTms - Reversion time in seconds
    * return: Dictionary of active settings for limit max power.
* `volt_var(self, params=None)`
    * Get/set volt/var control
    * Params:
        * Ena - Enabled (True/False)
        * ActCrv - Active curve number (0 - no active curve)
        * NCrv - Number of curves supported
        * NPt - Number of points supported per curve
        * WinTms - Randomized start time delay in seconds
        * RmpTms - Ramp time in seconds to updated output level
        * RvrtTms - Reversion time in seconds
    * return: Dictionary of active settings for volt/var control.
* `volt_var_curve(self, id, params=None)`
    * Get/set volt/var curve
        * v [] - List of voltage curve points
        * var [] - List of var curve points based on DeptRef
        * DeptRef - Dependent reference type: 'VAR_MAX_PCT', 'VAR_AVAL_PCT', 'VA_MAX_PCT', 'W_MAX_PCT'
        * RmpTms - Ramp timer
        * RmpDecTmm - Ramp decrement timer
        * RmpIncTmm - Ramp increment timer
    * return: Dictionary of active settings for volt/var curve control.
* `freq_watt(self, params=None)`
    * Get/set freq/watt control
    * Params:
        * Ena - Enabled (True/False)
        * ActCrv - Active curve number (0 - no active curve)
        * NCrv - Number of curves supported
        * NPt - Number of points supported per curve
        * WinTms - Randomized start time delay in seconds
        * RmpTms - Ramp time in seconds to updated output level
        * RvrtTms - Reversion time in seconds
    * return: Dictionary of active settings for freq/watt control.
* `freq_watt_curve(self, id, params=None)`
    * Get/set freq/watt curve
        * hz [] - List of frequency curve points
        * w [] - List of power curve points
        * CrvNam - Optional description for curve. (Max 16 chars)
        * RmpPT1Tms - The time of the PT1 in seconds (time to accomplish a change of 95%).
        * RmpDecTmm - Ramp decrement timer
        * RmpIncTmm - Ramp increment timer
        * RmpRsUp - The maximum rate at which the power may be increased after releasing the frozen value of snap shot function.
        * SnptW - 1=enable snapshot/capture mode
        * WRef - Reference active power (default = WMax).
        * WRefStrHz - Frequency deviation from nominal frequency at the time of the snapshot to start constraining power output.
        * WRefStopHz - Frequency deviation from nominal frequency at which to release the power output.
        * ReadOnly - 0 = READWRITE, 1 = READONLY
    * return: Dictionary of active settings for freq/watt curve.
* `freq_watt_param(self, params=None)`
    * Get/set frequency-watt with parameters
    * Params:
        * Ena - Enabled (True/False)
        * HysEna - Enable hysteresis (True/False)
        * WGra - The slope of the reduction in the maximum allowed watts output as a function of frequency.
        * HzStr - The frequency deviation from nominal frequency (ECPNomHz) at which a snapshot of the instantaneous power output is taken to act as the CAPPED power level (PM) and above which reduction in power output occurs.
        * HzStop - The frequency deviation from nominal frequency (ECPNomHz) at which curtailed power output may return to normal and the cap on the power level value is removed.
        * HzStopWGra - The maximum time-based rate of change at which power output returns to normal after having been capped by an over frequency event.
    * return: Dictionary of active settings for frequency-watt with parameters control.
* `soft_start_ramp_rate(self, params=None)`
* `ramp_rate(self, params=None)`
* `volt_watt(self, params=None)`
    * Get/set volt/watt control
    * Params:
        * Ena - Enabled (True/False)
        * ActCrv - Active curve number (0 - no active curve)
        * NCrv - Number of curves supported
        * NPt - Number of points supported per curve
        * WinTms - Randomized start time delay in seconds
        * RmpTms - Ramp time in seconds to updated output level
        * RvrtTms - Reversion time in seconds
        * curve - curve parameters in the repeating block in another dictionary with parameters:
                * v [] - List of voltage curve points (e.g., [95, 101, 105])
                * w [] - List of watt curve points based on DeptRef (e.g., [100, 100, 0])
                * DeptRef - Dependent reference type:  'W_MAX_PCT', 'W_AVAL_PCT'
                * RmpTms - Ramp timer
                * RmpDecTmm - Ramp decrement timer
                * RmpIncTmm - Ramp increment timer
    * return: Dictionary of active settings for volt/watt control.
* `reactive_power(self, params=None)`
    * Set the reactive power
    * Params:
        * Ena - Enabled (True/False)
        * VArPct_Mod - Reactive power mode
                * 'None' : 0,
                * 'WMax': 1,
                * 'VArMax': 2,
                * 'VArAval': 3,
        * VArWMaxPct - Reactive power in percent of WMax. (positive is overexcited, negative is underexcited)
        * VArMaxPct - Reactive power in percent of VArMax. (positive is overexcited, negative is underexcited)
        * VArAvalPct - Reactive power in percent of VArAval. (positive is overexcited, negative is underexcited)
    * return: Dictionary of active settings for Q control.
* `active_power(self, params=None)`
    * Get/set active power of EUT
    * Params:
        * Ena - Enabled (True/False)
        * P - Active power in %Wmax (positive is exporting (discharging), negative is importing (charging) power)
        * WinTms - Randomized start time delay in seconds
        * RmpTms - Ramp time in seconds to updated output level
        * RvrtTms - Reversion time in seconds
    * return: Dictionary of active settings for HFRT control.
* `storage(self, params=None)`
    * Get/set storage parameters
    * Params:
        * WChaMax - Setpoint for maximum charge.
        * WChaGra - Setpoint for maximum charging rate. Default is MaxChaRte.
        * WDisChaGra - Setpoint for maximum discharge rate. Default is MaxDisChaRte.
        * StorCtl_Mod - Activate hold/discharge/charge storage control mode. Bitfield value.
        * VAChaMax - Setpoint for maximum charging VA.
        * MinRsvPct - Setpoint for minimum reserve for storage as a percentage of the nominal maximum storage.
        * ChaState (Read only) - Currently available energy as a percent of the capacity rating.
        * StorAval (Read only) - State of charge (ChaState) - (storage reserve (MinRsvPct) * capacity rating (AhrRtg))
        * InBatV (Read only) - Internal battery voltage.
        * ChaSt (Read only) - Charge status of storage device. Enumerated value.
        * OutWRte - Percent of max discharge rate.
        * InWRte - Percent of max charging rate.
        * InOutWRte_WinTms - Time window for charge/discharge rate change.
        * InOutWRte_RvrtTms - Timeout period for charge/discharge rate.
        * InOutWRte_RmpTms - Ramp time for moving from current setpoint to new setpoint.
    * return: Dictionary of active settings.
* `frt_stay_connected_high(self, params=None)`
    * Get/set high frequency ride through (must stay connected curve)
    * Params:
        * curve:
            * t - Time point in the curve
            * Hz - Frequency point in the curve
    * return: Dictionary of active settings for HFRT control.
* `frt_stay_connected_low(self, params=None)`
    * Get/set high frequency ride through (must stay connected curve)
    * Params:
        * curve:
            * t - Time point in the curve
            * Hz - Frequency point in the curve
    * return: Dictionary of active settings for LFRT control.
* `frt_trip_high(self, params=None)`
    * Get/set high frequency ride through (trip curve)
    * Params:  params = {'curve': 't': [299., 10.], 'Hz': [61.0, 61.8]}
        * curve:
            * t - Time point in the curve
            * Hz - Frequency point in the curve
    * return: Dictionary of active settings for HFT control.
* `frt_trip_low(self, params=None)`
    * Get/set lower frequency ride through (trip curve)
    * Params: params = {'curve': 't': [299., 10.], 'Hz': [59.0, 58.2]}
        * curve:
            * t - Time point in the curve
            * Hz - Frequency point in the curve
    * return: Dictionary of active settings for LFT control.
* `vrt_stay_connected_high(self, params=None)`
    * Get/set high voltage ride through (must stay connected curve)
    * Params:
        * curve:
            * t - Time point in the curve
            * v - voltage point in the curve
    * return: Dictionary of active settings for HVRT control.
* `vrt_stay_connected_low(self, params=None)`
    * Get/set low voltage ride through (must stay connected curve)
    * Params:
        * curve:
            * t - Time point in the curve
            * v - voltage point in the curve
    * return: Dictionary of active settings for LVRT control.
* `vrt_trip_high(self, params=None)`
    * Get/set high voltage ride through (trip curve)
    * Params:  params = {'curve': 't': [60., 10.], 'V': [110.0, 120.0]}
        * curve:
            * t - Time point in the curve
            * Hz - Voltage point in the curve % of Vnom
    * return: Dictionary of active settings for HVT control.
* `vrt_trip_low(self, params=None)`
    * Get/set lower voltage ride through (trip curve)
    * Params:  params = {'curve': 't': [60., 10.], 'V': [110.0, 120.0]}
        * curve:
            * t - Time point in the curve
            * Hz - Voltage point in the curve % of Vnom
    * return: Dictionary of active settings for LVT control.
* `watt_var(self, params=None)`
    * watt/var control
    * params: Dictionary of parameters to be updated.
        * 'ModEna': True/False
        * 'ActCrv': 0
        * 'NCrv': 1
        * 'NPt': 4
        * 'WinTms': 0
        * 'RvrtTms': 0
        * 'RmpTms': 0
        * 'curve': {
             * 'ActPt': 3
             * 'w': [50, 75, 100]
             * 'var': [0, 0, -100]
             * 'DeptRef': 1
             * 'RmpPt1Tms': 0
             * 'RmpDecTmm': 0
             * 'RmpIncTmm': 0}
    * return: Dictionary of active settings for volt_watt

* `deactivate_all_fct(self)`