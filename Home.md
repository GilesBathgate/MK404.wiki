![](https://github.com/vintagepc/MK404/raw/master/assets/Logo.png)
# Welcome to the MK404 wiki!

This is a new addition so we'll see what it morphs into... I envision it'll expand as we need to document more technical info in a defined location. Please feel free to request pages or info and we'll do our best to get them put together!

### Supported Printers, Current Status:
Model|Status (Not started, In Progress, Awaiting Merge, or Finished)
-----|------
Prusa MK1 | <ul><li>- [ ] Awaiting Merge</li></ul>
Prusa MK2/MK2S | <ul><li>- [ ] Awaiting Merge</li></ul>
Prusa MK2/MK2S MMU | <ul><li>- [ ] Awaiting Merge</li></ul>
Prusa MK2.5 | <ul><li>- [ ] Awaiting Merge</li></ul>
Prusa MK2.5 MMU2 | <ul><li>- [ ] Not Started</li></ul>
Prusa MK2.5S | <ul><li>- [ ] Awaiting Merge</li></ul>
Prusa MK2.5S MMU2 | <ul><li>- [ ] Not Started</li></ul>
Prusa MK3 | <ul><li>- [x] Finished</li></ul>
Prusa MK3 MMU2 | <ul><li>- [x] Finished</li></ul>
Prusa MK3S | <ul><li>- [x] Finished</li></ul>
Prusa MK3S MMU2 | <ul><li>- [x] Finished</li></ul>

### Command line arguments:
- Current arguments can be viewed with the -h flag, should this README become outdated.

[Argument reference](CommandLine)

### Scripting:
- The simulator supports basic command line scripting. At some point we will probably also support more advanced VCD input options.

[General scripting info](/vintagepc/MK404/blob/master/scripts/Scripting.md)

[Script command reference](Scripting)

### Telemetry:
- The simulator's VCD trace system is categorized so you can enable groups or individual trace items from the command line with the `-t` argument.

[Trace option reference](TraceOptions)
