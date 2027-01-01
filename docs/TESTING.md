# Testing the Android experience

[Overview](../README.md) · [Screen tour](TOUR.md) · [Architecture](ARCHITECTURE.md)

## Verification snapshot

For Android version **1.04.00.002**, the debug APK built successfully and **57 of 57 local JVM tests passed** with no skipped tests. This was a single run against the private Android project using JDK 17 and Android SDK Platform 36.

The separate Android lint check reported one error and 225 warnings. The error concerned how a Compose screen obtains a localized email subject. Device and emulator tests were outside this run.

## What the tests check

The suite uses fake service clients to reproduce slow responses, failures and empty results. ViewModel tests check the state a screen receives after a user action.

| Scenario | Expected result |
| --- | --- |
| Apply year and project type together | Only projects matching both appear. Removing one filter preserves the other. |
| Open a detail route with a saved project ID | The intended project and its gallery load. |
| Interrupt a portfolio load | The repository retains the previous snapshot. |
| Delay optional startup settings | Sign-in becomes available after the timeout. |
| Cancel biometric sign-in | Manual login remains available. |
| Reorder live videos or return an empty list | Matching videos keep their topics. An empty response restores the stored list. |
| Sign out | The current portfolio snapshot clears and the session ends. |

## Checks that need a device

These are manual review scenarios for the Android build. They cover behaviour that screen-state assertions alone cannot establish.

- **Biometrics** — Enrol on a supported phone, cancel a subsequent prompt, retry and verify manual recovery after the device enrolment changes.
- **Gallery** — Open a filtered result, compare its cover with the gallery, then return to the list and check the active filters.
- **Sharing** — Capture a project on different Android versions and verify the receiving app can open the intended image.
- **Layout** — Increase the system font size and inspect long project titles, bilingual channel text and filter controls on a narrow screen.
