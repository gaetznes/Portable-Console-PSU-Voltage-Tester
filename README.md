# Portable-Console-PSU-Voltage-Tester
Portable tester to verify N64 NGC WII and 5.5x2.1 negative centre pin Unregulated Power Supply Units

Regulated 3.3 & 9v to 12v.

Unregulated 9v to 10v.

# Still in Development

I have yet to test it but as it stand, errors were found. 

Kicad files and Gerber Zip files have been added if you want to make corrections on your own.

Additional information below.


<img width="1723" height="892" alt="Portable voltage tester V4" src="https://github.com/user-attachments/assets/58652af4-2373-4820-ab17-4002b659e5e8" />

<img width="1723" height="892" alt="Portable voltage tester V4Back" src="https://github.com/user-attachments/assets/7826d758-43a3-4551-a362-405009444cc4" />


# Purpose 

The idea here is you can go into a thrift store or your work bench and test the functionality of certain power supplies. When a multimeter and a steady hand isn't available. Nor do you trust plugging it into a console.

Regulated Power Supplies : N64, GameCube, Wii or 5.5x2.1mm Centre Pin Negative.

Unregulated: Super Nintendo
              
Anything that is 5.5x2.1mm Centre Pin Negative. A few examples: Famicom / AV, SMS, Genesis Model 1.

This is done by two separate circuits A: Monitoring B: Load

A: The Monitoring Circuit Starts with the Charging Circuit and GBA SP Battery. Which travels via the switch (bottom left). Once activiated it supplies power to a battery health monitor and it's LED indicator (future revision need). Two Voltmeters (3.3v and another dedicated for 9-12v), and a TLV3704IN. The TLV3704IN is here to monitor the climbing temperature of the heat sink. For safety it monitors temperature of 20°C thru to 41°C. At 41°C, for safety let it cool down.

B: The load side, which is need more for unregulated power supplies, then for regulated. We start with the power ports, which pass through a reverse polarity protector (In case a centre positive drum is inserted into the 5.5x2.1mm plug). Than a fuse, switches to limit the active resistors by voltage or type of power supply. Then to the switch at the top right corner. This will allow the circuit to be complete, which in turn allow heat to build up in the heat sink. 

# Notes on future revisions. 

Currently nothing is planned.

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

# Parts List By Circuit

# Load Circuit Power Input Section

N64 Power Port (Salvaged)

SNES (Aliexpress, trimed down)

Wii (Aliexpress)

GC (Salvaged)

DC Jack socket 5.5 X 2.1 mm DC-005 (Aliexpress)

# Load Circuit Reverse Polarity Protection

Si2319  (Aliexpress)

10K Resistor

# Load Circuit Selection and overcurrent protection

Fuse MF-R090  (Digikey)

3q 500ASSP3M2QE  (Digikey)

# Load Circuit Dummy Load

PWR220T-20-47R0F or Fan Only  (Digikey)

PWR220T-35-11R0F or 14ROF with Fan (Digikey)

PWR220T-35-12R0F or 16ROF with Fan (Digikey)

GB215AH Momentary Switch Low Profile (Digikey)

# Monitoring Circuit Battery to Switch Section

TP4056 +Protection Dual Functions 5V 1A type c 18650 Lithium Battery Charging Board Charger Module
Replace resistor 3, with a 2-3Kohm resistor. This drops the charge to around 400-600mA (Aliexpress)

GBA-SP Style Rechargable Lithium Ion Battery. You will need to build a battery contact and enclosure

GB215AH Momentary Switch Low Profile (Digikey)

# Monitoring Circuit Battery Low Warning Section

MCP-111T-315E/TT (Aliexpress or Digikey)

10Kohm 0805 Resistor (Aliexpress or Digikey)

0.1µF 1206 (Aliexpress or Digikey)

Red LED 1206 Aliexpress

# Monitoring Circuit Voltmeter

Mini Digital Voltmeter 0-30V Ultra-Thin with 0.5-inch OLED Display High Precision Voltage Measurement

# Monitoring Circuit Crude Temperature Indicator

TLV3704IN

2q 0.1µF 1206 (Aliexpress or Digikey)

24Kohm 0805 resistor (Aliexpress or Digikey) 

5.1Kohm 0805 resistor (Aliexpress or Digikey)

2q 5.6Kohm 0805 resistor (Aliexpress or Digikey)

33Kohm 0805 resistor (Aliexpress or Digikey)

4q 750ohm resistor (Aliexpress or Digikey)

4q Red LEDS 1206

10Kohm Resistor (Aliexpress or Digikey)

10Kohm Thermistor (Aliexpress or Digikey)


