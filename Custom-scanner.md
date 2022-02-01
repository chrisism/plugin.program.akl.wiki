## Before you start
Here we go through how to create a custom scanner plugin for AKL. We assume you already know all the basics about how to code with python, how to create kodi addons and how to work with git. On this page we only go in to the specifics about the needed code, so if not prepared, start [here](https://github.com/chrisism/plugin.program.akl/wiki/Extend-AKL#create-your-own-plugin-addon-for-akl).

## Code examples
A good example is the default plugin for AKL. Get the code [here](https://github.com/chrisism/script.akl.defaults). We will refer to this codebase.

## The scanner base class: ScannerStrategyABC
Just as with the [launcher](https://github.com/chrisism/plugin.program.akl/wiki/Custom-Launcher) you can use a base class to extend your own custom scanner from. Next to the bare minimum version you can extend from as *ScannerStrategyABC* there is also the *RomScannerStrategy* class which itself extends *ScannerStrategyABC* but already covers the basics of scanning file systems for certain files. So if you are building a file based scanner you might want to extend from that class instead.  
In the following paragraphs we cover the methods which needs to be implemented in your child class.

### Constructor / Initialization 
When you create a new instance of the Scanner class you will need to pass through several parameters. Most of them are already provided through the addon call from kodi, from AKL as mentioned [here](https://github.com/chrisism/plugin.program.akl/wiki/Custom-AKL-plugin#defaultpy). The only parameter you need to provide yourself is the *progress_dialog* argument. Luckily you can simply create one with `progress_dialog = kodi.ProgressDialog()` and pass it through to the constructor.

```python
def __init__(self, 
  scanner_id: str,        # unique id for this instance provided by AKL (empty if new)
  romcollection_id: str,  # unique id of the collection to be scanned
  webservice_host:str,    # host url/ip of the AKL webserve. Will be passed through from AKL when the addon is called
  webservice_port:int,    # host port of the AKL webserve. Will be passed through from AKL when the addon is called
  progress_dialog: kodi.ProgressDialog):  # a progress dialog 
```
### General information
These methods will probably be deprecated soon enough and will get the data from the settings file etc.  
**get_name()** : A simple method to give back the 'friendly' name of this addon.  
**get_scanner_addon_id()** : This will return the addon id.  

### Configuration
These methods are involved in configuring the addon or plugin for a specific ROM collection. The resulting configuration will be stored in the AKL database for that case and re-used when that specific case is called again.  

**def configure(self) -> bool**  
This method is called when the plugin needs to configure a scanner instance for a specific ROM collection case. It needs to provide the user with options or steps to fill in all the needed settings to make the plugin work for the specific case.