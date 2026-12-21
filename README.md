# GaN-Totem-Pole-PFC
It is my design of the totem Pole PFC based GaN ,which can convert 220Vac to a 400Vdc  electricity, with the 600kW power and THD < 5%
It can continuously working under 150kHz at least 15min


# 600 W Totem-Pole PFC

I designed the AC–DC front end of a power supply, from the input EMI filter to the DC bus. My work covered the schematics and four-layer PCB layout in Altium Designer, including the gate drivers, sensing circuits and auxiliary supplies.

<img width="2048" height="1220" alt="image" src="https://github.com/user-attachments/assets/1cb86e76-5335-4bc1-ad0d-facd203de35c" />

<img width="1280" height="718" alt="image" src="https://github.com/user-attachments/assets/d496f336-6eca-4296-8e4c-cd1b6a592786" />



*Board layout in Altium Designer.* The AC input connectors P1 and P3 sit on the left. The filter runs along the top edge toward the boost inductor L3. The controller U14 sits below the input section, while the switching devices and DC bus occupy the right side.

## Design targets

| Parameter | Target |
| --- | --- |
| AC input | 220 V RMS, 50 Hz |
| DC bus | 400 V |
| Output power | 600 W |
| Switching frequency | 150 kHz |
| Power factor | > 0.98 |
| Input current THD | < 5% |

These values are design goals. This page documents the circuit design and PCB layout. It does not report bench measurements.

## Circuit walkthrough

Select any schematic to open the full-size image.

### 1. AC input and EMI filter

The line and neutral inputs pass through a two-stage EMI filter with common-mode chokes L1 and L2. The input sheet also shows the fuse, surge protection and inrush limiter RT1 with its bypass relay K1. The filtered lines continue to the power stage as `AC-L` and `AC-N`.

<img width="1825" height="1065" alt="image" src="https://github.com/user-attachments/assets/37ca91c3-8ff0-412f-853c-476c5d7d73de" />


### 2. Power stage and gate drivers

Follow `AC-L` through boost inductor L3 and the Hall current sensor to `SWNODE1`. The neutral line connects to `SWNODE2`. The two switching legs share the DC bus, where C44 provides bulk energy storage. Separate divider networks feed the bus-voltage measurement and overvoltage protection circuits.

<img width="1926" height="1108" alt="image" src="https://github.com/user-attachments/assets/85b4e6c5-8034-468d-b1bd-68a92b3e28ad" />


### 3. Auxiliary power

The auxiliary supply takes a 12 V input. The schematic shows a TPS54202 buck converter for the 5 V rail and a TLV76133 regulator for the 3.3 V rail. Headers J11 and J12 expose the two rails for measurement.

<img width="1899" height="1108" alt="image" src="https://github.com/user-attachments/assets/ecaa0697-399c-4584-bbbe-1043e892c93e" />


### 4. Digital control and sensing

The TI C2000 F280049C interfaces with the gate drivers, relay and analog sensing circuits. The Hall sensor on the power sheet provides a current signal and reference. The control sheet shows how these signals pass through the analog front end before reaching the controller.

<img width="1678" height="1204" alt="image" src="https://github.com/user-attachments/assets/c770121e-177b-47ca-8f3e-820c1e701956" />


## Design reference

I used the PFC stage of Texas Instruments’ [TIDA-010062](https://www.ti.com/tool/TIDA-010062) as a reference for the front-end topology.
