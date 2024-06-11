# Sending and receiving OSC messages


## Different end points

Sending network messages can be a complex topic, because there are many pitfalls like different protocols and firewall settings.
Here we collect frequent questions on that topic:

## ZigOSC (iOS app)


## Hexler Protokol
Protokol is a very nice debugging and logging application available for various platforms. In Windows you might need to switch the protokol from IP6 to IP4:
![image](https://github.com/tooll3/t3/assets/1732545/1e540459-22b7-427d-8a0c-1d8a88333d0c)


## Bitwig

1. Install the [DrivenByMoss](https://www.mossgrabers.de/Software/Bitwig/Bitwig.html) extension for your version of Bitwig.
2. Follow the installation guide for "Open Sound Controllers" and create a new OSC controller on the Controllers page in Settings:

![image](https://github.com/tooll3/t3/assets/113698935/ddba4c52-4706-4a8f-8281-7b2461796350)

You should see the controller settings then (or open them with the gear icon):

![image](https://github.com/tooll3/t3/assets/113698935/7178155e-78ae-4e21-b5be-e8826c44a37e)

3. Set up the ports and IP address and the resolution for the values you need.

Important: The values for for instance volume faders are sent and expected as integers between 0 and the value you set in the "Value Resolution" dropdown, so 0-127 for Low, 0-1023 for Medium and 0-16383 for High.

