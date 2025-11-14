# jkbms monitor

A Python monitor for JKBMS RS485-2 Modbus communication frames. This tool passively listens to the RS485-2 bus communication between JKBMS batteries and extracts battery status and configuration data, outputting it as structured JSON.

The monitor connects via TCP (e.g., from a Tasmota RS485-to-TCP bridge) or directly via serial port using an RS485-to-USB adapter. It passively monitors the existing communication between batteries without interfering with their operation, making it ideal for integration with home automation systems, monitoring dashboards, or data logging applications.

## Features

- **Real-time battery monitoring**: Extracts battery status including cell voltages, temperatures, SOC, current, and power
- **Configuration extraction**: Reads battery configuration parameters (voltage limits, current limits, temperature protection settings)
- **Multi-battery support**: Monitors up to 15 batteries (IDs 0-14) on the RS485-2 bus
- **Protocol parsing**: Parses Modbus RTU frames with CRC16 validation and data frames (55aaeb90 pattern)
- **Passive monitoring**: Only outputs responses (filters out requests), doesn't interfere with battery communication
- **Automatic reconnection**: Automatically reconnects on connection loss
- **Clean JSON output**: Structured JSON output suitable for piping to other tools (Node-RED) or logging systems

## Requirements

- Python 3.7+
- `pyserial` package (required for serial port support): `pip install pyserial`
- TCP connections use stdlib only (no additional dependencies)

## Supported Devices

This monitor supports the following JKBMS RS485-2 compatible devices:

- **PB2A16S20P** (tested with 2x batteries)
- **PB2A16S15P**
- **PB1A16S15P**
- **PB1A16S10P**

The monitor should work with other JKBMS RS485-2 compatible devices that use the same Modbus protocol.

## Limitations

- **Battery Support**: Only 15 batteries are supported (battery IDs 0-14). Battery ID 15 wraps around to battery ID 0, as battery ID 0 does not send requests.


## Installation

1. Clone or download this repository:
   ```bash
   git clone <repository-url>
   cd jkbms_monitor
   ```

2. Install dependencies (only needed for serial port support):
   ```bash
   pip install -r requirements.txt
   ```

   Or install only pyserial:
   ```bash
   pip install pyserial
   ```

   **Note**: If you only need TCP support, you can skip this step as TCP connections use Python's standard library.

3. Make the script executable (optional):
   ```bash
   chmod +x jkbms_monitor.py
   ```

## JK BMS Connection

To monitor existing communication between batteries on the RS485-2 bus, connect your monitoring device in parallel to the existing bus:

1. **RS485-to-USB Adapter** (for direct serial connection):
   - Connect the RS485 adapter's A+ and B- terminals to the corresponding A+ and B- lines on the RS485-2 bus
   - The adapter acts as a passive listener and does not interfere with battery communication
   - Use the serial connection format: `serial:/dev/ttyUSB0:115200`

2. **RS485-to-TCP Converter** (for network connection):
   - Connect the converter's RS485 terminals (A+, B-) to the RS485-2 bus
   - Configure the converter to listen/passively monitor the bus
   - Connect to the converter via TCP: `tcp:192.168.1.20:505`

**Important Notes:**
- Connect in **parallel** to the existing bus - do not break the connection between batteries
- The monitor listens passively and does not send commands to the batteries
- Ensure proper RS485 termination if you're at the end of the bus
- Typical RS485-2 settings: 115200 baud, 8N1 (8 data bits, no parity, 1 stop bit)

## Usage

The connection string is required as the first positional argument:

### TCP Connection

```bash
python3 jkbms_monitor.py tcp:192.168.1.20:505
```

### Serial Port Connection

```bash
python3 jkbms_monitor.py serial:/dev/ttyUSB0:115200
```

### Options

- `--debug`: Show detailed frame parsing information
- `--pretty`: Format JSON output with indentation

```bash
python3 jkbms_monitor.py tcp:192.168.1.20:505 --debug --pretty
```

## Output Format

