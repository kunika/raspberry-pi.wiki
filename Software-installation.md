# Snap
What is: https://snapcraft.io/about

How to install: https://snapcraft.io/docs/installing-snap-on-raspbian

<br />

# VS Codium
What is: https://vscodium.com

How to install (via APT): https://vscodium.com/#install-on-debian-ubuntu-deb-package

How to install (via Snap): https://snapcraft.io/install/codium/raspbian

<br />

# Twine
What is: https://twinery.org

How to install (via Snap): https://snapcraft.io/install/twinejs/raspbian

<br />

# Pimoroni Blinkt!
What is: https://shop.pimoroni.com/products/blinkt

**Installation**

1. Create a Python virtual environment for Pimoroni projects, if it doesn't already exist.
   ```
   python3 -m venv --system-site-packages $HOME/.virtualenvs/pimoroni
   ```

1. Install [gpiodevice](https://pypi.org/project/gpiodevice/) library.
   ```
   $HOME/.virtualenvs/pimoroni/bin/python -m pip install gpiodevice
   ```

1. Make sure the [RPi.GPIO](https://pypi.org/project/RPi.GPIO/) package is not present to cause conflict with [rpi-lgpio](https://pypi.org/project/rpi-lgpio/) package.
   ```
   $HOME/.virtualenvs/pimoroni/bin/python -m pip uninstall RPi.GPIO
   ```

1. Clone the Repackage branch of the blinkt code repository in the desired directory e.g. Downloads.
   ```
   cd $HOME/Downloads
   git clone -b repackage https://github.com/pimoroni/blinkt.git
   ```

1. Install blinkt.
   ```
   cd $HOME/Downloads/blinkt/ && ./install.sh
   ```
   By default, blinkt will be installed at: `$HOME/Pimoroni/blinkt`

**Running example scripts**

1. Activate the Pimoroni Python virtual environment
   ```
   source $HOME/.virtualenvs/pimoroni/bin/activate
   ```
   Once the virtual environment is activated, the terminal prompt will be prefixed by `(pimoroni)` to remind you that you are working in a specific virtual environment.

1. Navigate to the examples folder inside the blinkt installation directory.
   ```
   cd $HOME/Pimoroni/blinkt/examples
   ```

1. Run a script in the examples folder.
   ```
   python rainbow.py
   ```
   Press `Ctrl+C` to stop and exit the script.

1. Deactivate and exit the Pimoroni Python virtual environment.
   ```
   deactivate
   ```




