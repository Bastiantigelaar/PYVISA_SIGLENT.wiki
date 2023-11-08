# TABVIEW
The tabview is based on the [customer tkinter wiki](https://github.com/TomSchimansky/CustomTkinter/wiki/CTkTabview)

first all the tabs are added that are needed: 
```ruby
# create tabview
        self.tabview = customtkinter.CTkTabview(self, width=860) 
        self.tabview.grid(row=0, column=0, padx=(20, 0), pady=(40, 0), sticky="nsew")
        self.tabview.add("SINUS")
        self.tabview.add("BLOK")
        self.tabview.add("RAMP")
        self.tabview.add("PULSE")
        self.tabview.add("NOISE")
        self.tabview.add("AUTOMATED MODE")
```
After the tabs are added the grid needs to be set like preferred, for example i like to have them all close on the top of the tab screen like this:
```ruby
 # set grid level for each tab view    
        self.tabview.tab("SINUS").grid_columnconfigure(0, weight=1) 
        self.tabview.tab("BLOK").grid_columnconfigure(0, weight=1)
        self.tabview.tab("RAMP").grid_columnconfigure(0, weight=1) 
        self.tabview.tab("PULSE").grid_columnconfigure(0, weight=1)
        self.tabview.tab("NOISE").grid_columnconfigure(0, weight=1) 
        self.tabview.tab("AUTOMATED MODE").grid_columnconfigure(0, weight=1)
```
and that is it. You created your own tabview. 

A handy function you can use to locate the tab is, (this was barely named in the customer wiki unfortunately :( ):
```ruby
# create tabview
        name = self.tabview.get()
```
This will get the tab name where it currently on. (in string format)





