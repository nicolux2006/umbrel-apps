# nicolux2006 Umbrel App Store

Community applications for umbrelOS, maintained by nicolux2006.

## Included apps

- **Z-Wave JS UI**: Hardware-independent Z-Wave network management for compatible USB controllers.

## Install

1. Open the App Store in umbrelOS.
2. Open the menu in the top-right corner.
3. Select **Community App Stores**.
4. Add this repository:
   `https://github.com/nicolux2006/umbrel-apps`
5. Find **Z-Wave JS UI** and install it.

## Supported hardware and first setup

The app is not tied to a specific controller or USB serial path. It provides access to host devices and udev information so users can select the serial device exposed by their own Z-Wave controller.

1. Connect a compatible Z-Wave USB controller to the Umbrel host.
2. Open Z-Wave JS UI.
3. Find the controller's stable path under `/dev/serial/by-id/` (recommended), or its device path such as `/dev/ttyACM0` or `/dev/ttyUSB0`.
4. Select that path in the Z-Wave JS UI driver settings and start the driver.

The serial path varies by controller and host. Do not assume that every device uses the same `ttyUSB` or `ttyACM` number.

**Security note:** The app runs with privileged container access to support different USB serial controllers. Install it only on an Umbrel host you trust.

## Home Assistant

The Z-Wave JS UI WebSocket server is published on TCP port `3000`.
In Home Assistant, configure the Z-Wave integration with:

`ws://<umbrel-ip>:3000`

Keep this port on your trusted local network. Do not expose it publicly.

## Z-Wave security

Generate and securely back up the S0/S2 security keys in Z-Wave JS UI before pairing secure devices.
