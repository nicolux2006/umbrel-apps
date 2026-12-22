# nicolux2006 Umbrel App Store

Community applications for umbrelOS, maintained by nicolux2006.

## Included apps

- **InfiniDysk** (`nicolux-infinidysk`): Usenet-backed virtual media library with a SABnzbd-compatible API, WebDAV and on-demand streaming for Jellyfin and other media servers.
- **Z-Wave JS UI** (`nicolux-zwave-js-ui`): Hardware-independent Z-Wave network management for compatible USB controllers.

## Install

1. Open the App Store in umbrelOS.
2. Open the menu in the top-right corner.
3. Select **Community App Stores**.
4. Add this repository: `https://github.com/nicolux2006/umbrel-apps`
5. Refresh the app store and find the desired app.

## InfiniDysk

This app packages the official InfiniDysk container and uses the original upstream project logo. Configuration is stored persistently in the app data directory. InfiniDysk 2.x requires FUSE and elevated container capabilities for its virtual filesystem.

After installation:

1. Open InfiniDysk and create the initial administrator account.
2. Add your Usenet provider in the InfiniDysk settings.
3. Add InfiniDysk to Sonarr and Radarr as a SABnzbd-compatible download client.
4. Configure Jellyfin using InfiniDysk's WebDAV or STRM integration as described in the [upstream documentation](https://www.infinidysk.com/v2/).

The InfiniDysk web UI is exposed through Umbrel's app proxy. Other apps on the Umbrel Docker network can reach its internal API at `http://nicolux-infinidysk_server_1:3000`. The app uses the unique Umbrel browser port `3190`.

**Security note:** InfiniDysk is granted access to `/dev/fuse`, `SYS_ADMIN`, and the host's shared `/mnt` mount. Install it only on an Umbrel host you trust.

## Z-Wave JS UI

The app is not tied to a specific controller or USB serial path. It provides access to host devices and udev information so users can select the serial device exposed by their own Z-Wave controller.

1. Connect a compatible Z-Wave USB controller to the Umbrel host.
2. Open Z-Wave JS UI.
3. Find the controller's stable path under `/dev/serial/by-id/` (recommended), or its device path such as `/dev/ttyACM0` or `/dev/ttyUSB0`.
4. Select that path in the Z-Wave JS UI driver settings and start the driver.

The serial path varies by controller and host. Do not assume that every device uses the same `ttyUSB` or `ttyACM` number.

**Security note:** The app runs with privileged container access to support different USB serial controllers. Install it only on an Umbrel host you trust.

## Home Assistant

The Z-Wave JS UI WebSocket server is published on TCP port `3000`. In Home Assistant, configure the Z-Wave integration with `ws://<umbrel-ip>:3000`. Keep this port on your trusted local network. Do not expose it publicly.

## Z-Wave security

Generate and securely back up the S0/S2 security keys in Z-Wave JS UI before pairing secure devices.

## Contact

[contact@nicolux2006.at](mailto:contact@nicolux2006.at)
