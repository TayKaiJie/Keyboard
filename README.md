# Keyboard

**Turn your iPad into a wireless keyboard and multi-touch trackpad for your Mac.**

Keyboard is an experimental open-source project with two companion applications: an iPad app that displays the keyboard and trackpad, and a macOS app that receives input events and translates them into Mac keyboard, pointer and system actions.

> **Work in progress:** This project is under active development. Compatibility and behaviour may vary across macOS versions and Mac hardware.

## Features

### Keyboard
- Mac-style virtual keyboard layout on iPad
- Letter, number, punctuation, modifier, arrow and function keys
- Keyboard shortcuts and Mac lock-screen shortcut

### Trackpad and gestures
- One-finger pointer movement and tap-to-click
- Two-finger scrolling, right-click and pinch gestures
- Three-finger dragging
- Four-finger Mission Control, App Exposé and desktop switching gestures
- Scroll momentum
- Two-finger right-edge swipe for Notification Centre

Some system actions are implemented through macOS Automation and may depend on system settings, language, and OS version.

## Project structure

- `Keyboard-iPad/` — iPad user interface, touch recognition and network client
- `Keyboard-mac/` — macOS network server, keyboard event handling, pointer handling and system gestures
- `Assets.xcassets/` and `KeyboardIcon.icon/` — app assets
- `Keyboard.xcodeproj/` — Xcode project and shared schemes

The apps discover each other using Bonjour (`_keyboard._tcp`) and communicate over TCP on the local network using newline-delimited JSON events.

## Requirements

- A Mac and an iPad
- Both devices connected to the same local network
- A compatible version of Xcode and the Apple SDKs required by this project
- Your own Apple development team/signing configuration to run on a physical device

The project was configured using the Xcode 27.2 project format and currently specifies macOS 27.2 as its macOS deployment target. The iPad deployment target follows the recommended deployment target in the installed Xcode version. Older Xcode/macOS versions may require project-setting changes.

## Build and run

1. Clone or download this repository.
2. Open `Keyboard.xcodeproj` in a compatible version of Xcode.
3. Select the `Keyboard-mac` target. In **Signing & Capabilities**, select your own development team and set a unique bundle identifier. Build and run the Mac app.
4. Select the `Keyboard-iPad` target. Select your own development team and a unique bundle identifier, then build and run on your iPad.
5. Keep both devices on the same local network and allow local-network access when prompted.
6. Grant the macOS app the permissions it requests for input events and automation.

The example bundle identifiers in this repository (`com.example...`) are placeholders. Replace them with identifiers you control before signing and installing the apps.

## macOS permissions

Depending on the features used, macOS may ask you to grant: 

- **Accessibility / input monitoring or event-posting permission:** required for the Mac app to generate keyboard and pointer events. The exact permission label depends on the macOS version.
- **Automation:** required for Apple Events that invoke System Events for certain system gestures.
- **Local Network:** required for Bonjour discovery and communication with the iPad.

Only grant permissions to software you trust. Review and revoke permissions in System Settings when you no longer need them.

## Hardware compatibility

Trackpad aspect ratio currently uses a small device-dimension lookup with a generic fallback. It does not automatically read the physical dimensions of every Mac's built-in trackpad. Contributions to add verified measurements and improve cross-device behaviour are welcome.

## Contributing

Bug reports, feature suggestions and pull requests are welcome. Please include your Mac model, macOS version, iPad model, iPadOS version and steps to reproduce issues. Avoid including personal information, logs containing private data, signing credentials or provisioning profiles.

## Disclaimer

Keyboard is an independent project and is not affiliated with, endorsed by, or sponsored by Apple Inc. Apple, Mac, iPad, macOS, iPadOS and Xcode are trademarks of Apple Inc.

## Licence

This project is licensed under the MIT License. See [LICENSE](LICENSE) for details.
