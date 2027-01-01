# Offline Mode & Data Sync

The AeroQuote Crew app is designed to work reliably in areas with limited or no internet connectivity — a common reality at remote airfields and during flights.

## How It Works

All data is stored locally on your device in a dedicated database. The app never reads directly from the server during normal use — it reads from the local copy and syncs in the background.

### Automatic Sync

The app syncs data from the server in three ways:

1. **On login** — A full sync runs immediately when you sign in
2. **Every 5 minutes** — While the app is open, data refreshes automatically
3. **On app resume** — When you switch back to the app after using other apps, a sync runs immediately

### Manual Sync

Pull down on the **Bookings list** to trigger an immediate sync.

### Offline Queue (Outbox)

Actions you take while offline are queued locally:

* Passenger and cargo check-ins
* Flight departure and arrival status updates
* Block off and block on times
* ETA updates
* GPS position logs
* Tech log entries, including sectors, uplifts, submit and sign
* Trend readings
* Flight summary edits, including times, missed sectors and Hobbs
* Messages replies and other message actions

These are stored in an outbox and automatically sent to the server when connectivity returns. You'll see a **sync pending** indicator next to any queued action. Failed syncs are retried with exponential backoff (up to 5 minutes between retries).

A handover tech log entry can be edited offline. It cannot be submitted while the screen shows **Waiting for the previous tech log entry to be closed**. See [Crew tech log entries](../maintenance/crew-tech-log-entries.md#offline-handover).

Messages shows **Offline — showing cached messages. Replies will queue.** while the device is disconnected.

## Actions that need a connection

These actions need internet. They are not queued:

* **Due Items** — offline, the button shows **Offline**
* PDF exports, including a tech log entry PDF that is not already on the device, and **Trend reading PDF**
* Roster swap and open-shift actions, including offering a swap and claiming or cancelling a claim

<!-- 📸 PLACEHOLDER: Screenshot showing the sync pending indicator next to a queued check-in, and the offline banner -->
<!-- Suggested filename: .gitbook/assets/mobile-offline-sync.png -->

## Connectivity Indicator

* **Green dot + "Online — System Synced"** on the Dashboard means you're connected
* **"Offline" indicator** appears when the device loses connectivity
* An **offline banner** may appear at the top of certain screens

## Tips

* **Don't worry about signal** — Complete your check-ins, flight status updates, ETA changes, position reports, tech log entries, trend readings, flight summary edits and Messages replies as normal. Those actions queue safely. Due Items, PDF exports, and roster swap or open-shift actions need a connection.
* **Force a sync** — If you need the latest data right now, pull to refresh on the Bookings screen.
* **Restarting the app** — All local data and pending actions survive app restarts. Nothing is lost.

{% hint style="success" %}
Boarding and flight operations can continue with no connection. Check-in passengers, mark departures, and record arrivals — the data will sync when it can. Due Items, PDF exports, and roster swap or open-shift actions still need a connection.
{% endhint %}
