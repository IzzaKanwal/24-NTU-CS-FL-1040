# ESP32-Static-IP-Homework

## Objective
Connect an ESP32 to Wi-Fi using a manually configured Static IP address (instead of DHCP) with `WiFi.config()`, and show the connection details on the Serial Monitor.

## Hardware / Simulation Setup
- Board: ESP32 DevKit C (simulated in Wokwi, no extra components needed)
- Tools: VS Code, PlatformIO extension, Wokwi for VS Code extension
- Serial Monitor baud rate: 115200

## Wi-Fi Configuration
| Setting  | Value |
|----------|-------|
| SSID     | `Wokwi-GUEST` |
| Password | (empty, open network) |
| Channel  | 6 |

## Static IP Parameters
| Parameter     | Value |
|---------------|-------|
| IP Address    | 10.13.37.200 |
| Gateway       | 10.13.37.1 |
| Subnet Mask   | 255.255.255.0 |
| Primary DNS   | 8.8.8.8 |
| Secondary DNS | 8.8.4.4 (optional) |

For a real router, change these to match your own network (for example 192.168.1.200 / 192.168.1.1) and use your real SSID and password.

## How to Run
1. Clone the repository and open the folder in VS Code.
2. Build with PlatformIO: click the tick icon or run `pio run`.
3. Press `F1` and choose **Wokwi: Start Simulator**.
4. Open the Serial Monitor panel inside Wokwi.

## Expected Output
```
Connecting to WiFi...
....
WiFi Connected Successfully!
Network Configuration:
IP Address: 10.13.37.200
Gateway: 10.13.37.1
Subnet Mask: 255.255.255.0
Primary DNS: 8.8.8.8
Secondary DNS: 8.8.4.4
```

## Notes / Limitation
Wokwi's virtual network is not a real router, so static-IP behaviour may not be fully verified in simulation. For a full test, flash the same code to a physical ESP32 on a real router with matching settings.
