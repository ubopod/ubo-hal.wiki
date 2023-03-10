# AW9523 GPIO Expander

Created: March 6, 2023 6:47 PM
Creator (indiv):: https://www.notion.so/JP-ac6d959da5974db5b54307f18946213f

![Untitled](Images/Untitled.png)

# Overview

The ***adafruit_aw9523*** is a Python library that enables communication with the Adafruit ***AW9523 GPIO*** Expander over ***I2C***. 

***The AW9523*** is an I/O expander that provides 16 I/Os with LED drivers. It is commonly used for interfacing with multiple peripherals or adding more GPIOs to a microcontroller.

In this tutorial, we will cover the following topics:

1. Installing the adafruit_aw9523 library
2. Wiring the AW9523 to a Raspberry Pi
3. Controlling the AW9523 GPIOs with Python

# **Installing the adafruit_aw9523 library**

Before we can start using the adafruit_aw9523 library, we need to install it on our Raspberry Pi. 

The easiest way to do this is by using pip. 

Open up a terminal on your Raspberry Pi and type in the following command:

```cpp
***pip3 install adafruit-aw9523***
```

This will install the latest version of the adafruit_aw9523 library and any dependencies that it requires.

# ****Wiring the AW9523 to a Raspberry Pi****

Now that we have installed the adafruit_aw9523 library, we can proceed to wire up the AW9523 to our Raspberry Pi. The AW9523 communicates with the Raspberry Pi over I2C, so we will need to connect the following pins:

- VCC to 3.3V
- GND to GND
- SCL to GPIO3 (Pin 5)
- SDA to GPIO2 (Pin 3)

Once you have connected the AW9523 to your Raspberry Pi, we can move on to the next step.

# ****Controlling the AW9523 GPIOs with Python****

Now that we have installed the adafruit_aw9523 library and wired up the AW9523 to our Raspberry Pi, we can start controlling its GPIOs with Python.

The first thing we need to do is import the necessary modules:

```cpp
***import board
import busio
import adafruit_aw9523***
```

We will also need to create an I2C object and an AW9523 object:

```cpp
***i2c = busio.I2C(board.SCL, board.SDA)
aw = adafruit_aw9523.AW9523(i2c)***
```

Now we can start using the AW9523 object to control its GPIOs. For example, to set GPIO 0 to high, we can use the following code:

```cpp
***aw.gpio[0] = True***
```

Similarly, to set GPIO 0 to low, we can use the following code:

```

***aw.gpio[0] = False***
```

We can also set the direction of the GPIOs to either input or output. To set GPIO 0 to output, we can use the following code:

```

***aw.direction[0] = adafruit_aw9523.DIRECTION_OUTPUT***
```

To set GPIO 0 to input, we can use the following code:

```

***aw.direction[0] = adafruit_aw9523.DIRECTION_INPUT***

```

We can read the state of an input GPIO using the following code:

```

***state = aw.gpio[0]***
```

Finally, we can control the LEDs connected to the AW9523 using the following code:

```

***aw.led[0] = True***
```

This will turn on the LED connected to GPIO 0. We can also turn off the LED using the following code:

```

***aw.led[0] = False***
```

# References

## Datasheets

[AW9523B datasheet](https://cdn-shop.adafruit.com/product-files/4886/AW9523+English+Datasheet.pdf)

[AW9523B Guide](https://www.digikey.com/en/htmldatasheets/production/7733520/0/0/1/4886.html) 

## Pictures

![AW9523](Images/Untitled%201.png)

AW9523G
