# Description

### Description

The MARCEL Application is a desktop app meant to control the humanoid robot MARCEL. It has 6 main pages (**Home**, **Debug**, **Camera**, **Chat**, **Hands**, **Eyes**), each controlling a certain feature.

### Technologies

- NextJS
- React
- Tailwind
- Electron

## Pages

### **Home**

![Untitled](https://github.com/user-attachments/assets/e2377884-3a7e-4fa2-b01a-eeadcd0712d2)

The home page is meant to allow the user to quickly interact with MARCEL. It presents the following widgets:

- Chat
    - A quick and handy way to directly talk to MARCEL
    - Shows the current chatting context
- Gestures
    - A list of motion gestures that can be directly triggered which make MARCEL to perform certain pre-known motions using its head and hands
- Quick actions
    - A list of actions that immediately take effect that make MARCEL to perform more complex actions
- Speak
    - A testing environment through which we can make MARCEL directly talk
- Status
    - The current status of MARCEL
- Camera
    - A widget where we can see what MARCEL sees as well as the status, and the frames per second
- Toolbar
    - An easy access toolbar we can use to turn on or off the camera, microphone, speaker, or the entire robot

### Debug

![Untitled](https://github.com/user-attachments/assets/2a3ed146-ffda-4395-a752-54d76fa8533c)

The debug page is meant to allow debugging when interacting with MARCEL. It presents multiple terminal windows:

- Terminal
    - A Linux terminal MARCEL constantly has access to and can execute anything it wants
- Serial console - Hand
    - The UART output of the ESP32 managing hand movement
- Serial console - Eyes
    - The UART output of the ESP32 managing eyes display
- Logs
    - Shows the logs of MARCEL, all events that have fired, basically a big history

### Camera

![Untitled](https://github.com/user-attachments/assets/39548ce5-5e83-4937-9530-1a52899333b5)

The camera page is meant to give more control over how the camera works and displays:

- Camera
    - The main widget
    - Displays the image, the status and the frames per second of the camera
- Change resolution
    - changes the resolution of the camera
- Change recognition model
    - Changes the model used for recognition
- Capture
    - Instantly captures an image through the camera
- Upload image
    - Uploads an image for MARCEL to see

### Chat

![Untitled](https://github.com/user-attachments/assets/a0fc9ecc-3518-4813-b094-1464a62f45b2)

The chat allows the user to control how MARCEL behaves in conversation, as well as controlling the audio and figuring conversation management:

- Chat
    - Allows the user to communicate with MARCEL either as System, User or Bot, depending on the mode selected. MARCEL will only respond to User commands
- Load, Delete, Save conversation
    - Allows the user to manage conversations
- Audio input / output
    - Shows the audio coming in an out and manages volume
- Model settings
    - Controls the language as well as the chat model for MARCEL

### Hands

Allows manually controlling the hands as well as programming gestures and quick actions.

### Eyes

Controls and sees what is displayed on the eyes