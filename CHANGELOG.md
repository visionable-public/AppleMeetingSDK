# Changelog

All notable changes to the AppleMeetingSDK are documented here.
Format based on [Keep a Changelog](https://keepachangelog.com/).

## [1.3.29] - 2026-12-15 (build 26.12.11.197)

### Changes / Fixes
- No changes, increment version to match other platform SDKs

## [1.3.27] - 2026-12-11 (build 26.12.11.197)

### Changes / Fixes
- Fix potential heap corruption in audio and video libraries

## [1.3.26] - 2026-11-24

### Changes / Fixes
- Fix MeetingSDK crash caused by heap corruption

## [1.3.25] - 2026-07-19

### Changes / Fixes
- Build MeetingSDK, CoreMeeting, IGAudio and IGVideo libraries with Xcode 26.5

## [1.3.24] - 2026-06-15

### Changes / Fixes
- Fix intermittent crash during joining meeting
- Fix issue with black preview feed

## [1.3.23] - 2026-06-11

### Changes / Fixes
- Fix intermittent crash during frame publishing caused by resizing video (camera resolution)
- Fix intermittent crash during device list fetching
- Fix intermittent crash during frames updates

## [1.3.22] - 2026-06-05

### Changes / Fixes
- Updated JSON serialization and deserialization for ModeratorSDK
- Fixed crashes caused by incorrect json sent from macOS and iOS platforms

## [1.3.21] - 2026-05-12

### Changes / Fixes
- Enhanced frame handling performance within the underlying video library and optimized SDK publishing
- Fixed build issue with using ModeratorPTZCommand swift class due to missing initializer

## [1.3.20] - 2026-04-01

### Changes / Fixes
- PTZ Control and info enhancements, to support better remote and local control

## [1.3.19.2] - 2026-03-17

### Changes / Fixes
- Added sanity checks and memory alignment for in memory sharing feature.
- Fixed returned frame size for in memory sharing feature

## [1.3.19.1] - 2026-03-12

### Changes / Fixes
- Correct RGB colorspace string to match expected by underlying processing library

## [1.3.19] - 2026-03-10

### Changes / Fixes
- Fixed in memory sharing crashing and RGB sharing support

## [1.3.18.2] - 2026-02-25

### Changes / Fixes
- Fixed issue with ModeratorSDK commands publishing to meeting

## [1.3.18.1] - 2026-02-19

### Changes / Fixes
- Fixed issue with missing initializers for ModeratorSDK response objects

## [1.3.18] - 2025-11-25

### Changes / Fixes
- FFmpeg version upgrade to 8.0
- Provide API to set userAgent from client side for internal https requests

## [1.3.17] - 2025-10-14

### Changes / Fixes
- Fixed crash in underlying video library
- Provide a new API on macOS for in-memory client to SDK sharing capabilities.

## [1.3.16] - 2025-08-24

### Changes / Fixes
- Fixed highlighting of shared windows on macOS
- Fixed crash on macOS during resizing of shared window
- Added mute / unmute callback for local participant
- Added moderator disabled device callback
- Updated Moderator SDK to work in request - response mode to avoid waiting for response from client
- Updated Moderator SDK to send request status instead of failure only
- BREAKING: participantAmplitudeChanged is no longer sent when local user got microphone enabled / disabled
- BREAKING: ModeratorSDK delegate no longer uses callbacks for onRequest
  methods. Instead requestId is passed to client and should be used later with
  sendModeratorResponse

## [1.3.15] - 2025-07-17

### Changes / Fixes
- Fix high memory usage when reported resolution is negative
- Fix GETROOT timeout that occurs after system suspend and resume

## [1.3.14] - 2025-07-11

### Changes / Fixes
- Added `participantAmplitudeChanged` notification when local participant is muted / unmuted
- Added `deviceListUpdated` notification when local participant is muted / unmuted
- Fixed check if local participant is moderator
- Fixed loss, jitter and network bars values for network conditions update

## [1.3.13] - 2025-04-24

### Changes / Fixes
- Fixed crash on macOS during update of capturing area of current window

## [1.3.12] - 2025-04-24

### Changes / Fixes
- Missing `updateCurrentWindowAreaSharing` method for macOS

## [1.3.11] - 2025-04-22

### Changes / Fixes
- Moderator SDK commands support for macOS and iOS devices

## [1.3.10] - 2025-03-26

### Changes / Fixes
- Fixed crash during network conditions processing
- On macOS updated SDK to return capture cards as video devices
- Enhance NAT traversal logging for audio and video libraries
- Update SDK logging to close file on name change

## [1.3.9] - 2025-01-31

### Changes / Fixes
- Ability to perform screen sharing of particular area of current process window

## [1.3.7] - 2025-01-10

### Changes / Fixes
- No changes, increment version to match other platform SDKs

## [1.3.6] - 2025-01-08

### Changes / Fixes
- Update logging to open file once and flush content after full log message has been written to filestream

## [1.3.5] - 2024-12-12

### Changes / Fixes
- Updated Audio and Video library dependencies
- Corrected Network Stats types and added streamId
- Added configuration capability to Audio and Video

## [1.3.4] - 2024-12-02

### Changes / Fixes
- Fix imports for Audio and Video conditions

## [1.3.3] - 2024-11-28

### Changes / Fixes
- Fix for device info updates during join to meeting
- Relative zoom instead of absolute for CAM520

## [1.3.1] - 2024-11-05

### API Changes
Added new callbacks for audio and video network conditions.

```swift
public func audioConditionUpdate(audioCondition: AudioCondition)
public func videoConditionUpdate(videoCondition: VideoCondition)
```

Added dedicated objects for conditions data:

`AudioCondition` – represents general audio network condition and contains data for audio
streams

`AudioStreamCondition` - represents audio stream specific network conditions

`VideoCondition` - represents general video network condition and contains data for video
streams

`VideoStreamCondition` - represents video stream specific network conditions

### Changes / Fixes
- No changes, increment version to match other platform SDKs

### Known Issues
- Same as in v1.3.0

## [1.3.0] - 2024-10-03

### API Changes
Added APIs to allow for an “Image Capture” device. This is a device that the
application “creates” with an API call by specifying a directory to which image
files can be written to (via a new API call) and from which the underlying video
engine can read image files to be sent up into a meeting.

```swift
public func enableImageCapture(displayName: String, directory: String, mode: String)->Int32
```

Asks the SDK to create a new image device. The `displayName` parameter is the
name that will appear in the corresponding `VideoInfo siteName` field for this
stream. The `directory` parameter is an absolute path to a directory on the
local device that can be written to. This absolute path **must** contain a
trailing directory separator. The `mode` parameter is a screen sharing mode to
be used for this stream (such as “BEST SCREEN”).

Returns an integer ID to be used with other API calls that need to reference
this device. Successful execution of this API call will generate an immediate
`participantVideoAdded` callback for this user in all applications connected to
the meeting.

```swift
public func disableImageCapture(deviceId: Int32) -> Bool
```

Disables a previously created image capture device. The `deviceId` parameter is
the identifier returned by the corresponding call to `enableImageCaptureDevice`
(which created this capture device). Returns a `boolean` indicating whether or
not the call was successful.

```swift
public func imageCapturePutImage(deviceId: Int32, data: Data, width: Int32, height: Int32, size: Int32) -> Bool
```

Send a YUV420P image into the meeting for the specified device. The `deviceId`
parameter is the identifier returned by the call to `enableImageCaptureDevice`
the application used to create the capture device being used. The `data`
parameter is a Data (NSData) object containing an unpadded YUV420P image. The
`width` and `height` parameters are the width and height of the image,
respectively. The `size` parameter is the size of the Data object being passed
in. Returns a Boolean indicating whether or not the image was successfully
received.

### Changes / Fixes
- Miscellaneous Audio/Video engine fixes

### Known Issues
- When screen sharing from iOS and placing the application in the background,
  iOS may suspend the app (and cause screen sharing to be paused) if the iOS
  device is running low on system resources.
- When sharing a window into the meeting, the remote user may see the share
  freeze if the shared window is resized while being actively shared.
- The new `previewVideoUpdated` delegate method may not be called when a device
  rotates. This will be resolved in a future SDK release.
- In support of the new threading model, all delegate methods are executed on a
  serial OperationQueue that is created by the SDK. Future versions will allow
  you to specify an OperationQueue that you create (or use the main queue)

## [1.2.3] - 2024-08-26

### Changes / Fixes
- Fixed bug that mistakenly allowed H.261 as a video send resolution option.

## [1.2.2] - 2024-08-22

### Changes / Fixes
- Further fixes to reporting accuracies of network quality for all participants

## [1.2.1] - 2024-08-20

### Changes / Fixes
- Miscellaneous fixes in underlying audio/video engines.
- More accurate reporting of network quality for all participants

## [1.2] - 2024-08-10

### Changes / Fixes
- Fixed problem that might cause incoming screen shares from displaying properly
  (no frames rendered)

## [1.1.1] - 2024-07-31

### Changes / Fixes
- Fixed obscure bug that could have caused some problems when implementing the
  `participantNetworkQuality` delegate method.

## [1.1] - 2024-07-23

### Changes / Fixes
- Added ability for SDK to detect when USB audio/video devices are added /
  removed and will update the RTN service accordingly.
- When notifying the RTN service about the devices available to the user in a
  meeting, properly communicate whether or not a video device is enabled and
  what its encoding is.
- Miscellaneous fixes in underlying audio and video engines

## [1.0.2] - 2024-07-03

### Changes / Fixes
- Fixed a bug that prevented the `ModeratorSDK::sendPTZCommand()` from
  functioning properly when remote PTZ commands are allowed.
- Fixed a generic problem with sending JSON payloads to the RTN service

## [1.0.1] - 2024-07-02

### Changes / Fixes
- Fixed a crash that resulted when attempting to enable a video preview.

## [1.0] - 2024-06-24

NOTE:
This is the first major release of the Visionable SDK. It contains three main modules:
* MeetingSDK
* ModeratorSDK
* VisionableAPI

These are all represented as separate singletons bundled in an Apple XCFramework
file named MeetingSDK.xcframework and which has slices for both macOS and iOS.
All APIs are documented in our readme.io-based documentation repository. The
release notes below will cover changes made to the original MeetingSDK
singleton; please consult the readme.io repository for information on new
singletons (ModeratorSDK, VisionableAPI)

### API Changes
The initializeMeeting and initializeMeetingWithToken APIs have been moved to the VisionableAPI singleton.

```swift
public func enableVideoPreview(camera: String, withMode: String, andBlurring: Bool = false, lowLevel: Bool, completion: @escaping (Bool) -> ())
```

Add parameter to enable background blurring for previews. If omitted, blurring
will be disabled by default.

### Changes / Fixes
- Any functionality associated with calling Visionable’s web service APIs has
  been moved into the new ModeratorSDK singleton.
- When connecting to a V3 or later server, the SDK now establishes a web socket
  connection to Visionable’s RTN service for the purposes of information updates
  from the Visionable back-end as well as out-of-band commands that may be sent
  to the client from a meeting Moderator or for the purposes of receiving PTZ
  commands (for supported cameras) from remote users.

### Known Issues
- When screen sharing from iOS and placing the application in the background,
  iOS may suspend the app (and cause screen sharing to be paused) if the iOS
  device is running low on system resources.
- When sharing a window into the meeting, the remote user may see the share
  freeze if the shared window is resized while being actively shared.
- The new `previewVideoUpdated` delegate method may not be called when a device
  rotates. This will be resolved in a future SDK release.
- In support of the new threading model, all delegate methods are executed on a
  serial OperationQueue that is created by the SDK. Future versions will allow
  you to specify an OperationQueue that you create (or use the main queue)
