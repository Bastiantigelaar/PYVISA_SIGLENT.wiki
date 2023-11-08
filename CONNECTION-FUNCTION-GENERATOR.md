# CONNECTION FUNCTION GENERATOR
This page explains how to connect to your device with pyvisa. 

make sure python and pip runs on your system, then install pyvisa in the cmd:
## first install
first install:
```bash
pip install pyvisa
```
## first step
first you need the device name, this file can also be found on the [github](https://github.com/basktanios/PYVISA_SIGLENT/blob/main/search_devices.py)
```ruby
#this script will look for devices that are connected with your pc.
  import pyvisa
  rm = pyvisa.ResourceManager()
  print(rm.list_resources())
```

check this with the connected device in the utility menu of the device !

## second step 
The second step is to check the connection, we do this with IDN command which will return the state of the scope/function generator
this file can also be found on the [github](https://github.com/basktanios/PYVISA_SIGLENT/blob/main/check_connection)
```ruby
   import pyvisa
   rm = pyvisa.ResourceManager()

   device = rm.open_resource('YOUR DEVICE INIST..') #function generator
   #test IDN 
   print(device.query("*IDN?"))
```
after this you can use device.write(___) to send a command to the device


