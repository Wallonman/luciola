# Functional specifications

## Requirements

- Switch on 30 minutes after local sunset and off at 22:30 local time.
- Skip automatic lighting if the calculated start is at or after the stop time (proposed edge-case behavior).
- Handle daylight saving time and configurable location without internet access.
- Retain manual control using the existing button, subject to electrical verification.
- Preserve time when LED batteries are replaced.
- Integrate the controller into the cork lid and protect it from condensation.

## Existing hardware

Five LEDs, two AAA cells, measured LED board voltage 3 V and reported current 1.5 mA. Confirm measurement and switch wiring before final design.

## Proposed architecture

ATtiny85V, RV-3028-C7 RTC, low-voltage MOSFET and separate CR2032 supply for control electronics. Share ground only between supplies. Component selection, power budget, physical dimensions and time-setting method remain to be validated.
