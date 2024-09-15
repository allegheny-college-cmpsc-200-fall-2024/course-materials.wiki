The last part of our debug setup is physical wiring. Completing this setup allows us to take a "live look" at what's happening on our devices _from our PCs_ regardless of their differing architecture.

## "Pinout" diagram

The diagram below demonstrates the correct way to wire the probe and target devices together. This is referred to as a "pinout" diagram, a figure
displaying the relationships and connections between contact points and "pins" on a device. 

![image](https://www.raspberrypi.com/documentation/microcontrollers/images/wiring.png)

### "Pinout" listing

|Pin name |Destination |
:---------|:-----------|
|Pico A Ground |Pico B Ground |
|Pico A GPIO2    |Pico B SWCLK |
|Pico A GPIO3    |Pico B SWDIO |
|Pico A GPIO4/UART1 TX |Pico B GPIO1/UART0 RX |
|Pico A GPIO5/UART1 RX |Pico B GPIO1/UART0 TX |
|Pico A VSYS |Pico B VSYS |

