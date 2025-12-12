
## Writing Abstraction Layers

Creating abstraction layers should be relatively uncommon now that most of the equipment types have been added to the SVP Energy Lab. However, it's likely there will be new equipment types added over time. In those cases, it would be be good to study the previously designed equipment drivers and take a look at the **([heavily commented Abstraction Layer] insert link)**. 

Here are the basic steps: 
1. The majority of the code can be recycled from other drivers. Find the one that most closely aligns with the new functionality and 
   create the new abstraction layers via copy + paste. 
2. Change out of the file names for the new abstraction in the `<abstraction>Error(Exception)` object, `<abstraction>(object)` object, 
   the `<abstraction>_init()` function, the `<abstraction>_scan()` function, and the `params()` function. 
3. Create the high-level methods that will be required for the devices.  In general, it is good to include 
   `open()`, `close()`, `info()`, and `config()` at a minimum. 
4. Create at least 1 driver for the abstraction layer and test it in the GUI environment. 
5. Debug and run again. 


