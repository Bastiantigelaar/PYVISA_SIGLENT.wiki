# SETTING VALUES TO SCOPE
This wiki page will cover up the code that is needed to send the data to the function generator.
## note 
- The delays is necessary, especially if you want to set the blok waveform. 
- The delays are used with python time library
- The delay can be better optimised
- Try and except is used for debug and can be deleted later on in this project

## set_value_sinus
The attributes that are set are:
- amplitude
- frequency
- phase
- offset
```ruby
    def set_value_sinus(self,amp,fre,phase,offset):
        try:
            print("de ontvange waardes zijn ....")
            print(amp,"\n",fre,"\n",phase,"\n",offset)

            functie_generator = self.config_functie_generator()
            print("dit is de waarde van de functie generator" , functie_generator)
            functie_generator.write('C1:BSWV WVTP,SINE')   
            functie_generator.write(f'C1:BSWV FRQ,{fre}')
            time.sleep(0.2)
            functie_generator.write(f'C1:BSWV AMP,{amp}')
            time.sleep(0.2)
            functie_generator.write(f'C1:BSWV OFST,{offset}')
            time.sleep(0.2)
            functie_generator.write(f'C1:BSWV PHSE,{phase}')
            time.sleep(0.2)
            functie_generator.write('C1:OUTP ON')

            
            print("De ingevulde waarde zijn ", "amp ", amp, " freq", fre)
        except:
            print("an error accured during set function of the function generator")
```
## set_value_blok
The attributes that are set are:
- frequency
- phase
- offset
- low level
- high level
- dutycycle
```ruby
    def set_value_blok(self,fre,phase,offset,low,high,duty):
         try:   
            functie_generator = self.config_functie_generator()
            print("dit is de waarde van de functie generator" , functie_generator)
            amp = high - low
            functie_generator.write('C1:BSWV WVTP,SQUARE')
            time.sleep(0.2)
            functie_generator.write(f'C1:BSWV FRQ,{fre}')
            time.sleep(0.2)
            functie_generator.write(f'C1:BSWV HLEV,{high}')
            time.sleep(0.2)
            functie_generator.write(f'C1:BSWV LLEV,{low}') 
            time.sleep(0.2)
            functie_generator.write(f'C1:BSWV AMP,{amp}')
            time.sleep(0.2)
            functie_generator.write(f'C1:BSWV OFST,{offset}')
            time.sleep(0.2)
            functie_generator.write(f'C1:BSWV PHSE,{phase}')
            time.sleep(0.2)
            functie_generator.write(f'C1:BSWV DUTY,{duty}')
            time.sleep(0.2)
            functie_generator.write('C1:OUTP ON')
         except:
             print("the blok waveform could not be set properly")    
```
## set_value_ramp
The attributes that are set are:
- frequency
- phase
- offset
- low level
- high level
- symmerty 
```ruby
    def set_value_ramp(self,fre,phase,offset,low,high,sym ):
            functie_generator = self.config_functie_generator()
            print("dit is de waarde van de functie generator" , functie_generator)
            amp = high - low
            functie_generator.write('C1:BSWV WVTP,RAMP')
            time.sleep(0.2)
            functie_generator.write(f'C1:BSWV FRQ,{fre}')
            time.sleep(0.2)
            functie_generator.write(f'C1:BSWV HLEV,{high}')
            time.sleep(0.2)
            functie_generator.write(f'C1:BSWV LLEV,{low}') 
            time.sleep(0.2)
            functie_generator.write(f'C1:BSWV AMP,{amp}')
            time.sleep(0.2)
            functie_generator.write(f'C1:BSWV OFST,{offset}')
            time.sleep(0.2)
            functie_generator.write(f'C1:BSWV PHSE,{phase}')
            time.sleep(0.2)
            functie_generator.write(f'C1:BSWV SYM,{sym}') 
            time.sleep(0.2)
            functie_generator.write('C1:OUTP ON')
```
## set_value_noise
The attributes that are set are:
- SDEV
- MEAN
```ruby
    def set_value_noise(self,stdev,mean):
           try:
               functie_generator = self.config_functie_generator()
               functie_generator.write('C1:BSWV WVTP,NOISE')
               time.sleep(0.2)
               functie_generator.write(f'C1:BSWV STDEV,{stdev}')
               time.sleep(0.2)
               functie_generator.write(f'C1:BSWV MEAN,{mean}')
               time.sleep(0.2)
               functie_generator.write('C1:OUTP ON')
           except:
               print("an error occurred while setting up the noise signal...") 
```
## set_value_sweep
The attributes that are set are:
- time
- start frequency
- stop frequency
```ruby 
    def set_value_sweep(self,sweep_time,sweep_stop,sweep_start):
           try:
               functie_generator = self.config_functie_generator()
               functie_generator.write(f'C1:SWWV TIME,{sweep_time}')
               time.sleep(0.2) 
               functie_generator.write(f'C1:SWWV STOP,{sweep_stop}')
               time.sleep(0.2) 
               functie_generator.write(f'C1:SWWV START,{sweep_start}')  
               time.sleep(0.2)
               functie_generator.write('C1:SWWV STATE,ON')
               time.sleep(0.2)
               functie_generator.write('C1:OUTP ON')
               print("set is called")
           except:
               print("an error occured during set")
```
## set_values_pulse
The attributes that are set are:
- frequency
- offset
- low level
- high level
- pulse width
- pulse fall
```ruby 
    def set_values_pulse(self,fre,offset,low,high,width,fall):
        try:   
            functie_generator = self.config_functie_generator()
            print("dit is de waarde van de functie generator" , functie_generator)
            amp = high - low
            functie_generator.write('C1:BSWV WVTP,PULSE')
            time.sleep(0.2)
            functie_generator.write(f'C1:BSWV FRQ,{fre}')
            time.sleep(0.2)
            functie_generator.write(f'C1:BSWV HLEV,{high}')
            time.sleep(0.2)
            functie_generator.write(f'C1:BSWV LLEV,{low}') 
            time.sleep(0.2)
            functie_generator.write(f'C1:BSWV AMP,{amp}')
            time.sleep(0.2)
            functie_generator.write(f'C1:BSWV OFST,{offset}')
            time.sleep(0.2)
            functie_generator.write(f'C1:BSWV WIDTH,{width}')
            time.sleep(0.2)
            functie_generator.write(f'C1:BSWV FALL,{fall}')
            time.sleep(0.2)
            functie_generator.write('C1:OUTP ON')
        except:
             print("the pulse waveform could not be set properly") 
```