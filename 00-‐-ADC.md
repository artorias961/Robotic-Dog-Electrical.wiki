# Analog-to-Digital Converters (ADCs)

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
<img src="https://www.analog.com/en/_/media/images/analog-dialogue/en/volume-39/number-2/articles/the-right-adc-architecture/adc_application-02.gif" alt="Analog Devices: basic SAR ADC architecture" width="270" /><br/>
<sub>Diagram: Analog Devices</sub>
</td>
<td valign="top">
A **SAR ADC** uses a comparator and an internal DAC to perform a **binary search**, progressively determining the digital value of the sampled analog voltage.<br/><br/>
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
<img src="https://www.analog.com/en/_/media/images/analog-dialogue/en/volume-39/number-2/articles/the-right-adc-architecture/adc_application-07.gif" alt="Analog Devices: first-order sigma-delta ADC architecture" width="270" /><br/>
<sub>Diagram: Analog Devices</sub>
</td>
<td valign="top">
A **Sigma-Delta ADC** uses high-rate sampling, noise shaping, and digital filtering to produce high-resolution digital measurements.<br/><br/>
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
<img src="https://www.analog.com/en/_/media/analog/en/landing-pages/technical-articles/understanding-flash-adcs/810fig01.gif" alt="Analog Devices: Flash ADC comparator and resistor ladder" width="270" /><br/>
<sub>Diagram: Analog Devices</sub>
</td>
<td valign="top">
A **Flash ADC** compares the input against many reference levels **simultaneously**, using a resistor ladder and parallel comparators to generate a digital result.<br/><br/>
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
<img src="https://www.analog.com/en/_/media/images/analog-dialogue/en/volume-39/number-2/articles/the-right-adc-architecture/adc_application-15.gif" alt="Analog Devices: generalized pipelined ADC stages" width="270" /><br/>
<sub>Diagram: Analog Devices</sub>
</td>
<td valign="top">
A **Pipeline ADC** splits conversion into multiple stages. Each stage resolves part of the sample while other stages process subsequent samples, allowing high continuous throughput.<br/><br/>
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
<img src="https://www.analog.com/en/_/media/analog/en/landing-pages/design-notes/precise-calibration-of-dualslope-adcs/4539fig01.gif" alt="Analog Devices: dual-slope ADC measurement system block diagram" width="270" /><br/>
<sub>Diagram: Analog Devices (system block diagram)</sub>
</td>
<td valign="top">
A **Dual-Slope ADC** integrates the unknown input voltage for a fixed interval and then measures how long a known opposite-polarity reference takes to bring the integrator back to zero.<br/><br/>
<strong>Benefits:</strong> Stable DC measurements and excellent rejection of interference, especially 50/60 Hz mains noise when the timing is chosen appropriately.<br/><br/>
<strong>Cons:</strong> Slow conversion rates; not ideal for rapidly changing signals.<br/><br/>
<strong>Applications:</strong> Digital multimeters, laboratory instruments, and precision DC measurement.<br/><br/>
<a href="https://en.wikipedia.org/wiki/Integrating_ADC">Wikipedia — Integrating ADC</a> · <a href="https://wiki.analog.com/university/courses/electronics/electronics-lab-adc">Manufacturer tutorial (Dual-Slope section)</a>
</td>
</tr>
</table>

---

**Key takeaway:** **SAR** balances speed and efficiency; **Sigma-Delta** emphasizes resolution and noise rejection; **Flash** emphasizes minimum conversion latency; **Pipeline** emphasizes high sample throughput; and **Dual-Slope** emphasizes stable low-frequency or DC measurement.

> **Wiki note:** GitHub's Markdown renderer supports Mermaid and HTML tables, but some wiki engines sanitize HTML or do not render Mermaid. The manufacturer images are referenced by external URLs, so their display depends on the manufacturer's hosting and whether the wiki permits remote images. If the images fail to load, download them from the linked manufacturer articles and upload them to your wiki.
