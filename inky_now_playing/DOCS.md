# Inky Now Playing

Display album artwork and track details on an Inky Frame 7.3″ Spectra.
The app renders the six-ink PNG on Home Assistant and publishes its LAN
address over MQTT. The frame downloads the finished image.

## Requirements

- An ARM64 Home Assistant system such as Home Assistant Green.
- The Mosquitto broker app providing the internal MQTT service.
- A media player that supplies a track title and artwork.
- Access to the private container image through the Supervisor registry.

## Configure

1. On the **Configuration** tab, set **Media player** to the entity ID
   for the player, for example `media_player.music`.
2. Set **Frame download address** to the LAN address of Home Assistant,
   for example `http://192.168.1.10:8099`. Use the port under **Network**.
   Use an address reachable from the frame's Wi-Fi network.
3. Keep **Artwork MQTT topic** at `inky/preview/artwork` for testing.
   Using a separate topic lets the existing publisher keep serving the frame.
4. Choose a theme and save. **Adaptive** uses black, white or dark blue
   behind centred text. **Accent** uses centred text on white.
   **Classic** uses left-aligned text on white.
5. Start the app. After verifying a preview, enable **Start on boot** and
   **Watchdog** on the **Info** tab.

## Verify a preview

Listen to `inky/preview/artwork` in the MQTT integration and play a track.
The retained message contains the title on the first line and the PNG
address on the second. When available, the third line identifies the recording
so the frame can match it to playback timing even when titles repeat.
Open the address from another device on the LAN.
The 800 × 480 image is rotated clockwise for the panel.

For a frame with playback timing, use the matching automation version.
From 1.0.0 the recording ID also accounts for title, artist and album
because some players reuse one stream ID. After upgrading from 0.3.0,
update the timing automation and run it once to replace the retained message.

If the frame cannot reach the address, check the mapped port and open
`/health` at the same address. A successful response means the HTTP server
is running. Check the **Log** tab for player, artwork or broker errors.
The last published picture stays available during a temporary outage.

If **MQTT discovery** fails, check whether Mosquitto's log confirms it
sent service information to Supervisor. A running broker can still be
missing from service discovery. Restarting Mosquitto registers it again
but briefly disconnects all MQTT clients. Inky retries automatically.

Each published frame has one log entry. `ready_ms` measures time from
complete player metadata to a downloadable PNG. `ack_ms` includes the
broker acknowledgement. Both include time spent waiting for retries.

Frame URLs are accessible without login on the local network. Keep the
HTTP port private. The app obtains its API and broker credentials from
the Supervisor.
