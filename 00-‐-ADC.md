# Analog-to-Digital Converters (ADCs)
> [!WARNING]
>
> Initially, we explored **high-precision, high-speed SAR ADCs** to develop our own current-sensing circuit for the robotic dog. Our goal was to achieve high **sampling speed, resolution, low latency, and power efficiency** while maintaining flexibility over the current measurement process.
>
> However, after evaluating the additional circuitry, signal conditioning, calibration, and implementation complexity required, we decided to use a **dedicated current-sensor IC** instead. These devices provide a more straightforward, nearly **plug-and-play solution**, reducing development time and hardware complexity.
>
> Although we will no longer pursue a custom SAR ADC-based current sensor, this page will remain as a **technical reference** for future development, should we need to implement ADCs for other applications within the robotic dog.

## 1. How Does an ADC Work?

An **Analog-to-Digital Converter (ADC)** converts a continuous analog voltage into a digital number that a microcontroller, FPGA, or processor can understand.

For example, suppose a Teensy reads an analog sensor operating between **0 V and 3.3 V** using a **12-bit ADC**.

<div align="center">

```mermaid
flowchart LR
    A["Sensor<br/>Analog Input: 1.65 V"] --> B["12-bit ADC<br/>Conversion"] --> C["Digital Output<br/>2048"]
    style A fill:#d3f2ef,stroke:#078b80,color:#123
    style B fill:#edf0f4,stroke:#64748b,color:#123
    style C fill:#dbeafe,stroke:#2563eb,color:#123
```

*Figure 1: Analog-to-digital conversion from sensor voltage to a digital value.*

</div>

A 12-bit ADC represents **2¹² = 4096 discrete levels**, from **0 to 4095**. Its approximate voltage resolution (one least significant bit, or LSB) is:

```text
Resolution = Reference voltage / 2^N
           = 3.3 V / 4096
           ≈ 0.000806 V = 0.806 mV per LSB
```

