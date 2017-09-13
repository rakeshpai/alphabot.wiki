# Kinematics

At a very high level, this app is essentially a stream processor, taking in a stream of sensor readings, and generating a stream of appropriate motor commands.

You might not be fiddling with the app at this level - it's mostly the physics and maths of the infrastucture code - but it's fun to fully understand how the bot bots. :)

[index.js:](https://github.com/rakeshpai/alphabot/blob/master/index.js)
```javascript
hardware
  .pipe(interpretSensors)
  .pipe(brains)
  .pipe(setMotorSpeeds)
  .pipe(hardware);
```

This document mainly expands on the `interpretSensors` stream and the `setMotorSpeeds` stream. A lot of the interesting stuff happens in the `brains` stream, so you might want to refer to [[its docs|Brains]] too.

`interpretSensors`, `brains` and `setMotorSpeeds` are all transform streams - they modify the data along the way.

## `hardware`

Defined in [/hardware.js](https://github.com/rakeshpai/alphabot/blob/master/hardware.js)

This is the source and sink of the data streams of the bot. It is implemented as a node.js duplex stream, just to be all fancy. It puts objects containing sensor data into the stream, every `config.clock` milliseconds. Also, as a sink, it listens for motor commands, and in turn (hehe) causes the motors to move.

```javascript
// Sample data read from sensors, pushed into the stream every config.clock milliseconds
{
  ticks: { left: 0, right: 0 }, // buffered up since the last time
  batteryVoltage: 8.4  // volts
}
```

## `interpretSensors`

Defined in [/sensors/index.js](https://github.com/rakeshpai/alphabot/blob/master/sensors/index.js)

This takes the raw sensor data object and adds some additional computed data to it.

### Odometry

Defined in [/sensors/odometry.js](https://github.com/rakeshpai/alphabot/blob/master/sensors/odometry.js)

Converts the wheel encoder tick data into `(x, y, phi)` for the robot's pose. x and y are the cartesian (x,y) coordinates of the robot in mm (assuming it operates on a flat plain), and phi is the direction the robot is pointing towards (in radians). In other words, **odometry keeps track of the robot's position and heading**.

The robot starts off at x=0, y=0, which is at the center of the coordinate system, and phi = 0, pointing towards positive infinity along the x-axis.

The tick events from the wheel encoder, along with the robot geometry as defined in [config.js](https://github.com/rakeshpai/alphabot/blob/master/config.js), is used in the forward kinematic equations of the differential drive robot model to compute its location. Explaining the kinematics of differential drive robots is out of the scope of this document, but I recommend watching [this lecture series on YouTube](https://www.youtube.com/watch?v=aE7RQNhwnPQ).

At the end of the odometry calculations, a new `odometry` property is added to the sensor object in the stream, which contains properties `x`, `y` and `phi`.

It's probably worth noting that keeping track of odometry is inherently stateful. The code needs to keep track of the last computed position to compute its estimate of the next position. Or maybe I'm completely wrong, and it isn't worth noting that.

## `brains`

The `brains` stream is described in [[a different document|Brains]], so refer to that. It's worth pointing out here that after `interpretSensors`, the brain receives objects that looks like the following:
```javascript
{
  raw: { /* raw sensor data from `hardware` */ },
  odometry: {
    x: 123,
    y: 456,
    phi: 0
  }
}
```
and the brain is expected to output objects that look as follows:
```javascript
{
  speed: 123,
  steering: 456
}
```
which is the format that `setMotorSpeeds` expects.

## `setMotorSpeeds`

Defined in [/motor-control.js](https://github.com/rakeshpai/alphabot/blob/master/motor-control.js)

This reads the desired `speed` and `steering` value from the `brain`, and converts it to appropriate PWM levels for the left and right wheels' motors.

This essentially implements the differential drive's mechanics, but in it's inverse kinematics sense. Again, explaining the kinematics is out of the scope of this document.

'Differential drive kinematics' sounds all complicated, but it really isn't. I'm sure you can even derive the equations yourself by applying elementary geometry. Also, in my opinion, kinematics is one of the most interesting things about robotics. So, I encourage you to understand what's going on in the maths here. Don't be afraid. Maths is your friend.