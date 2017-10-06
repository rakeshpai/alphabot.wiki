# Behaviours and actions

This is the guts of the system that makes the bot navigate autonomously. It is an implementation of the 'Subsumption Architecture'. 

[Wikipedia](https://en.wikipedia.org/wiki/Subsumption_architecture) explains it best:
> Subsumption architecture is a control architecture that was proposed in opposition to traditional AI, or GOFAI. Instead of guiding behavior by symbolic mental representations of the world, subsumption architecture couples sensory information to action selection in an intimate and bottom-up fashion

Ok, maybe Wikipedia doesn't explain it best. Let me try to explain it with more concrete examples.

The robot is given (by us the programmers) a list of 'behaviours'. (I know I haven't explained what behaviours are yet, but just go with the flow for now.) These behaviours are ordered in a prioritised list. Let's say the robot is executing a 'drive-straight' behaviour. While it's driving straight, let's say it comes up against an obstacle, and one of the sensors detects this. When this happens, a higher priority behaviour called 'avoid-obstacle' takes over from the lower-priority 'drive-straight' behaviour. The 'avoid-obstacle' behaviour effectively _subsumes_ the 'drive-straight' behaviour, hence the name of the architecture. When 'avoid-obstacle' has run its course, and the obstacle has been avoided, it hands control back to the 'drive-straight' behaviour.

The thing I find most interesting about this architecture is that it allows for [emergent behaviours](https://en.wikipedia.org/wiki/Emergence). One way of think of this is to think about birds flying in the familiar v-pattern. They aren't planning to fly like that. They are only trying to get into a comfortable position so as to reduce drag on their wings. The beautiful v-pattern _emerges_ out of this simple behaviour. Similarly, with the subsumption architecture, we can expect complex behaviour that we've never programmed in, to emerge from simpler primitives.

## Behaviours
Defined in [`/behaviours/`](https://github.com/rakeshpai/alphabot/tree/master/behaviours)

A behaviour essentially consists of two things. The first is a function called `needsControl`, which returns `true` if it wants to take over. The second is a list of 'actions'. An example explains it best.

```javascript
const { createBehaviour } = require('../utils/behaviour-engine');
const stop = require('../actions/stop');
const driveStraight = require('../actions/drive-straight');

module.exports = createBehaviour({
  name: 'Avoid obstacle',
  needsControl: sensors => sensors.obstacleSensors.left < config.obstacleThreshold,
  actions: [
    stop(),
    driveStraight({ direction: 'reverse', distance: 300 }),
    turn({ by: Math.PI / 18 }), // 10 degrees
    driveStraight({ distance: 100 })
  ]
});
```

What this is essentially saying is that when `needsControl()` is `true`, execute the supplied `actions` in sequence.

(In reality, there are two behaviours to deal with obstacles, `avoidLeftObstacle`, and `avoidRightObstacle`, one for each obstacle sensor. One behaviour sets the turn to be +10 degrees while the other sets it to -10 degrees depending on whether the obstacle was to the left or the right.)

The behaviour's `needsControl` is called every `config.clock` milliseconds. (Default: 50ms).

Only one behaviour runs at any particular time. However, you can create many such behaviours, and control could switch between different behaviours frequently, always finding the highest priority behaviour that `needsControl`.

This is really the fun part of programming the bot. You can make your bot better by creating new behaviours to handle situations that are unique to your space. Well written behaviours is what makes the robot look intelligent, since it reacts to things in its environment, so it's really fun to try to make it look convincing.

I encourage you to look through the existing behaviours in [`/behaviours`](https://github.com/rakeshpai/alphabot/blob/master/behaviours) to see how they are defined. Once you've understood how it works (and it isn't much different to the example above), you can add your own new behaviours to the bot.

## Actions
Defined in [`/actions/`](https://github.com/rakeshpai/alphabot/tree/master/actions)

This is a thing I made up to make it easy to program the bot. It isn't formally described in the subsumption architecture.

Actions are the most primitive thing the bot can do. It is the workhorse of the bot, handling what the bot does every clock tick (defined by `config.clock`).

Actions are slightly more complicated in their definitions. However, you might not have to write any action code yourself. Since these are 'primitives', there are very few of them, and you should be able to create your behaviours just by composing existing actions as described above.

There are four actions defined: `driveStraight`, `stop`, `turn` and `goToGoal`.

### `driveStraight(options)`
Drives the robot along a straight line. `options` is optional, and should be an object with the following properties:
* `distance`: The distance to be travelled, in millimeters
* `direction`: Optional. Defaults to `forward`. Can be set to `reverse`.
* `time`: The time for which the robot should drive straight, in milliseconds.

If both `distance` and `time` are specified, `distance` takes precedence. If neither properties are specified, the robot drives straight indefinitely.

The `velocity` is set using a 'ramp-up, hold, ramp-down' function, and PID controllers are used to set the `rotation`.

### `stop(options)`

Ramps down the robot motor speeds until the robot stops. You can pass in an optional `options` object with the following property:
* `emergency`: If `true`, i.e. it's an emergency stop, the robot speed is immediately set to 0, bypassing the ramp-down function. Don't overuse the emergency brakes; it's hard on the gearbox, and might cause the teeth of the gears to snap. Remember, the robot is always resting on one tooth in the gearbox, so abrupt changes can be damaging.

### `turn(options)`

Turns the robot around the centre of its wheel-base. Options is again a plain object containing the following:
* `by`: Angle in radians. A positive angle turns the bot clockwise, and a negative angle turns it counter-clockwise. 
* `time`: Sets the number of milliseconds that the bot should turn for.
* `direction`: Used if `time` is specified. Defaults to `left` or `counter-clockwise`. Can be `right` or `clockwise`.

When turning, the robot's `velocity` is set to 0, and its `rotation` is managed with a PID controller.

### `goToGoal(options)`

Goes to a specified location using wheel odometry. Options can be:
* `x` and `y`: The location that the bot should drive to. The bot adjusts its `velocity` and `rotation` simultaneously to get to the specified location. The coordinates are always calculated using the last reset position of the bot as the origin.

As with `driveStraight`, the `velocity` is set to a ramp function, and the `rotation` is set by a PID controller.

### Defining actions

Actions are defined using the `createAction` function as follows:

```javascript
const { createAction } = require('../utils/behaviour-engine');

module.exports = createAction({
  name: 'Sample action',
  action: (options, done) => {
    // Perform initialisation
    // Useful for creating variables that'll be
    // shared across clock ticks.
    
    return sensors => {
      // This function is called every `config.clock` ms,
      // with the latest sensor data

      if(/* action is complete */) {
        done();
      }

      // This function's return values are sent to the motors
      return { velocity, rotation };
    }
  }
})
```

Actions get complicated in their internals because this is where control theory, in the form of PID controllers, is applied. Explaining how PID controllers work is out of the scope of this document, but I encourage you to search for tutorials about it. PID controllers are very interesting in their own right, and they are used in all sorts of things all around you. Once you know how to spot them, you'll see them in use everywhere, from controlling the temperature in your oven, to controlling the speed of your computer fan.

## Arbiter

The arbiter is responsible for picking the most appropriate behaviour given a list of behaviours. It is at the heart of the subsumption architecture. It checks the `needsControl` of every behaviour, and hands over control to the highest priority behaviour asking for it.

You don't need to call the arbiter; it is already called in [`/behaviours/index.js`](https://github.com/rakeshpai/alphabot/blob/master/behaviours/index.js). However, you are encouraged to modify the behaviours array it is given.

```javascript
const behaviours = [
  // ... ordered list of behaviours, each created using `createBehaviour`
]

arbitrate(behaviours);
```

Behaviours at the top of the list (i.e. with the lowest index) are considered to be a higher priority, and behaviours at the bottom of the list (higher index) are lower priority.

The arbiter itself is pretty simple: it essentially just calls [`behaviours.find`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/find) to find the highest priority behaviour that sets its `needsControl` to `true`. Once such a behaviour is found, its actions are executed in sequence from top to bottom. If a higher-priority behaviour claims that it `needsControl`, the currently executing behaviour is simply abandoned, actions and all, and the higher-priority behaviour takes over.