Therefore, an input of **1.65 V** corresponds to approximately **2048** (depending on the ADC's transfer function and rounding).

> **Important:** Resolution is not the same as accuracy. A 16-bit converter offers more possible codes, but real-world measurement accuracy also depends on noise, reference-voltage stability, linearity, electrical interference, and signal conditioning.

---

## 2. Main Types of ADCs

The diagrams below are linked from **Analog Devices (a semiconductor manufacturer)** and accompanied by short explanations, advantages, disadvantages, applications, and further reading. The images are illustrative; internal implementations vary among devices.

### 2.1 SAR (Successive Approximation Register)


<table>
<tr>
<td width="36%" align="center" valign="top">
<img src="https://github.com/user-attachments/assets/9feff989-d24c-43fa-902c-f3e1953116fa" alt="Analog Devices: basic SAR ADC architecture" width="270" /><br/>
<sub>Diagram: Analog Devices</sub>
</td>
<td valign="top">
A <b>SAR ADC</b> uses a comparator and an internal DAC to perform a <b>binary search</b>, progressively determining the digital value of the sampled analog voltage.<br/><br/>
<strong>Benefits:</strong> Good speed, low-to-moderate power use, reasonable cost, and straightforward microcontroller integration.<br/><br/>
<strong>Cons:</strong> Input noise and source impedance matter; sufficient acquisition time and a stable reference are required.<br/><br/>
<strong>Applications:</strong> Robotics, battery monitoring, motor-current sensing, and general sensor acquisition.<br/><br/>
<a href="https://en.wikipedia.org/wiki/Successive-approximation_ADC">Wikipedia — SAR ADC</a> · <a href="https://www.analog.com/en/resources/analog-dialogue/articles/the-right-adc-architecture.html">Manufacturer explanation</a>
</td>
</tr>
</table>

### 2.2 Sigma-Delta (ΔΣ)

<table>
<tr>

<td width="36%" align="center" valign="top">
<img src="https://github.com/user-attachments/assets/beb262d2-a36a-480c-b386-2749258b4fdb" alt="Analog Devices: first-order sigma-delta ADC architecture" width="270" /><br/>
<sub>Diagram: Analog Devices</sub>
</td>
<td valign="top">
A <b>Sigma-Delta ADC</b> uses high-rate sampling, noise shaping, and digital filtering to produce high-resolution digital measurements.<br/><br/>
<strong>Benefits:</strong> Very good resolution and noise rejection, particularly for low-bandwidth, low-level sensor signals.<br/><br/>
<strong>Cons:</strong> Digital filtering adds latency and settling time; useful output bandwidth may be limited.<br/><br/>
<strong>Applications:</strong> Load cells, strain gauges, thermocouples, audio, and precision measurement.<br/><br/>
<a href="https://en.wikipedia.org/wiki/Delta-sigma_modulation">Wikipedia — Sigma-Delta</a> · <a href="https://www.analog.com/en/resources/analog-dialogue/articles/the-right-adc-architecture.html">Manufacturer explanation</a>
</td>
</tr>
</table>

### 2.3 Flash ADC


<table>
<tr>
<td width="36%" align="center" valign="top">
<img src="https://github.com/user-attachments/assets/d61d7aa8-c458-4e21-a144-d3c5b2835ecb" alt="Analog Devices: Flash ADC comparator and resistor ladder" width="270" /><br/>
<sub>Diagram: Analog Devices</sub>
</td>
<td valign="top">
A <b>Flash ADC</b> compares the input against many reference levels <b>simultaneously</b>, using a resistor ladder and parallel comparators to generate a digital result.<br/><br/>
<strong>Benefits:</strong> Extremely fast conversion and very low latency.<br/><br/>
<strong>Cons:</strong> A conventional N-bit flash converter requires <strong>2^N − 1 comparators</strong>, so component count, power, and cost increase rapidly with resolution.<br/><br/>
<strong>Applications:</strong> Very high-speed oscilloscopes, RF, radar, and wideband instrumentation.<br/><br/>
<a href="https://en.wikipedia.org/wiki/Flash_ADC">Wikipedia — Flash ADC</a> · <a href="https://www.analog.com/en/resources/technical-articles/understanding-flash-adcs.html">Manufacturer explanation</a>
</td>
</tr>
</table>

### 2.4 Pipeline ADC

<table>
<tr>
<td width="36%" align="center" valign="top">
<img src="https://github.com/user-attachments/assets/fdcf6f52-2bf4-4832-abd9-4f6e5e7fbe91" alt="Analog Devices: generalized pipelined ADC stages" width="270" /><br/>
<sub>Diagram: Analog Devices</sub>
</td>
<td valign="top">
A <b>Pipeline ADC</b> splits conversion into multiple stages. Each stage resolves part of the sample while other stages process subsequent samples, allowing high continuous throughput.<br/><br/>
<strong>Benefits:</strong> High sample throughput with useful resolution for broadband signals.<br/><br/>
<strong>Cons:</strong> Pipeline delay, higher design complexity, and often greater power consumption than slower SAR designs.<br/><br/>
<strong>Applications:</strong> Radar, communication receivers, imaging, and high-speed data acquisition.<br/><br/>
<a href="https://en.wikipedia.org/wiki/Analog-to-digital_converter#Pipelined">Wikipedia — ADC overview (Pipeline)</a> · <a href="https://www.analog.com/en/resources/analog-dialogue/articles/the-right-adc-architecture.html">Manufacturer explanation</a>
</td>
</tr>
</table>

### 2.5 Integrating ADC (Dual-Slope)

<table>
<tr>
<td width="36%" align="center" valign="top">
<img src="https://github.com/user-attachments/assets/76f06a64-3d58-4039-9d1f-8979bdcb3978" alt="Analog Devices: dual-slope ADC measurement system block diagram" width="270" /><br/>
<sub>Diagram: Analog Devices (system block diagram)</sub>
</td>
<td valign="top">
A <b>Dual-Slope ADC</b> integrates the unknown input voltage for a fixed interval and then measures how long a known opposite-polarity reference takes to bring the integrator back to zero.<br/><br/>
<strong>Benefits:</strong> Stable DC measurements and excellent rejection of interference, especially 50/60 Hz mains noise when the timing is chosen appropriately.<br/><br/>
<strong>Cons:</strong> Slow conversion rates; not ideal for rapidly changing signals.<br/><br/>
<strong>Applications:</strong> Digital multimeters, laboratory instruments, and precision DC measurement.<br/><br/>
<a href="https://en.wikipedia.org/wiki/Integrating_ADC">Wikipedia — Integrating ADC</a> · <a href="https://wiki.analog.com/university/courses/electronics/electronics-lab-adc">Manufacturer tutorial (Dual-Slope section)</a>
</td>
</tr>
</table>

---
## 3. ADC Comparison Table


> [!WARNING]
> **Approximate values — not guaranteed chip specifications.** The resolution, sampling rate, and power consumption ranges below are broad engineering estimates. Individual chips may fall outside these ranges. **Always check the specific manufacturer's datasheet** before selecting an ADC.

| ADC type | Illustrative resolution | Illustrative output sample rate | Estimated power consumption | Main advantage |
| :--- | :--- | :--- | :--- | :--- |
| **SAR** | ~8–24 bits | ~10 kSPS–10 MSPS | 0.1–50 mW (0.0001–0.05 W) | Balanced speed, precision, and low latency |
| **Sigma-Delta (ΔΣ)** | ~16–24 bits (some devices offer 32-bit output codes) | ~1 SPS–10 MSPS | 0.5–100 mW (0.0005–0.1 W) | High precision and noise rejection |
| **Flash** | ~4–8 bits | ~100 MSPS–10 GSPS | 100–5,000 mW (0.1–5 W) | Extremely low conversion latency |
| **Pipeline** | ~8–16 bits | ~1 MSPS–1 GSPS | 100–4,000 mW (0.1–4 W) | High sustained throughput |
| **Dual-Slope** | ~12–20 bits | ~1–100 SPS | 1–50 mW (0.001–0.05 W) | Stable DC measurements and mains-noise rejection |


**Units:** SPS = samples per second; kSPS = thousand SPS; MSPS = million SPS; GSPS = billion SPS. **Resolution in bits is not a guarantee of effective accuracy (ENOB).** For Sigma-Delta converters, the listed rates refer to **filtered output data rate**, not the much faster internal modulator clock. Dual-Slope rates depend on integration time and the selected noise-rejection period.

**Technical references:** [Analog Devices — ADC Architecture Comparison](https://www.analog.com/en/resources/technical-articles/a-simple-adc-comparison-matrix.html) · [Analog Devices — Choosing an ADC Architecture](https://www.analog.com/en/resources/analog-dialogue/articles/the-right-adc-architecture.html) · [Texas Instruments — SAR and Delta-Sigma ADC Comparison](https://www.ti.com/content/dam/videos/external-videos/en-us/8/3816841626001/6273979670001.mp4/subassets/sar-delta-sigma-adcs-understanding-basic-operation-presentation.pdf)

---

## 4. Why Are There So Many Different ADC Types?

Different ADC architectures exist because **speed, resolution, power consumption, cost, and latency** cannot all be maximized simultaneously. Consider these three engineering scenarios (all numbers below are **illustrative design targets, not required specifications**):

> [!NOTE]
> ### Scenario A — Robotic Dog Monitoring Battery Voltage
>Suppose the battery voltage changes slowly enough that **100–1,000 measurements/second** and **12-bit resolution** are sufficient. A **SAR ADC** is a practical choice because it offers quick measurements without needing a high-power, high-speed converter. A voltage divider, correct reference, and filtering still matter; the ADC input must stay within its rated range.

> [!NOTE]
> ### Scenario B — Robotic dog measuring small force changes with a load cell
>Suppose the system needs about **80–1,000 filtered measurements/second** and a converter with **24-bit nominal output resolution**. A **Sigma-Delta ADC** with a suitable programmable-gain amplifier can help resolve small bridge-sensor signals and reject noise. **24-bit output does not mean 24 noise-free or accurate bits**; check the effective noise-free resolution, filter settling time, and actual load-cell bandwidth.


> [!NOTE]
> ### Scenario C — FPGA capturing a high-bandwidth signal
>Suppose a signal contains useful frequencies up to **100 MHz**. Under ideal band-limited sampling assumptions, the sample rate must exceed **200 MSPS** to satisfy the Nyquist criterion; real designs often require additional margin and anti-alias filtering. A **Pipeline ADC** (or another appropriate high-speed converter) may be suitable for this throughput. The complete analog front end, clock jitter, FPGA interface, and ADC latency also affect the design.

> **Design Reminder:** SAR ADCs were initially considered for the robotic dog's custom current-sensing circuit because of their balance of speed, resolution, low latency, and power efficiency. However, a dedicated current-sensor IC was selected as the preferred approach due to its simpler integration and reduced external circuitry. SAR ADCs remain an option for future analog sensing applications where their characteristics may be beneficial.


---

## 5. ADC Fundamentals and Design Considerations

Selecting an ADC architecture is only part of designing reliable sensor acquisition. The following fundamentals explain how to evaluate actual measurement quality, timing, and data handling for our robotic dog.

| Topic | What it means | Why it matters |
| :--- | :--- | :--- |
| **1. Resolution (Bits)** | Number of possible digital levels | Determines the nominal size of each voltage step |
| **2. Accuracy vs. Precision** | Closeness to the true value vs. repeatability | Consistent readings can still be wrong |
| **3. Sampling Rate** | Measurements acquired per second | Determines how rapidly changing signals are observed |
| **4. Aliasing & Nyquist** | High-frequency content appearing at false lower frequencies | Helps prevent misleading measurements |
| **5. Noise & ENOB** | Interference and effective converter resolution | Advertised bit count may overstate useful detail |
| **6. Reference Voltage (Vref)** | Reference establishing the measurement scale | Reference drift can alter reported values |
| **7. Input Range & Impedance** | Permitted input voltages and source loading | Protects hardware and allows accurate settling |
| **8. Conversion Time & Latency** | Acquisition-to-result and end-to-end delays | Affects real-time sensor feedback |
| **9. Calibration & ADC Errors** | Offset, gain, and nonlinearity | Helps identify and reduce measurement errors |
| **10. Buffering & Data Integrity** | Storage and transfer of ADC results | Helps avoid dropped samples and stale data |

### 5.1 Resolution (Bits)

A converter with **N bits** produces **2^N possible output codes**. For an ideal unipolar converter spanning 0 to Vref, the nominal voltage step is:

```text
Number of codes = 2^N
LSB size ≈ Vref / 2^N

12-bit example at 3.3 V:
Codes = 2^12 = 4096 (0 through 4095)
LSB ≈ 3.3 / 4096 = 0.000806 V = 0.806 mV
```

> **Note:** More bits provide smaller *nominal* steps, not necessarily better accuracy. Real noise and nonlinearity can obscure the extra codes.

**Wikipedia:** [Analog-to-digital converter — Resolution](https://en.wikipedia.org/wiki/Analog-to-digital_converter#Resolution)

### 5.2 Accuracy vs. Precision

**Accuracy** means closeness to the true value; **precision** means repeatability. A sensor can consistently report the wrong number (precise but inaccurate).

| Actual voltage | Repeated readings | Interpretation |
| :--- | :--- | :--- |
| 2.500 V | 2.498, 2.500, 2.501 V | Accurate and precise |
| 2.500 V | 2.599, 2.600, 2.601 V | Precise but inaccurate |
| 2.500 V | 2.450, 2.500, 2.550 V | Correct mean, poor precision |

```text
Error = Measured value - Reference value
Percent error = |Error| / |Reference value| × 100%

2.600 V instead of 2.500 V → 4% error
```

> **Warning:** Averaging repeatable measurements does not remove a fixed calibration error.

**Wikipedia:** [Accuracy and precision](https://en.wikipedia.org/wiki/Accuracy_and_precision)

### 5.3 Sampling Rate

The **sampling rate (Fs)** is how many measurements the ADC acquires each second. The time between samples is the **sampling period (Ts)**.

```text
Ts = 1 / Fs

At Fs = 10,000 samples/s (10 kSPS):
Ts = 1 / 10,000 s = 100 microseconds
```

| Sample rate | Time between samples |
| :--- | :--- |
| 100 SPS | 10 ms |
| 1 kSPS | 1 ms |
| 10 kSPS | 100 µs |
| 100 kSPS | 10 µs |
| 1 MSPS | 1 µs |

> **Note:** Sensor sampling and master-controller reporting are separate. For example, a Teensy may sample at **10 kSPS** but send processed results at **100 updates/second**; this is a design example, not a final project requirement.

**Wikipedia:** [Sampling (signal processing)](https://en.wikipedia.org/wiki/Sampling_(signal_processing))

### 5.4 Aliasing & Nyquist

**Aliasing** makes fast signal changes appear as misleading lower-frequency changes when a signal is sampled too slowly. For ideal reconstruction of a strictly band-limited signal, the sampling rate must exceed twice the highest signal frequency.

```text
Fs > 2 × Fmax

For a highest signal frequency of 1,000 Hz:
Fs > 2,000 samples/s
```

For example, a **900 Hz** sinusoid sampled at **1,000 SPS** can masquerade as a **100 Hz** sinusoid.

> **Warning:** Use appropriate **analog anti-alias filtering before the ADC**. Digital filtering after sampling cannot reliably undo frequencies that have already aliased into the band of interest. Nyquist is a theoretical limit; practical filters often require additional sampling margin.

**Wikipedia:** [Aliasing](https://en.wikipedia.org/wiki/Aliasing) · [Nyquist–Shannon sampling theorem](https://en.wikipedia.org/wiki/Nyquist%E2%80%93Shannon_sampling_theorem)

### 5.5 Noise & Effective Number of Bits (ENOB)

Electrical noise, clock jitter, and distortion can reduce the usable resolution of an ADC. **ENOB** describes the effective resolution under specified test conditions; it is not necessarily the same as the physical output bit count.

```text
ENOB = (SINAD - 1.76 dB) / 6.02 dB

For SINAD = 62 dB:
ENOB ≈ (62 - 1.76) / 6.02 ≈ 10 bits
```

This common relationship is based on a **full-scale sinusoidal test** and must not be applied indiscriminately to DC sensor accuracy.

> **Important:** Motor drivers, PWM switching, power rails, and wiring can introduce interference. Consider grounding, short analog return paths, analog filtering, and decoupling. Averaging can help with random uncorrelated noise, but not every error type.

**Wikipedia:** [Effective number of bits](https://en.wikipedia.org/wiki/Effective_number_of_bits)

### 5.6 Reference Voltage (Vref)

The **reference voltage** determines the ADC's conversion scale. If the reference changes while the sensor voltage stays the same, the digital code can change.

```text
Approximate ideal code = (Vin / Vref) × 2^N
(Quantized and limited to the converter's valid code range)

For Vin = 1.65 V, 12-bit ADC:
Vref = 3.3 V → approximately 2048
Vref = 3.2 V → approximately 2112
```

> **Warning:** Do not assume a nominal 3.3 V supply is an accurate or noise-free reference. Consult the chip datasheet for its actual reference arrangement, tolerance, and recommended decoupling. Ratiometric measurement can help when the sensor and ADC reference share the same source.

**Wikipedia:** [Voltage reference](https://en.wikipedia.org/wiki/Voltage_reference)

### 5.7 Input Range & Source Impedance

ADC inputs must remain within their specified voltage ranges. A **voltage divider**, amplifier, or protection circuit may be needed to condition a sensor signal. SAR ADC inputs also need enough acquisition time for their sample-and-hold capacitor to settle.

```text
Voltage divider: Vout = Vin × R2 / (R1 + R2)

Vin = 16.8 V, R1 = 47 kΩ, R2 = 10 kΩ:
Vout ≈ 16.8 × 10 / 57 ≈ 2.95 V
```

> **Warning:** Verify the **maximum** input including transients and resistor tolerances, not just nominal battery voltage. Very high divider resistance saves current but increases source impedance and may cause SAR acquisition error. Check ADC input specifications and input-protection requirements.

**Wikipedia:** [Voltage divider](https://en.wikipedia.org/wiki/Voltage_divider) · [Input impedance](https://en.wikipedia.org/wiki/Input_impedance)

### 5.8 Conversion Time & Latency

**Acquisition time** is the interval required for the sampling circuit to settle; **conversion time** is the time needed to generate a digital result. **End-to-end latency** includes any additional processing, buffering, scheduling, and communication delays.

```text
Illustrative serial timing only:
Acquisition           5 µs
Conversion           10 µs
Processing           20 µs
Communication       100 µs
-------------------------
Total               135 µs
```

> **Note:** These are hypothetical numbers, **not measured Teensy specifications**. Stages can overlap, so the simple sum is not always the real system latency. Also distinguish ADC throughput (samples/s) from latency (time for one result).

**Wikipedia:** [Latency (engineering)](https://en.wikipedia.org/wiki/Latency_(engineering))

### 5.9 Calibration & ADC Errors

ADC measurements may contain **offset error** (constant shift), **gain error** (incorrect slope), **INL** (integral nonlinearity), **DNL** (differential nonlinearity), and temperature-dependent errors. Calibration can correct some predictable errors.

```text
Offset-only correction:
Corrected reading = Measured reading - Measured offset

Example: 2.050 V measured for a 2.000 V reference
Offset = +0.050 V
Corrected = 2.050 - 0.050 = 2.000 V
```

> **Important:** A single-point offset calibration cannot fix gain error or nonlinearities. Calibrate the complete measurement chain where possible: sensor, analog front end, reference, and ADC. Check whether recalibration is needed across temperature.

**Wikipedia:** [Calibration](https://en.wikipedia.org/wiki/Calibration) · [Integral nonlinearity](https://en.wikipedia.org/wiki/Integral_nonlinearity)

### 5.10 Buffering & Data Integrity

ADC results may arrive faster than they can be processed or transmitted. **Circular buffers**, **double buffering**, and **DMA** (if supported by the target hardware) can reduce data loss and CPU overhead. Timestamping and sequence numbers help detect stale or missing transmitted measurements.

```text
Raw payload rate = Sample rate × Bits per stored sample × Channels

4 channels × 10,000 samples/s/channel × 16 stored bits/sample
= 640,000 bits/s
= 80,000 bytes/s (about 78.1 KiB/s)
```

The example above excludes packet headers, retransmissions, timestamps, and other communication overhead.

> **Warning:** Buffer overflow or missed acquisition deadlines can drop samples even when a communication packet arrives successfully. Define what happens during overload and which measurements take priority.

> **Project note:** Teensies can sample sensors locally and send summaries or selected events to the master. A lower reporting rate is useful only when it preserves the time-critical information the master needs.

**Wikipedia:** [Circular buffer](https://en.wikipedia.org/wiki/Circular_buffer) · [Direct memory access](https://en.wikipedia.org/wiki/Direct_memory_access)


### 5.11 Project Takeaway

SAR ADCs offer a practical balance of sampling speed, resolution, low latency, and power consumption, making them suitable for a variety of robotic sensing applications. However, developing a custom current-sensing circuit would require additional components for signal conditioning, protection, calibration, and accurate data acquisition.

For the robotic dog, we decided to use a **dedicated current-sensor IC** to simplify hardware integration and reduce development complexity. Although SAR ADCs are no longer the preferred approach for current monitoring, they remain a potential option for future applications requiring high-speed or high-resolution analog measurements.

This page will remain as a technical reference for future electrical development and ADC selection.


## 6. High-Resolution SAR ADC Selection and Trade Analysis

Selecting a SAR ADC requires evaluating resolution, sampling frequency, power consumption, communication interface, physical packaging, and overall implementation cost. For the robotic dog, the ADC must also support voltage and current monitoring through appropriate signal conditioning while maintaining sufficiently low latency for real-time measurements.

### 6.1 Can a SAR ADC Function as a Current Sensor?

An ADC **measures voltage, not current directly**. However, a SAR ADC can be used as part of a current-sensing circuit if a sensing component first converts current into a voltage. For the robotic dog, this makes it possible to monitor motor current, battery current, and power consumption using the same general data-acquisition architecture.

| Method | Description | Benefits | Limitations |
|---|---|---|---|
| Shunt resistor | Measures the voltage drop across a known resistance | Low cost, fast response, accurate with suitable conditioning | Dissipates heat, adds voltage drop, may require amplification |
| Hall-effect current sensor | Converts the magnetic field caused by current into a measurable signal | Galvanic isolation is possible; low insertion loss | Offset, drift, noise, and bandwidth depend on the device |

For example, suppose a motor draws **20 A** through a **1 mΩ** shunt resistor:

\[
V_{shunt}=I\times R_{shunt}=20\times0.001=0.020\text{ V}=20\text{ mV}
\]

If a current-sense amplifier provides a gain of 100:

\[
V_{ADC}=V_{shunt}\times100=0.020\times100=2.0\text{ V}
\]

The Teensy can reconstruct the current from the digitized voltage:

\[
I=\frac{V_{ADC}}{Gain\times R_{shunt}}=\frac{2.0}{100\times0.001}=20\text{ A}
\]

**Benefits:** High-speed SAR ADCs can acquire rapid changes in motor current and provide data for power monitoring, diagnostics, and control feedback.

**Cons:** Accuracy also depends on shunt tolerance, amplifier offset and gain, temperature, noise, and reference stability. The current-sense amplifier must tolerate the common-mode voltage of the circuit being monitored.

> **Important:** An ADC and Teensy software should not be the only overcurrent protection. Critical faults should also have dedicated hardware protection, such as a gate-driver fault input or comparator.

---

### 6.2 High-Resolution SAR ADC Trade Analysis

The following chips were selected based on high resolution, high sampling frequency, low conversion latency, and potential integration with Teensy microcontrollers. **All five are SAR ADCs**; none can directly accept a 24 V analog input without an appropriate analog front end.

| Chip | Resolution | Maximum Sampling Rate | Channels | Package Type | Pin / Ball Count | Example Supply / Reference Configuration | Estimated Chip Cost (USD) |
|---|---:|---:|---:|---|---:|---|---:|
| [AD4630-24](https://www.analog.com/en/products/ad4630-24.html) | 24-bit | 2 MSPS per channel | 2 simultaneous | CSP-BGA | 64 balls | ~5.4 V analog, 1.8 V core, I/O supply per interface; external reference | $80–100 |
| [LTC2380-24](https://www.analog.com/en/products/ltc2380-24.html) | 24-bit | 2 MSPS | 1 | MSOP / DFN | 16 | 2.5 V supply, 3.3 V digital interface, 5 V reference | $50–105 |
| [AD4020](https://www.analog.com/en/products/ad4020.html) | 20-bit | 1.8 MSPS | 1 | MSOP / LFCSP | 10 | 1.8 V core, 3.3 V digital interface, 5 V reference | $35–75 |
| [ADS8900B](https://www.ti.com/product/ADS8900B) | 20-bit | 1 MSPS | 1 | VQFN | 24 | 5 V analog, 3.3 V digital interface, 5 V reference | $55–75 |
| [ADS9110](https://www.ti.com/product/ADS9110) | 18-bit | 2 MSPS | 1 | VQFN | 24 | 1.8 V supplies, reference per datasheet, level shifting if needed | $30–45 |

*Table 6: High-resolution SAR ADC comparison. Prices are rough small-quantity budgeting estimates, **not current distributor quotes**. Supply values are illustrative design targets and must be checked against the selected ordering code and datasheet. ADC supply voltage is **not** the same as the voltage the board can measure.*

**Package considerations:** MSOP packages have exposed leads and are generally easier to prototype or rework. DFN, LFCSP, and VQFN packages require suitable PCB footprints and surface-mount assembly. BGA places solder connections beneath the chip, increasing board fabrication, assembly, inspection, and rework complexity.

**Note:** Higher resolution does not necessarily mean higher accuracy. Effective number of bits (ENOB), sensor noise, reference stability, amplifier performance, calibration, and PCB layout determine the actual precision of the complete measurement chain. Maximum ADC sampling speed also does not guarantee that a Teensy can sustain the same rate over its chosen SPI connection.

### 6.3 Individual SAR ADC Evaluation

#### 6.3.1 AD4630-24 — Highest Performance

**Manufacturer:** Analog Devices  
**Chip / Datasheet:** [AD4630-24](https://www.analog.com/en/products/ad4630-24.html)

The AD4630-24 is a dual-channel, 24-bit SAR ADC capable of simultaneously sampling two channels at 2 MSPS per channel. It is useful when two analog signals must be measured at the same instant.

**Benefits:** Two simultaneous channels, high sampling rate, high nominal resolution, and a configurable high-speed serial interface.

**Cons:** Its 64-ball BGA package increases PCB complexity, and the high-speed digital interface may require careful hardware design. It is also relatively expensive for routine battery monitoring.

**Project Application:** Synchronized voltage and current measurements, precision instrumentation, and high-speed data acquisition.

**Assessment:** Strongest channel performance, but difficult to justify unless synchronized high-speed measurements are required.

#### 6.3.2 LTC2380-24 — High-Resolution Alternative

**Manufacturer:** Analog Devices  
**Chip / Datasheet:** [LTC2380-24](https://www.analog.com/en/products/ltc2380-24.html)

The LTC2380-24 is a single-channel, 24-bit SAR ADC capable of 2 MSPS operation. Its optional digital averaging filter can improve noise performance when a lower output rate is acceptable.

**Benefits:** High nominal resolution, fast SAR conversion, SPI-compatible communication, and comparatively accessible 16-pin packaging.

**Cons:** Higher cost, external reference and analog driver requirements, and one measurement channel. Digital averaging trades output rate for noise improvement.

**Project Application:** Precision current sensing and high-resolution voltage acquisition.

**Assessment:** A candidate when 24-bit nominal resolution is necessary without BGA assembly.

#### 6.3.3 AD4020 — Balanced Performance

**Manufacturer:** Analog Devices  
**Chip / Datasheet:** [AD4020](https://www.analog.com/en/products/ad4020.html)

The AD4020 is a 20-bit SAR ADC capable of 1.8 MSPS. Its Easy Drive analog input architecture can simplify input-driver design compared with some other high-speed precision ADCs.

**Benefits:** Low latency, high sampling speed, SPI-compatible digital communication, and relatively accessible 10-pin packaging.

**Cons:** Single-channel operation, external reference requirements, and additional front-end circuitry for 24 V or motor-current measurement.

**Project Application:** Motor-current sensing, battery monitoring, and high-speed analog measurements.

**Assessment:** One of the most balanced candidates for evaluation in the robotic dog.

#### 6.3.4 ADS8900B — General Precision Acquisition

**Manufacturer:** Texas Instruments  
**Chip / Datasheet:** [ADS8900B](https://www.ti.com/product/ADS8900B)

The ADS8900B is a 20-bit SAR ADC capable of 1 MSPS. Its integrated reference buffer and enhanced SPI interface can simplify some aspects of the supporting circuitry.

**Benefits:** High resolution, no pipeline latency, integrated reference buffer, and configurable digital interface.

**Cons:** Lower maximum sampling speed than the 2 MSPS alternatives, one channel, and VQFN assembly requirements.

**Project Application:** Battery-voltage measurement, current monitoring, and precision sensor acquisition.

**Assessment:** A strong candidate when 1 MSPS is sufficient.

#### 6.3.5 ADS9110 — High-Speed Alternative

**Manufacturer:** Texas Instruments  
**Chip / Datasheet:** [ADS9110](https://www.ti.com/product/ADS9110)

The ADS9110 is an 18-bit SAR ADC capable of 2 MSPS. It prioritizes high throughput and predictable conversion timing over maximum nominal resolution.

**Benefits:** Fast acquisition, low conversion latency, and an enhanced SPI interface.

**Cons:** Lower nominal resolution than the other candidates, digital logic-level considerations, and VQFN assembly requirements.

**Project Application:** Time-sensitive current measurements and high-speed analog acquisition.

**Assessment:** A practical option when sampling speed is more important than 20–24-bit nominal resolution.

---

### 6.4 Measuring 0–24 V Using a SAR ADC

Most high-resolution SAR ADCs cannot directly accept a 24 V input. An analog front end must first scale and protect the measured signal. A resistor voltage divider is a simple method for measuring a ground-referenced battery voltage, followed by filtering and an appropriate ADC input driver.

#### 6.4.1 Voltage Measurement Architecture

```mermaid
flowchart LR
    A["Battery Voltage<br/>0–24 V"] --> B["Voltage Divider<br/>24 V → 3.43 V"]
    B --> C["Input Protection<br/>Filter / Buffer"]
    C --> D["SAR ADC<br/>Digital Conversion"]
    D --> E["Teensy<br/>Voltage Calculation"]

    classDef input fill:#d7f4f0,stroke:#23a99b,color:#111827,stroke-width:1.5px;
    classDef process fill:#eceff3,stroke:#8b96a8,color:#111827,stroke-width:1.5px;
    classDef output fill:#dce9ff,stroke:#548cff,color:#111827,stroke-width:1.5px;
    class A input;
    class B,C,D process;
    class E output;
```

*Figure 6: Analog-to-digital conversion of a scaled battery voltage, using the same left-to-right block-diagram style as the earlier ADC example.*

A simplified resistor-divider circuit is shown below:

```text
             Battery Voltage
                 0–24 V
                    |
                 [ R1 ]  120 kΩ
                    |
                    +----------> Filter / ADC Input Driver
                    |                 (Vout)
                 [ R2 ]   20 kΩ
                    |
                   GND
```

*Figure 7: Conceptual voltage divider. This is not a complete protected ADC-input schematic.*

**Important:** The divider node is **not** necessarily connected directly to an ADC pin. Differential ADCs may require a suitable single-ended-to-differential driver and a defined common-mode voltage. Protection must also account for startup, reverse connections, regenerative braking, and motor switching transients.

#### 6.4.2 Voltage Divider Calculation

The divider equation is:

\[
V_{out}=V_{in}\times\frac{R_2}{R_1+R_2}
\]

Assuming a **24 V** battery voltage, **120 kΩ** for R1, and **20 kΩ** for R2:

\[
V_{out}=24\times\frac{20,000}{120,000+20,000}=\boxed{3.429\text{ V}}
\]

The Teensy reconstructs the original battery voltage using:

\[
V_{in}=V_{out}\times\frac{R_1+R_2}{R_2}=V_{out}\times7
\]

For a measured divider voltage of 3.429 V:

\[
V_{in}=3.429\times7\approx24.003\text{ V}
\]

The small difference is caused by rounding.

#### 6.4.3 Maximum Measurement Range

Assuming the **conditioned ADC measurement span** is 0–5 V, the ideal maximum battery voltage represented by this divider is:

\[
V_{in(max)}=5\times\frac{120,000+20,000}{20,000}=\boxed{35\text{ V}}
\]

| Battery Voltage | Divider Output |
|---:|---:|
| 0 V | 0 V |
| 12 V | 1.714 V |
| 24 V | 3.429 V |
| 28 V | 4.000 V |
| 30 V | 4.286 V |
| 35 V | 5.000 V |

*Table 7: Ideal voltage-divider output for different input voltages.*

**Benefits:** Low cost, simple calculations, and the ability to measure voltages above the ADC's direct input range.

**Cons:** Resistor tolerance and thermal drift reduce accuracy; the voltage signal is attenuated; higher resistor values increase source impedance and susceptibility to noise; and the divider continuously drains a small amount of battery current.

> **Warning:** **35 V is an ideal full-scale mapping, not a safe input-voltage rating.** Voltage spikes can exceed the measurement span or ADC absolute maximum ratings. Use appropriate transient suppression, current limiting, and protection; validate the design for battery and motor-driver fault conditions.

#### 6.4.4 Voltage Divider Power Consumption

Current flowing through the divider at 24 V:

\[
I_{divider}=\frac{V_{in}}{R_1+R_2}=\frac{24}{140,000}\approx0.171\text{ mA}
\]

Total divider power:

\[
P=V_{in}\times I_{divider}=24\times0.0001714\approx\boxed{4.11\text{ mW}}
\]

The equivalent output resistance is:

\[
R_{source}=R_1\parallel R_2=\frac{120,000\times20,000}{140,000}\approx\boxed{17.14\text{ k}\Omega}
\]

**Note:** This source resistance can be too high for a high-speed SAR ADC sampling input to settle accurately. An appropriately selected buffer amplifier, input RC filter, or dedicated ADC driver may be required. Lower resistor values reduce the source impedance but increase battery drain.

---

### 6.5 Measuring Motor Current Using a SAR ADC

To measure current, the circuit must first produce a voltage proportional to current. A common implementation uses a low-value shunt resistor and current-sense amplifier. The amplifier then drives the SAR ADC, and the Teensy converts the digital result back into amperes.

#### 6.5.1 Current Measurement Architecture

```mermaid
flowchart LR
    A["Motor Current<br/>0–50 A"] --> B["Shunt Resistor<br/>0–50 mV"]
    B --> C["Current-Sense Amplifier<br/>0–5 V"]
    C --> D["SAR ADC<br/>Digital Conversion"]
    D --> E["Teensy<br/>Current Calculation"]

    classDef input fill:#d7f4f0,stroke:#23a99b,color:#111827,stroke-width:1.5px;
    classDef process fill:#eceff3,stroke:#8b96a8,color:#111827,stroke-width:1.5px;
    classDef output fill:#dce9ff,stroke:#548cff,color:#111827,stroke-width:1.5px;
    class A input;
    class B,C,D process;
    class E output;
```

*Figure 8: Conversion of motor current into a digital reading using a shunt resistor, amplifier, and SAR ADC.*

This diagram shows the **measurement signal path**. The physical shunt is installed **in series with the current path**, and the amplifier measures the small differential voltage across it. It is not installed as a parallel branch carrying all motor current.

#### 6.5.2 Current Measurement Calculation

Assume a shunt resistance of **1 mΩ** and an amplifier gain of **100**:

\[
V_{ADC}=I\times R_{shunt}\times Gain
\]

For a current of **20 A**:

\[
V_{ADC}=20\times0.001\times100=\boxed{2.0\text{ V}}
\]

The Teensy reconstructs current using:

\[
I=\frac{V_{ADC}}{R_{shunt}\times Gain}
\]

| Current | Shunt Voltage | Ideal Amplifier Output |
|---:|---:|---:|
| 0 A | 0 mV | 0 V |
| 5 A | 5 mV | 0.5 V |
| 10 A | 10 mV | 1.0 V |
| 20 A | 20 mV | 2.0 V |
| 30 A | 30 mV | 3.0 V |
| 40 A | 40 mV | 4.0 V |
| 50 A | 50 mV | 5.0 V |

*Table 8: Idealized current measurements using a 1 mΩ shunt and gain of 100. Real amplifiers have offset, bandwidth, output-swing, and common-mode limits.*

#### 6.5.3 Shunt Resistor Power Dissipation

The shunt dissipates heat according to:

\[
P_{shunt}=I^2\times R_{shunt}
\]

At **20 A**:

\[
P_{shunt}=20^2\times0.001=\boxed{0.4\text{ W}}
\]

At **50 A**:

\[
P_{shunt}=50^2\times0.001=\boxed{2.5\text{ W}}
\]

**Benefits:** High-speed motor-current monitoring, stall detection, load analysis, and estimation of electrical power when paired with voltage measurements.

**Cons:** Shunt heating and voltage loss, amplifier offset and bandwidth errors, temperature dependence, switching noise, and extra analog circuitry. Select shunt power rating and Kelvin connections for the actual continuous and peak currents.

> **Important:** Battery current, motor supply current, and individual motor-phase current are **not interchangeable**. Motor phase-current feedback may require synchronized sampling with PWM and multiple acquisition channels. High-side current-sense amplifiers must tolerate the actual bus common-mode voltage, including transients. Bidirectional regenerative current may also require a bipolar or offset measurement scheme.