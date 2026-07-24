# 🌊 TUSS4470 Based Ultrasonic Sonar & Distance Measurement System

This repository contains the hardware design, firmware, and documentation for a high-performance ultrasonic sonar system built around the **Texas Instruments TUSS4470** ultrasonic transducer driver and signal conditioner.

---

## 📌 Project Overview

The **TUSS4470** is a highly integrated ultrasonic sensor driver and analog front-end (AFE) designed for time-of-flight (ToF) measurement applications. This project utilizes the TUSS4470 to drive ultrasonic transducers in transformer/direct-drive modes, process weak incoming echo signals via its internal Variable Gain Amplifier (VGA) and Logarithmic Amplifier, and output an analog envelope or digital threshold detection for distance processing.

Targeted for underwater navigation, obstacle avoidance (AUV/ROV), and precise echo-ranging systems.

---

## ✨ Key Features

* **Flexible Transducer Drive:** Supports active driving with adjustable burst frequencies (e.g., 40 kHz – 400 kHz) and programmable pulse counts.
* **Integrated Analog Front-End (AFE):**
  * Variable Gain Amplifier (VGA) with programmable gain profiles via SPI.
  * Bandpass filtering and logarithmic envelope detection for wide dynamic range.
* **SPI Communication:** Complete run-time control over internal registers, diagnostic readouts, threshold settings, and gain curves.
* **Dual Echo Detection:**
  * **Analog Mode:** Raw envelope signal output for high-precision ADC sampling / FFT processing.
  * **Digital Mode:** Interrupt-driven threshold comparator output (`OUT4` / zero-crossing) for direct ToF microsecond timing.
* **Low Noise & Compact Design:** Optimized PCB layout to minimize high-frequency switching noise on weak echo signals.

---

## 📐 System Architecture

```text
+-------------------+       SPI / GPIO       +-------------------+
|                   | <--------------------> |                   |
|  Microcontroller  |   Burst Trigger (IO)   |     TUSS4470      | <===> Ultrasonic Transducer
|  (STM32 / ESP32)  | ---------------------> | Driver / AFE IC   |        (Water / Air)
|                   | <--------------------- |                   |
+-------------------+   Echo Envelope / OUT  +-------------------+
