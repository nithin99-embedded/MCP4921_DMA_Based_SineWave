# MCP4921_DMA_Based_Sine_Wave

A high-quality **sine wave generator** using **STM32F103**, **Timer**, **DMA**, **SPI**, and the **MCP4921 12-bit DAC**.  
This project outputs a **smooth analog sine wave** with **0% CPU usage**, thanks to fully hardware-driven data transfers.

---

## 🎯 Features

- ✔ Generates a **100 Hz sine wave** (configurable)
- ✔ **100% hardware–driven**: Timer → DMA → SPI → MCP4921  
- ✔ **Zero CPU load** (main loop stays empty)
- ✔ 12-bit analog output (0–4095)
- ✔ Clean and stable waveform (perfect for audio/signal experiments)
- ✔ Reusable structure for any arbitrary waveform

---

## 📦 Hardware Used

- **STM32F103 (Nucleo or Blue Pill)**
- **MCP4921** 12-bit SPI DAC
- Breadboard + jumper wires
- Optional: Oscilloscope for viewing the waveform  
  (A multimeter will only show the average voltage)

---

## 🧰 How It Works

The waveform generation is handled entirely in hardware:

Timer (10 kHz) → DMA → SPI1 → MCP4921 → Analog Sine Wave

- **Timer** triggers DMA at the **sample rate** (10 kHz)
- **DMA** transfers one sample from a sine lookup table
- **SPI** transmits the 16-bit DAC command frame
- **MCP4921** outputs the corresponding analog voltage

With **100 samples per cycle** and a **10 kHz sample rate**:

Sine Frequency = 10,000 / 100 = 100 Hz

---

## 🔌 MCP4921 Connections

| MCP4921 Pin | STM32 Pin | Description |
|-------------|-----------|-------------|
| SDI         | PA7       | SPI1 MOSI   |
| SCK         | PA5       | SPI1 SCK    |
| CS          | PA4       | Chip Select (GPIO Output) |
| LDAC        | GND       | Immediate update |
| VREF        | 3.3V      | Reference voltage |
| VDD         | 3.3V or 5V| Power |
| VSS         | GND       | Ground |
| VOUT        | OUTPUT    | Analog sine wave |

---

## ⚙️ CubeMX Configuration Summary

### **SPI1**
- Mode: Master  
- Data Size: **16-bit**  
- Clock Polarity: Low  
- Clock Phase: 1 Edge  
- Baud Prescaler: 8 or 16  
- TX DMA enabled via CR2 register

---

### **TIM2 (Sample Rate Generator)**  
- Prescaler (PSC): **71**  
- Auto-reload (ARR): **99**  
- Update Event Frequency: **10 kHz**  
- DMA Request: **TIM2_UP**

---

### **DMA Settings**
- Channel: TIM2_UP  
- Direction: Memory → Peripheral  
- Mode: **Circular**  
- Data width: **Half-word (16-bit)**  
- Memory increment: Enabled  
- Peripheral increment: Disabled  

---

## 📸 Hardware Setup
![Full Setup](images/Full_Setup.jpg)

---


## 📝 License
This project is licensed under the **MIT License** — feel free to use it in your own projects.

---

## 💬 Author
**Nithin Reddy**  
Adaptive Embedded Systems Developer  
Hyderabad, India  

---