# Automatic Water Level Control System

A compact, low-cost water level control system using a Master and Slave unit to monitor and control tank levels automatically. This README summarizes the project purpose, hardware components, wiring, operation and includes photos from the Images folder.

---

## Overview

This project provides a simple, modular system to maintain water levels in tanks using sensor inputs and relay outputs. A Master unit coordinates a Slave unit; Slave measurea water level and switch pumps. The design emphasizes reliability, easy assembly, and enclosed Slave units for field deployment.

## Features

- Master–Slave architecture for scalability
- Enclosed Slave units for robust field use
- Button for pairing master and slave
- Simple wiring between Master, Slaves, sensors and pumps

## Components

- Master Unit: solar-powered controller that sits at the tank, aggregates inputs and controls Slave.
- Slave Unit: mains-powered having a relay (housed in enclosure).
- Slave Enclosure: weather-proof case for the Slave electronics.

## Photos

Master unit:

![Master Unit](Images/Master%20Unit.jpg)

Slave unit (assembled PCB):

![Slave Unit](Images/Slave%20Unit.jpg)

Slave enclosure (installed):

![Slave Enclosure](Images/Slave%20Enclosure.jpg)

> All photos are located in the Images/ folder.

## How it works

1. Sensor on master measure water level using float sensor.
2. Master reports level/status to Slave using ESP-NOW.
3. Slave decides pump actions and commands relay.
4. Slave actuates pumps via relay outputs.

## Wiring & Assembly (high level)

- Power: Provide regulated DC supply to Master and ac power to Slave.
- Sensors: Connect float sensor to digital input on master PCB.
- Actuators: Connect pump to Slave unit terminals; ensure mains wiring is done by qualified personnel.

## Safety

- Mains wiring must be performed by a qualified electrician.
- Use proper fusing and isolation for pump/valve circuits.

## License & Credits

Open for modification; include appropriate license file if publishing.

---
