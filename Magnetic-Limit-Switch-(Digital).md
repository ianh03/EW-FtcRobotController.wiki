![](https://2589213514-files.gitbook.io/~/files/v0/b/gitbook-legacy-files/o/assets%2F-MExlKIN2cpyvUycwOUX%2F-MF0yOstm6ltKB-btTKg%2F-MF17ZhweDCn4eWc8wBi%2Fimage.png?alt=media&token=8db53916-48ec-4ea5-bffd-0391ea7ac115)

### Object Declaration
> In this example, the Magnetic Limit Switch Sensor is plugged into Digital Ports 0-1, declared as **_magneticLimit_** in the Driver Hub Configuration, and the object instantiation is named **_magneticLimit_**. The object class is a TouchSensor, but is what gets used for the Magnetic Limit Switch.
```java
TouchSensor distance = hardwareMap.get(TouchSensor.class, "magneticLimit");
```

### Retrieving Data
> The Magnetic Limit Switch Sensor provides one of two possible outputs. This is known as a binary output; 0/1, true/false. When a magnet is detected, it will output true, and false otherwise.
```java
while (opModeIsActive(){
     telemetry.addData("Magnetic Detection", touch.isPressed()); // Displays true/false
     telemetry.update();
}
```

***

_Link to [Datasheet](https://docs.revrobotics.com/magnetic-limit-switch/) from REV Robotics_