The monitor outputs JSON objects to stdout, one per battery. Each battery data includes:

- `battery_id`: Battery ID (0-14)
- `timestamp`: Unix timestamp when data was collected
- `configuration`: Battery configuration parameters (voltage limits, current limits, temperature limits, etc.)
- `status`: Battery status information (cell voltages, temperatures, SOC, current, power, etc.)

### Example Output

```json
{
  "battery_id": 0,
  "timestamp": 1762940261,
  "status": {
    "cell_voltages": [
      3.345,
      3.345,
      3.345,
      3.345,
      3.348,
      3.346,
      3.345,
      3.346,
      3.347,
      3.346,
      3.346,
      3.345,
      3.344,
      3.346,
      3.345,
      3.345
    ],
    "cell_resistances": [
      0.08,
      0.077,
      0.091,
      0.102,
      0.119,
      0.129,
      0.142,
      0.148,
      0.146,
      0.129,
      0.123,
      0.109,
      0.101,
      0.086,
      0.077,
      0.068
    ],
    "mos_temp": 29.0,
    "power": 142.705,
    "current": 2.666,
    "temp1": 25.0,
    "temp2": 25.7,
    "temp3": 29.0,
    "temp4": 25.1,
    "balance_current": 0.0,
    "balance_action": false,
    "soc": 20,
    "remaining_capacity": 6.741,
    "total_capacity": 314.0,
    "cycle_count": 0.0,
    "cycle_capacity": 1.39,
    "soh": 100,
    "total_runtime": 75938.0,
    "charge_switch": true,
    "discharge_switch": true,
    "balance_switch": false,
    "pack_voltage": 53.52
  },
  "configuration": {
    "smart_sleep_voltage": 3.5,
    "cell_undervoltage_protection": 2.5,
    "cell_undervoltage_recovery": 2.9,
    "cell_overvoltage_protection": 3.65,
    "cell_overvoltage_recovery": 3.4,
    "balance_trigger_voltage": 0.01,
    "cell_soc100_voltage": 3.445,
    "cell_soc0_voltage": 2.7,
    "cell_request_charge_voltage": 3.45,
    "cell_request_float_voltage": 3.35,
    "power_off_voltage": 2.49,
    "max_charge_current": 200.0,
    "charge_overcurrent_delay": 3,
    "charge_overcurrent_recovery": 60,
    "max_discharge_current": 200.0,
    "discharge_overcurrent_delay": 300,
    "discharge_overcurrent_recovery": 60,
    "short_circuit_recovery": 30,
    "max_balance_current": 2.0,
    "charge_overtemp_protection": 70.0,
    "charge_overtemp_recovery": 60.0,
    "discharge_overtemp_protection": 70.0,
    "discharge_overtemp_recovery": 60.0,
    "charge_undertemp_protection": -10.0,
    "charge_undertemp_recovery": 0.0,
    "power_tube_overtemp_protection": 80.0,
    "power_tube_overtemp_recovery": 70.0,
    "cell_count": 16,
    "charging_switch": true,
    "discharging_switch": true,
    "balance_switch": true,
    "total_battery_capacity": 314.0,
    "short_circuit_delay": 5,
    "balance_starting_voltage": 3.0,
    "wire_resistance_1": 0.0,
    "device_address": 0,
    "display_always_on": true,
    "smart_sleep_switch": false,
    "disable_pcl_module": false,
    "timed_stored_data": true
  }
}
```

## Implementation Notes

- Parses both configuration and status frames
- Extracts all known fields including cell voltages, temperatures, SOC, current, power, and configuration parameters
- CRC16 validation uses standard Modbus RTU algorithm
- Outputs JSON to stdout, debug/log messages to stderr

## Error Handling

- Errors and connection status messages are logged to stderr
- JSON output goes to stdout (can be redirected to a file)
- Automatic reconnection on connection loss
- Invalid frames are skipped and parsing continues

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## References

- [jkbms-rs485-addon](https://github.com/jean-luc1203/jkbms-rs485-addon/)

