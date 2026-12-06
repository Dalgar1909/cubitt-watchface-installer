# Cubitt AURA Pro Watch-Face Installer (unofficial)

A single-page **Web Bluetooth** tool that reads a Cubitt AURA Pro smartwatch and installs custom watch faces (`.bin`) directly from the browser, without the vendor app.

The watch runs a Creek-based firmware. I reverse-engineered the BLE exchange from logs to understand how faces are listed and uploaded, then wrapped it in a small tool with strict validation before anything is written.

> ⚠️ Experimental and unofficial. Not affiliated with Cubitt or Creek. Writing to a device always carries some risk; use it at your own discretion.

## Features

- **Read-only diagnostics:** model and firmware, screen size, installed faces and free storage, active face and transfer MTU.
- **Container validation before upload:** magic number, compression type, resource index and CRC-32 are all checked; invalid files are rejected.
- **Safe transfer:** chunked upload with a CRC-16 acknowledgement for every block, duplicate and storage checks, and post-install verification that the watch lists the new face.
- **Full log** of every TX/RX frame, copyable for debugging.

## Usage

1. Close the vendor app (and any BLE tool such as nRF Connect) so the watch is free.
2. Open `index.html` in **Chrome on Android or desktop** (Web Bluetooth required; serve it over `https://` or `localhost`).
3. *Connect* → pick the watch → *Read* to see the diagnostics.
4. Choose a `.bin` face, tick the confirmation box and *Install*.

The interface is in Spanish.

## How it works

See [`docs/protocol.md`](docs/protocol.md) for the frame format, the inquiry messages and the upload sequence, and for the layout of the `.bin` container.

## What is not included

No watch-face files are distributed here. Faces built from third-party artwork belong to their owners.

## License

MIT
