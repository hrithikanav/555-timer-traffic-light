# 555 Timer Traffic Light

An individual project: a 555 timer circuit in **astable mode** that switches LEDs on and off in a repeating cycle, like a simple traffic signal. I drew the schematic in LTspice, then built and tested the circuit on a breadboard.

## How it works

In astable mode, the 555 timer outputs a continuous square wave. A capacitor charges through two resistors and discharges through one, and those charge and discharge times set how long the output stays high or low.

| Part | Value |
| --- | --- |
| R1 | 100 kΩ |
| R2 | 33 kΩ |
| C | 100 µF |
| Supply | 9 V battery |

**Timing:**
- Time high ≈ 0.693 × (R1 + R2) × C ≈ **9.2 s**
- Time low ≈ 0.693 × R2 × C ≈ **2.3 s**

**LED wiring:**
- Green LED: from the output (pin 3) through 1.5 kΩ to ground, so it's **on when the output is high**
- Yellow LED: from +9 V through 1.5 kΩ to the output, so it's **on when the output is low**

The two LEDs take turns, like a two-way signal.

## Build

1. Placed the 555 across the breadboard's center gap
2. Pins 1 and 8 to ground and +9 V; pin 4 (reset) to +9 V
3. Tied pins 2 and 6 together, with the 100 µF capacitor to ground
4. 100 kΩ from +9 V to pin 7; 33 kΩ from pin 7 to pins 2/6
5. Wired the LEDs to pin 3 as above

## Results

The green and yellow LEDs alternated continuously at a steady rate that matched the expected timing from the resistor and capacitor values.

The original design also had a red LED, but it stopped working during testing.

## Next steps

Add the third LED for a full red–yellow–green sequence, for example by driving the LEDs from a counter chip clocked by the 555.
