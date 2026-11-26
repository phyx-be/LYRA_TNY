# LYRA TNY
## LYRA
LYRA is a small development board based around the [WCH CH32X035G8U6](https://www.wch-ic.com/products/CH32X035.html) RISC-V microcontroller, with USB Power Delivery built in.

## CH32X035
The CH32X035G8U6 has a single 32-bit RISC-V core running up to 48MHz, with **62KB** Flash and **20KB** SRAM. Besides the usual peripherals (ADC, timers, USART, I²C, SPI) it has a few extras you don't often find on a small MCU:
- USB 2.0 full-speed device (the chip also supports USB host, but this board can't supply VBUS, so host mode isn't usable on LYRA)
- USB PD / Type-C controller (PD sink and PPS)
- Two built-in op-amps (OPA) and comparators
- A programmable I/O co-processor (PIOC)

## Power
LYRA uses the CH32X035's USB PD controller to negotiate a higher voltage from a USB-C PD or PPS charger.
- **VSYS** carries 3.3V up to 21V (USB PD or PPS), up to **3A** out.
- **3V3** comes from an on-board buck converter (EA9203) and delivers up to **500mA**.
- An ideal diode, built from an MX74700T ideal diode controller driving an external N-channel MOSFET (MDD06N03J, 30V 6A), sits in the VSYS path.

## Where can I get one?
Coming soon.

## Programming

### Writing code
TODO

### Loading code
The CH32X035 has a USB bootloader, which you activate by holding down the button while plugging in the USB cable. Alternatively you can use a [WCH-Link programmer and debugger](https://www.wch.cn/products/WCH-Link.html) on the exposed SWD pins (DIO / DCK on PC18 / PC19).

## TNY ?
TNY is our take on the [Adafruit QT Py](https://www.adafruit.com/category/595) and [Seeed studio XIAO](https://wiki.seeedstudio.com/Seeeduino-XIAO/) specifications, but with added SMD pins for extra IO and a built-in WS2812 RGB LED. LYRA also adds a 4-pin 1.0mm I²C connector (STEMMA QT / Qwiic compatible) on PC18 / PC19.

## Pinout
![LYRA TNY 00 pinout](media/pinout.png)

A vector version is available in [media/pinout.svg](media/pinout.svg).

## LYRA REV 00
![LYRA TNY 00 LED](media/LYRA_00_LED.webp)

![LYRA TNY 00 top](media/LYRA_00_TOP.webp)

![LYRA TNY 00 bottom](media/LYRA_00_BOTTOM.webp)
