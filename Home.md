![](https://github.com/vintagepc/MK404/raw/master/assets/Logo.png)
# Welcome to the MK404 wiki!

This is a new addition so we'll see what it morphs into... I envision it'll expand as we need to document more technical info in a defined location. Please feel free to request pages or info and we'll do our best to get them put together!

### Supported Printers, Current Status:
Model|Status (Not started, In Progress, Awaiting Merge, or Finished)
-----|------
Prusa CW1 |  :heavy_check_mark:  Passes self-test :grey_exclamation:  No 3D visuals.
Prusa CW1S |  :heavy_check_mark:  Passes self-test :grey_exclamation:  No 3D visuals.
Prusa MK1 |  :heavy_check_mark:  Finished :grey_exclamation:  No 3D visuals.
Prusa MK2/MK2S |  :heavy_check_mark:  Finished 
Prusa MK2/MK2S MMU |  :heavy_check_mark:  Finished
Prusa MK2.5 |  :heavy_check_mark:  Finished
Prusa MK2.5 MMU2 |  :x: Not Started
Prusa MK2.5S |  :heavy_check_mark:  Finished
Prusa MK2.5S MMU2 |  :x: Not Started
Prusa MK3 |  :heavy_check_mark:  Finished
Prusa MK3 MMU2 |  :heavy_check_mark:  Finished
Prusa MK3S |  :heavy_check_mark:  Finished
Prusa MK3S MMU2 |  :heavy_check_mark:  Finished

### Command line arguments:
- Current arguments can be viewed with the -h flag, should this README become outdated.
- See the [Command line configurator](https://vintagepc.github.io/MK404/MK404Exec.html) for a new tool!

[Argument reference](/vintagepc/MK404/wiki/Command-Line)

### Scripting:
- The simulator supports basic command line scripting. At some point we will probably also support more advanced VCD input options.

[General scripting info](/vintagepc/MK404/blob/master/scripts/Scripting.md)

[Script command reference](/vintagepc/MK404/wiki/Scripting)

### Telemetry:
- The simulator's VCD trace system is categorized so you can enable groups or individual trace items from the command line with the `-t` argument.

[Trace option reference](/vintagepc/MK404/wiki/Trace-Options)
