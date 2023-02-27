## pip3 installs:
* Si7021 (adafruit-circuitpython-si7021)
* AHT20 (adafruit-circuitpython-ahtx0)
* SHT40 (adafruit-circuitpython-sht4x)
* HTU31-D (?)

## Si7021
```
import board
import adafruit_si7021
sensor = adafruit_si7021.SI7021(board.I2C())
```

## SHT40
```
import board
import adafruit_sht4x

sensor = adafruit_sht4x.SHT4x(board.I2C())
```

## AHT20
```
import board
import adafruit_ahtx0

sensor = adafruit_ahtx0.AHTx0(board.I2C())
```

# Example `sensor` Read
```
print('Temperature: %.2f\xb0F, Humidity: %.2f%%'\
%(sensor.temperature * 1.8 + 32, sensor.relative_humidity))
```
_Temperature: 72.98°F, Humidity: 40.12%_