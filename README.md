# RF Amplifier - 368 MHz using BFP420

Student: N Zungu - 22406915

## What it does

This project designs, builds and tests a Radio Frequency amplifier using a BFP420 NPN RF transistor. The goal was to get the highest possible gain at 368 MHz while keeping the transistor unconditionally stable.

- Centre Frequency: 368 MHz
- Transistor: BFP420
- Supply: 5V DC
- Source / Load: 50 Ohm

## How it works

- S-parameter model was used to see how the transistor behaves at RF
- A stabilising resistor was added to make K greater than 1
- Input matching network transforms input to 50 Ohm
- Output matching network transforms output to 50 Ohm
- Bias network makes the transistor work in its active region

## Software used

- AWR Microwave Office
- S-parameter analysis
- Frequency sweep: 100 MHz to 800 MHz

## Simulation Results

- S11: -3.0896 dB
- S21: 21.487 dB
- S22: -15.016 dB
- Stability Factor K: 1.1882
- Final Simulated Gain: 25.44 dB at 368 MHz
- Simulated S11: -29.29 dB
- Simulated S22: -30.73 dB

## Construction

- PCB with SMA connectors
- Wire-wrapped copper coils for RF inductors
- Surface-mount resistors and capacitors for bias and stabilising network
- Solder paste reflow for soldering

## Measured Results - Real PCB

Tested on E5063A Network Analyser:

- Measured Gain S21: 20.53 dB at 368 MHz
- Measured S11: -20.38 dB
- Measured S22: -16.88 dB

Both return losses are below -10 dB, so the amplifier is well matched to 50 Ohm.

## Conclusion

The amplifier was successfully designed, simulated and built. It is stable, has good gain, and is well matched at 368 MHz.

## What I learned

- How to use S-parameters for RF design
- How to make an amplifier stable with K greater than 1
- How to do impedance matching to 50 Ohm
- How to build and test a real RF PCB with a network analyser
