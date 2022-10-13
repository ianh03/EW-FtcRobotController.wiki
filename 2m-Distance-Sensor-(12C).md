### Object Decleration
> In this example, the Distance Sensor is plugged into 12C Bus 1, declared as **_distance_** in the Driver Hub Configuration, and the object instantiation is named **_distance_**.
```java
DistanceSensor distance = hardwareMap.get(DistanceSensor.class, "distance");
```

### Retrieving Data
> There are other metric units you can use (CM, MM, M), but you can also convert the values on your own. In this example, data retrieved from the Distance Sensor is returned as a double in the Telemetry frame of the Driver Hub.
```java
while (opModeIsActive(){
     telemetry.addData("Distance", distance.getDistance(DistanceUnit.MM));
     telementry.update();
}
```

***

_Link to [Datasheet](https://docs.revrobotics.com/2m-distance-sensor/) from REV Robotics_