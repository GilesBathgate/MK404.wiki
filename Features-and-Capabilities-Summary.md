## This is a list of features and functionality present in MK404:

### Hardware Simulation Features
Name|Description|Status 
----|-----------|------
A4982|MiniRambo Stepper driver| :heavy_check_mark: Works
ADC_Buttons |MMU buttons| :heavy_check_mark: Works
Beeper| Simulated buzzer |:heavy_check_mark: Works - with mute option.
Button| Used as simulated Power Panic | :heavy_check_mark: Works
EEPROM|AVR persistent storage|  :heavy_check_mark: Works
Fan| Simulated fan component |:heavy_check_mark: Works - with tachometer feedback
GCodeSniffer | Used to detect MMU toolchange T-codes | :heavy_check_mark: Works
GLHelper | Used to snapshot visuals for automated tests | :heavy_check_mark: Works
HC595| MMU shift register for LEDS/stepper control pins | :heavy_check_mark: Works
HD44780GL| GL variant of the display module |:heavy_check_mark: Works, with brightness support.
Heater| Simulated heater cartridge | :heavy_check_mark: Works, feeds back temperature to thermistors.
IRSensor| IR-based MKxS sensor | :heavy_check_mark: Works - v0.3 and 0.4 as well as disconnected/shorted states.
LED|Generic indicator for UI | :heavy_check_mark: Works
MMU1| MK2 MMU/E stepper mux | :heavy_check_mark: Works - controls 4 steppers as directed.
MMU2| MMU2 |:heavy_check_mark: Works - complete Atmega32u4 simulated with attached hardware.
PAT9125| MKx filament sensor| :heavy_check_mark::warning: Works - but behaviour could be more detailed.
PINDA| Z-endstop sensor |:heavy_check_mark: Works, with XYZ calibration built in. :warning: No temperature behaviour/offsets, but has thermistor readout.
RotaryEncoder| Input knob | :heavy_check_mark: Works
SDCard| Simulated SD card| :heavy_check_mark: Works
SerialLineMonitor| Used for automated testing and serial I/O | :heavy_check_mark: Works
Thermistor| Assorted temperature inputs | :heavy_check_mark: Works  :warning: Bed/PINDA read higher than expected over 40C due to code in the official firmware (prusa3d#2601)
TMC2130| Einsy RAMBO stepper driver | :heavy_check_mark: Works :warning: Not all registers/features implemented, many are transparent to the simulator.
uart_pty| Serial I/O for external connections (e.g. flashing, pronterface) |:heavy_check_mark: Works
VoltageSrc| Simulated voltage readbacks for power rails | :heavy_check_mark: Works
w25x20cl| SPI flash chip for language storage on Einsy | :heavy_check_mark: Works (`-f` will auto-load language data if found in the .hex)
### General features and status 

- **The simulator can complete a self test!**


![](https://user-images.githubusercontent.com/53943260/80157964-63404880-8595-11ea-9bfe-55668a0d4807.png)

- Fancy graphics, either in full, Bear mod,  or minimal mode:

![](https://github.com/vintagepc/MK404/wiki/images/Advanced_gfx.png)
![](https://github.com/vintagepc/MK404/wiki/images/archive/Bear.png)

- Bootloader works

- SPI flash for language support works, but because PTYs lack DTR it must be done either in two stages, or using the example script to trigger a reset at the right time.
- Flash/eeprom is persisted between reboots.
- Virtual MMU2 support:

![](https://github.com/vintagepc/MK404/wiki/images/MMU2.png)

- The MMU supports multicolour printing:

![](https://user-images.githubusercontent.com/53943260/84335826-c432d880-ab63-11ea-9534-6cc61ae1a745.png)

- There is an extensive [Telemetry Trace](https://github.com/vintagepc/MK404/wiki/Trace-Options) and [Scripting](https://github.com/vintagepc/MK404/wiki/Scripting) system for automating simulations and capturing output to VCD files.

- Full integration with SimAVR's GDB capabilities for [debugging printer firmware](https://github.com/vintagepc/MK404/wiki/Debugging-Printer-Firmware-with-MK404). 

- Actual simulation of extrusion volumes with `--extrusion <type>` and/or `--colour-extrusion` modes. See [Command Line](https://github.com/vintagepc/MK404/wiki/Command-Line) for options.