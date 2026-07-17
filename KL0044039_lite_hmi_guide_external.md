| Sanz Clima Corporation |
|------------------------|
| Maxwell Lite Guide     |
| Use of the HMI         |

<table style="width:77%;">
<colgroup>
<col style="width: 77%" />
</colgroup>
<thead>
<tr>
<th><p>Telematics Team</p>
<p>Date</p></th>
</tr>
</thead>
<tbody>
</tbody>
</table>

# Contenido

[1 Contenido [2](#_Toc233297665)](#_Toc233297665)

[2 Version control [3](#version-control)](#version-control)

[3 Introduction [4](#introduction)](#introduction)

[4 Disclaimer [4](#disclaimer)](#disclaimer)

[5 Description [5](#description)](#description)

[5.1 Keys [5](#keys)](#keys)

[5.2 LEDs [7](#leds)](#leds)

[5.3 Initialization [7](#initialization)](#initialization)

[5.4 Ventilation settings
[8](#ventilation-settings)](#ventilation-settings)

[5.5 Setpoint Temperature settings
[8](#setpoint-temperature-settings)](#setpoint-temperature-settings)

[5.6 Air distribution and air circulation
[9](#air-distribution-and-air-circulation)](#air-distribution-and-air-circulation)

[5.7 Menu navigation [10](#menu-navigation)](#menu-navigation)

# Version control

| Date | Version | Responsible | Changes |
|----|----|----|----|
| 08/09/2025 | 1.0 | Bruno Ortiz Martinez | Document creation |
| 08/10/2025 | 1.1 | Bruno Ortiz Martinez | Changes for AI agent |
| 13/10/2025 | 1.2 | Bruno Ortiz Martinez | Improved some parts, added firmware version related and serial number screen |
| 15/10/2025 | 1.3 | Bruno Ortiz Martinez | Improved some descriptions for defog/reheat as well as for the valve and voltage errors |
| 03/11/2025 | 1.4 | Bruno Ortiz Martinez | Improved some descriptions of the error list |
| 09/04/2026 | 1.5 | Bruno Ortiz Martinez | Added LEDs meaning |
| 25/06/2026 | 1.6 | Bruno Ortiz Martinez | Deleted errors table, not applying to this document |

# Introduction

Maxwell Lite is a panel (HMI) that is part of the Maxwell platform,
which allows the control of Maxwell Core. Maxwell Lite has a menu where
it is possible to adjust parameters, check signal indicators, error
screen and serial number. This manual intends to describe its structure
and operation for the firmware version 1.5 of the Maxwell Lite.

# Disclaimer

The information and parameters described in this document are intended
as general guidelines. Some specifications, configurations, or operating
parameters may vary depending on the final project requirements or
customer-specific conditions. Therefore, the content presented here
should be considered as indicative.

# Description

## Keys

Maxwell Lite has 5 keys, numbered from 1 to 5 in the image below.
Depending on whether a simple button press or a long-press, different
functions will be triggered, according to the table below.

> <img src="./images/image1.png"
> style="width:3.73819in;height:2.35652in" />

<table>
<colgroup>
<col style="width: 9%" />
<col style="width: 29%" />
<col style="width: 20%" />
<col style="width: 21%" />
<col style="width: 20%" />
</colgroup>
<thead>
<tr>
<th style="text-align: center;"><strong>Number</strong></th>
<th style="text-align: center;"><strong>Key</strong></th>
<th style="text-align: center;"><p><strong>Function</strong></p>
<p><strong>single press</strong></p></th>
<th style="text-align: center;"><p><strong>Indication</strong></p>
<p><strong>long press</strong></p></th>
<th style="text-align: center;"><p><strong>Function</strong></p>
<p><strong>long press</strong></p></th>
</tr>
</thead>
<tbody>
<tr>
<td style="text-align: center;">1</td>
<td style="text-align: right;">Down <img src="./images/image2.png"
style="width:0.51969in;height:0.3937in"
alt="Icono El contenido generado por IA puede ser incorrecto." /></td>
<td style="text-align: center;">Decrease Setpoint</td>
<td style="text-align: center;"><img src="./images/image1.png"
style="width:0.50746in;height:0.62986in" /></td>
<td style="text-align: center;"><p>Access to the</p>
<p>Menu</p></td>
</tr>
<tr>
<td style="text-align: center;">2</td>
<td style="text-align: right;">Up <img src="./images/image3.png"
style="width:0.51969in;height:0.3937in"
alt="Icono El contenido generado por IA puede ser incorrecto." /></td>
<td style="text-align: center;">Increase Setpoint</td>
<td style="text-align: center;"><img src="./images/image1.png"
style="width:0.48707in;height:0.60764in" /></td>
<td style="text-align: center;">Change zone (3 characters indicate zone
name in screen – CBN for cabin, PSG for passage)</td>
</tr>
<tr>
<td style="text-align: center;">3</td>
<td style="text-align: right;">Ventilation <img src="./images/image4.png"
style="width:0.46019in;height:0.46959in"
alt="Icono El contenido generado por IA puede ser incorrecto." /></td>
<td style="text-align: center;">Enter Fan Speed Mode Change</td>
<td style="text-align: center;"><img src="./images/image1.png"
style="width:0.7607in;height:0.4685in" /></td>
<td style="text-align: center;">Defog / Reheat</td>
</tr>
<tr>
<td style="text-align: center;">4</td>
<td style="text-align: right;">Air Distribution <img
src="./images/image5.png" style="width:0.46389in;height:0.47222in"
alt="Icono El contenido generado por IA puede ser incorrecto." /></td>
<td style="text-align: center;">Change Air Distribution</td>
<td style="text-align: center;"><img src="./images/image1.png"
style="width:0.76449in;height:0.47244in" /></td>
<td style="text-align: center;">Air circulation</td>
</tr>
<tr>
<td style="text-align: center;">5</td>
<td style="text-align: right;">A/C <img src="./images/image6.png"
style="width:0.46448in;height:0.47244in"
alt="Texto, Icono El contenido generado por IA puede ser incorrecto." /></td>
<td style="text-align: center;">AC Mode</td>
<td style="text-align: center;"><img src="./images/image7.png"
style="width:0.6378in;height:0.3937in"
alt="Texto, Icono El contenido generado por IA puede ser incorrecto." /></td>
<td style="text-align: center;">On/Off</td>
</tr>
</tbody>
</table>

As for the Defog routine, this mode is intended to remove fog or
condensation from the windshield and windows, improving visibility for
the driver.

When activated (long press on <img src="./images/image1.png"
style="width:0.54478in;height:0.33552in" /> button while staying in CBN
zone - indicated as “PSG” on the screen <img src="./images/image8.jpeg"
style="width:0.43284in;height:0.3419in" />), the system performs the
following actions:

- If the **compressor** is turned **ON**, the driver’s cabin’s solenoid
  valve is open, enabling air dehumidification.

- The **condenser fan** switches to **maximum speed**.

- The **evaporator blower** changes to **maximum speed**.

- The **hot water valve** opens completely, allowing the reheating of
  dehumidified air.

- The **air circulation flap** is opened, ensuring fresh air intake.

- Air is directed toward the upper air outlets (defrost vents).

The mode operates for a predefined **timeout period** (defined in the
configuration file) or until the user deactivates it manually. After
this, the system returns automatically to the previous operating state.

In the case of the Reheat routine, this mode is used mainly for the
passenger zones, to reduce humidity without significant changes in
temperature.

When activated (long press on <img src="./images/image1.png"
style="width:0.54478in;height:0.33552in" /> button while staying in PSG
zone - indicated as “PSG” on the screen
<img src="./images/image9.jpeg" style="width:0.5in;height:0.31242in" />):

- Both **cooling** (compressor and condenser fan) and **heating** (hot
  water valve) circuits are enabled simultaneously.

- The **blower** operates at **maximum speed**.

- The **air circulation flap** opens, allowing controlled air exchange
  with the exterior.

- The system mixes cooled and reheated air, lowering humidity while
  maintaining comfort temperature.

As with *Defog*, this mode will automatically stop after the configured
**timeout** or upon manual deactivation by the user.

### Special function - FAN cleaning

There is a special function that makes the condenser fans to spin
counter-clockwise, in order to release dust and other particles that
could accumulate in the fins. This function is enabled by a key
combination of Defog/re-heat key first (long press Blower key for 3
seconds), and then turn off system (long press AC key for 3 seconds).
The system will turn off except for the fans, which will start spinning
in the opposite sense for 30 seconds, and the screen will show the
following message:

<img src="./images/image10.jpeg"
style="width:1.61867in;height:1.61032in" />

## LEDs

<img src="./images/image1.png"
style="width:3.73819in;height:2.35652in" />

| **Number** | **Meaning** |
|:--:|----|
| 1 | Error LED: it turns on when the system detects at least one error. It turns off when the error is solved. |
| 2 | Heating mode: it turns on when the setpoint is configured to heat the zone. It is related to the heating components (hot water valve servo, hot water pump) |
| 3 | Cooling mode: it turns on when the setpoint is configured to cool the zone. It is related to the cooling components (compressor, condenser fans) |

## Initialization

This screen exhibits Sanz Clima logo, product code and the Maxwell Lite
software version; it is displayed when the product is fed, and will be
exhibited for 30 seconds, or until receiving a message from Maxwell Core
for change to another screen. After 30 seconds and still no message
received, the product will display the communication failure screen.

> <img src="./images/image11.png" style="width:1.16832in;height:1.19625in"
> alt="Imagen de la pantalla de un celular con letras El contenido generado por IA puede ser incorrecto." /><img src="./images/image12.png" style="width:3.74016in;height:2.2791in"
> alt="Interfaz de usuario gráfica, Aplicación El contenido generado por IA puede ser incorrecto." />

## Ventilation settings

If the ventilation mode selected is **AUTO**, the display will indicate
<img src="./images/image13.png"
style="width:0.96065in;height:0.23228in" />.

If the ventilation mode selected is **MANUAL**, the display will turn
off <img src="./images/image13.png"
style="width:0.95869in;height:0.23228in" />

in the location shown in the figure below:

![](./images/image130.png) ![](./images/image150.png)

> AUTO mode MANUAL mode

The “**AUTO**” or “**MANUAL**” selection is adjusted on the current
ventilation status.

With the help of the arrow keys, the ventilation status is changed,
switching from AUTO to every configured step of manual steps of
ventilation speed levels.

The ventilation bar color changes according to the status of the A/C
function, as shown in the images below:

![](./images/image151.png) ![](./images/image190.png)

![](./images/image23.png) ![](./images/image27.png)

***Observation:*** The set of speed levels can vary on each project.

## Setpoint Temperature settings

While on the main screen, you can interact with the Up and Down keys.
The temperature will be Celsius or Fahrenheit degrees (0 to 99).

<img src="./images/image1.png" style="width:3.73819in;height:2.35652in"
alt="Interfaz de usuario gráfica, Aplicación El contenido generado por IA puede ser incorrecto." />

## Air distribution and air circulation

The air distribution setup is meant for the driver’s cabin zone. If “No
air position” occurs or an invalid information is received through the
communications network, the passenger symbol will be grayed out and the
air direction will not be indicated.

| **Image** | **Meaning** |
|:--:|:--:|
| <img src="./images/image29.png" style="width:0.3937in;height:0.3937in" /> | AUTO air direction |
| <img src="./images/image30.png" style="width:0.3937in;height:0.3937in" /> | UP air direction |
| <img src="./images/image31.png" style="width:0.3937in;height:0.3937in" /> | CENTER air direction |
| <img src="./images/image32.png" style="width:0.3937in;height:0.3937in" /> | LOW air direction |
| <img src="./images/image33.png" style="width:0.3937in;height:0.3937in" /> | No air direction |

Holding this button down will cycle the Maxwell Lite through the
following air circulation modes: recirculation (the air flap is always
closed), fresh air (the air flap is always open), and automatic (opens
and closes periodically according to a time and duty cycle). The icon
displayed will alternate between an "A"
<img src="./images/image12.png" style="width:0.21111in;height:0.20903in"
alt="Interfaz de usuario gráfica, Aplicación El contenido generado por IA puede ser incorrecto." />,
the active recirculation icon
<img src="./images/image1.png" style="width:0.24104in;height:0.20298in"
alt="Interfaz de usuario gráfica, Aplicación El contenido generado por IA puede ser incorrecto." />,
and the fresh air icon
<img src="./images/image1.png" style="width:0.18552in;height:0.21864in"
alt="Interfaz de usuario gráfica, Aplicación El contenido generado por IA puede ser incorrecto." />.

<img src="./images/image12.png" style="width:3.74016in;height:2.2791in"
alt="Interfaz de usuario gráfica, Aplicación El contenido generado por IA puede ser incorrecto." />

## Menu navigation

To access the menu, long-press the key
<img src="./images/image2.png" style="width:0.30654in;height:0.23228in"
alt="Icono El contenido generado por IA puede ser incorrecto." /> for 3
seconds, while navigating is done by using the keys
<img src="./images/image2.png" style="width:0.30654in;height:0.23228in"
alt="Icono El contenido generado por IA puede ser incorrecto." /> and
<img src="./images/image3.png" style="width:0.30654in;height:0.23228in"
alt="Icono El contenido generado por IA puede ser incorrecto." />, the
selection is done using the AC button
<img src="./images/image34.png" style="width:0.27095in;height:0.27559in"
alt="Texto, Icono El contenido generado por IA puede ser incorrecto." />.
If nothing is selected, the menu has a 15 second timeout to return to
main screen.

Currently, Maxwell Lite has the following options: Parameters, Signal,
GNSS, Errors and Serial Number.

### Parameters

For the parameters, Maxwell Lite allows to set backlight, both for day
and night.

<img src="./images/image35.png" style="width:1.37566in;height:1.375in"
alt="Interfaz de usuario gráfica, Aplicación El contenido generado por IA puede ser incorrecto." />
<img src="./images/image36.png" style="width:1.37566in;height:1.375in"
alt="Interfaz de usuario gráfica, Aplicación El contenido generado por IA puede ser incorrecto." />

<img src="./images/image37.png" style="width:1.37566in;height:1.375in"
alt="Interfaz de usuario gráfica, Aplicación El contenido generado por IA puede ser incorrecto." />
<img src="./images/image38.png" style="width:1.37566in;height:1.375in"
alt="Interfaz de usuario gráfica, Aplicación El contenido generado por IA puede ser incorrecto." />

### Signal and GNSS

For the signal option, it shows the strength of the network signal,
which is the basis for telemetry services. Same case for the GNSS
option, it shows the strength of the signal to calculate geolocation.
Both options range from 0 to 3.

<img src="./images/image39.png" style="width:1.375in;height:1.375in"
alt="Icono El contenido generado por IA puede ser incorrecto." />
<img src="./images/image40.png" style="width:1.375in;height:1.375in"
alt="Imagen que contiene Interfaz de usuario gráfica El contenido generado por IA puede ser incorrecto." />
<img src="./images/image41.png" style="width:1.375in;height:1.375in" />
<img src="./images/image42.png" style="width:1.375in;height:1.375in"
alt="Imagen de la pantalla de un celular con letras El contenido generado por IA puede ser incorrecto." />

<img src="./images/image43.png" style="width:1.37566in;height:1.375in"
alt="Icono El contenido generado por IA puede ser incorrecto." />
<img src="./images/image44.png" style="width:1.37566in;height:1.375in"
alt="Imagen que contiene Interfaz de usuario gráfica El contenido generado por IA puede ser incorrecto." />
<img src="./images/image45.png" style="width:1.37566in;height:1.375in" />
<img src="./images/image46.png" style="width:1.37566in;height:1.375in"
alt="Imagen que contiene Interfaz de usuario gráfica El contenido generado por IA puede ser incorrecto." />

### Errors

When talking about errors, it can be on different contexts: runtime
errors and errors menu.

#### Runtime errors

These errors occur triggered whether by a recognized fault, a
malfunction or in absence of a key component of the control system. In
the moment an error is detected, it will appear a pop-up message, with a
warning triangle, indicating the error code. Also, a special error
message will pop-up when the communication of the Maxwell Core with the
Maxwell Lite is interrupted. The error code table is presented along
with the table of pop-up message types. Also, an LED will turn on when
an error is detected (the one above the AC status LED).

<img src="./images/image47.png" style="width:1.2571in;height:1.2571in"
alt="Imagen de la pantalla de un celular con texto e imagen El contenido generado por IA puede ser incorrecto." />
<img src="./images/image48.png" style="width:1.2875in;height:1.25591in"
alt="Imagen de la pantalla de un celular con texto e imagen El contenido generado por IA puede ser incorrecto." />

By Safe Mode, it is referred to a state where both the compressor and
condenser fans are disabled, since the safety conditions are not given
for a secure operation. Also, for some errors in the table, the output
scenario could be different. For example, if there are more than one
freezing sensor, the system has some contingency to avoid a single
sensor failure and keep operating normally.

#### Errors menu

By entering the menu, it can be accessed to a errors menu, which will
have the following screen format:

<img src="./images/image49.png" style="width:2.53913in;height:2.38043in"
alt="Tabla El contenido generado por IA puede ser incorrecto." />

Where the left column will represent the error ID associated to that
component, and the right column will indicate the component ID defined
in the electrical schematic of the project.

The identification of the component is achieved by reviewing the
electrical schematic of the HVAC solution, where the component ID shown
in the HMI is indicated both in the component within the schema and also
as a legend in the corner of the document. For example, if there is an
issue regarding the external temperature, be it a disconnection, the HMI
error menu will show the “1A” code in the left column as the error ID,
and the “0B” code in the right column, as the component ID.

<img src="./images/image50.png"
style="width:1.27616in;height:1.55208in" /><img src="./images/image51.png"
style="width:4.42961in;height:0.85634in" />

### Serial number

The display will indicate 15 hexadecimal digits, ranging from 0 to 9 and
from A to F, as received from the controller, named Maxwell Core. If no
data is sent with the serial number, the panel will indicate all as
zero.

<img src="./images/image52.png" style="width:1.37566in;height:1.375in"
alt="Interfaz de usuario gráfica, Texto, Aplicación, Chat o mensaje de texto El contenido generado por IA puede ser incorrecto." />
<img src="./images/image53.png" style="width:1.37566in;height:1.375in"
alt="Imagen que contiene exterior, botella, firmar, foto El contenido generado por IA puede ser incorrecto." />
