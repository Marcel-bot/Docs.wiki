# Description

There are a lot of microcontrollers that make up MARCEL, some more important than others. In this section you will understand the use of each one and how they work.

# Technologies

All of the microcontrollers have been developed using the Arduino framework, following PlatformIO project structure.

# Purpose

Since MARCEL requires a lot of computing, we had to split up the whole body into different tasks that single microcontrollers could process to  ensure a good performance and a response delay close to 0. Given this, we believe that the following schema fits best.

![Group 9](https://github.com/user-attachments/assets/83f2f542-cb2f-49af-ad50-e1fca8c11ed5)

The  brain of the whole operation, as its name implies, is a Raspberry PI 5 situated in the base of Marcel. It directly communicates with 2 devices that control the top and bottom parts of the robot:

- ESP32 Base
- ESP32 Torso

The ESP32 Base directly communicates with another 2 microcontrollers that manage direct movement:

- ESP32 Wheels
- Arduino Nano Ultrasonic

The ESP32 Torso sole purpose is to pass information down to either the hands or the eyes. As you might have guessed, it controlls:

- ESP32 Eyes
- Arduino Nano Right hand
- Arduino Nano Left hand

For simplicity, this documentation will use only the part name to reference different microcontrollers, as it follows:

- Brain
    - Base
        - Ultrasonic
        - Wheels
    - Torso
        - Right hand
        - Left hand
        - Eyes

# Embedded communication system

Due to the large number of microcontrollers that communicate with each other, efficient and fast communication is a must. To benefit from the small distance between some microcontrollers, we use the following protocols:

- Brain - Base (UART)
    - Base  - Ultrasonic (I2C)
    - Base - Wheels (I2C)
- Brain - Torso (UART)
    - Torso - Right hand (I2C)
    - Torso - Left hand (I2C)
    - Torso Eyes (UART)

Because of the high complexity of some modules and low complexity of others, we use 2 main ways for communication

- Raw transmission
- Command based communication

## Raw Transmission (RT)

By raw transmission, we mean directly sending raw data through the protocol for the microcontroller to process. In most cases, RT would be a continuous or non-continuous stream of fixed size data that will come and go, making it easy to work with due to the format data is in, with no custom additions.

## Command Based Communication (CBC)

Command based communication is more complex than TR, using a system similar to how Computer Numerical Control (CNC) machines work. It utilizes A predefined template that each individual data batch should follow, enabling dynamic sized data.

All data must be sent using commands. A command has the following template:

```
Command (Value separator) Value1 (Value separator) Value2 (Value separator)  ...  ValueN (Command separator)
```

Where:

- `Command` - A predefined command that handles one action.
- `ValueN` - The value at index $N$ from the list of values passed to the command. The number and format of the values varies based on the command.
- `Value separator` - A separator character / string between values
- `Command separator` - A separator character string that defines where a command ends

> [!NOTE]  
> For simpler cases where organization is needed or when human understanding is less mandatory, a lighter version of CBC can also be used that removes separators and can have fixed size command values.

# Ensuring a working connection

For Marcel to properly power up, all devices must give some kind of “green light”, to show that they booted up properly. Marcel may only start after all of its microcontrollers gave a valid non corrupted boot message following the format:

```
Component up
```

If one or more of the components didn’t report back, it means that the message was never sent or that the message got lost on the way, indicating either a software or hardware connection problem, meaning something must be fixed.

> [!WARNING]  
> Microcontrollers will be stuck in a paused state on boot until first asked to give the initial status. To make a microcontroller work, you must give it approval to send you the boot up message. This is done to avoid situations where a component nested deeper boots before its master, sends a message, but the message gets lost due to the processing system not working yet.

> [!IMPORTANT]
> The universal confirmation request message received from a master will be `*`.

# Microcontrollers

In the following sections, the purpose, functionality, communication, error messages, logs and other important matters will be discussed. Now that we've defined a set of rules and boundaries, we can do that more easily.

## Base

### Metadata

| Parameter | Value |
| - | - |
| Model | ESP32 |
| Up command | `Base up` |
| Communication | CBC |

### Protocols

| Component | Protocol |
| - | - |
| Wheels | I2C (master) |
| Ultrasonic | I2C (master) |
| Brain | UART |

### Purpose

The Base microcontroller is meant to manage communication between the Brain and the Wheels and Ultrasonic. Its commands are mainly directly related to the 2 children microcontrollers.

### Commands

| Command | Value | Description |
| - | - | - |
| S | any | Changes the value of a setting |
| T | None | Gets the current settings |
| M | <left_speed> <right_speed> | Sets the speed of the wheels |
| $ | None | Get the current ultrasonic values. Works exactly like the communication between Base and Ultrasonic |
| ! | None | Alarm mode. Makes Wheels go into alarm mode | - |
| ~ | None | Stops alarm mode for the wheels | - |

### Settings

| Setting | Value | Description | Example |
| - | - | - | - |
| S | 6 bit mask | Determines if the robot should automatically stop movement in a certain direction when detecting an obstacle with one of the Ultrasonic sensors. The order in the mask is given by the order of the sensors | S 001011 |
| D{index} | number (cm) | Determines the distance that should be considered too close for a given index | D3 23 | 

## Ultrasonic

### Metadata

| Parameter | Value |
| - | - |
| Model | Arduino Nano |
| Up command | `Ultrasonic up` |
| Communication | RT |

### Protocols

| Component | Protocol |
| - | - |
| Base | I2C (slave) |

### Purpose

The Ultrasonic microcontroller is meant to report the current distance read by the ultrasonic sensors. It works by first sending the current distance, then waiting for a message to send again.

> [!NOTE]
> The Ultrasonic will not send new data unless asked, this was implemented to avoid filling any kind of buffer with data that will be processed in a longer period of time, making distance information outdated. This can potentially avoid accidents.

### Commands

| Command | Value | Description | Output Example |
| - | - | - | - |
| $ | None | Requests a new batch of sensor data. The data will be returned as numbers (cm) in the position order | 25 12 37 4 15 9 |

### Order

| Position | index |
| - | - |
| Front-Left | 0 |
| Front-Middle | 1 |
| Front-Right | 2 |
| Back-Left | 3 |
| Back-Middle | 4 |
| Back-Right | 5 |

## Wheels

### Metadata

| Parameter | Value |
| - | - |
| Model | Arduino Nano |
| Up command | `Wheels up` |
| Communication | CBC |

### Protocols

| Component | Protocol |
| - | - |
| Base | I2C (slave) |

### Purpose

The Wheels microcontroller only purpose is to move the wheels. It receives the delay in microseconds that each wheel should have and sets the stepper motor speed for each one.

### Commands

| Command | Value | Description | Output Example |
| - | - | - | - |
| M | <left_speed> <right_speed> | Sets the speed of the wheels by providing 2 4-digit numbers separated by a space |
| ! | None | Alarm mode. Completely stops all movement and ignores future commands | - |
| ~ | None | Stops alarm mode | - |

## Torso

### Purpose

The Base microcontroller is meant to manage communication between the Brain and the Wheels and Ultrasonic. Its commands are mainly directly related to the 2 children microcontrollers.

### Metadata

| Parameter | Value |
| - | - |
| Model | ESP32 |
| Up command | `Torso up` |
| Communication | CBC |

### Protocols

| Component | Protocol |
| - | - |
| Left hand | I2C (master) |
| Right hand | I2C (master) |
| Eyes | UART |

### Purpose

The Torso microcontroller is meant to establish communication between the eyes and hands with the Brain. It tells the hands how to move and the eyes what to display. It also redirects any output from the hands and eyes back to the brain.

### Commands

| Command | Value | Description |
| - | - | - |
| L | Hand command | Executes a movement command on the left hand |
| R | Hand command | Executes a movement command on the right hand |
| M | <left_speed> <right_speed> | Sets the speed of the wheels |
| ! | None | Sets the left hand, the right hand and the eyes in alarm mode. All movement will be instantly stopped and the eyes will only show black |
| ~ | None | Stops alarm mode for the left hand, the right hand and the eyes |

## Right hand

### Metadata

| Parameter | Value |
| - | - |
| Model | Arduino Nano |
| Up command | `Right hand up` |
| Communication | CBC |

### Protocols

| Component | Protocol |
| - | - |
| Torso | I2C (slave) |

### Purpose

Controls the servo motors in the right hand.

### Hand commands

| Command | Value | Description |
| - | - | - |
| S | number | Sets the speed that the longest operation should have. Any shorter operations will be slowed down to sync with the longest |
| M | {index1}{value1} {index2}{value2} ... {indexN}{valueN} | Moves certain motors to certain angles. The index is the index in the order of the motors |
| ! | None | Sets the hand in alarm mode. All movement will be instantly stopped |
| ~ | None | Stops alarm mode for the hand |

### Order

| Position | index |
| - | - |
| Inner shoulder | 0 |
| Outer shoulder | 1 |
| Under shoulder | 2 |
| Elbow | 3 |
| Wrist | 4 |
| Claw | 5 |

## Left hand

### Metadata

| Parameter | Value |
| - | - |
| Model | Arduino Nano |
| Up command | `Left hand up` |
| Communication | CBC |

### Protocols

| Component | Protocol |
| - | - |
| Torso | I2C (slave) |

### Purpose

Controls the servo motors in the left hand. Uses the Hand commands and order just like the Right hand.

## Eyes

### Metadata

| Parameter | Value |
| - | - |
| Model | ESP32 |
| Up command | `Eyes up` |
| Communication | CBC |

### Protocols

| Component | Protocol |
| - | - |
| Torso | UART |
| Left eye | SPI (master) |
| Right eye | SPI (master) |

### Purpose

Controls what is displayed on the eyes

| Command | Value | Description |
| - | - | - |
| ! | None | Sets the hand in alarm mode. All movement will be instantly stopped |
| ~ | None | Stops alarm mode for the hand |

More coming soon for eyes ...

# Other peripherals

Apart from the microcontrollers, Marcel also uses a speaker to produce sound and 2 cameras to see the world around him.