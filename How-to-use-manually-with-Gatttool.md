# HOW TO

For this you'll need [Bluez](http://www.bluez.org/) with gatttool (normally installed with Bluez).
Run gatttool --help to assert it is installed.

1. Run hciconfig

    	piouffb@Ordinatron-3000:~$ hciconfig
		hci1: Type: BR/EDR  Bus: USB
				BD Address: CC:52:AF:09:EC:60  ACL MTU: 1021:8  SCO MTU: 64:1
				UP RUNNING PSCAN 
				RX bytes:1050 acl:0 sco:0 events:52 errors:0
				TX bytes:1423 acl:0 sco:0 commands:52 errors:0
	
		hci0:	Type: BR/EDR  Bus: USB
				BD Address: 00:1A:7D:DA:71:13  ACL MTU: 310:10  SCO MTU: 64:8
				UP RUNNING PSCAN ISCAN 
				RX bytes:1238 acl:0 sco:0 events:71 errors:0
				TX bytes:1556 acl:0 sco:0 commands:69 errors:0

2. Run `sudo hciconfig hciX up` with X being the number of the interface you want to use
3. Only if you have multiple interfaces : Run `sudo hciconfig hciX down` for each interface you don't want to use with X being the number of the interface
4. List Bluetooth LE devices : `sudo hcitool lescan`. If your device isn't here, try to disconnect from it on others Apps / Devices. Bluetooth LE will stop broadcast its presence as soon as a device is paired.

            piouffb@Ordinatron-3000:~$ sudo hcitool lescan
            LE Scan ...
            5C:31:3E:42:25:3C XXXXXX
            C7:17:1D:43:39:03 LEDBLE-1D433903

5. Magic Blue light name should look like this LEDBLE-XXXXXXXX. Keep the MAC address (C7:17:1D:43:39:03 in my case)
6. Run `sudo gatttool -t random -b MAC_ADDRESS -I` to open a gatttool command shell and type `connect`

            sudo gatttool -t random -b C7:17:1D:43:39:03 -I
            [   ][C7:17:1D:43:39:03][LE]> connect
            [CON][C7:17:1D:43:39:03][LE]> 

You'll then be able to send commands to Magic Blue bulb from here. Type `help` to see a list of available commands.

# Samples

Change color : `char-write-req 0x000c 56FFFFFF00f0aa` (replace FFFFFF by any hexadecimal color)

# "Functions"

The MagicBlue app has a tab for a number of special functions, such as a strobe and a given color crossfade. Fortunelaty, these keep repeating after started. Unfortunately, the bulb only recognizes a static set, so we can't use this to crossfade specific colors. 

To set one of these cycles, you can craft a handle as following:
* [bb] - RUN PRESET PROGRAM. A code that tells the bulb to start a program
* [..] - PROGRAM TYPE. A 2 digit hex that tells what program to run. See the list below
* [..] - SPEED. A 2 digit hex from 01 and up that sets the speed for the program
* [44] - Uncertain, seems static. Can be changed but does not change bulb reaction
* [0x] - Uncertain, first digit is static. Can be changed but does not change bulb reaction
* [xxxxxx] - Uncertain, seems random, could be a time stamp. Can be changed but does not change bulb reaction.

A sample: `char-write-req 0x000c BB2603440A150722` will run a program that fades the bulb from off to red and back again.

Some PROGRAM TYPEs:
* 25: Seven color cross fade
* 26: Red gradual change
* 27: Green gradual change
* 28: Blue gradual change
* 29: Yellow gradual change
* 2a: Cyan gradual change
* 2b: Purple gradual change
* 2c: White gradual change
* 2d: Red, Green cross fade
* 2e: Red blue cross fade
* 2f: Green blue cross fade
* 30: Seven color stobe flash
* 31: Red strobe flash
* 32: Green strobe flash
* 33: Blue strobe flash
* 34: Yellow strobe flash
* 35: Cyan strobe flash
* 36: Purple strobe flash
* 37: White strobe flash
* 38: Seven color jumping change


SPEED
* 01 - fastest
* 20 - very slow (and goes slower still)


# Power Management
Getting the current bulb state is a two-step system. You'll first write a specific value, then the current bulb state will be updated in another handle. More on this can be found [here](https://github.com/madhead/saberlight/blob/master/protocols/ZJ-MBL-RGBW%20%28v3%29/protocol.md). Please refer to that page for the layout of the diagnostic message. 

So, to get that message:

`char-write-req 0x000c ef0177` 

`char-read-hnd 0x000f` 

This could return, for example, `Characteristic value/descriptor: 66 15 23 25 41 1f 48 ff 00 00 07 99 00 00 00 00 00 00 00 00`. The third hex pair there shows us the current power state. 23 means this bulb is off. To turn it on, we only need a single message: `char-write-req 0x000c cc2333` - and to turn it off, `char-write-req 0x000c cc2433`. 



