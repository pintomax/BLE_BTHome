# This is Python virtual env folder for latest ESPHome version 2026.1.5, Home Assistant version 2026.1.2

# Use Espressif ESP32 WROOM-32

# Ubuntu 24 LTS

# 1 create virtual env (venv)

python3 -m venv ./venv

# 2 activate it
source venv/bin/activate

# 3 connect DHT11 sensor to ESP32 nodemcu 32S

# 4 compile and upload via USB

esphome run blebthome.yaml

# 4 Make sure BTHome integration exists in Home Assistant

# 5 check Home Assistant for a new BTHome device and connect by using the encryption key in blebthome.yaml
