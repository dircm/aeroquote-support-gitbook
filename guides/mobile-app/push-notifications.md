# Push Notifications

The AeroQuote Crew app supports push notifications to keep your team informed of booking updates and flight events in real time. The Admin app also receives push notifications for flights, quotes and messages.

## Setup

Push notifications are enabled automatically when you sign in. The app will request notification permission on first launch:

* **iOS** — A system prompt asks to allow notifications. Tap **Allow**.
* **Android** — Notifications are enabled by default on most versions. Android 13+ will show a permission prompt.

{% hint style="warning" %}
If you denied notification permission, you can re-enable it in your device's **Settings → AeroQuote Crew → Notifications**.
{% endhint %}

## What You'll Receive

Notifications are sent for key flight events:

* **Flight departure detected** — When the flight tracking provider detects your aircraft has departed
* **Flight arrival detected** — When the flight tracking provider detects your aircraft has arrived
* **Flight data sync** — Silent background notifications that keep flight times and status up to date
* **Check-in sync** — Silent background notifications that update passenger check-in state across devices
* **Roster** — A publish, change or unpublish, a leave decision, a swap request, or a swap or open-shift decision. Staff Rostering is available when enabled for your operator. Contact AeroQuote support to enable it.
* **Messages** — A new direct message, flight thread message, or broadcast. Message Center is available when enabled for your operator. Contact AeroQuote support to enable it.

Silent background sync notifications stay silent. They update flight times, status and check-in state in the background and do not play a sound or show an alert.

### AeroQuote notification sound

Updated Crew and Admin apps play the custom AeroQuote chime for alerts. On Android, those updated apps register new notification channels that use this chime, so you can set sound and vibration per category in system settings. Install the latest Crew app and Admin app to get the chime.

<!-- 📸 PLACEHOLDER: Screenshot of an iOS rich notification with the route map image expanded -->
<!-- Suggested filename: .gitbook/assets/mobile-push-notification-ios.png -->

### Flight Status Notifications

When a flight departs or arrives, all crew assigned to that flight leg receive a push notification containing:

* The flight route (e.g. YBBN → YSSY)
* Aircraft registration
* The detected time from the tracking provider
* A static map image of the route

Tapping the notification opens a **confirmation sheet** where you can accept the detected time or adjust it before confirming. See [Flight Status](flight-status.md) for details.

### Rich Notifications (iOS)

On iOS, notifications include a **route map image** showing the flight path — giving you instant visual context without opening the app.

## Tapping a Notification

Tapping a notification opens the app and navigates directly to the relevant booking, flight, roster or message screen. For flight status notifications, a confirmation sheet appears automatically.

See [My Roster and the Crew app](../staff-rostering/my-roster.md) and [Message Center](../message-center/README.md).

## Troubleshooting

| Issue | Solution |
|-------|----------|
| Not receiving notifications | Check device Settings → AeroQuote Crew → Notifications is enabled |
| Notifications delayed | Ensure the app has background refresh enabled; check Do Not Disturb is off |
| No map image on notification (iOS) | Ensure you're running the latest app version |
