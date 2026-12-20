# Changelog

## 1.0.0

- Distinguish songs on players such as Sonos that reuse a stream ID across
  albums. Update the playback timing automation alongside the app so both
  messages identify the same recording. Run the automation once after updating.

## 0.3.0

- Distinguish recordings with the same title when the player supplies a media ID.
  The optional third MQTT line carries a hash so the source address stays private.
  The first two lines still contain the title and image address.

## 0.2.1

- Identify failures in MQTT discovery, artwork downloads and player checks.
- Show per-frame timings from complete metadata to download and MQTT acknowledgement.

## 0.2.0

- Preview album covers and multilingual track details from a media player.
- Choose Adaptive, Accent or Classic typography and colours.
- Reuse album artwork and skip obsolete downloads when changing tracks.
- Publish a retained MQTT message once the PNG is ready to download.
