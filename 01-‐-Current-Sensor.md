
# Current Sensor Selection and Trade Analysis

> [!WARNING] 
> **IMPORTANT — Scope of This Trade Analysis**
>
> This document evaluates current-sensing ICs for monitoring the electrical current consumed by individual servos in the robotic dog.
>
> During initial development, the robotic dog will be powered by an external DC power supply rather than a battery. The primary selection criteria are component cost, measurement capability, implementation complexity, and suitability for individual servo monitoring.
>
> Battery-level current monitoring and energy management are reserved for future development and are not the primary focus of this analysis.
>
> Any current or voltage values presented for comparison are illustrative unless otherwise specified. Final device compatibility, continuous-current ratings, thermal limitations, and manufacturer datasheet specifications must be verified before hardware integration.

Three current-sensing technologies are considered: 
- Digital current monitors with external shunt resistors 
- Digital current monitors with integrated shunt resistors
- Hall-effect current sensors

The analysis considers electrical specifications, measurement capabilities, communication interfaces, physical packaging, accuracy, thermal limitations, and estimated component costs.


---

## 1. Digital Current Sensor Trade Analysis

Digital current monitors measure the voltage developed across a current-sensing resistor using an integrated ADC. The measured voltage is converted into a digital representation of current and communicated to a microcontroller through I²C or SPI.

Unlike a discrete ADC implementation, these devices incorporate much of the required measurement circuitry and digital processing, reducing the number of external components and simplifying software integration.

> [!IMPORTANT]
> For this preliminary trade analysis, a **24 V nominal power system and a 50 A measurement target** are assumed. These values are illustrative and do not represent finalized system requirements. The actual selection must account for continuous current, peak current, regenerative current, thermal conditions, and motor operating characteristics.
>
> All component specifications should be verified against the latest manufacturer datasheet before final schematic development.


### 1.1 General Specifications

