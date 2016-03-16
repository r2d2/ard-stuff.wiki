# ard-dht

## Inspiration elements

http://graemewieden.github.io/temp_hum_sender/

http://labalec.fr/erwan/wp-content/uploads/2014/12/rf433_sendOOK_at85_dht11.txt

https://github.com/markruys/arduino-DHT

## Low consumption trick

Looking for a consumption optimisation for my ATMega328p, it appeared that lowering the consumption is achieved when the MCU is in deep power down. 
In this state, the only way to wake up the device is to use an external interrupt.

Idea is then the following :
- first connect a simple R*C circuit to the interrupt input
- configure the interrupt as input with internal pullup (the capacitor is then going to charge until a ViH value)
- Once the MCU is awaken, turn the interrupt pin as output, and apply 0 level (the capacitor will discharge)
- Do whatever needed after wakeup
- Configure the interrupt pin back a input, the capacitor will start charging again.

![low power description](https://github.com/r2d2/ard-stuff/blob/master/doc/ard-dht-lowpower.png)

Choose the right R*C pair will change the interrupt frequency. 

With high value of R*C pair, you will be able to reach long sleep period, optimizing the power consumption.

As an example, I used a 1.8MOhm resistor and a 1uF capacitor achieves a 5s period.
 