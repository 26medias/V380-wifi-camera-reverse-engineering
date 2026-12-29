# V380 Wi-Fi Camera — Reverse Engineering

Stream a **V380 / "macrovideo" Wi-Fi camera on your local network without the vendor app**.

This project documents the reverse-engineered communication protocol and provides a local Node.js client that discovers, authenticates, receives, decrypts, and serves the camera's video stream over HTTP.

No cloud account. No vendor app. No vendor cloud connection.

The goal is to access the camera directly on your LAN and make its video available through a standard web browser.

- 📖 **[PROTOCOL.md](PROTOCOL.md)** — protocol documented byte-by-byte: discovery, AES login, media-key derivation, frame framing, and decryption.
- 🎥 **[`v380-mjpeg.js`](v380-mjpeg.js)** — Node.js client with HTTP streaming and browser playback support.
- 🧪 Sibling project: **[CY365-wifi-camera-reverse-engineering](https://github.com/26medias/CY365-wifi-camera-reverse-engineering)** — reverse engineering of another encrypted Wi-Fi camera family.

---

## Does my camera match?

| | |
|---|---|
| **App** | V380 / V380 Pro |
| **Reference unit** | Model `AC54`, EXIF manufacturer `JLDV`, `deviceVersion 31` |
| **Bought from** | [AliExpress listing](https://www.aliexpress.com/item/1005009307282734.html) |
| **Known TCP port** | TCP `8800` |
| **Family marker** | Login key string `macrovideo+*#!^@` inside the app |

Different cameras and firmware versions may expose different video formats.

The reference camera used during protocol reverse engineering originally suggested an MJPEG stream. However, the tested unit in this project delivers **H.264 video**, which requires a different browser playback pipeline.

An open TCP port `8800` is a useful indicator, but it does not guarantee compatibility with every V380 camera.

---

## Quick start

Clone the repository:

```bash
git clone https://github.com/26medias/V380-wifi-camera-reverse-engineering
cd V380-wifi-camera-reverse-engineering
```

Create your configuration:

```bash
cp config.example.sh config.sh
```

Edit `config.sh` with your camera credentials:

```bash
DEVICE_ID=12345678
PASSWORD=
MAC=
HTTP_PORT=8090
```

Install the required local dependencies:

```bash
npm install
```

Install FFmpeg if it is not already available on your system.

On macOS with Homebrew:

```bash
brew install ffmpeg
```

Start the client:

```bash
./run-v380.sh
```

Open the browser:

```text
http://localhost:8090/
```

**Important:** Browser playback must use the local copy of `hls.js` served by the project. It must not load JavaScript from a CDN or any external website.

Once the required files and tools are installed, camera discovery, authentication, video processing, and browser playback operate entirely over the local network without an Internet connection.

---

## Video playback architecture

The client supports different video formats depending on the camera and firmware.

### MJPEG cameras

For cameras that deliver JPEG frames, the client can expose the original MJPEG HTTP stream.

```text
V380 camera
    |
    v
Proprietary TCP protocol
    |
    v
Authentication and decryption
    |
    v
JPEG frames
    |
    v
HTTP MJPEG stream
    |
    v
Browser / VLC / compatible clients
```

### H.264 cameras

The tested camera in this project delivers H.264 elementary-stream data rather than JPEG frames.

Browsers do not generally play a raw H.264 elementary stream directly through an HTML video element. The client therefore uses FFmpeg to package the incoming H.264 stream into HLS.

```text
V380 camera
    |
    v
Proprietary TCP protocol
    |
    v
Authentication and decryption
    |
    v
H.264 elementary stream
    |
    v
FFmpeg (stream copy, no video re-encoding)
    |
    v
HLS playlist + MPEG-TS segments
    |
    v
Local HTTP server
    |
    v
hls.js / native HLS
    |
    v
Browser
```

FFmpeg uses stream copy (`-c:v copy`), so the video is not decoded and re-encoded. It packages the existing H.264 stream into HLS segments.

This avoids unnecessary CPU usage and preserves the original video quality.

### Local-only playback

The entire playback pipeline is designed to run locally:

- FFmpeg runs on the same machine as the Node.js client.
- HLS playlists and video segments are generated locally.
- The HTTP server serves the playlist and segments.
- `hls.js` is hosted locally by the project.
- No vendor cloud service or external CDN is required during operation.

Internet access must not be required for normal camera viewing.

---

## HTTP endpoints

| Endpoint | Description |
|---|---|
| `/` | Browser live-view page |
| `/stream` | MJPEG multipart HTTP stream |
| `/snapshot` | Latest JPEG snapshot |
| `/hls/index.m3u8` | HLS live playlist |
| `/hls/segment_XXX.ts` | MPEG-TS video segments |

The MJPEG endpoints are intended for compatible cameras. The HLS endpoints are used for the H.264 playback pipeline.

---

## Requirements

### Base requirements

- Node.js 18 or newer.
- A V380 camera compatible with the reverse-engineered protocol.
- Local network connectivity between the camera and the computer.

### Additional requirements for H.264 playback

- FFmpeg installed and accessible by the Node.js process.
- A local copy of `hls.js` included in the project.

The project must not load `hls.js` from a remote CDN.

If FFmpeg is not in the system PATH, configure its executable path using `FFMPEG_PATH`.

Example:

```bash
FFMPEG_PATH=/opt/homebrew/bin/ffmpeg ./run-v380.sh
```

On other systems, use the appropriate FFmpeg executable path.

---

## The username gotcha

**The username is the device ID, not `admin`.**

Existing V380 tools often default to `admin`, which this firmware rejects with result code `1011` (invalid username).

The working username is the camera's device ID as a decimal string.

The login result codes are useful when debugging:

| Code | Meaning |
|---|---|
| `1001` | OK |
| `1011` | Invalid username |
| `1012` | Invalid password |
| `1018` | Invalid device ID |

---

## How the protocol works

The simplified communication sequence:

```text
UDP broadcast "NVDEVSEARCH^100" -> :10008
    |
    v
Discover camera and device ID

TCP :8800
    |
    v
Command 1167 (authentication)
    |
    v
Command 1168 + authTicket
    |
    v
Command 301 (stream login, carries ticket)
    |
    v
Response 401 + width / height
    |
    v
Command 303 (start video)
    |
    v
0x7F-framed fragments
    |
    v
Reassemble frames
    |
    v
AES decryption
    |
    v
JPEG or H.264/H.265 payload
```

Media is partially AES-128-ECB encrypted: 64 bytes of every 80-byte window, keyed by:

```text
u32le(authTicket) ++ 0x618123462c14795c ++ 0x82800df0
```

Full protocol details, packet structures, byte tables, and result codes are documented in **[PROTOCOL.md](PROTOCOL.md)**.

---

## Features

- **Automatic camera discovery** — native V380 discovery, followed by MAC-address lookup when necessary.
- **IP re-resolution** — the camera IP is resolved again on reconnect, so DHCP changes do not permanently break the connection.
- **Automatic reconnection** — a watchdog detects silent stream stalls and reconnects.
- **MJPEG support** — serves JPEG frames through the original HTTP streaming endpoint when supported by the camera.
- **H.264 browser playback** — packages H.264 video into HLS using FFmpeg.
- **No video re-encoding** — FFmpeg uses stream copy for H.264.
- **Local HTTP server** — serves the browser interface, playlists, and video segments.
- **Offline operation** — browser playback uses locally hosted assets, without external CDN dependencies.

---

## Known behaviours and limitations

### Single camera session

The camera may only serve one active client at a time.

If the vendor phone app connects, the local client may stop receiving frames until the app disconnects.

### Silent stalls

Some cameras leave a TCP connection open even when video frames stop arriving.

The watchdog monitors frame activity and reconnects when necessary.

### Different video formats

Not all V380 units deliver the same format.

- JPEG frames can be served through MJPEG.
- H.264 video requires the FFmpeg/HLS pipeline.
- H.265 cameras may require additional browser compatibility handling.

Do not assume that every camera in the V380 family behaves identically.

### HLS latency

HLS introduces some delay compared with a direct stream.

The current configuration uses short segments and a limited playlist to keep latency relatively low. Actual delay depends on the camera, network, browser, and FFmpeg configuration.

### Resource usage

The H.264 pipeline uses FFmpeg to package video without re-encoding.

This is substantially lighter than transcoding, but the server still needs enough resources to receive, process, and serve the stream.

---

## Security notes

This is worth stating plainly:

- The password is **obfuscated, not encrypted**. It is AES-ECB'd with a random key `rk` transmitted in the same packet, under a constant key (`macrovideo+*#!^@`) compiled into every copy of the app.
- The media key is derived from a hard-coded constant and a four-byte ticket supplied by the camera in plaintext.
- There is no meaningful secret key exchange.
- Treat V380 credentials as exposed on networks you do not control.
- Keep these cameras isolated from your main network when possible.
- Do not expose the local HTTP streaming server directly to the public Internet.

**Do not commit your own credentials.**

`config.sh` must remain gitignored. A device ID and password together are sufficient to authenticate to the camera. Never publish them in issues, logs, or screenshots.

---

## Generated files

The HLS pipeline creates files in:

```text
public/
└── hls/
    ├── index.m3u8
    ├── segment_XXX.ts
    └── ...
```

These files are generated while the camera is streaming.

They are temporary playback data, not permanent recordings.

Do not commit generated playlists or segments to the repository.

---

## Repository contents

| File / directory | Description |
|---|---|
| `PROTOCOL.md` | Full reverse-engineered protocol specification |
| `v380-mjpeg.js` | Node.js camera client and HTTP server |
| `run-v380.sh` | Launcher; reads `config.sh` |
| `config.example.sh` | Configuration template |
| `config.sh` | Local credentials; must be gitignored |
| `public/` | Browser assets and HLS output |
| `public/hls/` | Generated HLS playlists and segments |
| `node_modules/` | Locally installed Node.js dependencies |

---

## Prior art

- [`PyanSofyan/V380Decoder`](https://github.com/PyanSofyan/V380Decoder) — C#/.NET. The best existing reference; correct protocol, but defaults the username to `admin`.
- [`prsyahmi/v380`](https://github.com/prsyahmi/v380) — C. Implements the pre-encryption protocol; fails on `deviceVersion 31` firmware with `-11 / unknown 0x9c`.

This repository adds the device-ID-as-username finding, a dependency-light Node.js client, automatic IP discovery, stall recovery, and browser playback for H.264 cameras through local HLS packaging.

---

## Future development

The long-term goal is to build a local camera viewer and recording system.

Potential improvements include:

- Support for multiple cameras in a single interface.
- A camera grid with click-to-expand and return-to-grid navigation.
- Support for standard RTSP and ONVIF cameras alongside proprietary V380 devices.
- Local recording to disk.
- Integration with a Raspberry Pi or other low-power local server.
- No mandatory cloud services or vendor accounts.

---

## Legal

Research on hardware I own, on my own network, for interoperability — accessing a local video stream without routing it through a vendor cloud.

Point it only at cameras you own. No vendor firmware is copied, modified, or redistributed here.

## License

MIT — see [LICENSE](LICENSE).