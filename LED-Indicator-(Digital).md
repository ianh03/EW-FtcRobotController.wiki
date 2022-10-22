### Object Declaration
> In this example, the LED Indicator is plugged into Digital Ports 0-1, declared as **_green_** in 0 and **_red_** in 1 in the Driver Hub Configuration, and the object instantiations are named **_greenLED_** and **_redLED_**.
```java
DigitalChannel greenLED = hardwareMap.get(DigitalChannel.class, "green");
DigitalChannel redLED = hardwareMap.get(DigitalChannel.class, "red");
```

### Switching the LEDS
> The green and red LEDS can be controlled independently by changing its state. They are either on or off. In this code example, the LEDS amber/switch between red and green being on.
```java
while (opModeIsActive(){
     greenLED.setState(true);
     redLED.setState(false);
     wait(1000);
     
     redLED.setState(true);
     greenLED.setState(false);
     wait(1000);
}
```

***

_Link to [Datasheet](https://docs.revrobotics.com/rev-31-2010/) from REV Robotics_