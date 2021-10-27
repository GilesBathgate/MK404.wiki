## Avaliable telemetry streams:
- [By name](#by-name)
- [By category](#by-category)
### By Name:
Name | Categories
-----|-----------
74HCT4052_<mux.a| `Mux`
74HCT4052_<mux.b| `Mux`
74HCT4052_<mux.out_0| `Mux`
74HCT4052_<mux.out_1| `Mux`
74HCT4052_<mux.out_2| `Mux`
74HCT4052_<mux.out_3| `Mux`
74HCT4052_>adc.out| `ADC` `Mux`
Beeper_<digital.in| `OutputPin` `Misc`
Encoder_>encoder.a| `InputPin` `Display`
Encoder_>encoder.b| `InputPin` `Display`
Encoder_>encoder.button| `InputPin` `Display`
Fan1_<Fan.digital_in| `Fan` `OutputPin`
Fan1_<Fan.pwm_in| `PWM` `Fan`
Fan1_>Fan.speed_out| `Fan` `Misc`
Fan1_>Fan.tach_out| `Fan` `InputPin`
Fan2_<Fan.digital_in| `Fan` `OutputPin`
Fan2_<Fan.pwm_in| `PWM` `Fan`
Fan2_>Fan.speed_out| `Fan` `Misc`
Fan2_>Fan.tach_out| `Fan` `InputPin`
Fan_<Fan.digital_in| `Fan` `OutputPin`
Fan_<Fan.pwm_in| `PWM` `Fan`
Fan_>Fan.speed_out| `Fan` `Misc`
Fan_>Fan.tach_out| `Fan` `InputPin`
Heater_H_<heater.digital_in| `Heater`
Heater_H_<heater.pwm_in| `Heater` `PWM`
Heater_H_>heater.on| `Heater` `Misc`
Heater_H_>heater.temp_out| `Heater`
Heater_U_<heater.digital_in| `Heater`
Heater_U_<heater.pwm_in| `Heater` `PWM`
Heater_U_>heater.on| `Heater` `Misc`
Heater_U_>heater.temp_out| `Heater`
LCD_8<hd44780.BRIGHTNESS_PWM_IN| `Display` `PWM`
LCD_8>hd44780.DATA_IN| `Display`
LCD_<hd44780.E| `Display` `OutputPin`
LCD_<hd44780.RS| `Display` `OutputPin`
LCD_<hd44780.RW| `Display` `OutputPin`
LCD_=hd44780.BRIGHTNESS_IN| `Display` `OutputPin`
LCD_=hd44780.D4| `Display`
LCD_=hd44780.D5| `Display`
LCD_=hd44780.D6| `Display`
LCD_=hd44780.D7| `Display`
Lid_Lid| `InputPin` `Misc`
MCP23S17_8<mcp23s17.byte_in| `SPI` `Mux`
MCP23S17_8>mcp23s17.byte_out| `SPI` `Mux`
MCP23S17_<mcp23s17.cs_in| `SPI` `Mux` `OutputPin`
Tank_Tank| `InputPin` `Misc`
Thermistor1_>adc.out| `ADC` `Thermistor`
Thermistor1_>temp.out| `Thermistor` `Misc`
Thermistor_>adc.out| `ADC` `Thermistor`
Thermistor_>temp.out| `Thermistor` `Misc`
W_8<tmc2130.byte_in| `SPI` `Stepper`
W_8>tmc2130.byte_out| `SPI` `Stepper`
W_<tmc2130.cs_in| `SPI` `Stepper` `OutputPin`
W_<tmc2130.dir_in| `OutputPin` `Stepper`
W_<tmc2130.en_in| `OutputPin` `Stepper`
W_<tmc2130.step_in| `OutputPin` `Stepper`
W_>tmc2130.diag_out| `InputPin` `Stepper`
### By Category
#### Display
 - LCD_<hd44780.E
 - LCD_<hd44780.RS
 - LCD_<hd44780.RW
 - LCD_=hd44780.D4
 - LCD_=hd44780.D5
 - LCD_=hd44780.D6
 - LCD_=hd44780.D7
 - LCD_8>hd44780.DATA_IN
 - LCD_=hd44780.BRIGHTNESS_IN
 - LCD_8<hd44780.BRIGHTNESS_PWM_IN
 - Encoder_>encoder.button
 - Encoder_>encoder.a
 - Encoder_>encoder.b
#### Fan
 - Fan_<Fan.pwm_in
 - Fan_<Fan.digital_in
 - Fan_>Fan.tach_out
 - Fan_>Fan.speed_out
 - Fan1_<Fan.pwm_in
 - Fan1_<Fan.digital_in
 - Fan1_>Fan.tach_out
 - Fan1_>Fan.speed_out
 - Fan2_<Fan.pwm_in
 - Fan2_<Fan.digital_in
 - Fan2_>Fan.tach_out
 - Fan2_>Fan.speed_out
#### Heater
 - Heater_H_<heater.pwm_in
 - Heater_H_<heater.digital_in
 - Heater_H_>heater.on
 - Heater_H_>heater.temp_out
 - Heater_U_<heater.pwm_in
 - Heater_U_<heater.digital_in
 - Heater_U_>heater.on
 - Heater_U_>heater.temp_out
#### InputPin
 - Encoder_>encoder.button
 - Encoder_>encoder.a
 - Encoder_>encoder.b
 - W_>tmc2130.diag_out
 - Lid_Lid
 - Tank_Tank
 - Fan_>Fan.tach_out
 - Fan1_>Fan.tach_out
 - Fan2_>Fan.tach_out
#### OutputPin
 - LCD_<hd44780.E
 - LCD_<hd44780.RS
 - LCD_<hd44780.RW
 - LCD_=hd44780.BRIGHTNESS_IN
 - MCP23S17_<mcp23s17.cs_in
 - Beeper_<digital.in
 - W_<tmc2130.cs_in
 - W_<tmc2130.step_in
 - W_<tmc2130.dir_in
 - W_<tmc2130.en_in
 - Fan_<Fan.digital_in
 - Fan1_<Fan.digital_in
 - Fan2_<Fan.digital_in
#### Stepper
 - W_8<tmc2130.byte_in
 - W_8>tmc2130.byte_out
 - W_<tmc2130.cs_in
 - W_<tmc2130.step_in
 - W_<tmc2130.dir_in
 - W_<tmc2130.en_in
 - W_>tmc2130.diag_out
#### Thermistor
 - Thermistor_>adc.out
 - Thermistor_>temp.out
 - Thermistor1_>adc.out
 - Thermistor1_>temp.out
#### SPI
 - MCP23S17_8<mcp23s17.byte_in
 - MCP23S17_8>mcp23s17.byte_out
 - MCP23S17_<mcp23s17.cs_in
 - W_8<tmc2130.byte_in
 - W_8>tmc2130.byte_out
 - W_<tmc2130.cs_in
#### ADC
 - 74HCT4052_>adc.out
 - Thermistor_>adc.out
 - Thermistor1_>adc.out
#### PWM
 - LCD_8<hd44780.BRIGHTNESS_PWM_IN
 - Fan_<Fan.pwm_in
 - Fan1_<Fan.pwm_in
 - Fan2_<Fan.pwm_in
 - Heater_H_<heater.pwm_in
 - Heater_U_<heater.pwm_in
#### Misc
 - Beeper_<digital.in
 - Lid_Lid
 - Tank_Tank
 - Fan_>Fan.speed_out
 - Fan1_>Fan.speed_out
 - Fan2_>Fan.speed_out
 - Heater_H_>heater.on
 - Heater_U_>heater.on
 - Thermistor_>temp.out
 - Thermistor1_>temp.out
#### Mux
 - MCP23S17_8<mcp23s17.byte_in
 - MCP23S17_8>mcp23s17.byte_out
 - MCP23S17_<mcp23s17.cs_in
 - 74HCT4052_>adc.out
 - 74HCT4052_<mux.a
 - 74HCT4052_<mux.b
 - 74HCT4052_<mux.out_0
 - 74HCT4052_<mux.out_1
 - 74HCT4052_<mux.out_2
 - 74HCT4052_<mux.out_3
