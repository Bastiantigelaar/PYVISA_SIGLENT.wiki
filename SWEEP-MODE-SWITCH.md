# SWEEP MODE SWITCH
This was by far the hardest part. (spend a lot of time on this one :O )

# making the toggle switch
If you have read the configure screen page of this wiki you saw the toggle switch in the sinus, blok and ramp configure function:

```ruby
# places a switch in the left-top corner
        self.naam = customtkinter.StringVar(value="off")
        self.switch_var3 = customtkinter.StringVar(value="off")
        self.switch3 = customtkinter.CTkSwitch(self.tabview.tab("RAMP"), text="sweep mode", command=self.sweep_on,
                                 variable=self.switch_var3, onvalue="on", offvalue="off")
        self.switch3.place(relx = 0, rely = 0)
```
this will create for a switch var 1,2,3 (i will not display the code three times)

# sweep_on
after the sweep is set on, the function sweep_on will run. 
```ruby 
def sweep_on(self):
        print("switch1 was toggled: ", self.switch_var1.get())
        print("switch2 was toggled: ", self.switch_var2.get())
        print("switch3 was toggled: ", self.switch_var3.get())
        print("the current tab" , self.tabview.get())
        name = self.tabview.get()
        print(" dit is switch 1 ", self.switch_var1.get())
        print(" dit is switch 2 ", self.switch_var2.get())
        
        match name:
               case "SINUS":
                   #self.switch_var1.get()
                   #self.switch_var2 = customtkinter.StringVar(value="off")
                   #self.switch_var3 = customtkinter.StringVar(value="off")
                   self.configure_sweep_sinus()
               case "BLOK":
                   #self.switch_var1 = customtkinter.StringVar(value="off")
                   #self.switch_var3 = customtkinter.StringVar(value="off")
                   #print("swutcg2 ", self.switch_var2.get())
                   self.configure_sweep_blok()
               case "RAMP":
                    #self.switch_var1 = customtkinter.StringVar(value="off")
                    #self.switch_var2 = customtkinter.StringVar(value="off")
                    self.configure_sweep_ramp()
               case _: 
                    print("invalid cases /// unknown")
        
```
this function will have a "switch case" for each tab, when its on a tab it will run that sweep function. 

each sweep function is the same, only the switch variable varies like 1,2,3, therefor i only display one function of the configure screen of the sweep.
```ruby 

def configure_sweep_sinus(self):
            #print( "dit is de naam meegeven", naam)
            
            if self.switch_var1.get() == "on": 
               temp =  self.tabview.get()
               print("ik kom in de if")
               alling_x_for_buttons = 0.50
               alling_x_for_entries = 0.78
            # time value 
               self.labeltime = customtkinter.CTkLabel(self.tabview.tab(temp),text="Vul hier de tijd in")
               self.labeltime.place(relx = alling_x_for_buttons, rely = 0.12)

               self.swentrytime = customtkinter.CTkEntry(self.tabview.tab(temp))
               self.swentrytime.place(relx = alling_x_for_entries, rely = 0.12)

            # start frequency
               self.labelstart = customtkinter.CTkLabel(self.tabview.tab(temp),text="Vul hier de start frequentie in")
               self.labelstart.place(relx = alling_x_for_buttons, rely = 0.20)

               self.swentrystart = customtkinter.CTkEntry(self.tabview.tab(temp))
               self.swentrystart.place(relx = alling_x_for_entries, rely = 0.20)
            # stop frequency
               self.labelstop = customtkinter.CTkLabel(self.tabview.tab(temp),text="Vul hier de stop frequentie in")
               self.labelstop.place(relx = alling_x_for_buttons, rely = 0.28)

               self.swentrystop = customtkinter.CTkEntry(self.tabview.tab(temp))
               self.swentrystop.place(relx = alling_x_for_entries, rely = 0.28)

               self.checkbutton2 = customtkinter.CTkButton(self.tabview.tab(temp), text = "Check", command = self.get_values_sweep)
               self.checkbutton2.place(relx = alling_x_for_entries, rely = 0.54)     
            else: 
               print("ïk kom in de else ")
               self.labeltime.place_forget()
               self.swentrytime.place_forget()
               
               self.labelstop.place_forget()
               self.swentrystop.place_forget()
               
               self.labelstart.place_forget()
               self.swentrystart.place_forget()
               self.checkbutton2.place_forget()
```

if the switch is pressed the if loop will activate otherwise all the labels,entries and buttons will be hidden from the user. 





