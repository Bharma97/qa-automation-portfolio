# Mobile Automation — Appium

<sub>Status: Planned project — update after implementation and execution.</sub>

## Objective

Demonstrate mobile UI automation for Android and, where the environment permits, iOS using Appium. Focus on reliable element identification, user gestures, synchronisation, and device coverage.

## Planned technology stack

- Java
- Appium 2
- Appium Java Client
- TestNG
- Android Emulator / physical Android device
- Xcode and iOS Simulator for macOS-based iOS execution
- Maven
- Page Object Model

## Coverage plan

| ID | Scenario | Expected result |
|---|---|---|
| MOB-001 | Launch application | App opens successfully |
| MOB-002 | Login with valid data | User reaches authenticated screen |
| MOB-003 | Login with invalid data | Validation message is displayed |
| MOB-004 | Navigate between main screens | Correct screen is displayed |
| MOB-005 | Perform scroll gesture | Target content becomes visible |
| MOB-006 | Handle keyboard and text input | Input is entered correctly |
| MOB-007 | Handle app background and resume | App behaves as expected |
| MOB-008 | Verify layout on selected screen sizes | Key controls remain usable |

## Framework design

- Driver and capability configuration by platform
- Reusable screen objects
- Explicit waits and condition-based synchronisation
- Gesture helpers
- Test data and environment configuration
- Screenshots and logs for failures
- Device and OS details in test output

## Device coverage matrix

Record actual devices and versions used. Do not claim coverage for devices that were not tested.

| Platform | Device / simulator | OS version | Status |
|---|---|---|---|
| Android | [Add device] | [Add version] | Not run |
| iOS | [Add simulator/device] | [Add version] | Not run |

## Evidence to add

- Appium Inspector or element strategy examples
- Sanitised capability configuration
- Real execution screenshots
- Device and OS coverage table
- CI execution details, if configured

**Repository:** [Add verified repository URL]
