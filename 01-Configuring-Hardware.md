The last part of our debug setup is physical wiring. Completing this setup allows us to take a "live look" at what's happening on our devices _from our PCs_ regardless of their differing architecture.

## Raspberry Pi Pico W schematic

![image](https://github.com/allegheny-college-cmpsc-200-fall-2023/course-materials/assets/1552764/4db293c0-ca84-4f9d-b913-a07e5abc31d7)

## "Pinout" diagram

We have to acknowledge that the "Pinout" diagram below is slightly incorrect for our purposes. While the connections _are_ correct, the way that we're going to wire these up is consistent with the diagram, but a bit different in actual implementation. 

Given the parts you have, you may either attempt to wire the devices yourself or wait for instructor demonstration. You might wait for the latter if you're unsure of what to do, since you don't have as many wires or jumpers as the diagram below.

![image](https://github.com/allegheny-college-cmpsc-200-fall-2023/course-materials/assets/1552764/a5fdc464-efc1-4ca3-b14b-297c4e2120d9)

### "Pinout" listing

|Pin name |Destination |
:---------|:-----------|
|Pico A Ground |Pico B Ground |
|Pico A GPIO2    |Pico B SWCLK |
|Pico A GPIO3    |Pico B SWDIO |
|Pico A GPIO4/UART1 TX |Pico B GPIO1/UART0 RX |
|Pico A GPIO5/UART1 RX |Pico B GPIO1/UART0 TX |
|Pico A VSYS |Pico B VSYS |

