# STM32 LIS3DSH Accelerometer Control via SPI with PWM LEDs

An embedded C application developed for the **STM32F4 Discovery** board that interfaces with the onboard **LIS3DSH MEMS accelerometer** using the **SPI interface**. The application continuously reads raw X and Y-axis acceleration data via external hardware interrupts (EXTI) and maps these values to dynamically control the light intensity of the 4 onboard LEDs using PWM.

## 🚀 Features

* **SPI Communication**: Complete register-level interaction with the LIS3DSH sensor (including `WHO_AM_I` validation at startup).
* **Interrupt-Driven Acquisition (EXTI)**: Data is read efficiently from the sensor only when the Data Ready (DRY) interrupt signal is asserted on `PE0`, minimizing CPU overhead.
* **Proportional PWM Control**: Advanced control logic where LED brightness scales linearly with the degree of tilt on both X and Y axes.
* **Dead-Zone Implementation**: A calibrated software dead-zone (+/- 2000 raw values) prevents flickering and keeps all LEDs strictly **OFF** when the board is resting perfectly flat.
* **Logic Analyzer Verified**: Verified signal integrity and PWM modulation outputs via a digital logic analyzer.

## 🛠️ Hardware & Peripherals Configuration

* **MCU**: STM32F407VG (Discovery Board)
* **SPI1**: Master mode, 8-bit data size, Soft NSS management, Baud rate prescaler = 32.
* **TIM4**: 4-channel PWM configuration (Channels 1-4) configured with an auto-reload period to provide smooth dimming transitions.
* **EXTI Line 0**: Mapped to Pin `PE0` to capture the rising edge of the LIS3DSH hardware data-ready signal.
* **GPIO**: Chip Select line handled manually via software pins.

## 📺 Video Demonstration

Click the preview below to watch the project demonstration video (hosted on Google Drive):

[![Project Demonstration Video](thumbnail.png)](https://drive.google.com/file/d/1hx5K3YyPmyhBv4FQQGUc68C2G4IXi0GM/view?usp=drive_link)

> ⚠️ **Note on Video Quality**: Any visible flickering or strobing of the LEDs in the video is purely a camera artifact caused by the shutter speed/frame rate aliasing with the PWM frequency. To the human eye, the light intensity transition is completely smooth, fluid, and continuous.

## 📊 Signal Trace Analysis

The timing and accuracy of the SPI communication and PWM duty cycles have been fully verified using a logic analyzer. 

* The `*.sal` capture file containing the digital signals is available in this repository under the `/trace` directory.

## 📂 Project Structure

```text
├── Drivers/              # STM32Cube HAL Drivers
├── Core/
│   ├── Inc/
│   │   ├── main.h        # Peripheral configurations and pin definitions
│   │   └── stm32f4xx_it.h
│   └── Src/
│       ├── main.c        # Main application logic & EXTI Callback
│       └── stm32f4xx_it.c
├── trace/                # Logic analyzer session files (*.sal)
└── README.md             # Project documentation
```

## ⚙️ Logic Control Mapping

* **Forward Tilt (+Y)**: Dimming control of the **Top LED** (proportional to tilt angle).
* **Backward Tilt (-Y)**: Dimming control of the **Bottom LED** (proportional to tilt angle).
* **Right Tilt (+X)**: Dimming control of the **Right LED** (proportional to tilt angle).
* **Left Tilt (-X)**: Dimming control of the **Left LED** (proportional to tilt angle).
* **Flat State**: All LEDs remain **OFF**.