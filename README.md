<div align="center">

# Custom IR Remote

**A custom-built infrared remote for my custom desk fan project.**

An IR Remote containing 7 buttons, with a custom PCB.

---

</div>

---

<details open>
<summary><h2>Table of Contents</h2></summary>

> The links below will not work unless that dropdown has been opened

- [Overview](#overview)
  - [Description](#description)
  - [Why I'm Making This](#why-im-making-this)
- [Images/Screenshots](#imagesscreenshots)
  - [Schematic](#schematic)
  - [PCB](#pcb)
  - [CAD](#cad-case)
- [BOM (Bill of Materials)](#bom)
  - [Main PCB Components](#main-pcb-components)
  - [Remote Components Cost](#estimated-remote-components-cost)
  - [Other tools/parts](#other-toolsparts)
- [About the Parts Selected](#about-parts-selected)
- [Schematic Details](#schematic-details)
- [Downloading Instructions](#downloading-instructions)
- [3D Printing Details](#details-for-3d-printing)
- [Additional Information](#additional-info)
- [Assembly](#assembly)
  - [Prepare the PCB](#1-prepare-the-pcb)
  - [Install the PCB](#2-install-the-pcb)
  - [Install the Battery Compartment](#3-install-the-battery-compartment)
  - [Install the Heat-Set Inserts](#4-install-the-heat-set-inserts)
  - [Close the Case](#5-close-the-case)
- [Flashing the Firmware](#flashing-the-firmware)
  - [Required Tools](#required-tools)
  - [Install the Arduino IDE](#1-install-the-arduino-ide)
  - [Install megaTinyCore](#2-install-megatinycore)
  - [Connect the UPDI Programmer](#3-connect-the-updi-programmer)
  - [Configure the Arduino IDE](#4-configure-the-arduino-ide)
  - [Upload the Firmware](#5-upload-the-firmware)
  - [Test the Remote](#6-test-the-remote)
- [Credits](#credits)

</details>

---

<details open>
<summary><h2>Overview</h2></summary>

This is an overview of the whole project.

### Description

This is an IR remote designed specifically for a custom desk fan(currently in making).

The CAD files can be found here: [Onshape Link](https://cad.onshape.com/documents/b58003edcc261ab7ae8f67d9/w/804b285eff3510f2b31cd16c/e/22d5694021ff0b2514c67bd8?renderMode=0&uiState=6b076ec4ece0ab9f6f34b7ba)

### How it will work
 - The power button will be used to make the fan start or stop spinning.
 - The speed up/down buttons will be used to increase/decrease the speed of the fan.
 - The presets will be used to easily set the fan speed to a certain value. Ex: 25%, 50%, 75%, 100%
 - The power button does **not** completely power off the fan. It only stops the spinning. There will be a switch on the fan itself to completely switch of everything.
 - The IR remote has a switch at the top which can be used to switch it off.
 - Powered by 2 AAA batteries, which should last a very long time.

### Main Components

<details open>
<summary><strong>7 Buttons</strong></summary>

| Button | Purpose |
|:---|:---|
| **🔘 Power Button 🔘** | Used to power the fan on and off |
| **▲ Speed Up Button ▲** | Used to speed up the fan |
| **▼ Speed Down button ▼** | Used to lower the speed of the fan |
| **1️⃣ Preset 1 1️⃣** | The first fan speed preset |
| **2️⃣ Preset 2 2️⃣** | The second fan speed preset |
| **3️⃣ Preset 3 3️⃣** | The third fan speed preset |
| **4️⃣ Preset 4 4️⃣** | The fourth fan speed preset |

All buttons connect to the PCB using soldered wires.

</details>

<details open>
<summary><strong>Custom PCB</strong></summary>

- To make the remote more compact
- To make everything much neater, and lessen the need for physical wires.
- This is what all the components connect to.

</details>

<details open>
<summary><strong>Battery Holder</strong></summary>

- Holds the two AAA batteries
- Connects to the PCB using two wires connected to a 01x02 connector.

</details>

<details open>
<summary><strong>IR LED</strong></summary>

- Emits light in the IR spectrum that the IR Receiver on the fan can detect.
- Connects to the PCB using two wires connected to a 01x02 connector.

</details>

<details open>
<summary><strong>Microcontroller</strong></summary>

- The main brains of the remote
- Soldered onto the PCB

</details>

<details open>
<summary><strong>Power Switch</strong></summary>

- Used to switch the IR Remote on/off.
- Connected to the PCB using two wires.

</details>

<details open>
<summary><strong>USB-to-UPDI programmer</strong></summary>

- 'Talks' to the microcontroller
- Connected to the 01x03 connector on the PCB

</details>

<details open>
<summary><strong>N52 Magnets</strong></summary>

- Four on each corner of the back of the remote
- Used to magnetically attach the remote to the desk fan

</details>

<details open>
<summary><strong>Heat-Set Inserts</strong></summary>

- Will be melted into the top corners of the case
- Allows screws to be used to hold the lid down

</details>

<details open>
<summary><strong>Buttons</strong></summary>

- 7 buttons
- Each has a different function
- All of them will be connected to the PCB

</details>

### Why I'm Making This

I'm making this IR Remote because I wanted a way to wirelessly control my custom desk fan(which is still in the designing phase).

Instead of just using an app, I wanted to make my own way to control it. I wanted to make something that could work on it's own, not needing a phone or another device.

Even though I could just use a generic IR Remote that I can buy online, this project was also a learning challenge for me, and I personally think it's much better and more fun to make my own.

</details>

---

<details open>
<summary><h2>Images/Screenshots</h2></summary>

This is where I'm going to be adding all the images and screenshots.

### Schematic

<details>
<summary><strong>Click here to hide/show all schematic images</strong></summary>

#### Microcontroller Portion

![Microcontroller Portion](https://github.com/user-attachments/assets/83b8b4a8-8f16-4974-ac36-db7c4563ab2c)

---

#### Main LED Portion
![IR LED Portion](https://github.com/user-attachments/assets/e9089d64-6ebe-4e98-b873-b8c661b8aef6)

---

#### Power Switch Portion

![Power Switch Portion](https://github.com/user-attachments/assets/a9683ecd-7099-482b-ae4b-087781415219)

---

#### Buttons Portion

![Buttons Portion](https://github.com/user-attachments/assets/91e2e072-a190-40a5-8990-25fbfa01a6da)

---

#### Battery Connector Portion

![Battery Connector Portion](https://github.com/user-attachments/assets/40ec2d44-01db-4ba4-ab01-8d3e2de6c082)

---

#### Programming Connector Portion

![Programming Connector Portion](https://github.com/user-attachments/assets/e92d2575-e264-4748-9eb5-a200af25f2b1)

---

#### Complete Schematic

![Complete Schematic Screenshot](https://github.com/user-attachments/assets/b093bac4-4b5d-41d1-b8a2-2d518f6f8c62)

---

</details>

### PCB

<details>
<summary><strong>Click here to hide/show all PCB images</strong></summary>

#### PCB (Showing Filled Zones)
<img width="914" height="640" alt="Screenshot 2026-11-10 at 9 33 42 PM" src="https://github.com/user-attachments/assets/37df905b-5dd9-4ed2-842f-b31577b8bbd8" />

---

#### PCB (Not Showing Filled Zones)
<img width="914" height="640" alt="Screenshot 2026-11-10 at 9 34 16 PM" src="https://github.com/user-attachments/assets/fca2ff1c-7865-4406-9393-fd768775e069" />

---

#### PCB with 3D Models
<img width="648" height="466" alt="Screenshot 2026-11-25 at 3 20 11 PM" src="https://github.com/user-attachments/assets/5a480461-48b7-4661-b413-248c3c09e870" />
<img width="826" height="466" alt="Screenshot 2026-11-25 at 3 20 39 PM" src="https://github.com/user-attachments/assets/154ca3fb-3034-4a7f-a96b-4b183be15b88" />
<img width="826" height="466" alt="Screenshot 2026-11-25 at 3 20 57 PM" src="https://github.com/user-attachments/assets/bd4cee41-80ee-45fc-a9a9-79b7fcd34038" />


</details>

### CAD (Case)

<details>
<summary><strong>Click here to hide/show all CAD images</strong></summary>

#### PCB Holder Portion
<img width="841" height="600" alt="Screenshot 2026-11-14 at 9 02 55 PM" src="https://github.com/user-attachments/assets/fbde84e7-5a7f-4a89-afde-d9c641a2498b" />

---

#### Battery Case Bottom Portion (Without Battery Holder Component)
<img width="663" height="512" alt="Screenshot 2026-11-14 at 9 03 45 PM" src="https://github.com/user-attachments/assets/5f71ab6a-5b3c-478e-a024-b4da512777cf" />

---

#### Battery Case Bottom Portion (With Battery Holder Component)
<img width="630" height="558" alt="Screenshot 2026-11-14 at 9 04 41 PM" src="https://github.com/user-attachments/assets/90529d5c-0690-4505-8f51-d96701425a17" />

---

#### Battery Case Top-1
<img width="618" height="474" alt="Screenshot 2026-11-14 at 9 05 22 PM" src="https://github.com/user-attachments/assets/473c8dda-fcd4-4a32-aeb8-586fb7dfa291" />

---

#### Battery Case Top-2
<img width="618" height="474" alt="Screenshot 2026-11-14 at 9 05 52 PM" src="https://github.com/user-attachments/assets/eaf77669-8681-4177-9414-f89d5923abd6" />

---

#### Battery Case Top-Both
<img width="618" height="474" alt="Screenshot 2026-11-14 at 9 06 26 PM" src="https://github.com/user-attachments/assets/453a0e1f-68f6-4eed-8798-31a5605d522e" />

---

#### Complete Battery Case
<img width="618" height="474" alt="Screenshot 2026-11-14 at 9 06 58 PM" src="https://github.com/user-attachments/assets/4f9d2021-e205-40be-a7bd-6a1e72935008" />

---

#### Main Case Bottom (Without Other Parts)
<img width="563" height="594" alt="Screenshot 2026-11-24 at 4 50 47 PM" src="https://github.com/user-attachments/assets/df53439f-a90a-450d-9c6a-a02828e81896" />
<img width="563" height="594" alt="Screenshot 2026-11-24 at 4 53 36 PM" src="https://github.com/user-attachments/assets/e891c3d1-7985-4b91-93a2-63668d94f0db" />

---

#### Main Case Bottom (With Other Parts)
<img width="563" height="594" alt="Screenshot 2026-11-24 at 4 53 19 PM" src="https://github.com/user-attachments/assets/28d987f2-c6af-4669-a631-4e8e81db6b80" />

---

#### Main Case Top
<img width="563" height="594" alt="Screenshot 2026-11-24 at 4 52 00 PM" src="https://github.com/user-attachments/assets/e3da4903-6c68-492a-992f-3106bca72b2e" />

---

#### Main Case Both
<img width="563" height="594" alt="Screenshot 2026-11-24 at 4 52 07 PM" src="https://github.com/user-attachments/assets/c7c3893d-bb5e-45d0-a0e0-d5e46aaa894c" />

---

#### Everything Together
<img width="563" height="594" alt="Screenshot 2026-11-24 at 4 51 01 PM" src="https://github.com/user-attachments/assets/f48fddd9-f677-4498-bfa8-47f7e9be104b" />

---

#### Exploded View
<img width="646" height="627" alt="Screenshot 2026-11-23 at 8 34 45 PM" src="https://github.com/user-attachments/assets/62373e19-20d7-4239-a323-b7422dc17aa3" />

---

</details>

</details>

---

<details open>
<summary><h2 id="bom">BOM</h2></summary>

### Main PCB Components

| **Ref.** | **Component** | **Exact Part** | **Qty** | **Type** | **Est. Cost** | **KiCad Footprint** | **Supplier/Purchase Link** | **Purpose/Notes** |
|:--------:|---------------|----------------|:-------:|:--------:|---------------:|---------------------|----------------------------|-------------------|
| U1 | Microcontroller | Microchip ATtiny1616-SN | 1 | SMD | $1.16 | `Package_SO:SOIC-20W_7.5x12.8mm_P1.27mm` | [DigiKey](https://www.digikey.com/en/products/detail/microchip-technology/ATTINY1616-SN/10231345) | Controls the remote and sends IR commands. |
| D1 | IR LED | Vishay TSAL6200 | 1 | Through-Hole | $0.50 | `LED_THT:LED_D5.0mm` | [DigiKey](https://www.digikey.com/en/products/detail/vishay-semiconductor-opto-division/TSAL6200/1681339) | Sends infrared signals to the fan. |
| Q1 | IR LED driver transistor | onsemi BC547BTA | 1 | Through-Hole | $0.28 | `Package_TO_SOT_THT:TO-92_Inline` | [DigiKey](https://www.digikey.com/en/products/detail/onsemi/BC547BTA/965854) | Controls the IR LED when sending commands. |
| SW1–SW7 | Tactile Buttons | Aratas B3F-1000 | 7 | Through-Hole | $2.45 ($0.35 × 7) | `Button_Switch_THT:SW_PUSH_6mm` | [DigiKey](https://www.digikey.com/en/products/detail/omron-electronics-inc-emc-div/B3F-1000/33150) | Used for power, speed control, and the four presets. |
| SW8 | Power Switch | C&K OS102011MS2QS1 | 1 | Through-Hole | $0.85 | `Button_Switch_THT:SW_Slide_SPDT_Straight_CK_OS102011MS2Q` | [DigiKey](https://www.digikey.com/en/products/detail/c-k/OS102011MS2QS1/1981413) | Turns the remote on and off. |
| C1 | Decoupling Capacitor | Vishay K104K15X7RF5TH5 | 1 | Through-Hole | $0.29 | `Capacitor_THT:C_Disc_D5.0mm_W2.5mm_P5.00mm` | [DigiKey](https://www.digikey.com/en/products/detail/vishay-beyschlag-draloric-bc-components/K104K15X7RF5TH5/286723) | Helps keep the microcontroller's power supply stable. |
| C2 | Power-Supply Capacitor | Panasonic EEA-GA1C100H | 1 | Through-Hole | $0.29 | `Capacitor_THT:CP_Radial_D4.0mm_P2.50mm` | [DigiKey](https://www.digikey.com/en/products/detail/panasonic-industry/EEA-GA1C100H/2513289) | Helps smooth out the power supply. |
| R1 | IR LED current-limiting resistor | YAGEO CFR-25JB-52-47R | 1 | Through-Hole | $0.10 | `Resistor_THT:R_Axial_DIN0207_L6.3mm_D2.5mm_P7.62mm_Horizontal` | [DigiKey](https://www.digikey.com/en/products/detail/yageo/CFR-25JB-52-47R/2219) | Limits the current going to the IR LED. |
| R2 | Transistor base resistor | YAGEO CFR-25JB-52-330R | 1 | Through-Hole | $0.11 | `Resistor_THT:R_Axial_DIN0207_L6.3mm_D2.5mm_P7.62mm_Horizontal` | [DigiKey](https://www.digikey.com/en/products/detail/yageo/CFR-25JB-52-330R/1636) | Helps control the transistor. |
| R3 | UPDI series resistor | YAGEO CFR-25JB-52-1K | 1 | Through-Hole | $0.10 | `Resistor_THT:R_Axial_DIN0207_L6.3mm_D2.5mm_P7.62mm_Horizontal` | [DigiKey](https://www.digikey.com/en/products/detail/yageo/CFR-25JB-52-1K/96) | Used in the microcontroller programming connection. |
| R4 | Transistor base pull-down resistor | YAGEO CFR-25JB-52-100K | 1 | Through-Hole | $0.11 | `Resistor_THT:R_Axial_DIN0207_L6.3mm_D2.5mm_P7.62mm_Horizontal` | [DigiKey](https://www.digikey.com/en/products/detail/yageo/CFR-25JB-52-100K/245) | Keeps the IR LED driver turned off when not in use. |
| J1 | Battery Holder | Keystone Electronics 2469 | 1 | External / Wired | $1.40 | `Connector_Wire:SolderWire-0.25sqmm_1x02_P4.2mm_D0.65mm_OD1.7mm` | [DigiKey](https://www.digikey.com/en/products/detail/keystone-electronics/2469/303818) | Holds the two AAA batteries that power the remote. |
| J2 | UPDI Programming Header | Samtec TSW-103-07-G-S | 1 | Through-Hole | $0.27 | `Connector_PinHeader_2.54mm:PinHeader_1x03_P2.54mm_Vertical` | [DigiKey](https://www.digikey.com/en/products/detail/samtec-inc/TSW-103-07-G-S/1101324) | Connects a programmer for uploading firmware. |
| B1–B2 | AAA Batteries | Energizer Max Alkaline Batteries AAA 2 Each | 2 | External | $5.09 (2-pack) | N/A | [Amazon](https://www.amazon.com/Energizer-MAX-Alkaline-Batteries-Pack/dp/B00003IEM9) | Provides power to the remote. |

> J1 is a connector, which the battery holder will connect to. There is no physical component, so the battery holder has been put in its place.

### Estimated Remote Components Cost
#### Does not include tools/additional parts like screws, magnets, etc.

> The PCB does not need a stencil, since most of the components above are through-hole.

| **Category** | **Estimated Cost** |
|---|---:|
| PCB components, battery holder, and batteries | $13 |
| PCB | $7.80 |
| **Main Remote Components Total** | **$20.80** |

### Other Tools/Parts

| **Component** | **Exact Part** | **Qty** | **Est. Cost** | **Purchase Link** | **Purpose/Notes** |
|---|---|:---:|---:|---|---|
| UPDI Programmer | Adafruit UPDI Friend (Product 5879) | 1 | $6.95 | [Adafruit](https://www.adafruit.com/product/5879) | External USB-C programmer for uploading firmware to the ATtiny1616. Reusable and not installed on the remote PCB. |
| Soldering Iron | PINECIL - Smart Mini Portable Soldering Iron (Version 2) | 1 | $25.99 | [Pinecil Store](https://pine64.com/product/pinecil-smart-mini-portable-soldering-iron/) | Soldering iron to solder components onto the PCB |
| Soldering Iron Tips | PINECIL Threaded Insert Tips Set and Adapter | 1 | $14.99 | [Pinecil Store](https://pine64.com/product/pinecil-threaded-insert-tips-set-and-adapter/) | Needed to install heat-set inserts into the case using the soldering iron |
| Neodymium Magnets | N52 Neodymium Magnet Disc 10mm OD x 3mm H | 4 | $3.92 ($0.98 x 4) | [Supreme Magnets](https://suprememagnets.com/products/n52-neodymium-magnet-disc-10mm-od-x-3mm-h) | Needed to magnetically attach the remote onto the desk fan |
| Glue | Loctite Super Glue Gel Control, Clear, 0.14 fl oz Bottle, 1 Pack - Superglue for Plastic, Wood, Metal, Crafts & Repair, Cyanoacrylate Adhesive Instant Glue, Quick Dry | 1 | $4.18 | [Amazon](https://www.amazon.com/dp/B0006HUJCQ) | Needed to glue magnets onto case |
| Heat-Set Inserts | Heat Set Threaded Inserts (M3 x 5.7) | 4 | $2.00 ($0.50 x 4) | [Pev Dispensary](https://pevdispensary.com/products/heat-set-threaded-inserts) | Installed into the case using the soldering iron so screws can be used on the case |
| Screws | M3.0 x 8mm Black Screws KM3X8 | 5 | $0.45 ($0.09 x 5) | [MODDIY](https://www.moddiy.com/products/1291/M3.0-x-8mm-Black-Screws-KM3X8.html) | Screwed into heat-set inserts to hold case lid down |

**Other tools total: $58.48**

### 3D Printing Costs

> These estimates are from Bambu Studio.
> Different printers may have slightly different filament costs or times.
>
> Does not account for printing on the same plate
>
> Support is enabled for all parts in this estimate to ensure maximum stability
> See [Details for 3D Printing](#details-for-3d-printing) to understand what parts require supports


| **Part** | **Filament Usage** | **Printing Time (Normal speed)** | **Est. Cost ($18/kg)** | **Purpose/Notes** |
|---|:---:|:---:|:---:|---|
| Case Bottom | 85.84g | 2h 28m | $1.55 | The walls of the model are thick enough to not require additional infill (Support enabled, not required) |
| Case Top | 35.71g | 1h 14m | $0.64 | 30% infill with four wall loops to increase strength and durability |
| PCB Holder | 19.29g | 0h 36m | $0.35 | Support is enabled, but is not required |
| Battery Case Bottom | 19.33g | 0h 43m | $0.35 | Support enabled, but is not required |
| Battery Case Top 1 | 15.67g | 0h 44m | $0.28 | 30% infill, four wall loops, support enabled (and required) |
| Battery Case Top 2 | 11.84g | 0h 33m | $0.21 | 30% infill, four wall loops, support enabled (and required) |

**3D Printing Costs Total: $3.38**

**Final Estimated Total: $82.66**

*Prices are estimates and may change. Most shipping prices and taxes have not been included. Most discounts have also not been considered.*


</details>

---

<details open><summary><h2 id="about-parts-selected"> About Parts Selected </h2></summary>

### Batteries
I'm using an Amazon link, since even though the batteries may seem cheaper in other places, after factoring in shipping, it ends up being much more.

### Soldering Iron
I've put the Pinecil in the BOM, but most soldering irons will work as long as you can use heat-set inserts with them.
I've selected the Pinecil since it's quite reliable.

### Soldering Iron Tips
These tips were selected because they are the ones meant for the Pinecil. Use the correct tips for other soldering irons.

### PCB
The PCB is being ordered from PCBway due to it being cheaper.

### Screws
The screws are being bought individually to get the cheapest options. The M3 screws will fit inside the heat-set inserts to hold it together. 5 screws are being bought just to be safe.

### Heat-Set Inserts
The heat-set inserts are also being bought individually to keep it cheap. Only four heat-set inserts will be necessary for the case, so only the price of four is in the BOM.

</details>

---

<details open>
<summary><h2 id="schematic-details"> Schematic Details </h2></summary>

Refer to the [Schematic Screenshots](#schematic) to see the images of the schematic.

### Buttons

How the buttons connect to the microcontroller

**SW1 (Power)** - *BTN_POWER* ➜ PA4(Pin 2)

**SW2 (Speed Down)** - *BTN_DOWN* ➜ PA5(Pin 3)

**SW3 (Speed Up)** - *BTN_UP* ➜ PA6(Pin 4)

**SW4 (Preset 1)** - *BTN_PRESET1* ➜ PA7(Pin 5)

**SW5 (Preset 2)** - *BTN_PRESET2* ➜ PB5(Pin 6)

**SW6 (Preset 3)** - *BTN_PRESET3* ➜ PB4(Pin 7)

**SW7 (Preset 4)** - *BTN_PRESET4* ➜ PB1(Pin 10)

</details>

---

<details open>
<summary><h2 id="downloading-instructions">Downloading Instructions</h2></summary>

You can either use the quick links or navigate to the file in the repository.

### CAD
You can find both folders in the _CAD_ folder.

The single-file version has all the parts in one .step file, including the PCB and the Battery Holder component. In your slicer, you can seperate them into objects and print the files you need to print (everything except for the PCB and the battery holder component). 

The multiple-file version has the parts in different .step files. The composite parts, like the PCB and the Battery Holder component are in a separate folder. They are not necessary for 3d printing. 

If you want the caps for the buttons and switches, then also download the 'SwitchAndButtonCaps.step'.

### Firmware

You can find the firmware in the _Firmware_ folder.

The firmware contains the base code.

### PCB
You can find all the PCB files in the _PCB_ folder. This includes the source files, along with a *Gerbers* folder containing the Gerber files.

</details>

---

<details open>
<summary><h2 id="details-for-3d-printing">Details for 3D Printing</h2></summary>

The only 2 parts that need supports are the two parts of the lid of the battery case.
You can still enable supports for other parts if you wish, but they should not be required since most modern printers can handle bridging of those distances.

**(KEYCAPS ARE TEMPORARY MODELS. THEY ARE QUITE WEAK.)**

Parts can be printed in PLA.

### Recommended Printing Settings

> These are recommended printing settings. You can change them to what you think will work best.

(This is for Bambu Studio. Most slicers should be similar)

**Infill %:** 15%

**Infill Type:** Gyroid

Most of the other settings are at their default. Just make sure to enable support for the parts that need it.

### Orientation

Look at the screenshots below to understand how to correctly orient all the parts on your build plate while it is printing to avoid problems.


**Case_Top**

<img width="998" height="709" alt="Screenshot 2026-11-19 at 8 34 02 PM" src="https://github.com/user-attachments/assets/04c497da-3eb0-43b4-b2dc-2d7ee2d705a5" />

---

**Case_Bottom**

<img width="1011" height="729" alt="Screenshot 2026-11-19 at 8 34 23 PM" src="https://github.com/user-attachments/assets/b9a6d581-5dfd-49e4-a415-4bff6106d20d" />

---

**Battery_Case_Lid01**

<img width="381" height="453" alt="Screenshot 2026-11-19 at 8 35 00 PM" src="https://github.com/user-attachments/assets/495d8452-3dcd-472f-8db8-01127683f82f" />

---

**Battery_Case_Lid02**

<img width="381" height="453" alt="Screenshot 2026-11-19 at 8 35 19 PM" src="https://github.com/user-attachments/assets/c2b89aef-44b3-4c99-9bcd-40e863cccd34" />

---

**Battery_Case_Bottom**

<img width="487" height="470" alt="Screenshot 2026-11-19 at 8 35 33 PM" src="https://github.com/user-attachments/assets/82d6993c-f43f-45ce-a5bc-ed08bafd7669" />

---

**PCB_Holder**

<img width="604" height="511" alt="Screenshot 2026-11-20 at 8 35 30 PM" src="https://github.com/user-attachments/assets/928b0467-08da-406c-a358-7f8828bfb7ba" />

</details>

---

<details open>
<summary><h2 id="additional-info">Additional Information</h2></summary>

Powered by two AAA batteries. The battery holder has to be ordered, while there is a 3d printed battery case that holds the battery compartment in place. There is also a PCB holder, which holds the PCB in place. Both the battery case and the PCB holder snap into the main bottom part of the case. 

The battery case has a lid, which is divided into 2 parts. The two parts snap together, and the whole lid also snaps to the battery case.

The top part of the case uses screws to stay on the bottom part of the case. Heat-set inserts are installed to allow screws to be used.

<details>
<summary><strong>Dimensions</strong></summary>

- The whole case is approximately (to the nearest mm): 132mm x 114mm x 31mm
- The PCB is 81mm x 57mm

</details>

<details>
<summary><strong>Details about the case</strong></summary>

There are four magnets in the back of the case. These magnets will be used to attach the remote to the desk fan for easy access.

The case has five rectangular slots in the bottom. This will be used as an alternate way from the magnets, to keep the ir remote more secure.

</details>

<details>
<summary><strong>How the IR Remote works</strong></summary>

Each button will have a custom address that the ir receiver will pick up on.

*Ex: 0xABCD will be transmitted, the ir receiver will constantly be checking to see if a signal contains the address 0xABCD, and if it is, then it does something.*

There is a power switch on the fan itself. This is basically the real power switch, and switching it off also switches off the ir receiver. The IR remote power button however, only switches off the fan motor, not the actual device itself.

</details>

<details>
<summary><strong>ATtiny1616-S (Micro controller)</strong></summary>

This is the microcontroller used in the IR Remote.

- The ATtiny1616-S or ATtiny1616-SN, uses a SOIC package. It has 20 pins, and it's pretty easy to solder by hand.
  - However, since it uses a SOIC package, it uses a lot more space in the PCB.
  - Though it uses more space, I felt like it was more important to have something that I could solder without causing problems.
- It has Hardware IR Modulation, which is basically perfect for IR remotes.
  - This eliminates the need for the CPU to constantly toggle pins through the software to blink the IR LED.
- This microcontroller uses a very low amount of power, so the batteries will be able to last for a long time.

</details>

<details>
<summary><strong>PCB</strong></summary>

- The PCB was created in Kicad.
- It is exactly 81mm x 57mm.
- Instead of wiring components directly to GND, a GND plane fills the PCB.
- It is a two layer PCB
- Most components will be soldered to the PCB, while others will have wires connecting them.

</details>
</details>

---

---

<details open>
<summary><h2 id="assembly">Assembly</h2></summary>

Once all the components have arrived and the 3D-printed parts are ready, you can start to assemble the remote. Make sure you have all the necessary components ready before starting.

### 1. Prepare the PCB

1. Make sure you have all the components listed in the [BOM](#bom).
2. Solder all the components onto the PCB, following the schematic and PCB screenshots.
3. Pay attention to the orientation of polarized components, especially the capacitors, IR LED, and transistor.
4. Solder all seven tactile buttons onto their designated footprints.
5. Solder the UPDI programming header onto the PCB.
6. Connect the battery holder, IR LED, and power switch to their respective connectors using wires.
7. Double-check all solder joints and make sure there are no accidental solder bridges.

**Important:** Do not install the batteries yet. The firmware should be uploaded and tested before closing the case.

### 2. Install the PCB

1. Take the PCB holder and place the assembled PCB into it.
2. Make sure the PCB snaps securely into the holder.
3. Bend the IR LED carefully so that it lines up with the opening in the case.
4. Snap the PCB holder into the bottom portion of the main case.
5. Make sure the buttons line up with their corresponding openings.

### 3. Install the Battery Compartment

1. Place the two AAA batteries into the battery holder, observing the correct polarity.
2. Place the battery holder into the 3D-printed battery case.
3. Snap the battery case into the bottom portion of the main case.
4. Snap the two battery-case lid pieces together.
5. Attach the completed lid to the battery case.

### 4. Install the Heat-Set Inserts

1. Align the top and bottom portions of the main case.
2. Check that the alignment slots fit together correctly.
3. Use a soldering iron with the correct insert-installation tip to install the four M3 heat-set inserts into their designated locations.
4. Allow the inserts to cool before installing the screws.

Be careful not to overheat or deform the plastic.

### 5. Close the Case

1. Place the top portion of the case onto the bottom portion.
2. Make sure everything fits correctly and no wires are being pinched.
3. Use the M3 screws to secure the case.
4. Check that all seven buttons and the power switch move freely.

Once everything is assembled, you can install the batteries and test the remote!

</details>

---

<details open>
<summary><h2 id="flashing-the-firmware">Flashing the Firmware</h2></summary>

The remote uses an ATtiny1616 microcontroller, which is programmed using UPDI.

### Required Tools

- Adafruit UPDI Friend (Product 5879)
- USB-C data cable
- Computer
- Arduino IDE
- Firmware from the `Firmware` folder

### 1. Install the Arduino IDE

1. Download the [Arduino IDE](https://www.arduino.cc/en/software).
2. Open the Arduino IDE.
3. Navigate to **File → Preferences**.
4. Find the **Additional Boards Manager URLs** field.
5. Add the following URL:

`http://drazzy.com/package_drazzy.com_index.json`

6. Click OK.

### 2. Install megaTinyCore

1. Navigate to **Tools → Board → Boards Manager**.
2. Search for `megaTinyCore`.
3. Find the megaTinyCore package by Spence Konde.
4. Click Install.
5. Wait for it to install, since it might take some time.

### 3. Connect the UPDI Programmer

1. Make sure the remote is switched off and the batteries are removed.
2. Find the three-pin UPDI programming header on the PCB.
3. Connect the Adafruit UPDI Friend to the programming header.
4. Make sure the connections match:

| UPDI Friend | PCB |
|---|---|
| UPDI | UPDI |
| GND | GND |
| PWR | VCC |

5. Connect the UPDI Friend to your computer using a USB-C cable.

### 4. Configure the Arduino IDE

1. Open the firmware from the `Firmware` folder.
2. Navigate to **Tools → Board**.
3. Select the megaTinyCore ATtiny1616-compatible board.
4. Select **ATtiny1616** as the chip.
5. Under **Tools → Programmer**, select **Serial UPDI**.
6. Select the COM port corresponding to your UPDI Friend under **Tools → Port**.

For the remaining board settings, use the settings expected by the firmware. Do not change clock, pin configuration, or other fuse settings without checking the firmware requirements.

### 5. Upload the Firmware

1. Make sure the UPDI Friend is connected properly.
2. Click the **Verify** button (checkmark) to compile the firmware.
3. If compilation succeeds, click **Upload**.
4. Wait for the upload process to finish.
5. The Arduino IDE should report that the upload completed successfully.

### 6. Test the Remote

1. Disconnect the UPDI Friend from the PCB.
2. Install the two AAA batteries
3. Turn on the remote using its power switch.
4. Test each of the seven buttons.

If everything works correctly, then that's great!

</details>

---

<details open>
<summary><h2 id="credits">Credits</h2></summary>
The case was modeled completely in Onshape. 

The schematic and PCB were designed in Kicad.

Links to all components can be found in the [BOM](#bom)
</details>
