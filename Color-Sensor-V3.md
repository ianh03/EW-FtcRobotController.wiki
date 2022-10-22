### Object Declaration
> In this example, the Color Sensor is plugged into 12C Bus 1, declared as **_distance_** in the Driver Hub Configuration, and the object instantiation is named **_color_**.
```java
ColorSensor distance = hardwareMap.get(ColorSensor.class, "color");
```

### Retrieving Data
> There are several values which you can retrieve from the Color Sensor, such as red, green, blue, and alpha. In this example, data retrieved from the Color Sensor is returned as doubles in the Telemetry frame of the Driver Hub.
```java
while (opModeIsActive(){
     telemetry.addData("Red Value", color.red());
     telemetry.addData("Green Value", color.green());
     telemetry.addData("Blue Value", color.blue());
     telemetry.addData("Alpha Value", color.alpha());
     telemetry.update();
}
```

***

_Link to [Datasheet](https://docs.revrobotics.com/color-sensor/) from REV Robotics_