## 0.2.0 - 2026-11-28

### Added

* Added Zebra DataWedge preference with automatic camera fallback on supported
  Android devices and camera scanning on iOS.
* Added DataWedge diagnostics, profile configuration, barcode events, status
  events and normalized command error reporting.
* Added short, application-specific DataWedge profile names derived from the
  application label and application ID.
* Added duplicate scan suppression with a configurable cooldown window.
* Added an independent example app with Auto/Zebra preferred and Camera
  fallback modes, lifecycle controls and diagnostics for real-device testing.
* Added hardware-free Zebra provider contract tests and Android JVM command
  builder tests.

### Changed

* Stabilized Zebra stop/start lifecycle transitions and normalized idempotent
  DataWedge results.
* Added automatic provider selection and fallback when Zebra initialization or
  start fails.
* Fixed the example app's Android launcher packaging for debug deployments.

## 0.1.0

* Added the initial provider-neutral barcode scanner API.
* Added Zebra DataWedge detection and barcode event handling on Android.
* Added camera barcode scanning for iOS and Android fallback.
* Added provider selection and lifecycle tests.
