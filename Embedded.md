# Description

There are a lot of microcontrollers that make up MARCEL, some more important than others. In this section you will understand the use of each one and how they work.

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