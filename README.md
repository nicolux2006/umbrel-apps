# nicolux2006 Umbrel App Store

Community applications for umbrelOS, maintained by nicolux2006.

## Included apps

- **Z-Wave JS UI** (`zwave-js-ui`): Hardware-independent Z-Wave network management for compatible USB controllers.
- **InfiniDysk**: Usenet-backed virtual media library with a SABnzbd-compatible API, WebDAV and on-demand streaming for Jellyfin and other media servers.

## Install

1. Open the App Store in umbrelOS.
2. Open the menu in the top-right corner.
3. Select **Community App Stores**.
4. Add this repository:
   `https://github.com/nicolux2006/umbrel-apps`
5. Find the desired app and install it.

## InfiniDysk

This app packages the official InfiniDysk container and uses the original upstream project logo. It stores its configuration in the Umbrel app data directory and keeps the official FUSE mount and shared mount configuration required by InfiniDysk 2.x.

After installation:

1. Open InfiniDysk and create the initial administrator account before exposing it beyond your trusted network.
2. Add your Usenet provider in the InfiniDysk settings.
3. Add InfiniDysk to Sonarr and Radarr as a SABnzbd-compatible download client.
4. Configure the Jellyfin library integration using InfiniDysk's WebDAV or STRM options as described in the [upstream documentation](https://www.infinidysk.com/v2/).

The app does not publish TCP port 3000 directly on the Umbrel host. Umbrel's app proxy handles browser access, and other apps on the Umbrel Docker network can reach the service at `http://infinidysk_server_1:3000`.

**Important:** InfiniDysk requires FUSE and elevated container capabilities to provide its virtual filesystem. The container is granted access to `/dev/fuse`, `SYS_ADMIN`, and the host's shared `/mnt` mount. Install it only on an Umbrel host you trust.

## Z-Wave JS UI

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
