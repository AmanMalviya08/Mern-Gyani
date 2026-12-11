# 49. How did you implement Background Location Tracking without draining the battery?

## Overview

Continuous high-accuracy GPS polling drains mobile batteries rapidly. Battery-efficient background tracking relies on **OS-managed significant-change / geofencing APIs**, **distance filtering**, **adaptive accuracy**, and **batched network uploads** instead of waking the JS/radio stack every second.

---

## Battery-Saving Strategies

1. **Use `distanceFilter` & `deferredUpdates`**: Only fire location callbacks when the user actually moves (e.g., `distanceInterval: 50` meters) instead of every N seconds when stationary.
2. **Adaptive Accuracy**: Use `Balanced` (Wi-Fi/cell tower triangulation) for general tracking; switch to `High` (GPS) only during active turn-by-turn navigation.
3. **Geofencing & Significant Location Changes**: Let the OS hardware chip wake the app only when entering/exiting regions or moving ~500m.
4. **Batch Network Uploads**: Queue coordinates locally (SQLite/AsyncStorage) and upload in batches every few minutes or when on Wi-Fi, rather than firing an HTTP request on every GPS tick (cellular radio wakeups are a huge battery drain).
5. **Foreground Service Notification (Android)**: Required on Android 8+ for reliable background execution (`foregroundService` config).

---

## Code Example (Expo Location + TaskManager)

```ts
import * as Location from "expo-location";
import * as TaskManager from "expo-task-manager";

const LOCATION_TASK = "background-location-task";
let coordinateBuffer: Location.LocationObject[] = [];

// 1. Define background task (runs even when app is backgrounded)
TaskManager.defineTask(LOCATION_TASK, async ({ data, error }) => {
  if (error) return console.error(error);
  const { locations } = data as { locations: Location.LocationObject[] };

  coordinateBuffer.push(...locations);

  // Batch upload every 10 points to avoid waking the cellular radio per point
  if (coordinateBuffer.length >= 10) {
    const batch = coordinateBuffer.splice(0, coordinateBuffer.length);
    await fetch("https://api.example.com/locations/batch", {
      method: "POST",
      headers: { "Content-Type": "application/json" },
      body: JSON.stringify(batch),
    }).catch(() => {
      // Re-queue on failure
      coordinateBuffer.unshift(...batch);
    });
  }
});

// 2. Start battery-friendly tracking
export async function startTracking() {
  const { status } = await Location.requestBackgroundPermissionsAsync();
  if (status !== "granted") return;

  await Location.startLocationUpdatesAsync(LOCATION_TASK, {
    accuracy: Location.Accuracy.Balanced, // Uses Wi-Fi/cell + low-power GPS
    distanceInterval: 50,                 // Only trigger after 50m movement
    timeInterval: 30_000,                 // At most every 30s
    pausesUpdatesAutomatically: true,     // iOS pauses when stationary
    foregroundService: {
      notificationTitle: "Tracking Active",
      notificationBody: "Location updates are running efficiently.",
    },
  });
}
```
