# This is Python virtual env folder for latest esphome version 2026.1.5

# Ubuntu 24 LTS

# 1 create virtual env (venv)

python3 -m venv ./venv

# 2 activate it
source venv/bin/activate

# 3 compile and upload via USB

esphome run blebthome.yaml
