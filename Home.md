Welcome to the esphome-lg-controller wiki!

# Supported AC Units
The ESPHome controller should be compatible with LG AC indoor units that support the LG PREMTB100 and/or LG PREMTA200 controller.

List of *success stories* from users:

* LG PC12SQ (Standard Plus), AP09RT units connected to a multi-split outdoor unit (heat pump, MU2R17 Multi F).
* LG AS-W123MMM9 single wall mounted unit from 2013, heat pump, replaces PREMTB10U controller ([source](https://github.com/JanM321/esphome-lg-controller/issues/1#issuecomment-1631718974)).
* LG Artcool Gallery and 4 Way Cassette connected to LG MU3R19 Multi F ([source](https://github.com/JanM321/esphome-lg-controller/issues/11)).
* LG S12ET indoor unit ([source](https://github.com/JanM321/esphome-lg-controller/issues/3#issuecomment-1761040745)).
* LG ARNU18GSCR4 and LG ARNU36GSVA4 Multi V indoor units ([source](https://github.com/JanM321/esphome-lg-controller/issues/8#issuecomment-1817444454)).
* LG TC07GQR and LG PC12SQ units ([source](https://github.com/JanM321/esphome-lg-controller/issues/25#issuecomment-1911668782)).
* LG B55AWYU3G5 indoor unit and LG ABUW55G7SB0 outdoor unit, 17.1 kW Ducted ([source](https://github.com/JanM321/esphome-lg-controller/issues/30)).
* LG LMN079HVT and LG LSN090HSV5 indoor units with LG LMU361HHV outdoor unit ([source](https://github.com/JanM321/esphome-lg-controller/issues/36)).
* LG S09EQ.NSJ indoor unit with LG S09EQ.UA3 outdoor unit ([source](https://github.com/JanM321/esphome-lg-controller/discussions/42)).
* LG MT09R NU1 indoor ceiling cassette with LG MU4R25 U21 outdoor unit ([source](https://github.com/JanM321/esphome-lg-controller/discussions/47)).
* LG S09ET.NSK and LG S12ET.NSK indoor units ([source](https://github.com/JanM321/esphome-lg-controller/discussions/50) and [pictures](https://github.com/JanM321/esphome-lg-controller/discussions/51)).
* LG ARNU12GSBL2 and LG ARNU09GSBL2 units ([source](https://github.com/JanM321/esphome-lg-controller/issues/53#issuecomment-2081033924))
* LG Indoor unit B70AWYN9L6 Outdoor unit B70AWYU7L6 Controller PREMTA000 confirmed working. 
* LG PM07SK.NSA Indoor Unit
* LG LMU540HV Multi-F Max ODU, LMCN077HV & LMCN185HV Ceiling Cassettes confirmed working.
* LG AMNW12GQA0 aka LQN120HV4 (Low-Wall Console Indoor Unit) and the 9kbtu siblings AMNW09GQA0 aka LQN090HV4 work very well. Only oddity: airflow up-down is reversed. Outdoor unit is A4UW30GFH0 aka LMU300HHV ([source](https://github.com/JanM321/esphome-lg-controller/discussions/66))
* LG S18EQ (S18EQ.NSK and S18EQ.UL2) !without! WLAN / LGThinkQ  ([source](https://github.com/JanM321/esphome-lg-controller/discussions/69))
* LG Art Cool Mirror AM12BP (indoor unit)
* LVN241HV4 and PREMTB100 ([source](https://github.com/JanM321/esphome-lg-controller/discussions/86))
* LG KSSAL091A (KNSAL091A indoor unit with KUSAL091A outdoor unit)
* LG PM05SP/AMNW05GSJB0 indoor unit(s) connected to a multi-split outdoor unit.
* LG LMU187HV / Generic Indoor to Indoor Air Exchanger([source](https://github.com/JanM321/esphome-lg-controller/discussions/186))
* LG DC18RQ.NSK Deluxe unit ([source](https://github.com/JanM321/esphome-lg-controller/issues/41#issuecomment-2009415493)).
* LG DC09RH NSJ indoor unit, unit connected to a multi-split outdoor unit. No exposed Input fields for fan speed installer setting
* LG DC**RK "Deluxe" indoor units <u>on iobroker using MQTT</u>
* LG LMCN078HV Ceiling Cassette confirmed working.
* LG PC12ST NSJ ([source](https://github.com/JanM321/esphome-lg-controller/discussions/196)).
* LG H12S1DA & H09S1DA indoor units (with MU2R17.U13 multi-split outdoor unit)

# LG Naming Convention
LG air conditioning splits have a naming convention for most indoor and outdoor units. It generally follows this:
* The first two or three letters designate a commercial model (S for "Standard", DC for "Deluxe", LMU for "DUALCOOL" and so on)
* The two or three numbers for cooling power in kW or BTU (09 means 0.9 kW, 18 means 1.8 kW, 090 for 9,000 BTU and so on)
* The final two/three letters to designate a model variant

Some other types of AC units or older ones might not follow this, but it is true for any reasonably modern AC unit that uses the supported LG wall controller

It's a wiki so feel free to add your unit to this list.