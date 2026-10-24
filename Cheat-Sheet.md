# Links
* Pybricks website: https://code.pybricks.com/
* Pybrics documentation: https://code.pybricks.com/static/docs/v2.20.0/index.html

# Starter Template

```python
# Sets up the libraries and hub
from pybricks.hubs import PrimeHub
from pybricks.pupdevices import Motor, ColorSensor, UltrasonicSensor, ForceSensor
from pybricks.parameters import Button, Color, Direction, Port, Side, Stop
from pybricks.robotics import DriveBase
from pybricks.tools import wait, StopWatch

# Clear console at start
print("\x1b[H\x1b[2J", end="")

hub = PrimeHub()

# Defines how the ports are used
left_motor = Motor(Port.A, Direction.COUNTERCLOCKWISE)
right_motor = Motor(Port.B)
front_motor = Motor(Port.C)
rear_motor = Motor(Port.D)
left_color_sensor = ColorSensor(Port.E)
right_color_sensor = ColorSensor(Port.F)

# Initialize the drive base
# The wheel diameter is 56mm and distance between wheels is 112mm.
drive_base = DriveBase(left_motor, right_motor, wheel_diameter=56, axle_track=112)

# Use the gyro to navigate more accurately
drive_base.use_gyro(True)

###################################
# Mission specific code is below:
```


# Starter code actions

## Go Straight

```python
# Drive forward by 500mm (half a meter)
drive_base.straight(500)
```

## Spin in Place Turn

```python
# Value is degrees to spin.
# Positive is right/clockwise; Negative is left/counter-clockwise
drive_base.turn(90)
```

## Sweeping Turn

```python
# Drives an arc (a partial circle) with a given radius.
# First value is radius (mm). [positive is right turn; negative is left turn]
# Angle is robot heading end. [positive is forward; negative is backward]
drive_base.arc(100, angle=90)
```

## Pivot Turn

```python
# Turn one wheel only.
# 56 is half of wheel base. [positive is right turn; negative is left turn]
# Angle is robot heading end. [positive is forward; negative is backward]
drive_base.arc(56, angle=90)
```

# Speed Changes

The following are OPTIONAL ways to change the speed the `drive_base` moves.
Add these changes for `settings()` before before any code that drives or turns.

## Drive Faster

```python
# Default speed is 200, but can change as needed (Minimum = 4, Max = 977)
drive_base.settings(straight_speed=300)
```

## Turn Slower

```python
# Default speed is 200, but can change as needed (Minimum = 4, Max = 977)
drive_base.settings(turn_acceleration=100)
```

# Motor Control

## Move a motor a number of degrees

```python
# First value is speed (deg/sec)
# Second value is the amount of rotation (deg)
front_motor.run_angle(500, 360)
```

# Formatting

'''python
###################################
# Mission specific code is below:

#CODE OWNERS


#### MISSION NAME


###Navigation 1 or Operation 1
## DESCRIBE SHORT OVERVIEW

#START: DESCRIBE WHERE TO START THE ROBOT
'''

## Reset all motors to absolute zero at start of program (shortest path)

```python
# First value is speed (deg/sec)
left_motor.run_target(500,0)
right_motor.run_target(500,0)
front_motor.run_target(500,0)
rear_motor.run_target(500,0)
```

# Multitasking

Run multiple operations at the same time.
See more at https://docs.pybricks.com/en/stable/tools/index.html?highlight=multi#multitasking

```python
# add this to top with the other imports
from pybricks.tools import multitask, run_task

async def drive_and_lift():
    await multitask(drive_base.straight(100), front_motor.run_angle(500, 90))

# Runs from start to finish while blocking the rest of the program
run_task(drive_and_lift())

```


# General Utilities

## Print to console examples

```python
print(123)
print("running code here...")
i = 500
print(i)
print(f"i: {i}")
```

## Infinite loop

```python
while True:
    print("running forever...")
```

## Loop a few times

```python
# Run from 0 to 4
for i in range(5):
    print(i)
```

## Mutate strings

```python
# Create a string named str
str = "Jack and Jill"

# Convert a string to uppercase
str.upper() # 'JACK AND JILL'

# Convert a string to lowercase
str.lower() # 'jack and jill'

# Convert a string to title case
str.title() # 'Jack And Jill' 

# Replaces matches of a substring with another
str.replace("J", "P") # 'Pack and Pill'
```

## Custom function

```python
def my_new_function(n, m):
    return n * m

print(my_new_function(3, 4))
```
