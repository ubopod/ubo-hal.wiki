# IR (Remote Control Send/Receive)

## Receive

Maps to "/dev/lirc1"

Show available features of receiving device
'''
ir-ctl -f -d /dev/lirc1
'''

Print raw IR codes, add "-1" for one shot, single capture
'''
ir-ctl -r -d /dev/lirc1
'''

## Send

Maps to "/dev/lirc0"

Show avaialable features of transmitting device
'''
ir-ctl -f -d /dev/lirc1
'''
