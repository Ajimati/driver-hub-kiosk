# Drivers and faces: kiosk mode

## The problem

A driver proves it is really them at the start of a shift, before they can take trips. Drivers will try to let a friend take the shift. Liveness matters more here than the match threshold.

## What this does

A full-screen kiosk for the driver app that resets itself after every driver and has an operator fallback.

`KioskController` is a small state machine (attract, capturing, result, back to attract) driven by timers. The activity takes a still with CameraX `ImageCapture`, runs identify on the engine worker, and a long press opens an operator PIN prompt for the manual path.

Built on the on-device FaceOnLive SDK ([Android SDK](https://github.com/FaceOnLive/Face-Recognition-SDK-Android), [liveness SDK](https://github.com/FaceOnLive/Face-Liveness-Detection-SDK-Android)). Nothing is uploaded for the check itself.

## Try it

Grab `facerecognitionsdk.aar` from https://github.com/FaceOnLive/Face-Recognition-SDK-Android and drop it in `app/libs/`. Request a licence with your device's machine code (`FaceSdk.machineCode(context)`), then add `face.license=...` to `local.properties`. Open the folder in Android Studio (Hedgehog or newer, JDK 17) and let Gradle sync. Use a physical device; liveness needs a real camera. Tap the screen to start a check. Long-press anywhere to open the operator PIN prompt.

## FAQ

**How often should the check run?**
At shift start, and again after a long idle gap or an account change. More than that and drivers start resenting it.

**Can it run unattended?**
Yes, but plan for a remote way to restart it. A kiosk that wedges at 2am is worse than none.

## More from FaceOnLive

This app only does the face. For a full ID verification flow, take a look at https://github.com/faceonlive/idv-agent. More on-device and server SDKs are at https://solutions.faceonlive.si.
