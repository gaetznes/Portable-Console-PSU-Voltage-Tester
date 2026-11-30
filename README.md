# Portable-Console-PSU-Voltage-Tester
Portable tester to verify N64 NGC WII and 5.5x2.1 negative centre pin Unregulated Power Supply Units

Regulated 3.3 & 9v to 12v.

Unregulated 9v to 10v.

# Still in Development

I will be uploading the files as soon as I've finalized a few changes, and finished the BOM.

Additional information below.

<img width="1723" height="892" alt="Portable voltage tester V4" src="https://github.com/user-attachments/assets/f86d3fca-0d73-4fbb-8651-7b3b36e8333a" />
<img width="1723" height="892" alt="Portable voltage tester V4Back" src="https://github.com/user-attachments/assets/b5673b6d-eaf5-4ac0-9824-5dac2a891892" />

# Purpose 

The idea here is you can go into a thrift store or your work bench and test the functionality of certain power supplies. When a multimeter and a steady hand isn't available. Nor do you trust plugging it into a console.

Regulated Power Supplies : N64, GameCube, Wii or 5.5x2.1mm Centre Pin Negative.

Unregulated: Super Nintendo
              
Anything that is 5.5x2.1mm Centre Pin Negative. A few examples: Famicom / AV, SMS, Genesis Model 1.

This is done by two separate circuits A: Monitoring B: Load

A: The Monitoring Circuit Starts with the Charging Circuit and GBA SP Battery. Which travels via the switch (bottom left). Once activiated it supplies power to a battery health monitor and it's LED indicator (future revision need). Two Voltmeters (3.3v and another dedicated for 9-12v), and a TLV3704IN. The TLV3704IN is here to monitor the climbing temperature of the heat sink. For safety it monitors temperature of 20°C thru to 41°C. At 41°C, for safety let it cool down.

B: The load side, which is need more for unregulated power supplies, then for regulated. We start with the power ports, which pass through a reverse polarity protector (In case a centre positive drum is inserted into the 5.5x2.1mm plug). Than a fuse, switches to limit the active resistors by voltage or type of power supply. Then to the switch at the top right corner. This will allow the circuit to be complete, which in turn allow heat to build up in the heat sink. 

# Notes on future revisions. 

(_You will see two momentary switches. Bottom left hand momentary switch for The Monitoring Circuit. Top right hand momentary switch The load Circuit_) These two switches will most likely be changed to Latching Switches due to current requirements.

Also need to consider a alternative to the MCP-111, as it's part of a previous vision with a lower drain capable battery.

 Parts list at the end. 

# Additional information is provided on the silkscreens. Including safety information. 

Warning: Turning on two or more switches can DESTROY unregulated power supplies (PSU). 
Fuse offers limited protection. Match your power supplies voltage to a switich above. 
So Voltmeter can display the closest correct reading. Regulated / Switching power supplies should 
use "Test Load" switch. Momentary Switches: Left/Voltmeter : Right/PSU

WARNING : Install HeatSink 34x40x8mm
-Only Operate as intended Duty Cycle 
5-10 Sec. ON / 65-110 Sec. OFF.

-Continuously Operation of 50-60 Sec. ON, 
it will reach 40°C and risk of burns.
Will contuniue well beyound a 100°C.

Fan of 30×30 mm axial fan at 2.95 CFM
Will allow 10 Sec ON / 20 Sec OFF Duty Cycle.
If you speed run your testing.

Intended results for 9v.
<img width="1686" height="351" alt="Screenshot 2026-11-30 141613" src="https://github.com/user-attachments/assets/ddf1cc1a-feac-4775-9f09-5a1db684e921" />

# Parts List

Connectors: 

N64 Power Port (Salvaged)

SNES (Aliexpress, trimed down)

Wii (Aliexpress

GC (Salvaged)

Momentary Switch 12x12mm low mA siginal

TP4056 +Protection Dual Functions 5V 1A type c 18650 Lithium Battery Charging Board Charger Module
Replace resistor 3, with a 2.0Kohm resistor. This drops the charge to around 580mA

GBA-SP Style Rechargable Lithium Ion Battery.

Si2319 Reverse Polarity Protection

Fuse MF-R090

MCP-111-270 (Still need to determine a bettery match, as im not using a lithium ion battery)

3q 10kohm 0805 Resistor

5q 750 ohm 0805 resistor

3q 0.1µF 1206

PWR220T-20-47R0F or Fan Only

PWR220T-35-11R0F or 14ROF with Fan

PWR220T-35-12R0F or 16ROF with Fan



