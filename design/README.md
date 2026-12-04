# MRPanalytics UI (design/)

The UI lives in `frontend/src` (the Android app bundles it, so one UI serves both).
This folder holds the notes, screenshots and a no-database preview.

| All | Recently opened | User detail |
|---|---|---|
| ![All](images/1-all.jpg) | ![Recently opened](images/2-recently-opened.jpg) | ![User detail](images/3-user-detail.jpg) |

## New in this change: four list tiles

The capsules under the search bar now start with:

| Tile | Shows | Order | Date on the card | Data used |
|---|---|---|---|---|
| **All** | every registered user | name, `A → Z` / `Z → A` button | Last seen | existing |
| **Recently registered** | every user | `createdAt`, newest first | Registered | existing |
| **Recently used** | users who have scanned | `stats.lastScanAt`, latest first | Last used | existing |
| **Recently opened** | users who opened the app and did nothing since | `lastSeenAt`, latest first | Opened | existing (see below) |

After them come the categories: **Favorite, Purchased, Free trial, Inactive** and `+ Category`.
The three "Recently" tiles are fixed views: they cannot be renamed or deleted and are not in the card's dropdown.
Search applies inside the selected tile. The list opens on **All**, now sorted by name.

## Backend: app-open times

`GET /api/users` sends this on each user (a field named `lastOpenedAt` is read the same way):

```
"lastSeenAt": "2026-12-01T10:15:00.000Z"   // last time the MRPscan app made a request; null if not recorded yet
```

MRPscan writes `lastSeenAt` on any request the app makes, at most once every 5 minutes. So a user is
listed under **Recently opened** when `lastSeenAt` is 30 minutes or more after `stats.lastScanAt`
(or they never scanned): a later visit with no scan, not the same visit carrying on after a scan.
While no user has `lastSeenAt` the tile is empty and says why.
"Activity" currently means scans only; counting invoices or wishlist saves needs their dates too.

## Categories
- Purchased (permanent license), Free trial (trial running) and Inactive (inactive, expired or finished trial)
  fill themselves from the license tag. The card's dropdown overrides this; `Automatic` resets it.
- Custom categories can be added, renamed and deleted. Prebuilt ones can be renamed only.
- Category choices are saved per device (`localStorage`).

## Not checked yet
Tested in a browser against fake data only, not in the Android WebView or against the real database.

## Preview without MongoDB
```bash
node design/preview/dev.js
```
Open http://localhost:4101 (Android-style frame; the plain app is on http://localhost:4100). All data is fake.
