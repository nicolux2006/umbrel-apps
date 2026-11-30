# nicolux2006 Umbrel App Store

Community applications for umbrelOS, maintained by nicolux2006.

## Included apps

- **Z-Wave JS UI**: Z-Wave network management for the Aeotec Z-Stick 10 Pro.

## Install

1. Open the App Store in umbrelOS.
2. Open the menu in the top-right corner.
3. Select **Community App Stores**.
4. Add this repository:
   `https://github.com/nicolux2006/umbrel-apps`
5. Find **Z-Wave JS UI** and install it.

## Hardware

The Z-Wave JS UI app maps the Aeotec Z-Stick 10 Pro's second CP2105 serial interface:

`/dev/serial/by-id/usb-Silicon_Labs_CP2105_Dual_USB_to_UART_Bridge_Controller_00C3A0B9-if01-port0`

The first interface (`if00-port0`) remains assigned to Zigbee2MQTT.

## Home Assistant

The Z-Wave JS UI WebSocket server is published on TCP port `3000`.
In Home Assistant, configure the Z-Wave integration with:

`ws://<umbrel-ip>:3000`

Keep this port on your trusted local network. Do not expose it publicly.

## Z-Wave security

Generate and securely back up the S0/S2 security keys in Z-Wave JS UI before pairing secure devices.
