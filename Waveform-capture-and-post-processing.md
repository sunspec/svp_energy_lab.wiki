# Overview
First off, in order to conduct must-trip, anti-islanding, phase jump, momentary cessation, and (arguably) ride-through experiments, it is necessary to capture waveform data from the DAQ because pass/fail is determined using the cycle-by-cycle data. Here is the actual structured experiments logic (though it’s slightly different for unintentional islanding tests, etc.)
## 1. Data acquisition system configuration
Configure the data acquisition system with the following parameters in das.waveform_config() :
*	 'sample_rate' - Sample rate (samples/sec)

*	'pre_trigger' - Pre-trigger time (sec)

*	'post_trigger' - Post-trigger time (sec)

*	'trigger_level' - Trigger level

*	'trigger_cond' - Trigger condition - ['Rising_Edge', 'Falling_Edge']

*	'trigger_channel' - Trigger channel 

*	'timeout' - Timeout (sec)

*	'channels' - Channels to capture 
