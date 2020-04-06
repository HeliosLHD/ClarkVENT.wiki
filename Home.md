![](https://github.com/HeliosLHD/ClarkVENT/blob/master/Pictures/Assembly.jpg)

# Welcome to the ClarkVENT wiki!

This is a completely open-source project with no warranties or fit-for-use statement of any kind expressed or implied.  This is simply something I'm trying with materials around the house in hope that my family or anyone else never needs to use it.

Basis:  Shortage of PAP mechanical ventilation equipment based on current outbreak projections
Objective:  Easily available parts and assembly, or ones that can be printed on a 125mm cube 3D printer
Safety:  Simplicity of design, reduction of moving parts and controls, easy to configure and operate

All files, parts, pictures, images, software, etc will be made available here.  This is a work in progress I started 5 April 2020.

Basic design:
- a commercially available HVLP spray  pump to provide adjustable and constant high volume, moderate static pressure airflow  (Wagner FLEXio 4000 or similar)
- a valve body to accept incoming and outgoing connections
- a rotary valve sequencer cartridge to control incoming/outgoing flow in a continuous fashion
- a small low-torque stepper motor and controller similar to those used on 3D printers
- a simple stepper motor control control electronics, based on Arduino or Raspberry PI

Near-term add-ons:
- mechanical pressure vent vale on inlet, pluggable and stacked design, possibly 8oz lead sinker on 1.12"/28mm diameter disc
- mechanical U-tube or electronic (manifold air pressure) sensor for system monitoring
- use second channel of motor control to speed adjust HVLP air source

Principle of Operation:
- airflow source is adjusted to provide nominal flow and maximum pressure required (40 cm H2O or about 0.57 psi)
- sequencer is aligned to start of inflow before locking the stepper poles (calibration)
- sequencer is started that adjusts the timing of the 200 steps/revolution to create desired inhale/exhale timing
- total inlet flow is controlled either with HVLP speed control or restrictor plate in inlet

Sources:
- https://www.adafruit.com/
- https://www.lowes.com/
- https://www.raspberrypi.org/