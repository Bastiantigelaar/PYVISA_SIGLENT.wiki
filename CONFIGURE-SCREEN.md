# CONFIGURE SCREEN
this wiki page will explain how to configure the tab screen of the tabview.

After initializing of the tabview, the follow command are coded:

```ruby 
    self.config_sinus()
    self.config_blok()
    self.config_ramp()
    self.config_noise()
    self.config_pulse()
```
This will display all the labels and entries, so the values of the waveform can be filled in. 

## self.config_sinus
In this function the sinus entries and labels are displayed. The grid levels are placed on a default value, y is increased with 0.08 each time.
the attributes that are used are:
- frequency
- amplitude
- offset
- phase
the sweep switch will toggle sweep mode on or off, see the page for this code.

```ruby 
        def config_sinus(self):
    # CONFIGURATION OF THE SINUS SIGNAL 
     # sweep on or off 
        self.naam = customtkinter.StringVar(value="SINUS")
        self.switch_var1 = customtkinter.StringVar(value="off")
        self.switch1 = customtkinter.CTkSwitch(self.tabview.tab("SINUS"), text="sweep mode", command=self.sweep_on,
                                 variable=self.switch_var1, onvalue="on", offvalue="off")
        self.switch1.place(relx = 0, rely = 0)
     # default values 
        alling_x_for_buttons = 0.1
        alling_x_for_entries = 0.28
     # frequency
        self.labelfrequenctie = customtkinter.CTkLabel(self.tabview.tab("SINUS"),text="Vul hier de Ferquentie in ")
        self.labelfrequenctie.place(relx = alling_x_for_buttons, rely = 0.12)

        self.sentryfrequenctie = customtkinter.CTkEntry(self.tabview.tab("SINUS"))
        self.sentryfrequenctie.place(relx = alling_x_for_entries, rely = 0.12)

     # amplitude 

        self.labelamplitude = customtkinter.CTkLabel(self.tabview.tab("SINUS"),text="Vul hier de amplitude in ")
        self.labelamplitude.place(relx = alling_x_for_buttons, rely = 0.20)

        self.sentryamplitude = customtkinter.CTkEntry(self.tabview.tab("SINUS"))
        self.sentryamplitude.place(relx = alling_x_for_entries, rely = 0.20)
     # offset 
        self.labeloffset = customtkinter.CTkLabel(self.tabview.tab("SINUS"),text="Vul hier de offset in ")
        self.labeloffset.place(relx = alling_x_for_buttons, rely = 0.28)

        self.sentryoffset = customtkinter.CTkEntry(self.tabview.tab("SINUS"))
        self.sentryoffset.place(relx = alling_x_for_entries, rely = 0.28)

     # phase 

        self.labelphase = customtkinter.CTkLabel(self.tabview.tab("SINUS"),text="Vul hier de fase in ")
        self.labelphase.place(relx = alling_x_for_buttons, rely = 0.36)

        self.sentryphase = customtkinter.CTkEntry(self.tabview.tab("SINUS"))
        self.sentryphase.place(relx = alling_x_for_entries, rely = 0.36)
        
     # accept changes 

        self.checkbutton = customtkinter.CTkButton(self.tabview.tab("SINUS"), text = "Check", command = self.get_values_sinus)
        self.checkbutton.place(relx = alling_x_for_entries, rely = 0.54)
```

