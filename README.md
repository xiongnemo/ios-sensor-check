English | [中文](README.zh.md)

# Sensor Check

> Merged into [System Check](https://github.com/xiongnemo/ios-system-check) (its Sensors tab), where it is updated
> now. This repository is no longer updated; its release stays for those who use it.

A small app with every sensor and hardware input an iOS app can reach on one screen: one row each, the live value
(about 10 updates a second) and its state on this device -- available, not available on this device, no permission,
or waiting for data. Each section says which API its values come from. Written for
[hakios-alioth](https://github.com/xiongnemo/hakios-alioth) -- iOS 16.5 on the Redmi K40 / POCO F3 / Xiaomi Mi 11X --
where some sensors work through the port's own shims and some do not yet. It has been tried on that port only.

- Ambient light (lux) from the private IOHIDEventSystemClient; failing that, the port's own
  `sysctl kern.hakios.als_millilux` (marked as the fallback); the screen's brightness
- Proximity
- Accelerometer, gyroscope, magnetometer (raw), device motion (attitude, gravity, user acceleration, calibrated field)
- Barometer and relative altitude, pedometer (steps since launch), activity
- Compass (magnetic and true north, accuracy), location (position, accuracy, altitude, speed, authorisation)
- Battery level and state, thermal state, Low Power Mode
- Microphone level (average and peak dBFS)
- Every camera (type, position, name) and the camera permission; no pictures are taken
- Bluetooth state and authorisation
- Orientation, volume buttons (volume and number of changes)
- Display (maximum frame rate, resolution, scale) and the frame rate CADisplayLink measures
- Multi-touch: a touch pad showing how many fingers now and at most, with force where there is 3D Touch
- Haptics: light / medium / heavy, notification and vibration buttons, and whether Core Haptics has an engine

All sensors start when the app comes to the front and stop when it goes to the background; each one is checked for
availability and permission first, so a missing one does not crash it.

Bundle ID `com.anzupop.ios.sensorcheck`, version 1.1; iOS 15.0 or later, iPhone, portrait. Objective-C and the
system's frameworks, one `main.m`.

## Install

Download `SensorCheck-1.1.ipa` from [Releases](https://github.com/xiongnemo/ios-sensor-check/releases). It is not
signed by Apple. The kit's `assemble` already puts it into the package's `apps` folder, which is installed on the port
at every boot; on the phone the **IPA Installer** app installs an IPA from its download link too. For a new install,
[System Check](https://github.com/xiongnemo/ios-system-check) has this and more. It has not been tried on an iPhone or
iPad.

## Build

```sh
./build.sh                                                   # macOS with Xcode (what GitHub Actions runs)
CC=xnu-clang SDK=$THEOS/sdks/iPhoneOS16.5.sdk ./build.sh     # a clang that targets iOS and links with ld64, an iPhoneOS SDK
```

The IPA is `build/SensorCheck.ipa`. Ambient light has no public API: the app needs the entitlement
`com.apple.private.hid.client.event-monitor` to see the light sensor's HID service, so with `ldid` on the PATH
`build.sh` signs the program with `Entitlements.plist`. Without `ldid` it keeps the linker's signature, and on the port
the light row uses the fallback. GitHub Actions builds it on macOS on every push (the run's artifact), with
ProcursusTeam's ldid from Homebrew (`ldid-procursus`); a tag `v<version>` publishes it on Releases.

## Licence

MIT (`LICENSE`).
