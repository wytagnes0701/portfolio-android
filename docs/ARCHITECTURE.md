# Keeping a filtered portfolio consistent

[Overview](../README.md) · [Screen tour](TOUR.md) · [Testing](TESTING.md)

A visitor filters the list until only one project remains. It now appears first, even if it was much further down the original list. How does the gallery know which images to open?

## Follow one selection

Each result retains its original project ID. When a visitor taps a card, Compose Navigation carries that ID to the detail screen. The detail ViewModel looks up the project in the original collection, and the repository uses its original position to find the corresponding cover.

That distinction matters when two projects share a year or similar names. The visible row can move without changing the project it opens.

```mermaid
flowchart TD
    A["Authenticated portfolio data"] --> B["Repository snapshot"]
    B --> C["List ViewModel"]
    C --> D["Filtered project cards"]
    D -->|Selected project ID| E["Detail ViewModel"]
    B -->|Original collection| E
    F["Packaged artwork"] --> G["Gallery and cover"]
    E --> G
```

## Moving from XML to Compose

I migrated the Android interface from XML layouts to a single activity hosting Compose destinations. Material 3 supplies the controls. Shared paper backgrounds, title labels and cards give the sections a consistent appearance.

Each ViewModel exposes screen state through StateFlow. Changing the year updates the selection, applying the filters updates the result list and removing a chip recalculates the remaining matches. The screen renders those changes. Hilt supplies repositories and service clients, which lets tests substitute predictable responses.

## Deciding when content is ready

| Decision | Benefit | Cost |
| --- | --- | --- |
| Publish one in-memory snapshot after the initial reads finish | Screens see a consistent set of records. A failed load leaves the previous snapshot unchanged. | A required read can delay entry. Content edits appear after a new sign-in. |
| Bundle project artwork with the app | Browsing covers requires no separate download per image. | New artwork needs an app update and adds to download size. |
| Load video updates separately | The channel remains readable when the live service is unavailable. | Stored figures may be older, and new uploads may have no topic tags yet. |

Pulling down on the project list reapplies filters to the current snapshot. It does not fetch a new collection. The app still needs a connection for sign-in and initial loading.

## Combining live uploads with curated topics

An editor can label a video by topic while the live service supplies a newer title and upload order. Matching the lists by video ID preserves those labels when the order changes. If the live list is empty, the screen uses the stored list. A new upload without labels appears in the unfiltered view.

## Sign-in and recovery

On supported devices, users can opt in to biometric sign-in after signing in manually. Android Keystore protects the key used to unlock saved credentials. Cancelling the system prompt leaves the manual form available. The app authenticates online before loading portfolio records.

Optional social links have a separate startup deadline of three seconds. A slow response leaves those links at their existing or default values so sign-in can proceed.

[See which behaviours the tests exercise](TESTING.md)
