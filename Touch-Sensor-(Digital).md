### Object Declaration
> In this example, the Distance Sensor is plugged into Digital Ports 0-1, declared as **_touch_** in the Driver Hub Configuration, and the object instantiation is named **_touch_**.
```java
TouchSensor distance = hardwareMap.get(TouchSensor.class, "touch");
```

### Retrieving Data
> The Touch Sensor provides one of two possible outputs. This is known as a binary output; 0/1, true/false. When the touch sensor is pressed, it will output true, and false otherwise.
```java
while (opModeIsActive(){
     telemetry.addData("Touch", touch.isPressed()); // Displays true/false
     telemetry.update();
}
```

***

_Link to [Datasheet](https://docs.revrobotics.com/touch-sensor/) from REV Robotics_