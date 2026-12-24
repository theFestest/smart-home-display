# smart-home-display

Firmware releases for a small wall and counter display built on the Elecrow CrowPanel Advance 5" (ESP32-S3, 800x480).

Displays check the latest release here and update themselves. Each release has two files:

- `firmware.bin`: the full application image
- `manifest.json`: its version, size, SHA-256, and an ECDSA P-256 signature

A display installs an image only if the signature matches the public key built into its current firmware. A new version that cannot get back online is rolled back automatically.

No settings, network names, or account details are included in the images.
