# CF-Device Rugged Linux Vehicle Terminals

Technical integration reference for vehicle OEMs, fleet telematics integrators, and precision-agriculture engineers deploying [CF-Device Linux Rugged Vehicle-Mount Terminals](https://www.cf-device.com/linux-rugged-vehicle-tablet/) across the 7"–12.1" VCM lineup and screenless vehicle computers.

## Hardware Platforms (Debian Linux 5.4.254 / 5.10 / 6.1)

- **TANK V2 (Screenless Fanless Vehicle Computer):** Compact `0.69 kg` die-cast aluminum chassis (**IP65 rated** with **100% factory airtightness and power-on functional inspection**), supporting Debian Linux `5.10`, 4× CAN channels (2× CAN 2.0B + 2× CAN FD), M12 8-Pin FPD-Link + optional HDMI video output, and fixed `9–36V DC` (12V/24V vehicle rail; hardware-fixed by model) configurable ACC-triggered delayed power-off / low-power mode via MCU & SDK (ms-level) with no internal Li-ion battery. Rated for `-30°C to +70°C` operation and `7.0 Grms` (`10–1000 Hz`) / `50g` vibration and shock tested to MIL-STD-810 & ISO 16750. See the [CF-Device TANK V2 Fanless CAN FD Vehicle Computer](https://www.cf-device.com/product/tank-v2/) specification page.
- **VCM M12 (10.1" AI & Multi-Camera Terminal):** Powered by Qualcomm QCM6490 (up to 12 TOPS AI), supporting Debian Linux `5.4.254`, 8× AHD camera inputs, 2× CAN channels, fixed `9–36V DC` (12V/24V vehicle rail; hardware-fixed by model) without an internal Li-ion battery, **IP65 rated** with **100% factory airtightness and power-on functional inspection**, and `-30°C to +70°C` operation.
- **VCM V12-2 / VCM V7-2 / VCM V12 PRO:** Rugged `7"–12.1"` IP65 Linux `5.10` terminals running `5–36V DC` direct vehicle power, offering up to 4× SocketCAN or Dual CAN + CAN FD interfaces for heavy machinery and agricultural cabs.

## Reboot-Safe `systemd` SocketCAN & CAN FD Configuration

Use `ExecStartPre` in `systemd` to reset bus-off states before starting telemetry workers:

```ini
[Service]
Type=simple
EnvironmentFile=/etc/default/can-telemetry
ExecStartPre=-/sbin/ip link set can0 down
ExecStartPre=/sbin/ip link set can0 type can bitrate 500000 dbitrate 2000000 fd on restart-ms 100
ExecStartPre=/sbin/ip link set can0 up
ExecStart=/usr/bin/python3 /opt/vehicle-can/can_worker.py
Restart=on-failure
RestartSec=3
```

For `250 kbps` J1939 or ISO 11783 agricultural implement buses paired with the [CF ISOBUS VT & ISO 11783 Task Controller SDK](https://www.cf-device.com/software/isobus-vt-sdk/), omit `dbitrate 2000000 fd on` and set `bitrate 250000`. Lock down `/etc/default/can-telemetry` with `chmod 600`.

## `python-can` `CanError` Reconnect Pattern

```python
import time
import can

def run_can_loop(channel: str = "can0") -> None:
    while True:
        bus = None
        try:
            bus = can.interface.Bus(interface="socketcan", channel=channel)
            while True:
                msg = bus.recv(timeout=1.0)
                if msg is not None:
                    pass
        except can.CanError:
            time.sleep(2.0)
        finally:
            if bus is not None:
                bus.shutdown()
```

---
*Maintained by CF-Device Engineering (Shenzhen CF INTECH Intelligent Technology Co., Ltd., Shenzhen in-house R&D & ISO 9001:2015 Shenzhen factory).*
