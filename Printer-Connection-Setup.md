# Printer Connection Setup

Connection settings are saved per printer. Open **3D Printer**, find the printer card, choose **Settings**, then use **Connection** to pick firmware, transport, host, and reconnect behavior.

![Cindr3D Klipper connection settings](images/help-conn-network-klipper.png)

## Setup Flow

1. Apply a printer preset if one matches the machine.
2. Choose the board firmware.
3. Choose Network or USB transport.
4. Fill the required host, password, or serial fields.
5. Run **Test Connection**.
6. Use **Connect** only after the test succeeds.

## Presets

Presets patch common defaults such as board type, baud rate, build volume, and kinematics. They do not save or connect automatically.

![Cindr3D printer preset row](images/help-conn-preset-row.png)

Use **Custom** when you want to leave existing values unchanged.

## Firmware Type

The board type controls which API and object model Cindr3D expects.

![Cindr3D board type selector](images/help-conn-board-types.png)

Supported paths include Duet/RRF, Klipper, Marlin, Smoothieware, grbl, Repetier, and generic G-code transport. Choosing the wrong firmware type is the most common setup mistake.

## Network Setup

For network mode, enter the hostname or IP without extra path text. Use a raw IP address when `.local` names are unreliable.

Examples:

- `192.168.1.100`
- `myprinter.local`
- `klipper.home`

## Duet Standalone vs SBC

Duet/RRF printers have an extra mode selector.

![Cindr3D Duet connection mode](images/help-conn-network-duet.png)

Standalone means the Duet board serves HTTP/WebSocket directly. SBC means Duet Software Framework runs on a Raspberry Pi or similar board connected to the Duet.

## USB Setup

USB mode uses Web Serial from a Chromium browser over HTTPS or `localhost`.

![Cindr3D USB connection setup](images/help-conn-usb.png)

Requirements:

- Chrome, Edge, Brave, Arc, or another Chromium browser.
- A real USB data cable.
- The correct baud rate for the firmware.
- No other application currently holding the serial port.

USB is useful for direct G-code transport, but network mode is required for richer file listings, object models, graphs, height maps, and firmware-specific dashboards.

For the deeper serial workflow, see [[USB Connection (Web Serial)]].

## Test, Then Connect

Always run **Test Connection** first. It verifies host, firmware type, and password without opening the persistent live session.

![Cindr3D connection action buttons](images/help-conn-buttons.png)

Common failures:

- Connection refused: wrong IP/host, printer off, or service not running.
- Unauthorized: wrong password or token.
- Timeout: network route, firewall, Wi-Fi, or printer service issue.
- Garbled USB output: wrong baud rate.

## Auto-Reconnect

Auto-reconnect can retry dropped network or USB sessions after the connection settings are known-good.

![Cindr3D auto reconnect toggle](images/help-conn-auto-reconnect.png)

Leave it off during first setup so connection errors stay obvious. Enable it once testing is stable, then tune retry interval and max retries to match the workshop network.

## Related Pages

- [[Printer Workflows]]
- [[USB Connection (Web Serial)]]
- [[Camera Setup]]
- [[Troubleshooting]]
