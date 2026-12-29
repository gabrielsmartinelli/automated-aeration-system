# Automated Aeration System

Keeps fish-farm tanks oxygenated: reads dissolved oxygen and temperature over Modbus RTU, sends the readings by radio to a Raspberry Pi, and switches four aerators based on thresholds set by the operator.

Graduation project, Computer Engineering, UTFPR (Brazil), 2025. Working prototype: the sensor is simulated and LEDs stand in for the aerators.

![Prototype running: Raspberry Pi with radio, laptop simulating the sensor, STM32 circuit with relays, and the control panel on a phone](images/setup.jpg)

*Left to right: Raspberry Pi with its radio, control panel shown on a phone, laptop running the sensor simulator, and the STM32 circuit. Three of the four aerators are on, matching the panel.*

<img src="images/circuit.jpg" width="560" alt="STM32 Black Pill, nRF24L01+ radio, RS-485 adapter, four relays and four lit LEDs on breadboards">

*STM32 circuit with all four aerators on.*

## How it works

```mermaid
flowchart LR
    S["Sensor simulator<br/>(Yokogawa DO71, Python)"] -- "Modbus RTU / RS-485" --> M["STM32 Black Pill"]
    M -- "nRF24L01+ : oxygen, temperature" --> R["Raspberry Pi<br/>control panel (PySide6)"]
    R -- "nRF24L01+ : relay mask" --> M
    M --> A["4 relays / aerators"]
```

1. The STM32 polls the sensor and transmits the readings.
2. The Raspberry Pi compares the oxygen level with each aerator's threshold, adds any manual override, and sends back a 1-byte relay mask.
3. The STM32 applies the mask, one relay every 5 seconds, so the aerators do not all start at once.

## Designed to fail safe

Without oxygen, fish die within a short time, so every failure turns the aerators **on**:

- All relays start on at power-up.
- No command from the Raspberry Pi for 5 minutes: all aerators turn on.
- No valid sensor reading for 5 minutes: oxygen is reported as zero, which triggers every aerator with a threshold set.
- Modbus frames are checked with CRC-16; radio messages use CRC, acknowledgement and retries.

## Repository

| Path | Contents |
|---|---|
| `BlackPill/` | STM32 firmware (Arduino framework, C++): Modbus master, radio, relays |
| `Raspberry/` | Control panel and radio communication (Python) |
| `yokogawa_do71.py` | Modbus RTU sensor simulator |

## Running it

- **Firmware:** Arduino IDE with STM32 board support and the `RF24` library. Pin mapping is in `BlackPill/pins.h`.
- **Control panel (Raspberry Pi):** `pip install PySide6 pyrf24`, then `python Raspberry/programa.py`.
- **Simulator (any computer with a USB/RS-485 adapter):** `pip install "pymodbus<3" pyserial`, then `python yokogawa_do71.py`. Type `o2=7.8` or `t=23.5` to change the readings.

## Known limitations

- An aerator is shown as on when the command is sent, even if the radio did not confirm it.
- There is no hysteresis: a reading that hovers around the threshold can switch an aerator repeatedly.
- The radio link is not encrypted or authenticated.
- The user interface and code comments are in Portuguese.

## License

MIT
