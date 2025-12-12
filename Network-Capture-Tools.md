
## Network

The Network abstraction layer was created to capture network traffic during experiments using a network tap or SPAN port. 

The methods include: 

* `info(self)`
    * Return information string for the device.
* `get_packets(self, iface=None, timeout=None, bpf_filter=None, filename=None, count=None)`
    * Start data capture and collect packets.
* `print_capture(self, n_packets=None)`
* `get_signal_data(self)`
    * Convert packets into dict of information for the given application.
    * return: dict with signal data
* `save_packets(self)`
    * Save pcap to net_dir directory
* `filter_packets(self)`
    * Apply filter on the captured packets

