# TODO 12 · Test Log and Reflection

Name: Vicente B. Genilza  Section: COM242  Date: December 5, 2026

Device or emulator used (name and API level): Android Studio emulator, Pixel 9 Pro (API 36)
Does it have a map app? (yes / no / tested both): yes

## Self-check result

LabSelfCheckTest: 8/ 8 passed. If any failed, write the test name and what you think caused it:

## Manual tests

| # | Test | Input or change | Expected result | Actual result | Pass? |
|---|------|-----------------|-----------------|---------------|-------|
| 1 | Valid input | Campus Tech Expo, 40 | Details: Campus Tech Expo · Seats: 40 · National University Manila |Test1| ✓|
| 2 | Zero seats | Campus Tech Expo, 0 | Seats: 0 |Test2|✓ |
| 3 | Blank title | (spaces), 40 | Error on title, stays on form |Test3| ✓|
| 4 | Blank seats | Campus Tech Expo, (blank) | Error on seats, stays on form |Test4| ✓|
| 5 | Too large | Campus Tech Expo, 2147483648 | Error on seats, stays on form |Test5| ✓|
| 6 | Missing data | SEATS and VENUE putExtra lines commented out | Seats unavailable · Venue unavailable · map button disabled |Test6| ✓|
| 7 | Map handoff | Tap Open venue in Maps | Map app opens, or "No map app available." and the screen stays open |Test7| ✓|

Screenshots attached (file names): EventDetails.png, IntentKeys.png, LabSelfCheck, MainActivity, Test1, Test2, Test3, Test4, Test5, Test6, Test7


## Reflection (3–5 sentences)

Explain:
1. Why does opening Event Details use an **explicit** Intent?
2. Why does opening the venue use an **implicit** Intent?
3. How does the receiver tell **0 seats** apart from **missing** seat data?

> Opening Event Details uses an explicit Intent because `EventDetailsActivity` is a known screen inside our own app, so we name its class directly and keep `android:exported="false"`. Opening the venue uses an implicit Intent because our app does not display maps itself; instead, it specifies `Intent.ACTION_VIEW` with a `geo:` URI so Android can find a matching map app. Because a device may have no map handler installed, `startActivity` is wrapped in a `try/catch` for `ActivityNotFoundException` to show `"No map app available."` instead of crashing. To tell `0` seats apart from missing seat data, `EventDetailsActivity` calls `getIntExtra(IntentKeys.SEATS, -1)`: since `MainActivity` rejects negative numbers, `-1` can never come from valid input and always triggers `"Seats unavailable"` instead of `"Seats: 0"`.
