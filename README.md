# Whereby iOS SDK demo

## Overview

This repository contains a sample app in Swift that shows how to integrate the [Whereby iOS SDK](https://github.com/whereby/ios-sdk) into a UIKit app. It demonstrates how to embed `WherebyRoomViewController` as a child view controller or push it full screen, configure the room with `WherebyRoomConfig`, toggle the microphone and camera, and handle room events through `WherebyRoomViewControllerDelegate`.

Other platforms:

- [Android SDK](https://github.com/whereby/android-sdk)
- [Browser SDK](https://github.com/whereby/sdk)

| Screen 1 | Screen 2 | Screen 3 |
|-------------|-------------|-------------|
| <img src="Screenshots/Screen1.png" alt="Screen1" width="200"/> | <img src="Screenshots/Screen2.png" alt="Screen2" width="200"/> | <img src="Screenshots/Screen3.png" alt="Screen3" width="200"/> |

## Prerequisites

- The latest stable version of [Xcode](https://apps.apple.com/us/app/xcode/id497799835)
- A [Whereby Embedded](https://whereby.com/information/embedded/) account
- A room URL. See [Creating and deleting rooms](https://docs.whereby.com/creating-and-deleting-rooms) for how to create rooms.
- A physical iOS device is recommended, since the simulator has no camera.

## Running the demo

The Whereby SDK is already added as a Swift Package dependency, so there is nothing to install.

1. Open `Demo-SwiftPM/WherebySDKDemo.xcodeproj` in Xcode and wait for the package dependencies to resolve.
2. In `DemoViewController.swift`, set `roomUrlString` to your room URL. You can also type it in the text field when the app is running.
3. Run the project and tap **Embed room** or **Push room** to join.

For SDK setup steps and options, see the [Whereby for iOS](https://docs.whereby.com/whereby-for-mobile-development/whereby-for-ios) documentation and the [iOS SDK README](https://github.com/whereby/ios-sdk).

## Disclaimer

Whereby publishes these packages to help the developer community understand how the Whereby Embedded product can be implemented.

Whereby does not recommend using such examples in a production environment without a prior assessment and appropriate testing relevant to the production setup targeted which can be of operational, technical, security or legal (e.g. library licenses assessment) nature. You expressly agree that the use of these packages is at your sole risk.

Whereby, its affiliates, suppliers, or licensors, whether express or implied, do not make any representation, warranties, contractual commitments, conditions, or assurances by the operation of these examples, or the information, content, materials, therein.
