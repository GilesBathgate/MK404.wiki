## Avaliable telemetry streams:
- [By name](#by-name)
- [By category](#by-category)
### By Name:
Name | Categories
-----|-----------
HC595_32<hc595.latch_in| `OutputPin` `Misc`
HC595_32>hc595.out| `Misc`
HC595_<hc595.clock_in| `OutputPin` `Misc`
HC595_<hc595.data_in| `OutputPin` `Misc`
HC595_<hc595.reset_in| `OutputPin` `Misc`
I_8<tmc2130.byte_in| `SPI` `Stepper`
I_8>tmc2130.byte_out| `SPI` `Stepper`
I_<tmc2130.cs_in| `SPI` `Stepper` `OutputPin`
I_<tmc2130.dir_in| `OutputPin` `Stepper`
I_<tmc2130.en_in| `OutputPin` `Stepper`
I_<tmc2130.step_in| `OutputPin` `Stepper`
I_>tmc2130.diag_out| `InputPin` `Stepper`
P_8<tmc2130.byte_in| `SPI` `Stepper`
P_8>tmc2130.byte_out| `SPI` `Stepper`
P_<tmc2130.cs_in| `SPI` `Stepper` `OutputPin`
P_<tmc2130.dir_in| `OutputPin` `Stepper`
P_<tmc2130.en_in| `OutputPin` `Stepper`
P_<tmc2130.step_in| `OutputPin` `Stepper`
P_>tmc2130.diag_out| `InputPin` `Stepper`
S_8<tmc2130.byte_in| `SPI` `Stepper`
S_8>tmc2130.byte_out| `SPI` `Stepper`
S_<tmc2130.cs_in| `SPI` `Stepper` `OutputPin`
S_<tmc2130.dir_in| `OutputPin` `Stepper`
S_<tmc2130.en_in| `OutputPin` `Stepper`
S_<tmc2130.step_in| `OutputPin` `Stepper`
S_>tmc2130.diag_out| `InputPin` `Stepper`
UART1_8<avr.uart1.in| `Serial`
UART1_8>avr.uart1.out| `Serial`
UART1_>avr.uart1.xoff| `Serial`
UART1_>avr.uart1.xon| `Serial`
### By Category
#### InputPin
 - P_>tmc2130.diag_out
 - S_>tmc2130.diag_out
 - I_>tmc2130.diag_out
#### OutputPin
 - HC595_32<hc595.latch_in
 - HC595_<hc595.reset_in
 - HC595_<hc595.clock_in
 - HC595_<hc595.data_in
 - P_<tmc2130.cs_in
 - P_<tmc2130.step_in
 - P_<tmc2130.dir_in
 - P_<tmc2130.en_in
 - S_<tmc2130.cs_in
 - S_<tmc2130.step_in
 - S_<tmc2130.dir_in
 - S_<tmc2130.en_in
 - I_<tmc2130.cs_in
 - I_<tmc2130.step_in
 - I_<tmc2130.dir_in
 - I_<tmc2130.en_in
#### Stepper
 - P_8<tmc2130.byte_in
 - P_8>tmc2130.byte_out
 - P_<tmc2130.cs_in
 - P_<tmc2130.step_in
 - P_<tmc2130.dir_in
 - P_<tmc2130.en_in
 - P_>tmc2130.diag_out
 - S_8<tmc2130.byte_in
 - S_8>tmc2130.byte_out
 - S_<tmc2130.cs_in
 - S_<tmc2130.step_in
 - S_<tmc2130.dir_in
 - S_<tmc2130.en_in
 - S_>tmc2130.diag_out
 - I_8<tmc2130.byte_in
 - I_8>tmc2130.byte_out
 - I_<tmc2130.cs_in
 - I_<tmc2130.step_in
 - I_<tmc2130.dir_in
 - I_<tmc2130.en_in
 - I_>tmc2130.diag_out
#### Serial
 - UART1_8>avr.uart1.out
 - UART1_8<avr.uart1.in
 - UART1_>avr.uart1.xon
 - UART1_>avr.uart1.xoff
#### SPI
 - P_8<tmc2130.byte_in
 - P_8>tmc2130.byte_out
 - P_<tmc2130.cs_in
 - S_8<tmc2130.byte_in
 - S_8>tmc2130.byte_out
 - S_<tmc2130.cs_in
 - I_8<tmc2130.byte_in
 - I_8>tmc2130.byte_out
 - I_<tmc2130.cs_in
#### Misc
 - HC595_32<hc595.latch_in
 - HC595_<hc595.reset_in
 - HC595_<hc595.clock_in
 - HC595_<hc595.data_in
 - HC595_32>hc595.out
