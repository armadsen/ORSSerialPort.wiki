ORSSerialPort Packet Parsing Programming Guide

Very commonly, data received through a serial port is structured in the form of packets. Packets are discrete units of data, with some structured format. Because the underlying serial APIs can’t know the specifics of any given packet format, they deliver data as it is received. Responsibility for buffering incoming data, and parsing an validating packets is left up to the application programmer.

ORSSerialPort includes an API to greatly simplify implementing this common scenario. The primary API for this class is `ORSSerialPacketDescriptor` and associated methods on `ORSSerialPort`. Use of this API is entirely optional, but it can be very useful for many applications.

This document describes the packet parsing API in ORSSerialPort including an explanation of its usefulness, an overview of how it works, and sample code. As always, if you have questions, please don't hesitate to [contact me](mailto:andrew@openreelsoftware.com).

# Brief Overview

The ORSSerialPort packet parsing API provides the following:

- An easy way to represent a particular packet format using `ORSSerialPacketDescriptor`
- Buffering and packetization of incoming data.
- Support for multiple simultaneous packet formats.

# Detailed Overview

## The Setup

For the sake of discussion, imagine a piece of hardware with a knob or slider (aka. a potentiometer). When the knob or slider’s position is changed, the device sends a serial packet:

`!pos<x>;` (where `<x>` is the knob position, from 1 to 100.)

Code is [available](https://github.com/armadsen/ArduinoPacketSend) for an [Arduino Esplora](http://arduino.cc/en/Main/arduinoBoardEsplora) to implement exactly this system.

## The Problem

For the device above, one might write a program containing the following:

```objective-c
- (void)serialPort:(ORSSerialPort *)port didReceiveData:(NSData *)data
{
    NSString *packet = [[NSString alloc] initWithData:data usingEncoding:NSASCIIStringEncoding];
    NSLog(@"packet = %@", packet);
}
```

However, this won't produce the desired results. As raw incoming data is received by a computer via its serial port, the operating system delivers the data as it arrives. Often this is one or two bytes at a time. This program would likely output something like:

```
$> response = !p
$> response = o
$> response = s4
$> response = 2
$> response = ;
```

Of course, we'd much prefer to simply receive a complete packet consisting of `!pos42;`!

In the absence of an API like the one provided by ORSSerialPort, an application would have to implement a buffer, add incoming data to that buffer, and periodically check to see if a complete packet had been received:

```objective-c
- (void)serialPort:(ORSSerialPort *)port didReceiveData:(NSData *)data
{
    [self.buffer appendData:data];
    if ([self bufferContainsCompletePacket:self.buffer]) {
        NSString *packet = [[NSString alloc] initWithData:self.buffer usingEncoding:NSASCIIStringEncoding];
        NSLog(@"packet = %@", packet);
        // Do whatever's next
    }
}
```

This very simple approach will often be acceptable. However, it suffers from a number of possible problems. It is actually deceptively difficult to implement in a robust, flexible way, and there are some very common mistakes to be made when implementing an incoming packet buffering and parsing system. These problems are compounded when multiple different packets are to be processed, the connection can be intermittent, etc. 

## The Solution

ORSSerialPort's packet parsing API makes solving these problems much easier. Using that API, the above program would look like:

```objective-c
- (void)setupSerialPort
{
	... // Set up serial port
	
}
