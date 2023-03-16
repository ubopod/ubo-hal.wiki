# IR (Remote Control Send/Receive)

## PiIR (Python Library)

[Project Homepage](https://pypi.org/project/PiIR/)

On the Ubo, the Infra Red transmit is mapped to GPIO 23, and receive is GPIO 24.

You can record the IR commands from any remote by running the following from the terminal. It will interactively prompt you to label and press keys to record and save the input to specified json formatted file.
```
piir record -g 24 --f REMOTE_FILE.json
```

Recorded IR commands can then be played with the following commands, as demonstrated in the RGB light strip controller "colors.py".
```
import piir
remote = piir.Remote("rgb.json", 23)
remote.send("POWER")
```

## ir-ctl (Command Line Utility)

### Receive

Maps to "/dev/lirc1"

Show available features of receiving device
'''
ir-ctl -f -d /dev/lirc1
'''

Print raw IR codes, add "-1" for one shot, single capture
'''
ir-ctl -r -d /dev/lirc1
'''

### Send

Maps to "/dev/lirc0"

Show avaialable features of transmitting device
'''
ir-ctl -f -d /dev/lirc1
'''
