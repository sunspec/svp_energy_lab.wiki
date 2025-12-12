
## DAS

The Data Acquisition System abstraction layer is tightly coupled with the SVP operations.  While not multi-threaded,
the SVP does use the `ts.sleep()` down time to capture data from the DAS equipment.  

The DAS module supports collecting time series data records in a dataset. Each time series data record is comprised
of a reading for each data point in the dataset. The Dataset object organizes the data point values as a list of values
for each data point. The data point lists are contained in a list. The DAS module supports both RMS and waveform
datasets and DAS devices may support either RMS data, waveform data, or both.

The DAS module supports the reading of a single data record as a point in time. The data record read can either be
the last data record placed in the current active dataset or a new data record read directly from the DAS device.
Data records read directly can be returned as a list of data point values or in the expanded form of a dictionary where
the keys are the data point names and values are the data point values.

> das_init() - Create das instance.
>
> data_capture() - Enable/disable RMS data capture
>
> data_capture_read() - Return the last data sample from the data capture in expanded format.
>
> data_capture_dataset() - Return dataset (Dataset) created from last data capture.
>
> device_data_read() - Read the current data values directly from the DAS. It does not create a new data sample in the data capture, if active.
>
> data_read() - Read the current data values directly from the DAS and return as expanded data record. It does not create a new data sample in the data capture, if active.
>
> data_sample() - Read the current data values directly from the DAS and place in the current dataset.
>
> waveform_capture() - Enable/disable waveform capture.
>
> waveform_status() - Get waveform capture status.
>
> waveform_force_trigger() - Create trigger event
>
> waveform_capture_dataset() - Return dataset (Dataset) created from last waveform capture.

The DAS module supports adding additional data points to those provided by the data acquisition device. The additional
data points are termed "soft channel" points and the values are maintained by updating the points in the dictionary.
Soft channel data points are indicated using the 'sc_points' argument in data_init(). The 'sc_points' argument is a
list of soft channel point names that are active. The value of a soft channel point name is updated with the 'sc'
dictionary of the DAS object. The soft channel points are added to each dataset record during data collection.

An example: 
```
sc_points = ['SC_1', 'SC_2']
daq = das.das_init(ts, sc_points = sc_points)
daq.sc['SC_1'] = ''
daq.sc['SC_2'] = 2
```

### RMS data

RMS data can be captured at sub-second data rates, through 1 second data is more common.  This data is either autonomously captured during the experiments when `data_capture()` is enabled and `ts.sleep()` is used or using `data_sample()`.

### Waveform data

To capture waveform data, the waveform must be enabled with the `waveform_capture()` method and then the triggering function set using `waveform_force_trigger()`.  Once the triggering function is met the data will be captured.  This data can be returned using `ds = waveform_catpure_dataset()`.  

This pattern has not been used significantly because it is more common to capture and parse results directly in HIL environments now. 

### Data Format

We have standardized on the following data point names: 
```
data_points = [  # 3 phase
                'TIME',
                'DC_V',
                'DC_I',
                'AC_VRMS_1',
                'AC_VRMS_2',
                'AC_VRMS_3',
                'AC_IRMS_1',
                'AC_IRMS_2',
                'AC_IRMS_3',
                'DC_P',
                'AC_S_1',
                'AC_S_2',
                'AC_S_3',
                'AC_P_1',
                'AC_P_2',
                'AC_P_3',
                'AC_Q_1',
                'AC_Q_2',
                'AC_Q_3',
                'AC_FREQ_1',
                'AC_FREQ_2',
                'AC_FREQ_3',
                'AC_PF_1',
                'AC_PF_2',
                'AC_PF_3',
                'TRIG',
                'TRIG_GRID'
            ]
```

Generally, it's the job of the DAS drivers to populate a list of these values when `data_read()` is called. When working with single and split-phase equipment, only a subset of the above list values will be used -- but the names will remain. 

### Methods


* `info(self)`
    * Return information string for the DAS device.
* `open(self)`
    * Open communications resources associated with the DAS device.
* close(self):
    * Close any open communications resources associated with the DAS device.
* data_capture(self, enable=True, channels=None):
    * Enable/disable data capture.
    * If sample_interval == 0, there will be no autonomous data captures and self.data_sample should be used to add data points to the capture
* data_capture_read(self):
    * Return the last data sample from the data capture in expanded format.
* data_capture_dataset(self):
    * Return dataset (Dataset) created from last data capture.
* device_data_read(self):
    * Read the current data values directly from the DAS. It does not create a new data sample in the
      data capture, if active.
* data_read(self):
    * Read the current data values directly from the DAS. It does not create a new data sample in the
      data capture, if active.
* data_sample(self):
    * Read the current data values directly from the DAS and place in the current dataset.
* waveform_config(self, params):
    * Configure waveform capture.
	* params: Dictionary with following keys:
        * `sample_rate` - Sample rate (samples/sec)
        * `pre_trigger` - Pre-trigger time (sec)
        * `post_trigger` - Post-trigger time (sec)
        * `trigger_level` - Trigger level
        * `trigger_cond` - Trigger condition - ['Rising_Edge', 'Falling_Edge']
        * `trigger_channel` - Trigger channel - ['AC_V_1', 'AC_V_2', 'AC_V_3', 'AC_I_1', 'AC_I_2', 'AC_I_3', 'EXT']
        * `timeout` - Timeout (sec)
        * `channels` - Channels to capture - ['AC_V_1', 'AC_V_2', 'AC_V_3', 'AC_I_1', 'AC_I_2', 'AC_I_3', 'EXT']
* waveform_capture(self, enable=True, sleep=None):
    * Enable/disable data capture.
* waveform_status(self):
    * Get waveform capture status.
* waveform_force_trigger(self):
    * Create trigger event
* waveform_capture_dataset(self):
    * Return dataset (Dataset) created from last waveform capture.



