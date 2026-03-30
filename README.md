# Mistubishi HVAC Control

Utilizes [MitsubishiCN105ESPHome](https://github.com/echavet/MitsubishiCN105ESPHome) to manage my Mitsubishi Mini-Split system.

## Architecture

Each mini-split has an [Adafruit ESP32-S3 Feather with 8MB
Flash](https://www.adafruit.com/product/5323) hooked up with a
[CN105 connector](https://www.amazon.com/dp/B0DJT6D67S).

## Usage

```
# Install esphome
brew install esphome

# Setup secrets
cp secrets.yaml.example secrets.yaml

# Compile the firmware based on the room you're setting up, e.g.
esphome clean office.yaml && esphome compile office.yaml

# Check the device you want to flash to
ls -la /dev/tty.*

# Push the firmware to that device, e.g.
esphome upload office.yaml --device /dev/tty.usbmodem2101
```
