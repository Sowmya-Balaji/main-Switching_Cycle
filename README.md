# Switch Controlled LED & Cycling Blinking — TM4C123GH6PM

Sowmya Balaji

Electronic Systems Engineering, IISc

Lab Report 2

## 1. Objective

Interface push-buttons (SW1, SW2) and the onboard RGB LED on GPIO Port F of the
TM4C123GH6PM microcontroller.

- **Task 1:** Display specific LED colors (Blue, Green, White, Red) based on
  static switch states.
- **Task 2:** Dynamically cycle through distinct LED colors and blinking
  frequencies upon detecting switch button presses (edge detection).

## 2. Hardware & GPIO Configuration

| Signal | Pin  | Direction | Notes |
|--------|------|-----------|-------|
| Red LED    | PF1 | Output | Onboard LED |
| Blue LED   | PF2 | Output | Onboard LED |
| Green LED  | PF3 | Output | Onboard LED |
| SW2        | PF0 | Input (pull-up) | Requires `GPIO_LOCK` unlock + `GPIO_CR` set |
| SW1        | PF4 | Input (pull-up) | Active-low |

PF0 is locked by default on the TM4C123 LaunchPad (shared with NMI), so it must
be unlocked via `GPIO_PORTF_LOCK_R` and `GPIO_PORTF_CR_R` before it can be
configured as a GPIO input.

## 3. Task 1 — Static Switch-to-LED Control

Both switches are polled continuously (active-low). The combination of SW1
(PF4) and SW2 (PF0) determines the active color by writing to bits PF3–PF1 of
`GPIO_PORTF_DATA_R`.

| SW1 (PF4) | SW2 (PF0) | Active LED |
|-----------|-----------|------------|
| Released (1) | Released (1) | Red   |
| Pressed (0)   | Released (1) | Blue  |
| Released (1) | Pressed (0)   | Green |
| Pressed (0)   | Pressed (0)   | White |

## 4. Task 2 — Dynamic Color & Blink Frequency Cycling

Edge detection (high-to-low transition) is used to detect individual switch
presses:

- **SW1** cycles through a set of delay intervals, changing the LED blink rate.
- **SW2** cycles through color configurations: **White → Magenta → Green**.

The two parameters (color and blink rate) are controlled independently.


## 5. Conclusion

This assignment demonstrated the fundamentals of GPIO interfacing on the
TM4C123GH6PM microcontroller using Port F peripherals. Static state decoding
(Task 1) and edge-based switch detection (Task 2) together show how digital
inputs (SW1, SW2) can dynamically drive multi-color RGB LED behavior and
blink-rate control in embedded systems.
