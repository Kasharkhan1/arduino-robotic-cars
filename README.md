# Arduino Robotic Cars

Three robot car projects built with Arduino:

- **Bluetooth-Controlled Car:** driven from a phone over a Bluetooth module
- **IR-Based Robotic Car:** uses IR sensors to react to its surroundings
- **Autonomous Robot:** moves on its own using sensor input

## How they work
### Bluetooth-Controlled Car
```mermaid
flowchart LR
    P[Phone app] -->|Bluetooth| B[Bluetooth module] --> A[Arduino] --> M[Motor driver] --> W[DC motors]
```
### IR-Based Robotic Car
```mermaid
flowchart LR
    IR[IR sensors] --> A[Arduino] --> M[Motor driver] --> W[DC motors]
```
### Autonomous Robot
```mermaid
flowchart LR
    S[Sensors] --> A[Arduino<br/>decides direction] --> M[Motor driver] --> W[DC motors]
```

_This diagram was drawn for this README to show how the project works. Photos of the real build are coming soon._

## Tech stack
Arduino, Embedded C/C++, motor drivers, DC motors, Bluetooth module, IR sensors, robotic chassis assembly

## Repository contents
Arduino sketches, photos and demo videos for each car will be added here.
