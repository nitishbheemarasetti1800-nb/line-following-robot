# 🤖 Line Following Robot

A Raspberry Pi-powered line following robot built using IR sensors and Python. This project was completed as part of the Raspberry Pi Foundation's physical computing curriculum.

---

## 📋 Project Overview

This robot autonomously follows a dark line on a light surface using two infrared (IR) line sensors. The sensors detect when the robot drifts off the line, and the Python program corrects the motor direction in real time to keep the robot on track.

---

## 🧰 Hardware Components

| Component | Quantity | Purpose |
|-----------|----------|---------|
| Raspberry Pi (any model with GPIO) | 1 | Main controller |
| Robot buggy chassis | 1 | Physical base |
| DC motors with motor controller board | 2 | Drive the wheels |
| IR line following sensors | 2 | Detect the line |
| Socket-to-socket jumper leads | 8 | Wiring connections |
| Soldering iron + solder | 1 | Join power/ground wires |
| Insulating tape | 1 | Cover soldered joins |

### GPIO Pin Connections
| Component | GPIO Pin |
|-----------|----------|
| Left motor (pin A) | GPIO 7 |
| Left motor (pin B) | GPIO 8 |
| Right motor (pin A) | GPIO 9 |
| Right motor (pin B) | GPIO 10 |
| Left line sensor (DO) | GPIO 17 |
| Right line sensor (DO) | GPIO 27 |
| Both sensors VCC | 5V pin |
| Both sensors GND | GND pin |

---

## ⚙️ How It Works — Theory

### IR Line Sensor
Each line sensor has 3 pins:
- **VCC** — Power (5V)
- **GND** — Ground
- **DO** — Digital Output (HIGH or LOW)

The sensor uses an infrared LED and a photodetector. When the sensor is over a **dark line**, the IR light is absorbed and the DO pin outputs **LOW (0)**. When over a **light surface**, IR light reflects back and DO outputs **HIGH (1)**.

A small potentiometer on the sensor board allows fine-tuning of the detection threshold.

### Motor Control Logic
The robot uses a two-sensor system with the following decision logic:

| Left Sensor | Right Sensor | Action |
|-------------|--------------|--------|
| 0 (on line) | 0 (on line) | Go forward |
| 0 (on line) | 1 (off line) | Turn left (reverse left motor) |
| 1 (off line) | 0 (on line) | Turn right (reverse right motor) |

---

## 🐍 Python Code

### Dependencies
```bash
pip install gpiozero
```

### Simple Version
```python
from gpiozero import Robot, LineSensor
from signal import pause

robot = Robot(left=(7, 8), right=(9, 10))
left_sensor = LineSensor(17)
right_sensor = LineSensor(27)

left_sensor.when_line = robot.left
right_sensor.when_line = robot.right
left_sensor.when_no_line = robot.forward
right_sensor.when_no_line = robot.forward

pause()
```

### Final Version (with speed control)
```python
from gpiozero import Robot, LineSensor
from time import sleep

robot = Robot(left=(7, 8), right=(9, 10))
left_sensor = LineSensor(17)
right_sensor = LineSensor(27)

speed = 0.65  # Speed multiplier (0 to 1)

def motor_speed():
    while True:
        left_detect = int(left_sensor.value)
        right_detect = int(right_sensor.value)

        left_mot = 1
        right_mot = 1

        # Both sensors on line — go forward
        if left_detect == 0 and right_detect == 0:
            left_mot = 1
            right_mot = 1

        # Right sensor off line — turn right
        if left_detect == 0 and right_detect == 1:
            left_mot = -1

        # Left sensor off line — turn left
        if left_detect == 1 and right_detect == 0:
            right_mot = -1

        yield (right_mot * speed, left_mot * speed)

robot.source = motor_speed()

sleep(60)  # Run for 60 seconds
robot.stop()
robot.source = None
robot.close()
left_sensor.close()
right_sensor.close()
```

---

## 🚀 How to Run

1. Connect hardware as per the GPIO table above
2. Boot your Raspberry Pi
3. Clone this repo:
```bash
git clone https://github.com/nitishbheemarasetti1800-nb/line-following-robot.git
cd line-following-robot
```
4. Run the script:
```bash
python3 line_follower.py
```
5. Place the robot on a track with a dark line on a white surface
6. The robot will autonomously follow the line!

---

## 🔧 Tuning Tips

- Use the **potentiometer** on each sensor to calibrate detection sensitivity
- Adjust the **speed** variable (0.0 to 1.0) if the robot moves too fast or too slow
- Ensure the sensors are mounted at the correct height (5–10mm from the surface)
- Test sensors individually before running the full program

---

## 📚 References

- [Raspberry Pi Foundation — Build a Line Following Robot](https://projects.raspberrypi.org/en/projects/rpi-python-line-following)
- [gpiozero Documentation](https://gpiozero.readthedocs.io/)

---

## 👤 Author

**Nitish Bheemarasetti**
- LinkedIn: [linkedin.com/in/nitish-bheemarasetti-025710152](https://linkedin.com/in/nitish-bheemarasetti-025710152)
- GitHub: [@nitishbheemarasetti1800-nb](https://github.com/nitishbheemarasetti1800-nb)
