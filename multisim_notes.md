# Multisim Basic Notes

Week 1 baseline

## What is Multisim?
NI Multisim is a circuit simulation tool used to design, simulate, and test electronic circuits before building them in hardware.

## Basic workflow
1. Create a new design and place components (source, resistors, ground).
2. Wire the components together and add a ground reference.
3. Set component values (for example, 5 V source, 1 kOhm resistors).
4. Run the simulation and measure voltage/current with probes or instruments.
5. Compare simulated values with hand calculations.

## Key formulas
- Ohm's law: V = I x R
- Power: P = V x I = I^2 x R = V^2 / R
- Series resistance: R_total = R1 + R2 + ...
- Parallel resistance: 1/R_total = 1/R1 + 1/R2 + ...
- Voltage divider: Vout = Vin x R2 / (R1 + R2)

## Instruments
- Multimeter: voltage, current, resistance
- Oscilloscope: waveform vs. time
- Function generator: AC / signal source

## Example in this repo
`basic_circuit.cir` is a SPICE netlist for a 5 V voltage divider (R1 = R2 = 1 kOhm), so Vout = 2.5 V. It can be imported/simulated in Multisim or any SPICE simulator.
