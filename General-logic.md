# Introduction

Even though the code in Marcel is what's making him do all kinds of tasks, there was a lot of thinking and pre-planning to writing that code. This page explains how the most important features of Marcel work, such as:
- Inverse Kinematics
- Differential Steering
- The event system
- Detecting video changes and image processing
- Detecting audio changes and STT
- Processing text, Chat models and TTS
- Saving instances

# Inverse Kinematics

The inverse kinematics in Marcel are used to control the position of the arm. It all resumes to finding the position of the elbow on the circle intersection of the 2 spheres determined by the 2 links of the arm and the origin and destination points. For more information and a document that goes into detail about the math, you can check out our [Docs](https://github.com/Marcel-bot/Docs).

# Differential Steering

The differential steering is used to control how the whole robot moves using its wheels. It tries to transform some input params like speed and direction to numbers representing the speed each wheel should have. For more information and a document that goes into detail about the math, you can check out our [Docs](https://github.com/Marcel-bot/Docs).

# The event and action system

We can imagine all functional objects in the world as doing the same thing, receiving inputs and executing actions based on these inputs to create outputs (results). This is true not only for simple functions in programming, but for everything! Even humans are at their core machines that receive all kind of olfactive, visual, audio, tactile, gustative and more types of inputs to produce outputs such as moving around, speaking, interacting with the world etc. In a similar pattern, the humanoid robot Marcel can receive video, audio and distance information through the ultrasonic sensors and can use them to create outputs such as eye display, hand movement, body movement, head turning, sound producing but also command executing, and event scheduling, two ways for the Brain to, in a way, communicate with itself and better process.

## Actions
Actions are, by far, the most important thing that Marcel can do, because they can influence the world around them. Actions can be split into different categories:
 - Interaction
 - Action schedule
 - Executing (executing commands in a bash terminal)
 - Callback (marking any action as needing post processing and calling the LLM with its and previous outputs)

### Interaction
Interaction means using a piece of hardware in any way to interact with the world.
There are multiple kinds of interactions:
 - Speaking
 - Hand moving
 - Body moving
 - Neck turning
 - Eye displaying

Each is triggered using proper commands as described in the Embedded section of the Wiki.

### Action schedule
Action schedule is Scheduling an action for the future. Actions can be composite. Actions can also run in groups as threads and either wait for the next one to finish or executing immediately. 

# Detecting video changes and image processing

# Detecting audio changes and STT

# Processing text, Chat models and TTS

# Saving instances

- Motions & actions
- Chats & environment actions
- Photos