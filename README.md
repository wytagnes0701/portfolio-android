# <img src="docs/images/icon.png" alt="" width="44"> Agnes Portfolio for Android

**A native Android portfolio by [Agnes Wong](https://github.com/wytagnes0701)**

I built this app to put the work behind each entry on my CV within a few taps. A visitor can find an Android project by year, open its gallery and see which parts I worked on. A separate video section brings my Japan travel channel into the same notebook-style interface.

**[Explore the public Web CV](https://wytagnes0701.github.io/portfolio-web/)** · [Screen tour](docs/TOUR.md) · [Architecture](docs/ARCHITECTURE.md) · [Testing](docs/TESTING.md)

## App preview

### Portfolio

<p align="center">
  <img src="docs/images/home.png" width="29%" alt="Home with the Portfolio card">
  <img src="docs/images/projects.png" width="29%" alt="Lykos listed first above SoePay and PayServer">
  <img src="docs/images/detail.png" width="29%" alt="Lykos project details with a muted video demonstrating Mac menu bar monitoring and controls for pause, sound and full screen">
</p>

<p align="center"><em>Home → Project list → Project details for <a href="https://github.com/wytagnes0701/lykos">Lykos</a>, my latest personal project.</em></p>

### Experience & content

<p align="center">
  <img src="docs/images/experience.png" width="29%" alt="Working Experience with the Fintech tab open and three roles at Spectra Technologies">
  <img src="docs/images/education.png" width="29%" alt="Education timeline with university qualifications and dates">
  <img src="docs/images/youtube.png" width="29%" alt="Ting’s Japan travel channel with profile, channel statistics and topics">
</p>

<p align="center"><em>Working Experience · Education · YouTube</em></p>

From **Home**, tap **Portfolio** and select **Lykos (macOS)**. A 50-second video loops silently above my role and the technologies I used. [Watch the Lykos tour online](https://wytagnes0701.github.io/lykos/). The [screen tour](docs/TOUR.md) also covers career milestones, education and my Japan travel channel.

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
