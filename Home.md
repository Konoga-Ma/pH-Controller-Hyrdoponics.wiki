The instructions refer to my Reddit post, [Diy pH-Controller](https://www.reddit.com/r/microgrowery/comments/1ckrp0r/diy_phcontroller/).

**Explanation:**

The links lead to the components I have used. I'm aware that there are cheaper alternatives and construction methods, but this was my first Arduino project and the first time I ever built anything electrical. The products have the advantage of being relatively foolproof. The wiring is described in detail, the sensors and motors come with modules that make them plug-and-play. Additionally, there are dedicated libraries and sample codes available. Personally, I wouldn't build the pH-controller the same way again, because it can be done much cheaper and I have found enjoyment in crafting. Nonetheless, the controller is still reasonably priced and especially easy to replicate. I didn't order all the parts from the official site, but rather from where they were cheapest. Generally, I am open to changes and tips.

The purpose of the Arduino, the pumps, and the sensors should be fairly obvious. The IO-Expansion Shield is used to easily connect the individual components directly to the Arduino with 5V (VCC) and ground (GND). It also allows for a separate voltage for the pumps, which require 6V or 12V. The DC-DC Power Module is a voltage regulator with outputs for the regulated and original voltage. For example, I use a 12V 5A power supply (don't worry, the controller doesn't consume that much energy) with which I supply the pumps with 6V and the Arduino with 12V via the power module. 
What wasn't mentioned in my post about the pH-controller is that the measurements are logged every 15 minutes and stored on a memory card. The SD Card Module and the RTC are intended for this. The Arduino sets up a simple web server that can be accessed locally to display current sensor data and download the log. About the display: It's currently only a temporary solution, but I chose it mainly for the buttons. You will need them to pump the pH solutions through the tubes. Buttons 1 and 2 are used to start the pumps to pump the pH solution through the hoses. Buttons 3 and 4 are used to adjust the pH setpoint upwards or downwards.


**Components:**

-	Arduino Uno R4 Wifi (or something similar, the R3 should also be sufficient) 
-	2 peristaltic pumps ([Link](https://wiki.dfrobot.com/Gravity__Digital_Peristaltic_Pump_SKU__DFR0523))
-	IO Expansion Shield ([Link](https://wiki.dfrobot.com/IO_Expansion_Shield_for_Arduino_V7_SKU_DFR0265))
-	DC-DC Power Module ([Link](https://wiki.dfrobot.com/Power_Module__SKU_DFR0205_))
-	pH-Sensor ([Link](https://wiki.dfrobot.com/Gravity__Analog_pH_Sensor_Meter_Kit_V2_SKU_SEN0161-V2))
-	TDS-Sensor ([Link](https://wiki.dfrobot.com/Gravity__Analog_TDS_Sensor___Meter_For_Arduino_SKU__SEN0244))
-	Temperatursensor Ds18b20 with Pull-up resistor ([Link](https://de.aliexpress.com/item/1005006431677780.html?algo_exp_id=fcfa466e-622f-461b-9920-83ef6926726d-8&utparam-url=scene%3Asearch%7Cquery_from%3A))
-	Micro SD Card Reader ([Link](https://de.aliexpress.com/item/1005005981296699.html?algo_exp_id=436c152f-c2d1-4c32-8bb9-9d87e9a0369c-6&utparam-url=scene%3Asearch%7Cquery_from%3A))
-	RTC (Real Time Clock) ([Link](https://wiki.dfrobot.com/Gravity__I2C_SD2405_RTC_Module_SKU__DFR0469))
-	OLED Display (I2C) mit Tasten ([Link](https://de.aliexpress.com/item/1005006322621064.html))
-	Netzteil 12V, 5A

**What you'll need besides the components:**
- Multimeter (just to adjust the voltage regulator)
- Wire 22awg different colors (female-male) (male-male)
- Wire 18awg approx. 60cm
- 2 bottles (acid-resistant)
- Switch box (or another suitable enclosure)
- Computer
- Arduino IDE (Software) or similar

**Wiring corresponding to the code:**
-	TDS-Sensor:            	A1
-	pH-Sensor:      	A2
-	Temperatursensor:     	D2
-	Button 1:     	D3
-	Button 2:     	D4
-	Button 3:     	D6
-	Button 4:     	D7
-	OLED 0.91:            		I2C
-	RTC:                     		I2C
-	Pumpe 1:               		D8
-	Pumpe 2:                 	D9
-	SD-Modul:			CS - D5; SCK - D13; MOSI - D11; MISO - D12
And of course, connect all the VCC and GND cables. The IO-Expansion Shield makes this very easy.

**Instructions:**
1. Attach the IO-Expansion Shield to the Arduino.
2. Set the voltage regulator (DC-DC Power Module) to the desired voltage (for Dfrobot pumps, this is 6V. You will need a multimeter for this).
3. Wire (18awg) the regulated DC output of the Power Module to the Servo Power connection of the IO-Expansion Shield, and the original DC output of the Power Module to the VIN connection of the IO-Expansion Shield. **(Note: The VCC connections for the digital (green) ports will then be supplied with more than 5V. Except for the pumps, all components should be connected to the VCC connections of the analog (blue) ports.)**
4. Connect the sensors and remaining modules as specified (see above).
5. For the code, you need to add a new tab titled arduino_secret.h. Search for arduino_secret.h
6. Upload the pH_Controller_Hydroponics.ino sketch to the Arduino.

Calibration and Setup:
1. The pH sensor must be calibrated. Dfrobot provides a sample code with which the sensor can be easily calibrated ([Link](https://wiki.dfrobot.com/Gravity__Analog_pH_Sensor_Meter_Kit_V2_SKU_SEN0161-V2)). **(Note: Calibration must be performed with the power supply connected. This is the only way to calibrate the sensor at a stable 5V. If you do not do this, you will get incorrect measurements.)**
2. The same applies to the RTC, without presetting your controller does not know the time or day. There is also a sample code for the module from Dfrobot ([Link](https://wiki.dfrobot.com/Gravity__I2C_SD2405_RTC_Module_SKU__DFR0469)). The power supply does not necessarily need to be connected for this.
Enclosure:
You can be creative with the enclosure. I myself plan to design and print one. For the transition and to test the controller, I built one from a switch box (20x30x13). I secured the components with hot glue and used waterproof screw caps for cable or hose entries. The pumps are mounted using broomstick holders XD.