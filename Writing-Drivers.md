
## Writing Drivers

If there isn't another device driver for equipment that you would like to use with the SVP, you will need to create a device driver.  Depending 
on the equipment, this process can be relatively quick or long, arduous process. It is recommended that you take the following steps in creating
the new driver: 
1. Study the abstraction layer to understand what common methods will need to be created in the device driver. 
2. Study the other device drivers to see how these were created (Look into the **([der_commented.py driver] insert link)**. It explain the different parts of a driver). 
3. Get equipment literature/manual that describe any standardize communication interfaces. 
4. Copy and paste the driver that most closely aligns with the new equipment.  Replace any references of the prior device with new name. 
5. Update the parameters and `__init__` with the methods that can be used to communicate with the devices. 
6. Update the methods with the application-layer information for getting/setting parameters in the equipment. 

Let's go through this process to create a dummy Grid Simulator. 

#### Example of creating a new Gridsim Driver

Let's assume that we have studied the `gridsim.py` abstraction layer and each of the `gridsim_*.py` device drivers. Let's say that our new
equipment most closely aligns with the Ametek Grid Simulator.  Let's duplicate `gridsim_ametek.py` and call it `gridsim_foo.py`. 

Opening this file, and let's take a look.

1. You can update the template based on your information - although we would like to leave this project open-source under 
the Apache 2.0 license. 
2. Next, review the Python packages that have been imported.  Add additional packages as needed and remove others that are unused.
	* for any packages that are not included in the SVP or in the standard Python install, please wrap the import in a try-except, 
	so that other users aren't impacted by these requirements.  An example: 
	```python
	try:
		import typhoon
		import typhoon.api.hil as cp  # control panel
		from typhoon.api.schematic_editor import model
		import typhoon.api.pv_generator as pv
	except Exception as e:
		print(('Typhoon HIL API not installed. %s' % e))
	```
3. Update the info for the device: 
	```python
	foo_info = {
		'name': os.path.splitext(os.path.basename(__file__))[0],
		'mode': 'Foo Grid Simulator'
	}

	def gridsim_info():
		return foo_info
		
	...
	
	GROUP_NAME = 'foo'
	```

	The GROUP_NAME is used in the parameter pnames when multiple foo grid simulators are used.  
	
4. Update params required for the operation of the driver. Please include power data as well as a full list of communication options (serial, TCP/IP, GBIP, etc.). 

	```python
	def params(info, group_name):
		gname = lambda name: group_name + '.' + name
		pname = lambda name: group_name + '.' + GROUP_NAME + '.' + name
		mode = foo_info['mode']
		info.param_add_value(gname('mode'), mode)
		info.param_group(gname(GROUP_NAME), label='%s Parameters' % mode,
						 active=gname('mode'),  active_value=mode, glob=True)
		info.param(pname('phases'), label='Phases', default=1, values=[1, 2, 3])
		info.param(pname('v_nom'), label='Nominal voltage for all phases', default=277.2)
		info.param(pname('v_max'), label='Max Voltage', default=300.0)
		info.param(pname('i_max'), label='Max Current', default=100.0)
		info.param(pname('freq'), label='Frequency', default=60.0)
		info.param(pname('comm'), label='Communications Interface', default='Serial', values=['Serial', 'TCP/IP'])
		info.param(pname('serial_port'), label='Serial Port',
				   active=pname('comm'),  active_value=['Serial'], default='com1')
		info.param(pname('ip_addr'), label='IP Address',
				   active=pname('comm'),  active_value=['TCP/IP'], default='192.168.1.10')
		info.param(pname('ip_port'), label='IP Port',
				   active=pname('comm'),  active_value=['TCP/IP'], default=5025)
	```
	
	Recall from [[Scripts]] that we can see several parameters that include a `name`, `label`, and `default` value.  The `name` is what is used to get the parameter value in the driver - e.g., `self.serial_port = self._param_value('serial_port')`.  The `label` is displayed in the GUI.  The `default` field is what is initially populated and it defines the type of value (str, float, int) so be careful with this selection.  Additionally, some of the parameters include a list of values, e.g., `values=['Disabled', 'Enabled']`.  These will be a drop-down menu for the user. Lastly, the `active` and `active_value` parameters define if the parameter is presented to the user.  

	`glob=True` is used to indicate that the group is global.  This will show it in when creating suites, and apply it to all tests under that suite. 
	
5. Confirm that the GridSim object is inheriting the methods from the super: 

	```python
	class GridSim(gridsim.GridSim):` 
		def __init__(self, ts, group_name, support_interfaces=None):
			gridsim.GridSim.__init__(self, ts, group_name, support_interfaces=support_interfaces)
	```

	Note: `support_interfaces` are a technique to share hil, pvsim, gridsim, DAS, and other driver objects.  In some cases this is necessary because, for example, the DAS may be collecting DC power data from the pvsim. 

6. Fill in the methods for the driver. 

	Where possible, try to recycle python packages to do low level communications, such as [PyVISA](https://pyvisa.readthedocs.io/en/latest/), [pySerial](https://pyserial.readthedocs.io/en/latest/), and [requests](https://requests.readthedocs.io/en/latest/). It's command to create `_cmd()`/`cmd()` and `_query()`/`query()` methods to format messages to the equipment and handle any errors/exceptions. 
	
	For the application layer communications, it is common for equipment to use SCPI commands (from IEEE 488.2).  There are many examples included in the SVP Energy Lab for working with this protocol. 
	
	At this point, it's often nice to have a stand-alone script where different experiments can be conducted with the equipment quickly.  Once the functionality is confirmed, it can be ported into the driver (**([The commented script] insert link)** can be usefull to figure out how to create a standalone script to test your equipment)

7. Once each of the methods are completed, you re-open the GUI. You can use the `gridsim_comm.py` **([script] insert link)**, to verify that the new Grid Simulator is there. This test only instantiates the gridsim and prints data from `info()`:

	```
	gsim = gridsim.gridsim_init(ts)
    ts.log(gsim.info())
	```

	Similar scripts are included in the SVP_Energy_Lab scripts directory for other abstraction layers. 
	
8. Run the test and verify things look good.  Then systematically test each of the methods to verify they are working correctly. 


9. Congrats, you've just created a new SVP equipment driver!  Please commit it to the repository and issue a pull request!


