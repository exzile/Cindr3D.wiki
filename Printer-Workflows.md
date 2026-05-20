# Printer Workflows

Cindr3D treats printer control as a cross-firmware workflow. Tabs and commands adapt to the connected printer when enough information is available.

For setup-specific guides, see [[Printer Connection Setup]], [[Camera Setup]], [[Filament Profiles]], [[Mid-print Object Cancellation]], [[Print Tuning and Utilities]], and [[Print Farm Intelligence]].

![Cindr3D printer dashboard connection view](images/cindr3d-printer-dashboard.png)

![Cindr3D printer feature filter](images/cindr3d-feature-printer-filter.png)

## Connected Printer Dashboard

When a printer is configured, Cindr3D opens the full printer ribbon and live dashboard controls.

![Cindr3D connected printer dashboard](images/cindr3d-printer-dashboard-live.png)

## Supported Ecosystems

| Feature Area | Klipper | Duet/RRF | Marlin USB | Other |
|--------------|---------|----------|------------|-------|
| Live dashboard | Yes | Yes | Yes | Yes |
| Cameras | Yes | Yes | Yes | Yes |
| Files | Yes | Yes | Varies | Varies |
| Macros | Yes | Yes | Varies | Varies |
| Object cancellation | `EXCLUDE_OBJECT` | `M486` | `M486` | Workaround notes |
| Bed maps | Moonraker mesh | `heightmap.csv` | `G29` | Varies |
| Input shaper | `SET_INPUT_SHAPER` | `M593` | `M593` | Notes |
| Pressure advance | `SET_PRESSURE_ADVANCE` | `M572` | `M900` | Notes |
| Power controls | Moonraker or HTTP plugs | HTTP plugs | HTTP plugs | HTTP plugs |
| Spools | Spoolman bridge or local | Local | Local | Local |
| Timelapse | moonraker-timelapse or browser | Browser | Browser | Browser |

## Object Cancellation

Cindr3D-sliced jobs emit object labels automatically. For files from other slicers, enable object labels in the slicer where available.

Object cancellation can be managed from:

- Exclude Object tab
- Object Cancellation dashboard card
- 3D Print Preview viewport context menu

## Fleet Operations

Fleet features help small workshops manage more than one printer:

- Persistent smart queue
- Job routing by build volume, loaded material, nozzle size, printer profile, and availability
- Split-copy workflows across multiple printers
- All Cameras view across saved printers
- Layer Gallery snapshots and ZIP export
- Per-printer camera stream configuration
- PTZ presets for supported network cameras
- Spool tracking and material roll-up

## Machine Status

The Status tab summarizes firmware state, endstops, probes, sensors, boards, motors, outputs, and network information from the connected printer.

![Cindr3D printer status tab](images/cindr3d-printer-status.png)

## Bed Height Map

The Height Map tab provides 2D and 3D bed visualization, probing actions, mesh compensation controls, and deviation statistics.

![Cindr3D printer height map](images/cindr3d-printer-height-map.png)

## Integrations

Cindr3D supports workshop automation through:

- Generic webhooks
- Discord
- Slack
- Telegram
- MQTT
- Home Assistant REST/discovery payloads

Common events include `PRINT_START`, `LAYER_CHANGE`, `PAUSED`, `FAILED`, and `DONE`.

## Enclosure And Safety

Safety-oriented controls include:

- Chamber temperature monitoring and control
- Ramp curves, preheat, and cooldown behavior
- Door-open interlock
- Air-quality thresholds through MQTT topics
- Stepper driver tuning for current, microsteps, and driver mode where firmware supports it
