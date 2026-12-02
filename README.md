# Pirate Fishing Game

An interactive pirate-themed fishing game built on a Raspberry Pi Pico for the Boston Children's Museum, as the final project for Cornerstone of Engineering II at Northeastern University (Spring 2026).

Players use magnetic fishing rods to catch fish off a spinning ocean disk and drop them into a collection box before a 2-minute timer runs out. An IR breakbeam sensor counts each catch, and an LCD shows the live score and time left.

**Results:** 76 children played 90 rounds at the museum.

<img src="images/finished-game.jpg" width="500">

## Hardware

| Component | Pico pin | Power |
| --- | --- | --- |
| LCD (16x2, I2C) SDA | GP0 | 5V (VBUS) |
| LCD (16x2, I2C) SCL | GP1 | |
| IR transmitter | GP14 | 5V (VBUS) |
| IR receiver | GP15 | 3V3 |
| 360° continuous servo (spins the disk) | GP16 | 5V |

All grounds tie to a shared ground rail.

<p>
<img src="images/wiring-prototype.jpg" width="320">
<img src="images/wiring-final.jpg" width="320">
<img src="images/pico-and-lcd.jpg" width="320">
</p>

## How the code works

All the code is in [`main.py`](main.py), written in MicroPython.

- **Catch counting:** the IR receiver reads LOW when a fish breaks the beam. An edge-triggered flag counts a catch only when the beam goes from clear to blocked, which fixed an early bug where one catch was counted several times.
- **Countdown:** a hardware timer interrupt fires every second to update the 2-minute countdown, so the timer stays accurate (within ±1 s) while the main loop handles the sensor.
- **Game over:** when time runs out, the servo stops, the IR transmitter turns off, and the LCD shows the final score. The auto-stop worked in 10 out of 10 test trials.

<img src="images/code-flowchart.jpg" width="450">

## Physical build

- Enclosure laser cut from MDF, designed in AutoCAD
- The 3 ft spinning ocean disk was too big for the laser cutter's 2 ft bed, so it was cut by hand in two halves

<img src="images/autocad-layout.jpg" width="450">

## Debugging

A servo stopped responding during testing. Testing each subsystem on its own showed the servo didn't share a ground with the Pico. Tying every ground to one shared rail fixed it.

## Team

Andrew Bertrand, Presthika Vijaykumar, Tiffany Zhang, Jonas Van Kirk

I led the electronics, wiring, and physical build.