| Chip | ADC Resolution | Bus Voltage Range | Communication | External Shunt | Measurement Capabilities |
|---|---|---|---|---|---|
| [INA228](https://www.ti.com/product/INA228) | 20-bit | 0–85 V | I²C | Yes | Current, voltage, power, energy, charge, temperature |
| [INA229](https://www.ti.com/product/INA229) | 20-bit | 0–85 V | SPI | Yes | Current, voltage, power, energy, charge, temperature |
| [INA238](https://www.ti.com/product/INA238) | 16-bit | 0–85 V | I²C | Yes | Current, voltage, power, temperature |
| [INA239](https://www.ti.com/product/INA239) | 16-bit | 0–85 V | SPI | Yes | Current, voltage, power, temperature |
| [INA226](https://www.ti.com/product/INA226) | 16-bit | 0–36 V | I²C / SMBus | Yes | Current, voltage, power |

*Table 1: Digital current-monitor specifications.*

All five devices support bidirectional current measurement and provide programmable conversion settings.

### 1.2 Electrical and Physical Specifications

| Chip | Supply Voltage | Shunt Input Range | Minimum Conversion Time | Package | Pins | Estimated Cost (USD) |
|---|---|---|---|---|---|---|
| INA228 | 2.7–5.5 V | ±40.96 / ±163.84 mV | 50 µs | VSSOP | 10 | $4–8 |
| INA229 | 2.7–5.5 V | ±40.96 / ±163.84 mV | 50 µs | VSSOP | 10 | $4–9 |
| INA238 | 2.7–5.5 V | ±40.96 / ±163.84 mV | 50 µs | VSSOP | 10 | $2–5 |
| INA239 | 2.7–5.5 V | ±40.96 / ±163.84 mV | 50 µs | VSSOP | 10 | $2–6 |
| INA226 | 2.7–5.5 V | ±81.92 mV | 140 µs | VSSOP | 10 | $2–5 |

*Table 2: Electrical characteristics, packaging, and preliminary cost estimates.*

**Note:** The conversion times represent individual ADC conversion settings. The complete measurement update interval may be longer due to sequential voltage and current conversions, averaging, and communication overhead.

**Cost Note:** All prices are preliminary single-device budgeting estimates in USD. They are not confirmed distributor quotations and exclude shunt resistors, PCB fabrication, connectors, and additional protection components.

### 1.3 Measurement Accuracy and Functional Capabilities

| Feature | INA228 | INA229 | INA238 | INA239 | INA226 |
|---|---|---|---|---|---|
| Bidirectional Measurement | Yes | Yes | Yes | Yes | Yes |
| High-Side Sensing | Yes | Yes | Yes | Yes | Yes |
| Low-Side Sensing | Yes | Yes | Yes | Yes | Yes |
| Internal ADC | 20-bit | 20-bit | 16-bit | 16-bit | 16-bit |
| Shunt Offset (Maximum) | ±1 µV | ±1 µV | ±5 µV | ±5 µV | ±10 µV |
| Shunt Gain Error (Maximum) | ±0.05% | ±0.05% | ±0.1% | ±0.1% | ±0.1% |
| Temperature Measurement | Yes | Yes | Yes | Yes | No |
| Power Measurement | Yes | Yes | Yes | Yes | Yes |
| Energy Accumulation | Yes | Yes | No | No | No |
| Charge Accumulation | Yes | Yes | No | No | No |
| Programmable Averaging | Yes | Yes | Yes | Yes | Yes |
| Programmable Alert | Yes | Yes | Yes | Yes | Yes |

*Table 3: Measurement and functional feature comparison.*

**Benefits:** These devices provide integrated digital measurements, relatively simple microcontroller communication, and reduced analog signal-conditioning requirements. They are suitable for battery-current monitoring, power-consumption analysis, and electrical diagnostics.

**Cons:** An external shunt resistor is required, introducing power loss and thermal considerations. Furthermore, ADC conversion and digital filtering introduce latency, which may limit suitability for high-bandwidth motor-control feedback.

> [!NOTE]
> The INA228 and INA229 provide additional energy and charge accumulation capabilities, making them particularly relevant to battery monitoring. The INA238 and INA239 provide similar current, voltage, and power monitoring with lower ADC resolution.
>
> The INA226 supports a lower maximum bus voltage of 36 V, requiring additional consideration of voltage transients on a nominal 24 V system.

---

## 2. Integrated-Shunt Current Sensor Trade Analysis

Integrated-shunt current monitors incorporate a current-sensing resistor within the IC package. This eliminates the requirement for a separate precision shunt resistor and can reduce component count, PCB area, and calibration complexity.

However, integrated shunt resistance, package current capability, and thermal dissipation establish practical limitations on continuous current measurement.

### 2.1 General Specifications

| Chip | Resolution | Maximum Bus Voltage | Continuous Current Rating | Internal Shunt | Communication | Package / Pins |
|---|---|---|---|---|---|---|
| [INA260](https://www.ti.com/product/INA260) | 16-bit | 36 V | ±15 A | 2 mΩ | I²C | TSSOP / 16 |
| [INA700](https://www.ti.com/product/INA700) | 16-bit | 40 V | ±15 A at 25°C | 2 mΩ | I²C | PowerWCSP / 8 |
| [INA745B](https://www.ti.com/product/INA745B) | 16-bit | 40 V | ±35 A at 25°C | 800 µΩ | I²C | VQFN / 14 |
| [INA780B](https://www.ti.com/product/INA780B) | 16-bit | 85 V | ±75 A at 25°C | 400 µΩ | I²C | VSON / 15 |

*Table 4: Integrated-shunt current-monitor specifications.*

The INA260 continuous-current rating applies over the manufacturer's specified temperature conditions. The INA700, INA745B, and INA780B ratings shown above are specified at 25°C and must be derated according to operating temperature and PCB thermal characteristics.

### 2.2 Electrical and Functional Comparison

| Feature | INA260 | INA700 | INA745B | INA780B |
|---|---|---|---|---|
| Supply Voltage | 2.7–5.5 V | 2.7–5.5 V | 2.7–5.5 V | 2.7–5.5 V |
| Bidirectional Measurement | Yes | Yes | Yes | Yes |
| Integrated Shunt | Yes | Yes | Yes | Yes |
| External ADC Required | No | No | No | No |
| External Shunt Required | No | No | No | No |
| Bus Voltage Measurement | Yes | Yes | Yes | Yes |
| Power Measurement | Yes | Yes | Yes | Yes |
| Energy Accumulation | No | Yes | Yes | Yes |
| Charge Accumulation | No | Yes | Yes | Yes |
| Internal Temperature Sensor | No | Yes | Yes | Yes |
| Programmable Alert | Yes | Yes | Yes | Yes |
| Operating Temperature | −40 to +125°C | −40 to +125°C | −40 to +125°C | −40 to +125°C |
| Estimated Cost (USD) | $4–9 | $2–5 | $2–6 | $3–8 |

*Table 5: Integrated-shunt electrical and functional comparison.*

**Benefits:** Integrated-shunt devices reduce external component count, eliminate external shunt selection, and simplify system calibration. Devices with integrated power and energy calculations can also reduce microcontroller processing requirements.

**Cons:** Maximum continuous-current capability is constrained by package thermal performance. The internal shunt cannot be changed to accommodate a different current range, and replacing the sensor requires replacing the entire IC.

### 2.3 Shunt Power Dissipation

Shunt resistors dissipate power according to:

\[
P_{shunt}=I^2R_{shunt}
\]

For an operating current of 50 A, the theoretical dissipation of each internal shunt resistance is:

| Chip | Shunt Resistance | Calculated Dissipation at 50 A |
|---|---|---|
| INA260 | 2 mΩ | 5.00 W |
| INA700 | 2 mΩ | 5.00 W |
| INA745B | 800 µΩ | 2.00 W |
| INA780B | 400 µΩ | 1.00 W |

*Table 6: Calculated shunt losses at an illustrative current of 50 A.*

> [!WARNING]
> The calculations above are provided for comparison only. **The INA260, INA700, and INA745B are not rated for 50 A continuous operation.** Their calculated power dissipation at 50 A must not be interpreted as an acceptable operating condition.
>
> The INA780B is rated for ±75 A continuous at 25°C; however, its allowable current depends on PCB thermal design, operating temperature, and manufacturer derating requirements.

### 2.4 Package and Implementation Considerations

The package directly influences assembly complexity, current-carrying capability, thermal performance, and PCB layout requirements.

- **TSSOP:** Exposed leads simplify inspection and rework relative to leadless packages.
- **VQFN:** Compact surface-mount package requiring appropriate soldering and thermal-pad design.
- **VSON:** Compact leadless package with increased dependence on PCB layout and thermal design.
- **PowerWCSP:** Wafer-level package with solder contacts underneath the component, requiring careful PCB manufacturing and assembly.

**Note:** An integrated current-sensing resistor does not eliminate the requirement for appropriate conductor sizing, thermal management, and protection against electrical faults.

---

## 3. Hall-Effect Current Sensor Trade Analysis

Hall-effect current sensors measure the magnetic field generated by current flowing through an integrated conductor. Unlike shunt-based digital monitors, these sensors can provide current measurements without a conventional precision shunt resistor.

Hall-effect sensors generally produce an analog voltage proportional to the measured current. Consequently, an ADC is required to convert the output into a digital representation.

For the robotic dog, the Teensy's internal ADC may be sufficient depending on the required measurement resolution, bandwidth, and accuracy.

### 3.1 General Specifications

| Chip | Measurement Capability | Bandwidth | Supply Voltage | Output | Isolation |
|---|---|---|---|---|---|
| [TMCS1101](https://www.ti.com/product/TMCS1101) | Up to 30 A continuous; variant-dependent span | 80 kHz | 3–5.5 V | Analog | Basic |
| [TMCS1123](https://www.ti.com/product/TMCS1123) | Up to 80 A RMS continuous | 250 kHz | 3–5.5 V | Analog + Alert | Reinforced |
| [TMCS1133](https://www.ti.com/product/TMCS1133) | Up to 80 A RMS continuous | 1 MHz | 3–5.5 V | Analog + Alert | Reinforced |
| [ACS772](https://www.allegromicro.com/en/products/sense/current-sensor-ics/integrated-current-sensors/acs772) | ±50 to ±400 A, variant-dependent | 200 kHz | 5 V | Analog | Galvanic |
| [ACS773](https://www.allegromicro.com/en/products/sense/current-sensor-ics/integrated-current-sensors/acs773) | ±50 to ±250 A, variant-dependent | 200 kHz | 3.3 V | Analog | Galvanic |

*Table 7: Hall-effect current sensor comparison.*

**Important:** The listed current ranges are not interchangeable with continuous-current thermal ratings. Available measurement spans depend on the specific ordering variant, and maximum continuous current must be checked against conductor heating, ambient temperature, and PCB conditions.

### 3.2 Performance and Implementation Features

| Feature | TMCS1101 | TMCS1123 | TMCS1133 | ACS772 | ACS773 |
|---|---|---|---|---|---|
| External Shunt Required | No | No | No | No | No |
| ADC Required | Yes | Yes | Yes | Yes | Yes |
| Analog Output | Yes | Yes | Yes | Yes | Yes |
| Bidirectional Variants | Yes | Yes | Yes | Yes | Yes |
| High-Side Sensing | Yes | Yes | Yes | Yes | Yes |
| Galvanic Isolation | Yes | Yes | Yes | Yes | Yes |
| Dedicated Alert Output | No | Yes | Yes | No | No |
| Bus Voltage Measurement | No | No | No | No | No |
| Internal Power Calculation | No | No | No | No | No |
| Internal Shunt | No | No | No | No | No |
| High-Bandwidth Acquisition | Moderate | High | Very High | High | High |

*Table 8: Hall-effect performance and functional comparison.*

### 3.3 Physical Packaging and Cost

| Chip | Package | Signal Pins / Configuration | Estimated Cost (USD) |
|---|---|---|---|
| TMCS1101 | SOIC | 8 pins | $2–5 |
| TMCS1123 | SOIC | 10 pins | $4–9 |
| TMCS1133 | SOIC | 10 pins | $5–12 |
| ACS772 | CB current-sensor package | Integrated high-current conductor and signal terminals | $6–15 |
| ACS773 | CB current-sensor package | Integrated high-current conductor and signal terminals | $6–15 |

*Table 9: Hall-effect sensor packaging and preliminary cost estimates.*

**Note:** The ACS772 and ACS773 are available in multiple lead configurations. The exact mechanical footprint and terminal arrangement must be determined from the selected ordering part number.

### 3.4 Sensor Bandwidth and Response Time

Bandwidth determines how rapidly the sensor can reproduce changes in measured current. This characteristic is particularly relevant when observing motor switching behavior, startup transients, and rapidly varying loads.

The TMCS1133 provides a 1 MHz signal bandwidth and a typical 120 ns response time, making it a candidate for high-speed current acquisition.

The TMCS1123 provides a 250 kHz bandwidth and a typical 1 µs response time, offering a lower-bandwidth alternative with an integrated alert function.

The ACS772 and ACS773 provide 200 kHz bandwidth, while the TMCS1101 provides 80 kHz bandwidth.

**Benefits:** Hall-effect sensors provide high measurement bandwidth, galvanic isolation, minimal conventional shunt losses, and support for bidirectional sensing.

**Cons:** The analog output requires ADC conversion. Measurement accuracy can be affected by offset, sensitivity drift, magnetic interference, and temperature variation. Additional filtering or calibration may be required.

> [!IMPORTANT]
> Analog bandwidth, ADC sampling frequency, sensor response time, and protection response time describe different performance characteristics. A sensor with 1 MHz bandwidth does not automatically provide 1 million digital current samples per second.
>
> The complete measurement chain, including the ADC, microcontroller, and communication interface, determines the final acquisition performance.

---


## 4. Current Sensor Selection and Microcontroller Compatibility

After comparing digital current monitors, integrated-shunt monitors, and Hall-effect sensors, the **Texas Instruments INA228** was selected as the preferred candidate for individual servo current monitoring.

The selection prioritizes measurement precision, accuracy, digital communication, and integration with the Teensy 4.1 microcontroller.

### 4.1 Selection Rationale

The INA228 was preferred for the following reasons:

- **High Resolution:** The integrated 20-bit ADC provides fine measurement resolution.
- **Measurement Accuracy:** Maximum shunt offset of ±1 µV and maximum gain error of ±0.05%.
- **Conversion Speed:** A minimum conversion time of 50 µs supports relatively fast digital current measurements.
- **Digital Communication:** I²C simplifies integration with the Teensy 4.1 and allows multiple devices to share communication lines.
- **Address Configuration:** Sixteen selectable I²C addresses allow multiple INA228 sensors to operate on a shared bus.
- **Flexible Current Range:** The external shunt resistor can be selected according to the servo's operating current.

Although the INA228 requires an external shunt resistor and may cost more than lower-resolution alternatives, its measurement capabilities and straightforward digital interface make it a strong candidate for monitoring individual servo loads.

> [!NOTE]
> The INA228 is selected for current monitoring rather than high-bandwidth motor-phase current control. Its minimum ADC conversion time does not represent the complete measurement update interval. Actual performance depends on ADC configuration, averaging, and I²C communication overhead.

### 4.2 INA228 and Teensy 4.1 Compatibility

The INA228 is compatible with the Teensy 4.1 microcontroller using a 3.3 V supply and I²C communication.

| Feature | INA228 | Teensy 4.1 | Compatible? |
|---|---|---|---|
| Operating Voltage | 2.7–5.5 V | 3.3 V logic | Yes |
| Communication | I²C | I²C | Yes |
| ADC | Integrated 20-bit ADC | External ADC not required | Yes |
| Digital Interface | Supports 3.3 V operation | 3.3 V | Yes |
| Multiple Sensors | 16 selectable I²C addresses | 3 I²C buses | Yes |

*Table 10: INA228 and Teensy 4.1 compatibility.*

The INA228 can operate directly from the Teensy's 3.3 V supply, provided the available supply current is sufficient. An external logic-level converter is unnecessary when the I²C bus is pulled up to 3.3 V.

The Teensy 4.1 provides three hardware I²C buses, allowing multiple sensors to be distributed across the system. Each sensor sharing a bus must have a unique address.

### 4.3 Additional Hardware Considerations


> [!WARNING]
> **External Shunt Resistor Requirement**
>
> The INA228 IC requires an external shunt resistor to measure current. However, certain breakout boards, such as the **Adafruit INA228 Breakout Board**, already include an integrated-on-board 15 mΩ precision shunt resistor.
>
> When using a breakout board, an additional shunt resistor is not required unless the existing resistor must be replaced to accommodate a different measurement range or application.
>
> When integrating the INA228 IC directly into a custom PCB, an appropriately rated external shunt resistor must be included in the design.
>
> The shunt resistance, power rating, and current-carrying capability must be verified against the servo's expected continuous and peak current before implementation.


Although the INA228 integrates its own ADC, additional passive components are required for proper operation.

| Component | Requirement | Purpose |
|---|---|---|
| External Shunt Resistor | Required per sensor | Converts servo current into a measurable voltage |
| 100 nF Bypass Capacitor | Required for bare IC implementation | Supply decoupling |
| I²C Pull-Up Resistors | Required per bus | Ensures proper I²C signaling |
| Input RC Filter | Optional / Recommended | Reduces switching noise |
| I²C Multiplexer | Conditional | Supports additional devices or bus segmentation |

*Table 11: Additional hardware considerations for INA228 implementation.*

For individual servo monitoring, the shunt resistor will be placed in series with the servo's power supply connection. The INA228 measures the differential voltage across this resistor and transmits the measurement to the Teensy through I²C.

The shunt resistance and power rating must be selected based on the servo's continuous and peak current characteristics.

### 4.4 Preliminary Selection

**Selected Sensor:** Texas Instruments INA228

**Microcontroller:** Teensy 4.1

**Communication Interface:** I²C

**Measurement Configuration:** One INA228 and external shunt resistor per servo

**Development Power Source:** External DC power supply

The INA228 is the preferred candidate for the initial implementation because it provides high-resolution digital current monitoring with low specified offset and gain error, while remaining compatible with the Teensy 4.1.

The final shunt selection, sensor count, and measurement configuration will be determined during hardware integration and testing.


---

## 5. Example: Current-Sensor Selection for a 24 V, 50 A System

To illustrate the electrical considerations associated with current-sensor selection, assume the robotic dog operates from a nominal 24 V battery and requires bidirectional current measurements over an illustrative 50 A operating range.

The current-monitor IC must tolerate the applicable bus voltage, while the sensing element must support the expected continuous current and transient operating conditions.

### 5.1 External-Shunt Example — INA228

Consider an INA228 configured with an external 1 mΩ shunt resistor.

Using Ohm's Law:

```math
V_{\text{shunt}} = I \times R_{\text{shunt}}
```

At 50 A:

```math
V_{\text{shunt}} = 50 \times 0.001
```

```math
\boxed{V_{\text{shunt}} = 50\,\text{mV}}
```

The INA228 supports selectable differential measurement ranges of ±40.96 mV and ±163.84 mV.

Therefore, the ±163.84 mV range is required for a 50 A measurement using a 1 mΩ resistor.

The shunt power dissipation is:

```math
P_{\text{shunt}} = I^2 R_{\text{shunt}}
```

```math
P_{\text{shunt}} = 50^2 \times 0.001
```

```math
\boxed{P_{\text{shunt}} = 2.5\,\text{W}}
```

A resistor capable of safely dissipating the calculated power, with suitable thermal margin, is required.

If the resistor is reduced to 0.5 mΩ:

```math
P_{\text{shunt}} = 50^2 \times 0.0005
```

```math
\boxed{P_{\text{shunt}} = 1.25\,\text{W}}
```

Reducing the resistance decreases power dissipation but also reduces the measured shunt voltage, potentially increasing the relative influence of offset and noise.

**Benefits:** Adjustable measurement range through external shunt selection, integrated current and voltage conversion, and digital power, energy, and charge calculations.

**Cons:** Requires an external resistor, suitable PCB layout, thermal management, and calibration of the complete sensing path where necessary.

### 5.2 Integrated-Shunt Example — INA780B

The INA780B contains an integrated 400 µΩ current-sensing resistor.

At 50 A:

```math
P_{\text{shunt}} = 50^2 \times 0.0004
```

```math
\boxed{P_{\text{shunt}} = 1\,\text{W}}
```

The INA780B supports an 85 V bus and specifies a continuous current capability of ±75 A at 25°C.

Consequently, the device is a potential candidate for the illustrative 24 V, 50 A operating condition, subject to thermal verification and manufacturer derating requirements.

**Benefits:** Eliminates the external shunt resistor, reduces component count, and integrates digital current, voltage, power, energy, and charge monitoring.

**Cons:** The integrated shunt cannot be changed, and sustained high-current operation depends heavily on package temperature, PCB copper area, and thermal design.

### 5.3 Electrical Power Measurement

When battery voltage and current are measured, instantaneous electrical power can be estimated using:

```math
P = V \times I
```

For a nominal 24 V system drawing 50 A:

```math
P = 24 \times 50
```

```math
\boxed{P = 1200\,\text{W}}
```

This represents the instantaneous electrical power associated with the assumed operating condition, not the robotic dog's established operating power.

**Note:** Accurate power measurement under dynamically changing loads depends on the synchronization and timing of voltage and current acquisition. The measured current must also correspond to the intended electrical path, since battery current and individual motor-phase currents are not equivalent.

> [!WARNING]
> High-current electrical measurements require appropriate trace sizing, conductor ratings, thermal management, and fault protection. The stated current-sensing capability of a device does not guarantee the safety of the complete electrical system.
>
> The final sensor selection must be validated using the actual continuous-current requirement, peak-current requirement, battery-voltage range, ambient temperature, and circuit operating conditions.


---

## References

[1] Texas Instruments, [INA228 — 85-V, 20-Bit Digital Power Monitor](https://www.ti.com/product/INA228).

[2] Texas Instruments, [INA229 — 85-V, 20-Bit SPI Power Monitor](https://www.ti.com/product/INA229).

[3] Texas Instruments, [INA238 — 85-V, 16-Bit Digital Power Monitor](https://www.ti.com/product/INA238).

[4] Texas Instruments, [INA239 — 85-V, 16-Bit SPI Power Monitor](https://www.ti.com/product/INA239).

[5] Texas Instruments, [INA226 — 36-V, 16-Bit Current and Power Monitor](https://www.ti.com/product/INA226).

[6] Texas Instruments, [INA260 — Precision Digital Current and Power Monitor With Integrated Shunt](https://www.ti.com/product/INA260).

[7] Texas Instruments, [INA700 — 40-V Integrated-Shunt Digital Power Monitor](https://www.ti.com/product/INA700).

[8] Texas Instruments, [INA745B — 40-V Integrated-Shunt Power Monitor](https://www.ti.com/product/INA745B).

[9] Texas Instruments, [INA780B — 85-V Integrated-Shunt Power Monitor](https://www.ti.com/product/INA780B).

[10] Texas Instruments, [TMCS1101 — Hall-Effect Current Sensor](https://www.ti.com/product/TMCS1101).

[11] Texas Instruments, [TMCS1123 — 250-kHz Hall-Effect Current Sensor](https://www.ti.com/product/TMCS1123).

[12] Texas Instruments, [TMCS1133 — 1-MHz Hall-Effect Current Sensor](https://www.ti.com/product/TMCS1133).

[13] Allegro MicroSystems, [ACS772 — 200-kHz Hall-Effect Current Sensor](https://www.allegromicro.com/en/products/sense/current-sensor-ics/integrated-current-sensors/acs772).

[14] Allegro MicroSystems, [ACS773 — 200-kHz Hall-Effect Current Sensor](https://www.allegromicro.com/en/products/sense/current-sensor-ics/integrated-current-sensors/acs773).
