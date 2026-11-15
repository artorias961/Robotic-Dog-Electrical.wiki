# Inertial Measurement Unit

An **Inertial Measurement Unit (IMU)** is an electronic sensing device that measures motion using accelerometers and gyroscopes. Some modules also include a magnetometer. IMUs are commonly used in aircraft, smartphones, vehicles, motion-capture systems, and robotics to support motion tracking and orientation estimation.

An IMU measures **acceleration and angular velocity**, not position or orientation directly. Software may combine its readings to estimate orientation, velocity, or position, but those estimates accumulate error unless corrected by other observations.

![Three-axis accelerometer and gyroscope illustration](https://github.com/user-attachments/assets/52e68075-26e8-4ca1-9ba7-e9ede2c66747)



*Image: [TDK — Inertial sensor configuration](https://www.tdk.com/en/tech-mag/sportstech/002). The X, Y, and Z axes represent independent sensing directions.*

**References:** [Wikipedia — Inertial Measurement Unit](https://en.wikipedia.org/wiki/Inertial_measurement_unit) · [Analog Devices — MEMS IMUs](https://www.analog.com/en/products/technology/mems-sensors/mems-inertial-measurement-units.html)

> [!NOTE]
> For the Robotic Dog Research Project, we will be using the **BNO055 IMU** because it offers a wide range of features at an affordable price, including integrated sensor fusion. In the future, we may consider upgrading to an **enclosed IMU** for additional protection against environmental conditions and mechanical disturbances.


> [!NOTE]
> This page is intended to provide a general understanding of **Inertial Measurement Units (IMUs)**, including their operation, sensor types, communication interfaces, measurement accuracy, and limitations.
---

## 1. Introduction to IMU

An IMU usually contains microscopic mechanical sensors, often made using **Micro-Electro-Mechanical Systems (MEMS)** technology. As an object moves, these sensors produce electrical signals that are converted into numerical measurements.

The measurements normally describe motion along or around three perpendicular axes:

- **X-axis:** One direction of linear movement or rotation.
- **Y-axis:** A second direction perpendicular to X.
- **Z-axis:** A third direction perpendicular to both X and Y.

The actual meanings of X, Y, and Z depend on the sensor's mounting orientation and the coordinate convention in use. They do not automatically correspond to forward, left, and up.

**Common applications:** Stabilization, navigation, activity detection, motion capture, camera stabilization, and vehicle dynamics.

> **Important:** An IMU does not automatically know its absolute position. Integrating acceleration to estimate position is particularly sensitive to measurement bias, orientation error, and noise.

**Reference:** [Wikipedia — Inertial Measurement Unit](https://en.wikipedia.org/wiki/Inertial_measurement_unit)

---

## 2. How Does an IMU Work?

Most modern IMUs combine several sensor outputs in one device. Each sensor measures a different physical quantity.

```mermaid
flowchart LR
    M[Physical motion and environment]
    M --> A[Accelerometer]
    M --> G[Gyroscope]
    M --> B[Magnetometer - optional]
    A --> AX[Ax, Ay, Az]
    G --> GX[Wx, Wy, Wz]
    B --> BX[Mx, My, Mz]
    AX --> F[Digital measurements]
    GX --> F
    BX --> F
    F --> C[Microcontroller or computer]
```

### Accelerometer

An **accelerometer** measures **specific force**, usually reported in metres per second squared (`m/s²`) or multiples of gravitational acceleration (`g`). A stationary accelerometer typically measures approximately **1 g in magnitude** because it senses the supporting force that counteracts gravity.

A three-axis accelerometer produces measurements such as `ax`, `ay`, and `az`.

- **Advantages:** Provides a gravity-related reference for tilt when other linear accelerations are small; measures impacts and vibration.
- **Limitations:** Cannot reliably separate gravity from other acceleration during rapid motion; noisy or vibrating environments can distort instantaneous tilt estimates.

**Example:** A stationary sensor tilted relative to the ground changes the distribution of measured gravity-related acceleration across its axes.

**Reference:** [Wikipedia — Accelerometer](https://en.wikipedia.org/wiki/Accelerometer)

### Gyroscope

A **gyroscope** measures **angular velocity**: how quickly an object rotates around an axis. Readings are usually reported in degrees per second (`°/s`) or radians per second (`rad/s`). A MEMS gyroscope commonly uses the Coriolis effect in a vibrating microstructure.

A three-axis gyroscope measures rotation rates `ωx`, `ωy`, and `ωz`.

For one axis, angular change can be approximated by:

$$\Delta\theta\approx\omega\Delta t$$

- **Advantages:** Responds quickly to changes in rotation and is useful during dynamic motion.
- **Limitations:** Small measurement biases accumulate into orientation drift when angular velocity is integrated over time.

**Example:** An angular rate of `90°/s` maintained for `0.5 s` corresponds to approximately `45°` of rotation.

**Reference:** [Wikipedia — Gyroscope](https://en.wikipedia.org/wiki/Gyroscope)

### Magnetometer

A **magnetometer** measures the local magnetic field along three axes, commonly reported in microteslas (`µT`). It may provide a horizontal heading reference when combined with tilt information from other sensors.

- **Advantages:** Helps correct long-term yaw drift when the magnetic field is known and undisturbed.
- **Limitations:** Nearby motors, magnets, steel, electrical currents, and local magnetic disturbances can distort the reading.

**Example:** A calibrated magnetometer can act like an electronic compass, but it may produce a misleading heading when placed near a strong magnetic source.

**Reference:** [Wikipedia — Magnetometer](https://en.wikipedia.org/wiki/Magnetometer)

---

## 3. Types of IMUs

The phrase **axis count** commonly describes the total number of sensing channels in a module, but manufacturers do not always use the naming consistently. Check the actual sensor list rather than relying only on the number in the product name.

### 3-Axis IMU

A **3-axis sensor** usually means a single three-axis accelerometer **or** a single three-axis gyroscope. Some products loosely call such a device an IMU, but a single sensor type cannot provide the full measurements of a typical six-axis inertial unit.

- **Advantages:** Low cost, simple processing, and often low power consumption.
- **Disadvantages:** Limited motion information if only one sensor type is present.

### 6-Axis IMU

A **6-axis IMU** normally contains a three-axis accelerometer and a three-axis gyroscope.

- Measures acceleration and angular velocity in three dimensions.
- Can estimate roll and pitch relative to gravity using sensor fusion, subject to dynamic acceleration errors.
- **Does not independently provide an absolute yaw reference.** Yaw estimated from a gyroscope alone drifts over time.

### 9-Axis IMU

A **9-axis module** usually combines a three-axis accelerometer, three-axis gyroscope, and three-axis magnetometer.

- Adds magnetic field measurements that can support heading correction.
- Provides more observations to a fusion algorithm.
- Is more sensitive to local magnetic interference and requires magnetometer calibration.

| Configuration | Accelerometer | Gyroscope | Magnetometer | Typical capability |
|---|---|---|---|---|
| 3-axis | One sensor type | One sensor type | Usually no | Limited acceleration **or** rotation sensing |
| 6-axis | 3 axes | 3 axes | No | Motion measurements and tilt estimation |
| 9-axis | 3 axes | 3 axes | 3 axes | Motion measurements and potential magnetic-heading correction |

### IMU vs. AHRS vs. INS

These terms describe related but different functions:

| Term | Meaning | Typical output |
|---|---|---|
| **IMU** | Inertial Measurement Unit | Acceleration and angular velocity; optional magnetic field |
| **AHRS** | Attitude and Heading Reference System | Estimated orientation (roll, pitch, and potentially heading) |
| **INS** | Inertial Navigation System | Estimated orientation, velocity, and position from inertial integration |

An **AHRS** uses sensor data and estimation algorithms to determine orientation. An **INS** integrates inertial measurements to estimate motion through space; unaided INS estimates drift and are often corrected using GNSS or other external references.

> **Note:** An IMU with an onboard orientation algorithm may be marketed as an AHRS. The terms describe capabilities, not necessarily different physical enclosures.

**References:** [Wikipedia — Inertial Measurement Unit](https://en.wikipedia.org/wiki/Inertial_measurement_unit) · [Wikipedia — Attitude and Heading Reference System](https://en.wikipedia.org/wiki/Attitude_and_heading_reference_system) · [Wikipedia — Inertial Navigation System](https://en.wikipedia.org/wiki/Inertial_navigation_system)

---

## 4. Understanding IMU Measurements

### Roll, Pitch, and Yaw

**Roll, pitch, and yaw** describe rotation about three mutually perpendicular axes. Under a common body-axis convention:

- **Roll:** Rotation about X.
- **Pitch:** Rotation about Y.
- **Yaw:** Rotation about Z.

![Roll, pitch, and yaw around three perpendicular axes](https://upload.wikimedia.org/wikipedia/commons/5/54/Flight_dynamics_with_text.png)

*Image: [Wikimedia Commons — Flight dynamics with text](https://commons.wikimedia.org/wiki/File:Flight_dynamics_with_text.png). The image uses an aircraft to illustrate the three rotations; the same mathematical idea applies to other rigid bodies.*

**Reference:** [Wikipedia — Aircraft Principal Axes](https://en.wikipedia.org/wiki/Aircraft_principal_axes)

### Euler Angles

**Euler angles** represent a three-dimensional orientation as a sequence of three rotations. Roll, pitch, and yaw are often used as a practical description, although the rotation order must be specified.

For example, a common yaw–pitch–roll convention uses:

$$R = R_z(\psi)R_y(\theta)R_x(\phi)$$

where `φ` is roll, `θ` is pitch, and `ψ` is yaw. **Rotation order matters:** changing the order generally changes the result.

- **Advantages:** Easy for people to interpret and display.
- **Disadvantages:** Can suffer from **gimbal lock**, in which two rotational degrees of freedom become indistinguishable for certain orientations.

**Reference:** [Wikipedia — Euler Angles](https://en.wikipedia.org/wiki/Euler_angles)

### Quaternions

A **quaternion** is a four-component mathematical representation frequently used to describe orientation without Euler-angle singularities:

$$q=w+xi+yj+zk$$

For a normalized orientation quaternion:

$$w^2+x^2+y^2+z^2=1$$

- **Advantages:** Avoids gimbal lock in the representation; useful for composing rotations and smooth interpolation.
- **Disadvantages:** Less intuitive to read than roll, pitch, and yaw; requires consistent component ordering and frame conventions.

A quaternion does **not** eliminate bad sensor readings or estimation drift. It only changes how orientation is represented and calculated.

**Reference:** [Wikipedia — Quaternions and Spatial Rotation](https://en.wikipedia.org/wiki/Quaternions_and_spatial_rotation)

### Coordinate Frames

A **coordinate frame** defines the origin and orientation of the axes used to describe measurements.

Common frames include:

- **Sensor frame:** Fixed to the IMU package or circuit board.
- **Body frame:** Fixed to the object carrying the sensor.
- **World/reference frame:** A chosen external frame, such as an Earth-referenced orientation.

A vector measured in one frame must be rotated before it can be compared directly with a vector in another frame. For example:

$$\mathbf{v}_{world}=R_{world\leftarrow sensor}\,\mathbf{v}_{sensor}$$

The rotation matrix `R` expresses the sensor frame relative to the world frame. In systems using quaternions, an equivalent quaternion rotation may be used.

**Important:** Define axis directions, handedness, units, and the direction of every transformation before combining measurements.

**References:** [Wikipedia — Cartesian Coordinate System](https://en.wikipedia.org/wiki/Cartesian_coordinate_system) · [Wikipedia — Rotation Matrix](https://en.wikipedia.org/wiki/Rotation_matrix)

---

## 5. Communication Interfaces

An IMU must transmit its measurements to another device, such as a microcontroller or computer. The available **communication interface** depends on the sensor chip or module.

```mermaid
flowchart TB
    IMU[IMU Sensor or Module]
    IMU --> I2C[I2C - two-wire shared bus]
    IMU --> SPI[SPI - clocked serial interface]
    IMU --> UART[UART - asynchronous serial]
    IMU --> OTH[Other module-level interfaces]
    OTH --> CAN[CAN / CAN FD]
    OTH --> USB[USB]
    OTH --> ETH[Ethernet]
    I2C --> HOST[Host processor]
    SPI --> HOST
    UART --> HOST
    CAN --> HOST
    USB --> HOST
    ETH --> HOST
```

*The diagram shows possible interface choices; **not every IMU supports all of them**. USB, CAN, and Ethernet are more often provided by complete modules rather than bare sensor chips.*

### I2C

**Inter-Integrated Circuit (I2C)** is a synchronous serial bus that typically uses two signal wires: serial data (`SDA`) and serial clock (`SCL`). Multiple devices can share the same bus when their addresses do not conflict.

**Advantages:** Few wires, simple shared-bus connection, widely supported by embedded sensors.

**Disadvantages:** Shared bandwidth, pull-up resistors and wiring capacitance affect signal quality, and long/noisy cables can be problematic.

**Example:** Reading acceleration registers from several compatible sensors connected to the same processor.

**Reference:** [Wikipedia — I2C](https://en.wikipedia.org/wiki/I%C2%B2C)

### SPI

**Serial Peripheral Interface (SPI)** is a clocked serial interface commonly using a clock, controller-to-device data, device-to-controller data, and chip-select signals.

**Advantages:** Often offers higher throughput than typical I2C configurations, full-duplex transfer capability, and straightforward control of individual devices.

**Disadvantages:** Usually requires more wires and chip-select connections; no universal application-level message format across sensor vendors.

**Example:** Reading high-rate gyroscope and accelerometer samples from an IMU with SPI support.

**Reference:** [Wikipedia — Serial Peripheral Interface](https://en.wikipedia.org/wiki/Serial_Peripheral_Interface)

### UART

A **Universal Asynchronous Receiver/Transmitter (UART)** sends serial data without a shared clock signal. Both ends agree on settings such as baud rate, parity, and frame format.

**Advantages:** Simple point-to-point communication; widely available on microcontrollers and development boards.

**Disadvantages:** Typically point-to-point, does not inherently define packet structure, and may be bandwidth-limited by the selected baud rate.

**Example:** A self-contained orientation sensor module that periodically sends roll, pitch, and yaw over a serial connection.

**Reference:** [Wikipedia — Universal Asynchronous Receiver-Transmitter](https://en.wikipedia.org/wiki/Universal_asynchronous_receiver-transmitter)

### Other Interfaces

Some complete sensor modules support **CAN/CAN FD**, **USB**, or **Ethernet**. These may provide longer-distance communication, existing industrial-network compatibility, or convenient integration with computers. They usually require extra interface hardware and firmware compared with a bare IMU chip.

| Interface | Typical wiring style | Main advantage | Main limitation |
|---|---|---|---|
| I2C | Shared two-wire bus | Low pin count | Shared bandwidth, bus capacitance |
| SPI | Clocked, often dedicated chip-select | High-rate transfers | More conductors |
| UART | Point-to-point serial | Simple integration | Protocol framing left to module/application |
| CAN/CAN FD | Multi-node differential bus | Robust networked modules | Requires compatible controller/transceiver |
| USB | Host/device link | Convenient computer connectivity | Requires a suitable USB stack |
| Ethernet | Network connection | Distributed network integration | Extra hardware and networking software |

**References:** [Wikipedia — Controller Area Network](https://en.wikipedia.org/wiki/CAN_bus) · [Wikipedia — USB](https://en.wikipedia.org/wiki/USB) · [Wikipedia — Ethernet](https://en.wikipedia.org/wiki/Ethernet)

---

## 6. Sensor Fusion

**Sensor fusion** combines measurements from multiple sources to estimate motion or orientation more accurately than one sensor can on its own. For example, a gyroscope captures short-term rotation well, while gravity-related accelerometer information can correct long-term tilt drift when non-gravitational acceleration is limited.

```mermaid
flowchart LR
    A[Accelerometer] --> F[Sensor Fusion Algorithm]
    G[Gyroscope] --> F
    M[Magnetometer - optional] --> F
    F --> Q[Estimated Orientation]
    Q --> OUT[Quaternion / Roll-Pitch-Yaw]
    F --> B[Optional estimated gyro bias]
```

> **Important:** Without a dependable external heading reference, yaw remains unobservable in the long term from only a gyroscope and accelerometer. Magnetic measurements can help, but magnetic interference may make the reference unreliable.

### Complementary Filter

A **complementary filter** combines a gyro-based angle estimate with an angle inferred from an accelerometer (and optionally a magnetometer). The gyro usually dominates rapid changes; the external reference gradually corrects drift.

A simplified one-axis form is:

$$\hat\theta_k=\alpha(\hat\theta_{k-1}+\omega_k\Delta t)+(1-\alpha)\theta_{acc,k}$$

where `α` is a blending factor between 0 and 1. The equation is a simplified tilt example rather than a complete three-dimensional orientation solution.

- **Advantages:** Simple, lightweight, and easy to tune.
- **Disadvantages:** Fixed weighting may perform poorly during strong linear acceleration or changing disturbance conditions.

**Reference:** [AHRS Documentation — Complementary Filter](https://ahrs.readthedocs.io/en/latest/filters/complementary.html)

### Kalman Filter

A **Kalman filter** estimates a system state by combining a mathematical motion model with noisy measurements. It accounts for the uncertainty of both the prediction and observations.

At a high level, the algorithm repeats two steps:

1. **Predict:** Estimate the next state from the previous state and a model.
2. **Correct:** Adjust the prediction using the new measurement and estimated uncertainty.

For nonlinear orientation systems, an **Extended Kalman Filter (EKF)** or related variant is often used.

- **Advantages:** Provides a structured method for incorporating measurement uncertainty, biases, and multiple sensors.
- **Disadvantages:** More complex to model and tune; requires additional computation and careful handling of incorrect model assumptions.

**References:** [Wikipedia — Kalman Filter](https://en.wikipedia.org/wiki/Kalman_filter) · [Wikipedia — Extended Kalman Filter](https://en.wikipedia.org/wiki/Extended_Kalman_filter)

### Madgwick Filter

The **Madgwick filter** is an orientation-estimation algorithm that uses gyroscope integration with a gradient-descent correction based on accelerometer measurements and, when available, magnetometer measurements.

A conceptual quaternion update is:

$$\dot q=\frac12 q\otimes\omega_q-\beta\frac{\nabla f}{\|\nabla f\|}$$

Here `⊗` represents quaternion multiplication, `ωq` is angular velocity written as a pure quaternion, `f` describes reference-direction error, and `β` controls correction strength. This is a conceptual form; practical implementations handle normalization and special cases.

- **Advantages:** Designed for efficient orientation estimation and commonly used in embedded systems.
- **Disadvantages:** Sensitive to tuning and misleading acceleration or magnetic observations.

**Reference:** [Madgwick — An Efficient Orientation Filter (Technical Report)](https://web.enib.fr/~kerhoas/iot/reseau-de-capteurs/carte-imu-mpu9250/documents/INVENSENSE/madgwick_internal_report.pdf)

### Mahony Filter

The **Mahony filter** is a nonlinear complementary orientation filter. It corrects the gyroscope-based orientation using the difference between estimated and measured reference directions. A proportional correction responds to current orientation error, and an optional integral term can estimate gyroscope bias.

- **Advantages:** Computationally practical and supports online gyroscope-bias correction.
- **Disadvantages:** Requires gain tuning; disturbed acceleration or magnetic measurements can mislead its correction.

**Reference:** [AHRS Documentation — Mahony Orientation Filter](https://ahrs.readthedocs.io/en/latest/filters/mahony.html)

### Sensor Fusion Comparison

| Method | General complexity | Main strength | Main concern |
|---|---|---|---|
| Complementary | Low | Easy to implement | Simplified weighting and assumptions |
| Kalman / EKF | Moderate–high | Explicit model and uncertainty handling | Model quality and tuning |
| Madgwick | Low–moderate | Efficient quaternion orientation updates | Disturbance sensitivity and gain tuning |
| Mahony | Low–moderate | Nonlinear correction and optional bias estimation | Disturbance sensitivity and gain tuning |

There is no universally best filter; performance depends on sensor quality, the motion environment, calibration, execution rate, and the estimation problem.

---

## 7. Sensor Accuracy and Calibration

Every IMU has non-ideal behavior. Understanding the error sources is necessary before interpreting measured acceleration, rotation, or orientation.

### Sensor Bias

**Bias** is a systematic offset in the reading. A gyroscope with a small nonzero output while motionless has a bias; integrating that value creates false rotation over time.

An idealized measurement model is:

$$x_{measured}=x_{true}+b+n$$

where `b` is bias and `n` is measurement noise.

**Reference:** [Wikipedia — Measurement Error](https://en.wikipedia.org/wiki/Observational_error)

### Noise

**Noise** is the unpredictable variation in measurements. Even a motionless sensor typically produces slightly different values at successive samples.

A sensor's **noise density** describes noise relative to measurement bandwidth. Greater bandwidth often admits more integrated noise, so filtering and bandwidth choices involve a tradeoff between responsiveness and noise.

**Reference:** [Bosch Sensortec — BMI270 Specifications](https://www.bosch-sensortec.com/en/products/motion-sensors/imus/bmi270)

### Gyroscope Drift

**Gyroscope drift** occurs when accumulated integration errors cause the estimated angle to move away from the true angle. Even a small constant angular-rate bias can cause substantial long-term error.

For a constant bias:

$$\text{Angle error}\approx\text{Rate bias}\times\text{Elapsed time}$$

A hypothetical `0.1°/s` bias would cause approximately `6°` error after 60 seconds if no correction were applied.

```mermaid
xychart-beta
    title "Illustrative gyro drift: constant 0.1 deg/s bias"
    x-axis "Elapsed time (seconds)" [0, 10, 20, 30, 40, 50, 60]
    y-axis "Accumulated angle error (degrees)" 0 --> 6
    line [0, 1, 2, 3, 4, 5, 6]
```

*Illustrative mathematical example, **not actual measured sensor data**.*

**Reference:** [Wikipedia — Inertial Navigation System](https://en.wikipedia.org/wiki/Inertial_navigation_system)

### Calibration

**Calibration** estimates and compensates for systematic errors so measurements better represent physical motion.

Common procedures include:

- **Accelerometer calibration:** Correcting offsets, scale errors, and sometimes axis misalignment using known orientations.
- **Gyroscope calibration:** Measuring zero-rate offset while stationary and checking scale accuracy where possible.
- **Magnetometer calibration:** Correcting hard-iron offsets and soft-iron distortion using measurements across orientations.
- **Alignment calibration:** Determining how the sensor axes are oriented relative to the reference axes.

Calibration improves estimates but does not remove all noise, drift, saturation, or disturbance.

**Reference:** [Analog Devices — Strapdown INS and Geomagnetic Sensor](https://www.analog.com/en/resources/analog-dialogue/articles/2019/02/19/16/38/strapdown-inertial-navigation-system-based-on-an-imu-and-a-geomagnetic-sensor.html)

### Temperature Effects

Sensor offsets and sensitivities can change with temperature. A reading calibrated at room temperature may differ after heating or cooling. Some IMUs provide temperature readings or built-in compensation, but residual errors may remain.

**Reference:** [Bosch Sensortec — BMI270 Specifications](https://www.bosch-sensortec.com/en/products/motion-sensors/imus/bmi270)

### Vibration

**Vibration** introduces real high-frequency motion and can also expose sensor-specific error mechanisms. Depending on sensor bandwidth, sampling, and mounting, vibration may produce noisy readings, resonances, aliasing, or apparent offsets.

Large disturbances can cause **saturation** when the acceleration or rotation rate exceeds the sensor's configured measurement range.

**References:** [Analog Devices — Practical Ways to Assemble MEMS Inertial Sensors](https://www.analog.com/en/resources/technical-articles/2022/07/16/11/53/overcoming-disorientation-practical-ways-to-assemble-mems-inertial-sensors.html) · [NovAtel — Vibration Considerations](https://docs.novatel.com/OEM7/Content/SPAN_Operation/VibrationConsiderations.htm)

---

## 8. Sampling Rate and Data Processing

The rate at which motion is sampled, filtered, transmitted, and processed determines how much detail is available and how quickly changes can be detected.

### Sampling Frequency

**Sampling frequency** is the number of measurements captured per second, measured in hertz (`Hz`). For example, `200 Hz` corresponds to one sample every `5 ms`.

The **Nyquist principle** requires a sampling rate greater than twice the highest signal frequency being reconstructed under ideal band-limited conditions. Real systems also need suitable anti-alias filtering and practical timing margins.

$$f_s > 2f_{max}$$

**Reference:** [Wikipedia — Nyquist–Shannon Sampling Theorem](https://en.wikipedia.org/wiki/Nyquist%E2%80%93Shannon_sampling_theorem)

### Output Data Rate

The **Output Data Rate (ODR)** is how frequently processed measurements become available from a sensor. It may differ from the device's internal sampling rate, especially when digital filters or averaging are involved.

For example, a sensor can sample internally at a high rate and deliver a filtered output at a lower rate.

**Reference:** [Bosch Sensortec — BMI270 Datasheet](https://www.bosch-sensortec.com/media/boschsensortec/downloads/datasheets/bst-bmi270-ds000.pdf)

### Latency

**Latency** is the delay between a physical event and the availability or use of its corresponding digital measurement. Sources may include internal filters, data-ready scheduling, bus transfer, buffering, and software processing.

Lower latency improves responsiveness, but aggressive filtering to reduce noise may introduce additional delay.

### Filtering

Filtering removes or reduces undesired frequency components, spikes, or random variation.

- **Low-pass filter:** Reduces high-frequency noise or vibration, with some delay or phase effects.
- **High-pass filter:** Emphasizes rapid changes while reducing slowly varying components.
- **Notch filter:** Targets a narrow unwanted frequency band.
- **Median filter:** Can reject isolated extreme samples, but may alter short real events.

**Important:** Filtering cannot reliably recover motion information already lost to aliasing or sensor saturation.

**Reference:** [Wikipedia — Digital Filter](https://en.wikipedia.org/wiki/Digital_filter)

### Data Resolution

**Resolution** describes the fineness of the sensor's digital output. A device with `N` bits can represent up to `2^N` distinct codes, though noise and nonlinearity may reduce its *effective* resolution.

For an ideal signed 16-bit accelerometer set to a total span of `32 g` (from `−16 g` to `+16 g`):

$$\text{Approximate step size}=\frac{32g}{2^{16}}\approx0.000488g/\text{count}$$

Resolution is **not the same as accuracy**. More bits do not guarantee less noise or lower bias.

### Sampling and Processing Pipeline

```mermaid
flowchart LR
    E[Physical motion] --> S[Sensor sampling]
    S --> A[Anti-alias / digital filtering]
    A --> D[Output data registers or FIFO]
    D --> I[Bus transfer]
    I --> P[Software processing]
    P --> F[Sensor fusion / final estimate]
```

---

## 9. Enclosed vs. Exposed IMUs

The physical environment around an IMU can strongly affect the measurements, especially when vibration, mechanical shocks, temperature changes, or electrical disturbances are present.

**Exposed** and **enclosed** describe the external installation or module housing. Even an exposed breakout board contains an IMU chip in its own miniature semiconductor package; the distinction here is the **additional housing and mounting arrangement**.

### 9.1 Exposed IMU

An **exposed IMU** is typically a bare circuit board or breakout module mounted without a separate protective enclosure.

**Advantages:** Easy access to connectors and test points; simple inspection and prototyping; minimal additional housing size and weight.

**Disadvantages:** More exposed to mechanical damage, dust, accidental contact, cable movement, and some environmental disturbances. A flexible PCB or poor mounting can introduce mechanical resonance.

An exposed board is **not automatically less accurate**. A rigidly mounted, well-designed board may perform better than a poorly enclosed unit.

### 9.2 Enclosed IMU

An **enclosed IMU** places the sensor board inside a protective housing, sometimes with sealing, vibration isolation, or thermal control.

**Advantages:** Better physical protection and potentially more controlled mounting and environmental conditions.

**Disadvantages:** Added size and weight; may retain heat; can introduce resonant structures; inappropriate soft mounts can amplify some motion frequencies or create unwanted relative movement.

> **Key distinction:** A housing alone does not filter vibration. The enclosure's mass, stiffness, mounting points, and isolation materials determine which vibrations are reduced or amplified.

### 9.3 Why Do IMU Measurements Spike?

A **spike** is a rapid, unusually large change in the reported sensor value. A spike may represent a real mechanical event or an error introduced by the sensing, electrical, or processing chain.

Possible explanations include:

1. **Impact or shock:** A genuine sudden acceleration or rotation can produce a sharp peak.
2. **Vibration resonance:** An enclosure, mounting bracket, or PCB can amplify motion near its natural frequency.
3. **Loose mounting or connectors:** Intermittent contact or mechanical movement can produce unexpected readings.
4. **Electrical and power disturbances:** Poor grounding, supply noise, or communication errors can corrupt measurements or transfers.
5. **Sampling and aliasing:** High-frequency vibration can be misrepresented when the signal is inadequately filtered before sampling.
6. **Saturation and clipping:** Motion beyond the configured full-scale range can produce truncated values or estimation artifacts.
7. **Temperature changes:** These more often alter offsets gradually, although sudden thermal or compensation transitions can appear as steps.
8. **Software handling:** Bad timestamps, byte-order mistakes, stale data, or a filter reset can create artificial jumps.

A spike in the **accelerometer** does not necessarily mean a rotation occurred; a spike in a **computed orientation** does not necessarily appear directly in the raw sensor data. Examine raw measurements and processed output separately.

**References:** [Analog Devices — MEMS Sensor Assembly and Resonance](https://www.analog.com/en/resources/technical-articles/2022/07/16/11/53/overcoming-disorientation-practical-ways-to-assemble-mems-inertial-sensors.html) · [NovAtel — Vibration Considerations](https://docs.novatel.com/OEM7/Content/SPAN_Operation/VibrationConsiderations.htm) · [Research — Reliability Testing of MEMS IMUs in Vibrating Environments](https://pmc.ncbi.nlm.nih.gov/articles/PMC3270851/)

### 9.4 Comparing Measurement Spikes

The following **two hypothetical examples** show how the same general motion might be measured by two different mounting arrangements. They are not experimental results, and the graphs do **not** prove that enclosures always reduce spikes.

**Example A — Exposed IMU on a vibration-sensitive mounting:**

```mermaid
xychart-beta
    title "Illustrative exposed setup - residual acceleration"
    x-axis "Sample index" [0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10]
    y-axis "Acceleration (g)" -0.5 --> 1.5
    line [0.02, 0.04, 0.06, 1.15, -0.35, 0.04, 0.90, 0.08, -0.12, 0.03, 0.05]
```

**Example B — Enclosed IMU with properly designed vibration isolation:**

```mermaid
xychart-beta
    title "Illustrative isolated setup - residual acceleration"
    x-axis "Sample index" [0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10]
    y-axis "Acceleration (g)" -0.5 --> 1.5
    line [0.01, 0.02, 0.03, 0.28, -0.08, 0.02, 0.20, 0.03, -0.04, 0.02, 0.01]
```

*Both plots use the same vertical scale. The numbers are **synthetic illustrations**, not sensor measurements. Real results may be reversed if the enclosure or isolation is poorly designed.*

```mermaid
flowchart LR
    V[External shock or vibration] --> EX[Exposed board and rigid mount]
    V --> EN[Enclosure and isolation mount]
    EX --> R1[Possible resonance or sharp peaks]
    EN --> R2[Frequency-dependent damping or amplification]
    R1 --> IM1[IMU reading]
    R2 --> IM2[IMU reading]
```

**Why might the peaks differ?** Mechanical structures transmit vibration differently. A correctly chosen isolator can reduce vibration above its effective isolation region, while a poorly tuned mount can amplify motion near its resonant frequency. Electrical design, sensor range, internal filtering, and processing can also affect the appearance of spikes.

### 9.5 How Can Measurement Spikes Be Reduced?

| Technique | Addresses | Important tradeoff |
|---|---|---|
| Secure, repeatable mounting | Loose or shifting hardware | A rigid mount can transmit more high-frequency vibration |
| Proper vibration isolator | Transmitted mechanical vibration | May amplify motion near its natural frequency |
| Control PCB/enclosure resonance | Structural amplification | May require mechanical redesign |
| Stable power and grounding | Electrical disturbances | Does not remove physical shocks |
| Low-pass / anti-alias filter | High-frequency noise and aliasing risk | Adds delay or reduces high-frequency detail |
| Median or outlier detection | Isolated anomalous samples | Can hide genuine impacts |
| Appropriate full-scale range | Saturation or clipping | Wider ranges may reduce sensitivity or resolution |
| Calibration and temperature compensation | Offset and scale variation | Cannot remove all random disturbances |
| Appropriate sampling/ODR | Undersampling and timestamp errors | More samples increase data rate and processing cost |
| Sensor fusion with confidence checks | Unreliable orientation estimates | Cannot reconstruct missing or corrupted raw data perfectly |

To identify the **actual** cause of spikes, log raw acceleration, raw angular velocity, timestamps, temperature, configuration, and the processed orientation estimate. Compare results under equivalent motion with controlled mounting changes. Check for resonance, clipping, and communication errors before attributing the difference to the enclosure itself.

**References:** [Analog Devices — MEMS Inertial Sensor Mounting](https://www.analog.com/en/resources/technical-articles/2022/07/16/11/53/overcoming-disorientation-practical-ways-to-assemble-mems-inertial-sensors.html) · [NovAtel — Vibration Considerations](https://docs.novatel.com/OEM7/Content/SPAN_Operation/VibrationConsiderations.htm)

---

## Additional References

- [Wikipedia — Inertial Measurement Unit](https://en.wikipedia.org/wiki/Inertial_measurement_unit)
- [Analog Devices — Strapdown Inertial Navigation with IMU and Magnetometer](https://www.analog.com/en/resources/analog-dialogue/articles/2019/02/19/16/38/strapdown-inertial-navigation-system-based-on-an-imu-and-a-geomagnetic-sensor.html)
- [Bosch Sensortec — BMI270 Datasheet](https://www.bosch-sensortec.com/media/boschsensortec/downloads/datasheets/bst-bmi270-ds000.pdf)
- [Madgwick — Orientation Filter Technical Report](https://web.enib.fr/~kerhoas/iot/reseau-de-capteurs/carte-imu-mpu9250/documents/INVENSENSE/madgwick_internal_report.pdf)
- [AHRS Documentation — Mahony Filter](https://ahrs.readthedocs.io/en/latest/filters/mahony.html)
- [Analog Devices — Practical Ways to Assemble MEMS Inertial Sensors](https://www.analog.com/en/resources/technical-articles/2022/07/16/11/53/overcoming-disorientation-practical-ways-to-assemble-mems-inertial-sensors.html)
- [GitHub Docs — Diagrams in Markdown and Wikis](https://docs.github.com/en/get-started/writing-on-github/working-with-advanced-formatting/creating-diagrams)
