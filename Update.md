# ESP-IDF Update

I want to update this codebase to be an ESP IDF project. The following details my plan for this project, in order:

## 1. Project Structure

First I want to create a template esp-idf project and run a blinky program on hardware to confirm it is working. My target ESP32 is a ESP32-WROOM-32E-H4. The LED to blink is on IO32. Once we have this, that's a commit, and I will attempt to use the IDF tooling to flash this on known working hardware.

The target can be flashed the usual way over UART, with a CP2102 and UART0.

## 2. CLI

UART0 (RXD0 and TXD0) are connected to a CP2102x with the usual bootloader enable circuit on pins 34 nd 35. These pins also are used in the current software state to implement a basic configuration CLI over UART once connected. I would like to carry the CLI over and test it. I am not expecting full functionality of each command - certain things like nonvolatile storage will not be implemented yet. We can make stubs of all these functions for compilation reasons.

The current software has an html/web console as well and an interface router. We will tackle the html side last - we'll keep the routing function but the actual functionality will be stubbed out until we are able to tackle the html functionality in a later step.

## 3. Flash Storage

We will need to enable persistent storage similar to the one used in the arduino implementation. This 