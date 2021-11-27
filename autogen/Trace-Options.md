# MK404 Trace

MK404 supports tracing to vcd files which can be viewed in gtkwave.

`-t <string>,  --trace <string>  (accepted multiple times)`

Enables VCD traces for the specified categories or IRQs.
e.g:

`MK404 --trace "PINDA_>pinda.out" ...`

When at least one trace option is set this will create a file in the current
working directory such as `Prusa_MK3S_13_VCD.vcd`

To start capturing to the `.vcd` file the trace has to be toggled on with the
+ key (and - will stop logging)


# Select a printer to view trace options:
- [Trace-Options-Prusa_CW1](Trace-Options-Prusa_CW1)
- [Trace-Options-Prusa_CW1S](Trace-Options-Prusa_CW1S)
- [Trace-Options-Prusa_MK1_mR13](Trace-Options-Prusa_MK1_mR13)
- [Trace-Options-Prusa_MK25S_mR13](Trace-Options-Prusa_MK25S_mR13)
- [Trace-Options-Prusa_MK25_mR13](Trace-Options-Prusa_MK25_mR13)
- [Trace-Options-Prusa_MK2MMU_mR13](Trace-Options-Prusa_MK2MMU_mR13)
- [Trace-Options-Prusa_MK2_mR13](Trace-Options-Prusa_MK2_mR13)
- [Trace-Options-Prusa_MK3](Trace-Options-Prusa_MK3)
- [Trace-Options-Prusa_MK3MMU2](Trace-Options-Prusa_MK3MMU2)
- [Trace-Options-Prusa_MK3S](Trace-Options-Prusa_MK3S)
- [Trace-Options-Prusa_MK3SMMU2](Trace-Options-Prusa_MK3SMMU2)
- [Trace-Options-Prusa_MMU2](Trace-Options-Prusa_MMU2)