## self.config_blok
In this function the blok entries and labels are displayed. The grid levels are placed on a default value, y is increased with 0.08 each time.
the attributes that are used are:
- frequency
- high level
- low level
- offset
- phase
- duty cycle
```ruby
    def config_blok(self):
    # CONFIGURATION OF THE BLOK SIGNAL 
     # sweep on or off 
        self.naam = customtkinter.StringVar(value="BLOK")
        self.switch_var2 = customtkinter.StringVar(value="off")
        self.switch2 = customtkinter.CTkSwitch(self.tabview.tab("BLOK"), text="sweep mode", command=self.sweep_on,
                                 variable=self.switch_var2, onvalue="on", offvalue="off")
        self.switch2.place(relx = 0, rely = 0)
     # default values 
        alling_x_for_buttons = 0.1
        alling_x_for_entries = 0.28
     # frequency
        self.labelfrequenctie = customtkinter.CTkLabel(self.tabview.tab("BLOK"),text="Vul hier de Ferquentie in ")
        self.labelfrequenctie.place(relx = alling_x_for_buttons, rely = 0.12)

        self.bentryfrequenctie = customtkinter.CTkEntry(self.tabview.tab("BLOK"))
        self.bentryfrequenctie.place(relx = alling_x_for_entries, rely = 0.12)

     # amplitude 

    #    self.labelamplitude = customtkinter.CTkLabel(self.tabview.tab("BLOK"),text="Vul hier de amplitude in ")
     #   self.labelamplitude.place(relx = alling_x_for_buttons, rely = 0.20)

      #  self.bentryamplitude = customtkinter.CTkEntry(self.tabview.tab("BLOK"))
       # self.bentryamplitude.place(relx = alling_x_for_entries, rely = 0.20)
     # high level
        self.labelhighlevel = customtkinter.CTkLabel(self.tabview.tab("BLOK"),text="Vul hier de high level in ")
        self.labelhighlevel.place(relx = alling_x_for_buttons, rely = 0.20)

        self.bentryhighlevel = customtkinter.CTkEntry(self.tabview.tab("BLOK"))
        self.bentryhighlevel.place(relx = alling_x_for_entries, rely = 0.20)

     # low level
        self.labellowlevel = customtkinter.CTkLabel(self.tabview.tab("BLOK"),text="Vul hier de low level in ")
        self.labellowlevel.place(relx = alling_x_for_buttons, rely = 0.28)

        self.bentrylowlevel = customtkinter.CTkEntry(self.tabview.tab("BLOK"))
        self.bentrylowlevel.place(relx = alling_x_for_entries, rely = 0.28)
     
     # offset 
        self.labeloffset = customtkinter.CTkLabel(self.tabview.tab("BLOK"),text="Vul hier de offset in ")
        self.labeloffset.place(relx = alling_x_for_buttons, rely = 0.36)

        self.bentryoffset = customtkinter.CTkEntry(self.tabview.tab("BLOK"))
        self.bentryoffset.place(relx = alling_x_for_entries, rely = 0.36)

     # phase 

        self.labelphase = customtkinter.CTkLabel(self.tabview.tab("BLOK"),text="Vul hier de fase in ")
        self.labelphase.place(relx = alling_x_for_buttons, rely = 0.44)

        self.bentryphase = customtkinter.CTkEntry(self.tabview.tab("BLOK"))
        self.bentryphase.place(relx = alling_x_for_entries, rely = 0.44)
     # duty cycle

        self.labeldutycycle = customtkinter.CTkLabel(self.tabview.tab("BLOK"),text="Vul hier de duty cycle in")
        self.labeldutycycle.place(relx = alling_x_for_buttons, rely = 0.52)

        self.bentrydutycycle = customtkinter.CTkEntry(self.tabview.tab("BLOK"))
        self.bentrydutycycle.place(relx = alling_x_for_entries, rely = 0.52)
        
     # accept changes 

        self.checkbutton = customtkinter.CTkButton(self.tabview.tab("BLOK"), text = "Check", command = self.get_values_blok)
        self.checkbutton.place(relx = alling_x_for_entries, rely = 0.60) 
```
the sweep switch will toggle sweep mode on or off, see the page for this code.
## self.config_ramp
In this function the ramp entries and labels are displayed. The grid levels are placed on a default value, y is increased with 0.08 each time.
the attributes that are used are:
- frequency
- high level
- low level
- offset
- phase
- symmerty 
```ruby
    def config_ramp(self):
   # CONFIGURATION OF THE RAMP SIGNAL 
     # sweep on or off 
        self.naam = customtkinter.StringVar(value="off")
        self.switch_var3 = customtkinter.StringVar(value="off")
        self.switch3 = customtkinter.CTkSwitch(self.tabview.tab("RAMP"), text="sweep mode", command=self.sweep_on,
                                 variable=self.switch_var3, onvalue="on", offvalue="off")
        self.switch3.place(relx = 0, rely = 0)
     # default values 
        alling_x_for_buttons = 0.1
        alling_x_for_entries = 0.28
     # frequency
        self.labelfrequenctie = customtkinter.CTkLabel(self.tabview.tab("RAMP"),text="Vul hier de Ferquentie in ")
        self.labelfrequenctie.place(relx = alling_x_for_buttons, rely = 0.12)

        self.rentryfrequenctie = customtkinter.CTkEntry(self.tabview.tab("RAMP"))
        self.rentryfrequenctie.place(relx = alling_x_for_entries, rely = 0.12)
     # high level
        self.labelhighlevel = customtkinter.CTkLabel(self.tabview.tab("RAMP"),text="Vul hier de high level in ")
        self.labelhighlevel.place(relx = alling_x_for_buttons, rely = 0.20)

        self.rentryhighlevel = customtkinter.CTkEntry(self.tabview.tab("RAMP"))
        self.rentryhighlevel.place(relx = alling_x_for_entries, rely = 0.20)

     # low level
        self.labellowlevel = customtkinter.CTkLabel(self.tabview.tab("RAMP"),text="Vul hier de low level in ")
        self.labellowlevel.place(relx = alling_x_for_buttons, rely = 0.28)

        self.rentrylowlevel = customtkinter.CTkEntry(self.tabview.tab("RAMP"))
        self.rentrylowlevel.place(relx = alling_x_for_entries, rely = 0.28)
     
     # offset 
        self.labeloffset = customtkinter.CTkLabel(self.tabview.tab("RAMP"),text="Vul hier de offset in ")
        self.labeloffset.place(relx = alling_x_for_buttons, rely = 0.36)

        self.rentryoffset = customtkinter.CTkEntry(self.tabview.tab("RAMP"))
        self.rentryoffset.place(relx = alling_x_for_entries, rely = 0.36)

     # phase 

        self.labelphase = customtkinter.CTkLabel(self.tabview.tab("RAMP"),text="Vul hier de fase in ")
        self.labelphase.place(relx = alling_x_for_buttons, rely = 0.44)

        self.rentryphase = customtkinter.CTkEntry(self.tabview.tab("RAMP"))
        self.rentryphase.place(relx = alling_x_for_entries, rely = 0.44)
     # duty cycle

        self.labelsymmetry = customtkinter.CTkLabel(self.tabview.tab("RAMP"),text="Vul hier de symmerty in")
        self.labelsymmetry.place(relx = alling_x_for_buttons, rely = 0.52)

        self.rentrysymmetry = customtkinter.CTkEntry(self.tabview.tab("RAMP"))
        self.rentrysymmetry.place(relx = alling_x_for_entries, rely = 0.52)
        
     # accept changes 

        self.checkbutton = customtkinter.CTkButton(self.tabview.tab("RAMP"), text = "Check", command = self.get_values_ramp)
        self.checkbutton.place(relx = alling_x_for_entries, rely = 0.60)
```

