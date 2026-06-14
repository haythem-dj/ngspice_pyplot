# Driver

## Overview

These are some helpful scripts to help plot ngspice simulations.

## How to run

```bash
python -m venv env
source env/bin/activate
pip install -r requirements.txt
```

## Usage

```bash
ngspice -b circuits/driver.cir
python loader.py -i data/driver.data
python plotter.py -i data/driver.json -o plots/driver.png
imv plots/driver.png
```

## LICENSE

This project is licensed under the [MIT License](LICENSE).
