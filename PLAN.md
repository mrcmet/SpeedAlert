# Speed Limit Alert App — Implementation Plan

## Context
Build an Android app that monitors driving speed via GPS, compares it to the posted speed limit for the current road, and sends a notification when the driver exceeds the limit by a configurable amount. App must work in the background (screen off, other apps open). Initial distribution is direct APK sharing with family/friends — no Play Store needed. User has some JavaScript/HTML/CSS experience.

---

## Recommended Stack

| Concern | Choice | Why |
|---|---|---|
| Framework | **Expo (React Native) SDK 55** | JavaScript — matches user's existing skills; handles native Android complexity via plugins |
| Language | JavaScript (TypeScript optional later) | User knows basics; strong ecosystem |
| Speed detection | `expo-location` GPS speed | Phone GPS gives speed directly in m/s — no external API needed |
| Speed limit data | **OpenStreetMap Overpass API** | Free, no account needed; query `maxspeed` tag on road segments |
| Map display | `react-native-maps` + Google Maps | Free tier (requires free Google Maps API key); familiar map style |
| Notifications | `expo-notifications` | Local device notifications, no server needed |
| Background service | `expo-location` background task + `expo-task-manager` | Android foreground service keeps app alive when screen is off |
| APK distribution | **EAS Build** (Expo Application Services) | Cloud builds → download APK → share via Google Drive/email |

---

## Architecture Overview

```
[GPS Location Updates] (expo-location, every 3–5 seconds)
        ↓
[Speed Extractor] → current speed in mph
        ↓
[Road Lookup Cache] ← last known road + position
  If moved >100m from last lookup:
        ↓
[Overpass API Query] → maxspeed tag for nearby road segment
        ↓
[Speed Comparator] current speed > speed limit + threshold?
        ↓ YES
[Notification + Alert] expo-notifications local alert
```

The entire location-checking loop runs inside an Android **Foreground Service**, which Android requires for any background location access. This shows a persistent notification (e.g., "Speed Monitor is active") — this is mandatory, not optional.

---

## Key Challenges & Mitigations

### 1. Background Location (Moderate Complexity)
- Requires `ACCESS_BACKGROUND_LOCATION` permission + `FOREGROUND_SERVICE_LOCATION`
- Requires a **development build**, NOT Expo Go (Expo Go does not support background location)
- Mitigation: Expo SDK 55 handles this via plugin config in `app.json` — no manual Android code needed

### 2. Speed Limit Data Gaps
- OSM coverage in the USA is good on highways/major roads, spotty on rural roads
- When no data is found, the app should display "Speed limit unknown" and not alert
- Mitigation: Cache results per road segment; re-query only when position changes >100m

### 3. Overpass API Rate Limits
- Not designed for high-frequency real-time queries
- Mitigation: Aggressive caching — only query when significantly repositioned; debounce queries

### 4. Battery Drain
- Continuous GPS is battery-intensive
- Mitigation: Use `expo-location` accuracy setting `Balanced` (not `BestForNavigation`) except when over threshold

---

## Build Phases (Step-by-Step)

### Phase 1 — Project Setup (~1 hour)
- Install Node.js, install Expo CLI: `npm install -g expo-cli eas-cli`
- Create project: `npx create-expo-app SpeedAlert`
- Install dependencies: `expo-location`, `expo-notifications`, `expo-task-manager`, `react-native-maps`
- Get a free Google Maps API key (Google Cloud Console, Maps SDK for Android)
- Configure `app.json` with permissions and Google Maps key

### Phase 2 — Speed Display (~2 hours)
- Request location permission on app launch
- Use `Location.watchPositionAsync()` to stream GPS updates
- Extract `coords.speed` (in m/s), convert to mph
- Display current speed on screen
- **Milestone**: App shows accurate current speed

### Phase 3 — Speed Limit Lookup (~3 hours)
- Write `getSpeedLimit(lat, lng)` function that queries Overpass API
- Cache last result; only re-query when moved >100m
- Display speed limit next to current speed
- Handle "no data" case gracefully
- **Milestone**: App shows current speed AND posted speed limit

### Phase 4 — Alerts (~1 hour)
- Add a configurable threshold setting (default: 10 mph over)
- When `currentSpeed > speedLimit + threshold`: trigger `expo-notifications` local notification
- Add cooldown (don't spam notifications — once per 30 seconds max)
- **Milestone**: Phone buzzes/notifies when speeding

### Phase 5 — Background Service (~2 hours)
- Move location polling into an `expo-task-manager` background task
- Configure foreground service notification ("Speed Monitor running")
- Test: lock phone screen, drive (or simulate), verify alerts still fire
- **Milestone**: App works with screen off

### Phase 6 — Map View (~2 hours)
- Add `react-native-maps` MapView component
- Show current position marker
- Update marker position on GPS updates
- **Milestone**: Live map shows your position

### Phase 7 — Build & Distribute (~1 hour)
- Set up EAS Build with APK profile in `eas.json`
- Run `eas build --platform android --profile preview`
- Download APK from EAS dashboard
- Share via Google Drive; friends enable "Install from unknown sources" on their Android

---

## Critical Files to Create

```
SpeedAlert/
├── app.json                    # Expo config, permissions, Google Maps key
├── eas.json                    # EAS Build config (APK profile)
├── App.js                      # Root component, navigation
├── src/
│   ├── tasks/
│   │   └── locationTask.js     # Background GPS task definition
│   ├── services/
│   │   ├── speedLimitService.js  # Overpass API queries + cache
│   │   └── notificationService.js
│   ├── screens/
│   │   └── HomeScreen.js       # Speed display + map
│   └── utils/
│       └── speedUtils.js       # m/s → mph conversion, threshold logic
```

---

## Verification Plan

1. **Speed accuracy**: Drive (or walk) and compare displayed speed to car speedometer or Google Maps
2. **Speed limit data**: Test on a known road (e.g., a 25 mph residential street) — verify app shows correct limit
3. **Alert trigger**: Set threshold to 0 mph, drive 5 mph, confirm notification fires
4. **Background operation**: Start app, lock screen, simulate movement — confirm alerts still fire
5. **No-data handling**: Drive somewhere with no OSM data — confirm app shows "unknown" without crashing
6. **Battery test**: Run app for 30 minutes, check battery usage in Android Settings

---

## Notes for Beginner
- Start with Phase 1–4 running in the foreground (don't worry about background yet). Get alerts working first.
- The Overpass API returns JSON — `response.elements[0].tags.maxspeed` is the speed limit string (e.g., `"35 mph"` or just `"35"`)
- US speed limits in OSM may be stored as `"35"` (assumed mph) or `"35 mph"` — parse both
- Google Maps API key for Android only costs money above 28,000 map loads/month — personal use will stay free