the sweep switch will toggle sweep mode on or off, see the page for this code.
## self.config_noise
In this function the blok entries and labels are displayed. The grid levels are placed on a default value, y is increased with 0.08 each time.
the attributes that are used are:
- SDEV
- mean 
```ruby
  def config_noise(self):
   # CONFIGURATION OF THE NOISE SIGNAL 
     # default values 
        alling_x_for_buttons = 0.1
        alling_x_for_entries = 0.28
     # standaard deviation 
        self.labelsd = customtkinter.CTkLabel(self.tabview.tab("NOISE"),text="Vul hier de STdev in ")
        self.labelsd.place(relx = alling_x_for_buttons, rely = 0.12)

        self.nentrysd = customtkinter.CTkEntry(self.tabview.tab("NOISE"))
        self.nentrysd .place(relx = alling_x_for_entries, rely = 0.12)
     # mean 
        self.labelmean = customtkinter.CTkLabel(self.tabview.tab("NOISE"),text="Vul hier de mean in ")
        self.labelmean.place(relx = alling_x_for_buttons, rely = 0.20)

        self.nentrymean  = customtkinter.CTkEntry(self.tabview.tab("NOISE"))
        self.nentrymean.place(relx = alling_x_for_entries, rely = 0.20)
     # check box 
        self.checkbutton = customtkinter.CTkButton(self.tabview.tab("NOISE"), text = "Check", command = self.get_values_noise)
        self.checkbutton.place(relx = alling_x_for_entries, rely = 0.28) 
```
## self.config_pulse
In this function the pulse entries and labels are displayed. The grid levels are placed on a default value, y is increased with 0.08 each time.
the attributes that are used are:

