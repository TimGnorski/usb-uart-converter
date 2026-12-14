# USB-to-UART Converter Board (FT232RL)

A USB-to-serial converter I designed in KiCad, hand-soldered, and verified on an oscilloscope. Built for COEN 4720 Embedded Systems at Marquette University (Fall 2026).

![Assembled board, top and bottom](images/board_top_bottom.jpg)

## The board

- **FTDI FT232RL** (SSOP-28, 0.65 mm pitch) handles USB on-chip and brings out a UART on a 6-pin header (J3)
- Jumper-selectable **3.3 V or 5 V** logic level (J2)
- TX and RX activity LEDs, ferrite bead on USB power, USB-B connector
- I did the schematic, component selection, and layout myself

KiCad source files: *coming soon*

## Assembly

The FT232RL went on first since it's the only surface-mount part. I tacked opposite corners, drag-soldered each row with flux, and checked the USB data pins and VCC/GND for shorts with a multimeter. Through-hole parts went on shortest to tallest.

**A bug I caught in my own layout:** the FT232R's TXLED/RXLED pins are active-low and sink current, but my footprints had each LED's anode on the FT232R pin. Placed per the silkscreen, the LEDs would have been reverse-biased and never lit. Since they're through-hole, I fixed it at assembly by installing both LEDs opposite to the silkscreen.

## Testing, in stages

1. **Short check:** about 272 kΩ from GND to VCCIO before first power-up.
2. **Enumeration:** Windows saw it as a USB serial port.
3. **Loopback:** jumpered TXD to RXD and typed in PuTTY at 9600 baud. Every character echoed back and both LEDs flickered; with the jumper pulled, nothing came back and only TX lit.
4. **STM32 test program:** a NUCLEO-L053R8 sends "T", "i", "m" over USART1 (9600 8N1) with 5 ms between characters. Code is in [`firmware/`](firmware/).
5. **Oscilloscope:** Rigol DS1104Z Plus with the RS232 decoder on the RX line.

![Three character frames of "Tim" at 2 ms/div](images/scope_tim_2ms.jpg)

At 100 µs/div the "T" frame reads bit by bit: start bit, then 0,0,1,0,1,0,1,0 LSB first, then stop. That's 0x54. Each bit is about 104 µs, matching 9600 baud, and the logic high measured 3.16 to 3.20 V on the 3.3 V setting.

![The T frame at 100 µs/div](images/scope_T_frame_100us.jpg)

The measured 7.0 ms character spacing also matches the code: one 10-bit frame is about 1.04 ms, and HAL_Delay(5) actually waits about 6 ms because HAL adds a tick.

## Other things that went wrong and how I fixed them

- **Wrong clock setup:** my first firmware used an STM32L4 clock config. Rewrote it for the L053 to run straight off HSI16, which is also the more accurate source for UART timing.
- **Scope showing only 60 Hz noise:** the trigger and decoder were on CH1 while the signal was on CH2. Moved both to CH2.
- **Decoder showing dots instead of letters:** the frames were too narrow at 5 ms/div to label. Zoomed in and used the event table.

Full write-up: [Lab10_Assembly_and_Test_Report.pdf](Lab10_Assembly_and_Test_Report.pdf)
