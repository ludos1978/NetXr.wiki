The NetXr system consists of these main components:

### Player Settings Control
Controls the Input devices and the prefabs of the Interfaces which needs to be setup according to the basic example.
For a Vive or Oculus VR device you should activate "VR-Enabled" as well as "Vive Controller Enabled". To test using the mouse disable "VR-Enabled" and activate "Mouse Controller Enabled". The Gaze controller can be setup to activate using a timer.

More details can be defined in the NetXr/Scripts/InputDevices/... (Mouse, Gaze, Vive/VR-Controller, Camera/Gaze)

                inputDevice = new InputDevice() {
                    controller = controller,
                    uiRaySource = uiRaySource,
                    physicsRaySource = physicsRaySource,
                    sphereCastPoint = sphereCastPoint,
                    grabAttachementPoint = grabAttachementPoint,

                    uiActivationMethod = ActivationMethod.ExternalInput,
                    deviceType = InputDeviceType.Mouse,
                    inputController = this,
                    physicsCastType = physicsCastTypeDefault,

                    showUiRaySetting = showUiRaySettingDefault,
                    showPhysicsRaySetting = showPhysicsRaySettingDefault,
                    uiCastActive = uiCastActiveDefault,
                    physicsCastActive = physicsCastActiveDefault,
                    uiPointerOffsetMode = PointerOffsetMode.screenCenter,

                    physicRayColors = InputDeviceManager.Instance.defaultPhysicsRayGradient,
                    physicsRayMaterial = InputDeviceManager.Instance.defaultPhysicsRayMaterial,
                    uiRayColors = InputDeviceManager.Instance.defaultUiRayGradient,
                    uiRayMaterial = InputDeviceManager.Instance.defaultUiRayMaterial
                };