- frequency
- high level
- low level
- offset
- phase
- dutycycle
- pulse width
- pulse fall

```ruby 
   def config_pulse(self):
      # CONFIGURATION OF THE PULSE SIGNAL 
     # default values 
        alling_x_for_buttons = 0.1
        alling_x_for_entries = 0.28
     # frequency
        self.labelfrequenctie = customtkinter.CTkLabel(self.tabview.tab("PULSE"),text="Vul hier de Ferquentie in ")
        self.labelfrequenctie.place(relx = alling_x_for_buttons, rely = 0.12)

        self.pentryfrequenctie = customtkinter.CTkEntry(self.tabview.tab("PULSE"))
        self.pentryfrequenctie.place(relx = alling_x_for_entries, rely = 0.12)

     # amplitude 

    #    self.labelamplitude = customtkinter.CTkLabel(self.tabview.tab("BLOK"),text="Vul hier de amplitude in ")
     #   self.labelamplitude.place(relx = alling_x_for_buttons, rely = 0.20)

      #  self.bentryamplitude = customtkinter.CTkEntry(self.tabview.tab("BLOK"))
       # self.bentryamplitude.place(relx = alling_x_for_entries, rely = 0.20)
     # high level
        self.labelhighlevel = customtkinter.CTkLabel(self.tabview.tab("PULSE"),text="Vul hier de high level in ")
        self.labelhighlevel.place(relx = alling_x_for_buttons, rely = 0.20)

        self.pentryhighlevel = customtkinter.CTkEntry(self.tabview.tab("PULSE"))
        self.pentryhighlevel.place(relx = alling_x_for_entries, rely = 0.20)

     # low level
        self.labellowlevel = customtkinter.CTkLabel(self.tabview.tab("PULSE"),text="Vul hier de low level in ")
        self.labellowlevel.place(relx = alling_x_for_buttons, rely = 0.28)

        self.pentrylowlevel = customtkinter.CTkEntry(self.tabview.tab("PULSE"))
        self.pentrylowlevel.place(relx = alling_x_for_entries, rely = 0.28)
     
     # offset 
        self.labeloffset = customtkinter.CTkLabel(self.tabview.tab("PULSE"),text="Vul hier de offset in ")
        self.labeloffset.place(relx = alling_x_for_buttons, rely = 0.36)

        self.pentryoffset = customtkinter.CTkEntry(self.tabview.tab("PULSE"))
        self.pentryoffset.place(relx = alling_x_for_entries, rely = 0.36)
     # duty cycle

        self.labeldutycycle = customtkinter.CTkLabel(self.tabview.tab("PULSE"),text="Vul hier de duty cycle in ")
        self.labeldutycycle.place(relx = alling_x_for_buttons, rely = 0.44)

        self.pentrydutycycle = customtkinter.CTkEntry(self.tabview.tab("PULSE"))
        self.pentrydutycycle.place(relx = alling_x_for_entries, rely = 0.44)
     
     # pulse width
        self.labelwidth = customtkinter.CTkLabel(self.tabview.tab("PULSE"),text="Vul hier de pulsewidth in ")
        self.labelwidth.place(relx = alling_x_for_buttons, rely = 0.52)

        self.pentrywidth = customtkinter.CTkEntry(self.tabview.tab("PULSE"))
        self.pentrywidth.place(relx = alling_x_for_entries, rely = 0.52)  
     # pulse fall 
        self.labelfall = customtkinter.CTkLabel(self.tabview.tab("PULSE"),text="Vul hier de fall time in")
        self.labelfall.place(relx = alling_x_for_buttons, rely = 0.60)

        self.pentryfall = customtkinter.CTkEntry(self.tabview.tab("PULSE"))
        self.pentryfall.place(relx = alling_x_for_entries, rely = 0.60)

        
     # accept changes 

        self.checkbutton = customtkinter.CTkButton(self.tabview.tab("PULSE"), text = "Check", command = self.get_values_pulse)
        self.checkbutton.place(relx = alling_x_for_entries, rely = 0.68)

```

