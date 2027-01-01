# <img src="docs/images/icon.png" alt="" width="44"> Agnes Portfolio for Android

**A native Android portfolio by [Agnes Wong](https://github.com/wytagnes0701)**

I built this app to put the work behind each entry on my CV within a few taps. A visitor can find an Android project by year, open its gallery and see which parts I worked on. A separate video section brings my Japan travel channel into the same notebook-style interface.

**[Explore the public Web CV](https://wytagnes0701.github.io/portfolio-web/)** · [Screen tour](docs/TOUR.md) · [Architecture](docs/ARCHITECTURE.md) · [Testing](docs/TESTING.md)

<p align="center">
  <img src="docs/images/home.png" width="29%" alt="Home with a lavender Portfolio card on squared paper">
  &nbsp;
  <img src="docs/images/projects.png" width="29%" alt="Project list with thumbnails and a filter action in the top right">
  &nbsp;
  <img src="docs/images/detail.png" width="29%" alt="AURALBOOK project showing the product image, dates, role and skills">
</p>

<p align="center"><em>Choose a section, find a project and inspect the work.</em></p>

## A project in three taps

From **Home**, open **Portfolio** and choose **AURALBOOK (Android)**. The detail page explains my role in developing and maintaining ear-training apps for several music exam boards. Tap the gallery icon to see more of the product.

For a broader view, filter projects by year and type, swipe through work experience and education, or browse travel videos by topic. The [screen tour](docs/TOUR.md) shows how the notebook layout changes across sections.

## Engineering highlights

| Design question | Approach |
| --- | --- |
| How can the list and gallery stay in sync after filtering? | Pass a stable project ID through navigation and resolve the media from a shared snapshot. |
| What happens when a service is slow? | Limit the wait for optional startup settings and keep stored channel content available when live updates fail. |
| How does biometric sign-in fit into the app? | Android's biometric prompt unlocks saved credentials on supported devices. Both sign-in paths use the same online authentication step. |
| How are changes checked? | Test screen state and data loading with fake clients, then check device-specific behaviour separately. |

**Platform** · Android 8.0+ · Kotlin · Jetpack Compose · Material 3<br>
**Architecture** · MVVM · Hilt · Coroutines · StateFlow · Navigation Compose<br>
**Services** · Firebase Authentication · Realtime Database · Remote Config · YouTube Data API

[Read the engineering case study](docs/ARCHITECTURE.md) · [See the test results and limitations](docs/TESTING.md)

## Access and credits

This repository contains screenshots and design documentation. The Android source and builds are private. The [Web CV](https://wytagnes0701.github.io/portfolio-web/) presents selected projects without an account.

[Copyright and image credits](COPYRIGHT.md)
