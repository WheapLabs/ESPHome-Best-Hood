### Fixed

- The Bluetooth watchdog no longer restarts the ESP32 every 6 minutes on a hood that answers but never reports
  its fan speed: any value from the hood now counts as a working link, and the log names the missing fan speed
  characteristic instead ([#19](https://github.com/WheapLabs/esphome-best-hood/issues/19)).
- The Bluetooth diagnostic sensor shows the link as connected on such hoods too.
