# MRPanalytics UI (design/)

The UI lives in `frontend/src` (the Android app bundles it, so one UI serves both).
This folder holds the notes, screenshots and a no-database preview.

| All | Long press | Trash |
|---|---|---|
| ![All](images/1-all.jpg) | ![Remove sheet](images/2-long-press.jpg) | ![Trash](images/3-trash.jpg) |

## Tiles under the search bar

| Tile | Shows | Order | Date on the card |
|---|---|---|---|
| **All** (opens first) | every registered user | name, `A → Z` / `Z → A` button | Last seen |
| **Recently registered** | every user | `createdAt`, newest first | Registered |
| **Recently used** | users who have scanned | `stats.lastScanAt`, latest first | Last used |
| **Recently opened** | every user who opened the app (iPhone or Android) | `lastSeenAt`, latest first | Opened |
| **Trash** | users removed permanently | | |

"Recently opened" lists everyone with a `lastSeenAt`, whether or not they scanned afterwards (owner, 5 Dec 2026).
MRPscan writes `lastSeenAt` on any request the app makes, at most once every 5 minutes.

The category tiles (Favorite, Purchased, Free trial, Inactive, `+ Category`) and the category
dropdown on the cards are **removed**.

## Removing users

Hold a card (about half a second) in any "Recently" tile:
- **Remove**: hidden from that tile only. The user stays in All and returns on new activity.
- **Remove permanently** (for test users): one tap, moves the user to **Trash** and hides them from
  every other tile and from search.

In **Trash**, tick users and press **Restore** to bring them back.

## Backend: still needed for this to apply everywhere

Removing is saved **on the device only** (`localStorage`). Another phone still shows the user, and
server totals still count them. To make "Remove permanently" real, the server should store a
"test user" flag, leave flagged users out of lists and totals, and allow clearing it (restore).
It must not delete the account.

No other backend change is needed: `lastSeenAt` is already sent.

## Not checked yet
Tested in a browser against fake data only. The long press has not been tried on a real phone or in
the Android WebView, and nothing has been run against the real database.

## Preview without MongoDB
```bash
node design/preview/dev.js
```
Open http://localhost:4101 (Android-style frame; the plain app is on http://localhost:4100). All data is fake.
In a desktop browser, hold the mouse button on a card to long press.
