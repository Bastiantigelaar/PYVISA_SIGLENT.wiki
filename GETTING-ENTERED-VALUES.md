# Getting entered values
This wiki explains how the get function of an entry is used, and how it is stored. 
All these functions will be called after the check is pressed on a specific tab in the tabview widget. 
## Note 
- try and except is used for debugging
- all self.____.get() values need to be converted to a float. 
- time.sleep is needed for a delay between getting and setting the values, this can be a bit faster if you want.

## get_values_sinus
```ruby
 def get_values_sinus(self):
        try:
            amp = float(self.sentryamplitude.get())
            fre = float(self.sentryfrequenctie.get())
            phase = float(self.sentryphase.get())
            offset = float(self.sentryoffset.get())
            self.set_value_sinus(amp,fre,phase,offset)
            time.sleep(0.5)
            self.set_value_sinus(amp,fre,phase,offset)
            print("De waardes die zijn ingevuld zijn .. " , amp, " ", fre, " ", phase," " ,offset)
        except:
            print("error with reading values of enterd values of sinus")
```
## get_values_blok
```ruby
   def get_values_blok(self):
        try:
            #amp = float(self.bentryamplitude.get())
            fre = float(self.bentryfrequenctie.get())
            phase = float(self.bentryphase.get())
            offset = float(self.bentryoffset.get())
            low = float(self.bentrylowlevel.get())
            high = float(self.bentryhighlevel.get())
            duty = float(self.bentrydutycycle.get())
            self.set_value_blok(fre,phase,offset,low,high,duty)
            time.sleep(0.5)
            self.set_value_blok(fre,phase,offset,low,high,duty)
            print("De waardes die zijn ingevuld zijn .. " ,  " ", fre, " ", phase," " ,offset, " ", duty, " ", low, " ", high)
        except:
            print("error with reading values of enterd values of blok")
```
## get_values_ramp
```ruby
   def get_values_ramp(self):
        try:
            fre = float(self.rentryfrequenctie.get())
            phase = float(self.rentryphase.get())
            offset = float(self.rentryoffset.get())
            low = float(self.rentrylowlevel.get())
            high = float(self.rentryhighlevel.get())
            sym = float(self.rentrysymmetry.get())
            self.set_value_ramp(fre,phase,offset,low,high,sym)
            print("de waardes zijn ", fre," ", offset," ",  high," ", low, " ", sym)
        except:
            print("error with reading values of enterd values of blok")
```
## get_values_sweep
```ruby
   def get_values_sweep(self):
      try:
          sweep_time = float(self.swentrytime.get())
          sweep_stop = float(self.swentrystop.get())
          sweep_start = float(self.swentrystart.get())
          print("the values of the sweep are " , sweep_time , " ", sweep_stop, " ", sweep_start)
          self.set_value_sweep(sweep_time,sweep_stop,sweep_start)
          time.sleep(0.5)
          self.set_value_sweep(sweep_time,sweep_stop,sweep_start)
      except:
          print("an error occured reading values of enterd values of sweep")
```
## get_values_pulse
```ruby 
    def get_values_noise(self):
        try:
            stdev = float(self.nentrysd.get())
            mean = float(self.nentrymean.get())
            print("the value of the sweeps are : ", stdev, " " , mean)
            self.set_value_noise(stdev,mean)
        except:
            print("an error occured reading values of enterd values of noise")      
```
