# Hi, I'm Hossam Ahmed Shahhat Mohamed👋

**Third-year Information Engineering Technology (IET) student at GIU Berlin**  
**Electronics • Embedded Systems • Photonics • Communications**

I study electronics at the German International University in Berlin on a full academic scholarship. I like working on both sides of a measurement, from the circuit that picks up a signal to the firmware and analysis that make sense of it.

In one project, I used a laser to send text between two microcontrollers. In another, I used reflected laser light to measure how fast a ruler vibrated. Both projects brought me back to the same question. **How much of what I see comes from the experiment, and how much comes from the electronics?**

I'm based in **Berlin** and interested in working student and research assistant opportunities in hardware development, embedded systems and experimental photonics.

## 🔧 Current Focus

- **Embedded systems** — Writing bare-metal C for STM32 and AVR microcontrollers, with a focus on peripheral drivers, interrupts and precise timing.
- **Electronics & PCB design** — Using Python and KiCad to automate component placement and routing, then comparing layouts using estimated crosstalk.
- **Optics & communications** — Building laser links and photodetector circuits, and exploring how modulation, receiver timing and noise affect the recovered signal.
- **Semiconductor devices** — Using device simulations to connect transistor structure and bias conditions to circuit behavior.

## 🧩 Projects

### Electronics & Embedded Systems

**[STM32F401 Peripheral Drivers](https://github.com/hossaamwer/STM32F401-Drivers)**  
I wrote register-level drivers for GPIO, SPI, I²C and USART on the STM32F401CCU6. The repository includes **18 standalone examples**, from switching an LED to communicating with an Arduino. Two examples run the same I²C exchange using polling and interrupts so you can compare how each approach handles incoming bytes.

**[BJT-TCAD · From Silicon to a Common-Emitter Amplifier](https://github.com/hossaamwer/BJT-TCAD)**  
My team and I modeled an NPN transistor in Silvaco Victory Device and used it in a simulated 5 V amplifier. At 10 MHz, a 4 mV peak-to-peak input produced a 293 mV peak-to-peak output. The simulated gain of **−73 V/V** closely matched the slope of the DC transfer curve.

### Photonics & Optical Communications

**[Free-Space Optical Communication Link](https://github.com/hossaamwer/free-space-optical-communication)**  
I built a **20 kbit/s** laser link between two ATmega328P microcontrollers. The transmitter reads text from a keypad and modulates the laser using on-off keying. The receiver samples the amplified photodiode signal near the center of each bit, reconstructs the message and displays it on an OLED. [See the setup on LinkedIn](https://lnkd.in/p/d7utTtXd)

**[Non-Contact Optical Vibration Sensing](https://github.com/hossaamwer/optical-vibration-sensing)**  
I measured a vibrating ruler using a reflected laser beam, a photodetector and an amplifier. Adding a €2 coin shifted the strongest FFT peak from **16 Hz to 14 Hz**. That was one frequency bin in my setup, so I treated it as a qualitative demonstration of the effect of added mass. [See the experiment on LinkedIn](https://lnkd.in/p/drneHqyc)

**[SEPSIS-PIC · Microring Biosensor Simulation](https://github.com/hossaamwer/SEPSIS-PIC-Microring-Biosensor)**  
I built a MATLAB model of a silicon nitride microring array for three biomarkers. I used a reference ring to estimate shared thermal drift and ran Monte Carlo trials to study how measurement noise and cross-reactivity affect concentration estimates.

### Signal Processing, Computer Vision & Software

- **[Bearing Fault Analysis](https://github.com/hossaamwer/bearing-fault-signal-processing)** — Compared FFT spectra and spectrograms from the CWRU bearing dataset to study how inner-race, outer-race and rolling-element faults change vibration signals.
- **[Air Canvas Pro](https://github.com/hossaamwer/gesture-controlled-whiteboard)** — Built a real-time whiteboard with Python, OpenCV and MediaPipe. Hand landmarks control drawing and erasing, and smoothing reduces cursor jitter.
- **[Convolution Effects](https://github.com/hossaamwer/Convolution-Effects-Audio-Image)** — Applied the same mathematical operation to two different problems, recreating room acoustics in audio and filtering images for blur, sharpening and edge detection.
- **[Clans of the Eclipse](https://github.com/hossaamwer/Clans-of-the-Eclipse)** — Co-developed a Java strategy game with a JavaFX interface, an AI opponent and a save/load system.
- **[SmartMart & C++ Data Structures](https://github.com/hossaamwer/cpp-dsa-capstone)** — Implemented graphs, heaps and AVL trees from scratch to model a supermarket supply chain.

## 🛠️ Skills & Tools

**Electronics & Embedded**  
C · C++ · STM32 · AVR · Arduino · ESP32 · GPIO · SPI · I²C · USART · KiCad · LTspice

**Photonics & Semiconductor Devices**  
Optical sensing · Laser modulation · Photodetection · Waveguides · Microring resonators · Silvaco Victory Device

**Signal Processing & Simulation**  
MATLAB · Simulink · Python · NumPy · Matplotlib · FFT · Digital filtering

**Software & Computer Vision**  
Java · JavaFX · OpenCV · MediaPipe · PyTorch · Flask · Git

## 📫 Connect

[LinkedIn](https://www.linkedin.com/in/hossam-ahmed-388499381/) · [XING](https://www.xing.com/profile/HossamAhmedShahhat_Mohamed)
