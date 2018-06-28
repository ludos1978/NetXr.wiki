The NetXr system consists of these main components:

### Player Settings Control
Controls the Input devices and the prefabs of the Interfaces which needs to be setup according to the basic example.
For a Vive or Oculus VR device you should activate "VR-Enabled" as well as "Vive Controller Enabled". To test using the mouse disable "VR-Enabled" and activate "Mouse Controller Enabled". The Gaze controller can be setup to activate using a timer.

### Event System
The Event System must contain the default "Unity Event System".
Also required is the InputModule.cs and InputDeviceManager.cs.

In the "Input Device Manager" you can setup the ray colors, materials and ray reticles. You can also add callbacks which fires when a new local input devices is created.


