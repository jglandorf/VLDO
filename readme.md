## A Very Low Dropout Regulator Based on G4COL / ND6T

Implemented for use with the [QMX+ HF transceiver](https://qrp-labs.com/qmxp.html).  
PCB designed in KiCAD v9.


References:  
https://www.gqrp.com/limiter.jpg (
via https://groups.io/g/QRPLabs/topic/qmx_battery/111670594)  
http://www.nd6t.com/qrp/VLDO.htm

PCB, top  
<img src="images/VLDO_PCB_overview_top.jpg" alt="photo, top" height="50%" >  

PCB, bottom  
<img src="images/VLDO_PCB_overview_bottom.jpg" alt="photo, bottom" height="50%" >  

Schematic  
<img src="VLDO_schematic.png" alt="VLDO schematic" height="50%" >  

PCB layout  
<img src="VLDO_PCB.png" alt="VLDO PCB" height="50%" >  

LTSpice schematic for static simulation  
<img src="design/VLDO_LTSpice_schematic.png" alt="LTSpice (static) simulation" height="50%" >  

### Output Voltage with a 5V LDO 
The schematic uses a 5V LDO as the reference voltage.  The output voltage is given by: 
```  
Vldo = Vout * (R4 / (R3 + R4))
Vout = Vldo / (R4 / (R3 + R4))
12.5V = 5V / ( 20k / (30k + 20k))
11.8V = 5V / ( 22k / (30k + 22k))
8.85V = 5V / (39k / (30k + 39k))
```  
In practice, depending on the quality of transistors used, you may need to tweak the value of R3 or R4.

### Parts Tested in Prototype  
The PCB has alternate footprints for the active components so that alternative parts may be tested, or that the PCB may be built mostly surface-mount or through-hole.  

| RefDes | Part | Source | Comments           |   
| ------ | ----------- | -------------------- | ------------------------------------ |  
| M1 | IRF4905S | https://www.aliexpress.us/item/3256806571411100.html | (TO-263) Works, but runs hotter than expected; Rds_on likely much higher than spec
| M1 | IRF4905 | https://www.aliexpress.us/item/3256806880410046.html | (TO-220 alternate) Part from this supplier does not work well  
| U3 | ME6203A50M3G  | https://www.aliexpress.us/item/3256806655687105.html | (SOT23-3) Works well  
| Q3/Q4 | MMBT2222A  | https://www.aliexpress.us/item/3256806768261444.html | (SOT23-3) Works well  


### Power In/Out Connectors  
The prototype used Anderson PowerPole [PP15/30/45 housings](https://powerwerx.com/anderson-powerpole-colored-housings) with [PP45 crimp pins](https://powerwerx.com/anderson-261g2-powerpole-contact-pp45) as these were on hand -- not the [special PCB-mount pins](https://powerwerx.com/printed-circuit-board-pcb-contact-25amp).  
The PCB is designed for 14 AWG solid wire. To fit 14 AWG solid wire into a PP45 pin (which is designed for 10 AWG wire), it is folded over at the pin end, then soldered into the PP45 pin.  PP30 pins are deisgned for 12-14 AWG wire and should solder in directly.

14 AWG Wire folded over for PowerPole crimp pin  
<img src="images/PP15_with_14AWG_folded_wire.jpg" alt="14 AWG Wire folded over for PowerPole crimp pin" height="25%" >  

14 AWG Wire soldered into PowerPole crimp pin  
<img src="images/PP15_with_14AWG_wire.jpg" alt="14 AWG Wire soldered into PowerPole crimp pin" height="50%" >  

14 AWG Wire soldered into PCB (be sure to cut excess lead length off)  
<img src="images/PP15_with_14AWG_wire_soldered_to_PCB.jpg" alt="14 AWG Wire soldered into PCB" height="50%" >  

### Thermal Test  
Although the [QMX+](https://qrp-labs.com/qmxp.html) is specified to consume slightly less than 1 amp at 12 volts, the VLDO prototype was tested with a [WEL-3005 30W constant-current load tester](https://www.hackster.io/john-bradnam/30w-constant-current-load-65ecdd) at 2.5A-- powered from a Hammatek [HM305](http://www.hanmatek.cn/en/index.php?s=/Show/index/cid/14/id/12.html).  
When using parts from AliExpress or of unknown pedigree, it is recommended that VLDO operating conditions do not exceed those normally expected for the QMX+; i.e., 1A@2 minutes (TX) / 0.1A@2 minutes (RX).   

Vin=13.24, Vout=12V (nominal)  
Iout=2.5A  
Q3/Q4=MMBT2222A  
U3=ME6203-5.0  
M1=IRF4905S (TO-263), __no heatsink__   

Temperature measured with a Cen-Tech 69465 infrared pyrometer aimed at M1's black marked surface, 
dist= 0.75", or at the bottom of the PCB directly under M1 at a distance of 0.75".  

| Time, seconds | T (deg C), M1 top | T (deg C) PCB bottom |
| ------------- | ----------------- | --------------- |  
| 0 | 22 | 20.6 |  
| 30 | 41.8 | 37.8 |  
| 60 | 52.8 | 47.4 |  
| 90 | 59.1 | 53.4 |  
| 120 | 62.5 | 56.8 |  
| 180 | 62.6 | 58.8 |  
| 240 | 64.4 | --- |  
| 300 | 65.4 | 60.3 |  
| 360 | 66.6 | 62.6 |  

### Rds(on) Measurement  
Rds(on) Measurement  
The IRF4905S's "ON" resistance, Rds(on), was measured with a 
[WEL-3005](https://www.hackster.io/john-bradnam/30w-constant-current-load-65ecdd) load tester 
and a UT161E multimeter.  VLDO input power is from a Hammatek [HM305](http://www.hanmatek.cn/en/index.php?s=/Show/index/cid/14/id/12.html).  For each constant-current test of Id below, current was only turned 
on for 3-4 seconds-- long enough to measure one parameter, but short enough to avoid significantly
heating the device. Power was supplied with a 9Ah LiFePo battery, nominal 12V output.

Device: IRF4905S from [this AliExpress vendor](https://www.aliexpress.us/item/3256806571411100.html).  
Rds(on) = Vds / Id  

| Vin, V |  Id, A | Vds, V | Vout, V | Rds(on)†, Ω |  
|  ---  |  --- |  --- |  ---  |  --- |  
| 13.33‡| 0.00 | 1.13 | 12.16 |  --- |  
| 13.28 | 0.50 | 1.12 | 12.13 | 2.24 |  
| 13.29 | 1.00 | 1.10 | 12.13 | 1.10 |  
| 13.20 | 1.50 | 1.06 | 12.12 | 0.71 |  
| 13.16 | 2.00 | 1.01 | 12.12 | 0.51 |  
| 13.11 | 2.50 | 0.96 | 12.11 | 0.38 |  

†Rds(on) is calculated; other table values are measured.
‡WEL-3005 voltage setpoint

At 2 amps, the LTSpice [simulation](design/vldo_nd6t1.asc) reports an Rds(on) value of ~21.6mΩ.  The OEM's IRF4905S [datasheet](datasheets/MOSFET_P-Channel-irf4905s-datasheet-en_Infineon.pdf) says it should be ~20mΩ @Vgs = -10V, Id = -42A.
<img src="design/VLDO_LTSpice_simulation.png" alt="LTSpice simulation" height="50%" >  

[IRF4905L](https://www.mouser.com/ProductDetail/Infineon-Technologies/IRF4905LPBF?qs=2r01AXMCG3Pj0GyUF3rZ7A%3D%3D), [datasheet](https://www.infineon.com/assets/row/public/documents/24/49/infineon-irf4905s-datasheet-en.pdf), 
 from Mouser (i.e., 'genuine').  No heatsink on PCB or on the IRF4905L.
Rds(on) = Vds / Id  

| Vin, V |  Id, A | Vds, V | Vout, V | Rds(on)†, Ω |  
|  ---  |  --- |  --- |  ---  |  --- |  
|  Vin  |   Id |  Vds |  Vo   |  Rds |  
| 13.33‡| 0.00 | 1.31 | 12.03 |  --- |  
| 13.31 | 0.50 | 1.29 | 12.01 | 2.62 |  
| 13.29 | 1.00 | 1.27 | 12.02 | 1.27 |  
| 13.27 | 1.50 | 1.25 | 12.02 | 0.83 |  
| 13.25 | 2.00 | 1.22 | 12.03 | 0.61 |  
| 13.23 | 2.50 | 1.19 | 12.03 | 0.48 |  

†Rds(on) is calculated; other table values are measured.
‡WEL-3005 voltage setpoint; current limit is 3A

IRF4905L Rds-on test setup  
<img src="images/IRF4905_loadTest_PXL_20260129_212654794.RAW-01.COVER.jpg" alt="IRF4905L Rds-on test setup" height="300" >


[SI2369DS-T1-BE3](https://www.mouser.com/ProductDetail/Vishay-Siliconix/SI2369DS-T1-BE3?qs=CiayqK2gdcIOn%252BvoBWrtBg%3D%3D&srsltid=AfmBOopFaKR8DY3DDuvKnWgyYi7B2HVvSPs1UI_gXruorNeapYC_9SSa), [datasheet](https://www.vishay.com/docs/62865/si2369d.pdf), from Mouser (i.e., 'genuine').  No heatsink on PCB or on the SI2369DS.
Rds(on) = Vds / Id  
Pd, W = Vds * Id 

| Vin, V |  Id, A | Vds, V | Vout, V | Rds(on)†, Ω | °status | Pd, W | 
|  ---  |  --- |  --- |  ---  |  --- |  ---  | --- |  
|  Vin  |   Id |  Vds |  Vo   |  Rds |   °   | Pd, W | 
| 13.33‡| 0.00 | 1.37 | 11.96 |  --- | ---   | ---   | 
| 13.31 | 0.50 | 1.35 | 11.95 | 2.70 | ok    | 0.68  |
| 13.30 | 0.60 | 1.35 | 11.95 | 2.25 | warm  | 0.81  |
| 13.30 | 0.70 | 1.34 | 11.95 | 1.91 | warm  | 0.94  |
| 13.29 | 0.80 | 1.33 | 11.96 | 1.66 | hot   | 1.06  |
| 13.29 | 0.90 | 1.28 | 11.96 | 1.42 | hot!  | 1.12  |
| 13.29 | 1.00 | 1.33 | 11.96 | 1.33 | hot!! | 1.33  |

†Rds(on) is calculated; other table values are measured.
‡WEL-3005 voltage setpoint; current limit is 3A

SI2369DS Rds-on test setup  
<img src="images/SI2369DS_PXL_20260129_215654586.RAW-01.jpg" alt="SI2369DS Rds-on test setup" height="300" >

### Vdo (dropout voltage) Measurement
The IRF4905S's dropout voltage, was measured with a 
[WEL-3005](https://www.hackster.io/john-bradnam/30w-constant-current-load-65ecdd) load tester,
a [UT161E](https://meters.uni-trend.com/product/ut161-series/) multimeter, and a [Hanmatek HM305](http://www.hanmatek.cn/en/index.php?s=/Show/index/cid/14/id/12.html) adjustable power supply.
For each constant-current test of Id, below, current was only turned on for 3-4 seconds-- long enough to measure one parameter, but short enough to avoid significantly
heating the device.  

Dropout Voltage when Vin is close to the nomimal Vout:  
| Vin, V |  Id, A | Vout, V | ΔVout-Vin, V |  
| --- | --- | --- | ---- |  
| 12.10 | 0.00 | 12.11 | 0.01 |  
| 12.10 | 0.50 | 12.05 | -0.05 |  
| 12.10 | 1.00 | 12.00 | -0.10 |  
| 12.10 | 1.50 | 11.95 | -0.15 |  
| 12.10 | 2.00 | 11.90 | -0.20 |  
| 12.10 | 2.50 | 11.84 | -0.26 |  

For a nominal QMX+ TX current of somewhat under 1A, the dropout voltage is ~150mV using the IRF4905S from [this AliExpress vendor](https://www.aliexpress.us/item/3256806571411100.html).  Vdo should be lower using a higher quality part.

(Vout - Vin) Voltage at 1A:
<img src="tests/Vdo_1A.png" alt="Dropout Voltage at 1A" height="50%" >  
Additional data is [here](tests/vldo_tests.ods). 