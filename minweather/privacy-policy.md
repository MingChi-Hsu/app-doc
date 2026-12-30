---
title: MinWeather Privacy Policy
---

# MinWeather Privacy Policy

**Effective date:** 31 December 2026

This privacy policy explains how the MinWeather Android app ("the app"), developed by Mindy Hsu ("I", "me"), handles your information. MinWeather is a weather app that shows current conditions and a 5-day forecast for your current location or for a city you search for.

## Summary

- MinWeather does not require an account and does not ask for your name, email address or any other personal details.
- If you allow location access, your approximate device location is used only to fetch weather for where you are.
- Weather, the places you recently viewed and the place you choose for the widget are saved on your device, so the app can show them straight away and without a connection. They are not sent to me.
- If the app crashes or hits an unexpected error, a crash report is sent to Firebase Crashlytics so I can fix the problem. Crash reports do not include your location or what you search for.
- I do not run my own servers, and I do not sell or share your data for advertising.
- The app contains no ads and does not track how you use it.

## Information the app uses

### Location

If you grant location permission, the app requests your device's approximate location through Google Play services (the Fused Location Provider). The app does not ask for precise location.

Your latitude and longitude are sent to OpenWeatherMap only to retrieve the weather for that location. The weather is then saved on your device, as described under "Data storage and retention" below. The app does not send your location to me, and does not track your location in the background.

Location access is optional. The app only accesses your location with your consent, which you give by granting location permission, and you can withdraw it at any time in your device settings. If you deny it, you can still search for a city by name.

### City searches

When you search for a city, the text you type is sent to OpenWeatherMap's geocoding service to find matching places. The text you type is not saved.

When you open the weather for a place, that place (its name and coordinates) is saved on your device as a recently viewed place, so you can open it again quickly.

### Home screen widget

If you add the widget, you choose the place it shows. That place (its name and coordinates) is saved on your device, and is also added to your recently viewed places.

To keep the widget up to date, the app sends the coordinates of that place to OpenWeatherMap, including in the background when you are not using the app. This uses only the place you chose, never your device's location. Background updates stop when you remove the last widget.

### Crash reports

Release versions of the app use Firebase Crashlytics, a Google service, to report crashes and some unexpected errors, such as the weather service sending data the app cannot read. A crash report includes:

- the part of the app's code that failed (the stack trace)
- the state of the app at the time, and short messages about what the app was doing, such as "loading weather for the current location"
- information about the device, such as its model, operating system version and the app version
- a random identifier created for this installation of the app, used to count how many users a problem affects. It does not identify you by name, and a new one is created if you reinstall the app

Crash reports never include your location, the places you search for or view, or the weather results. Losing your internet connection is not reported.

Crash reports are sent automatically, and the app has no setting to turn them off.

### Technical information

Like any app that connects to the internet, network requests to OpenWeatherMap and Firebase include standard technical information such as your IP address. I do not collect or have access to this information.

## Third-party services

The app relies on the following services, which process data under their own privacy policies:

- **OpenWeatherMap** (weather data, city search and weather icons): <https://openweather.co.uk/privacy-policy>
- **Google Play services** (device location): <https://policies.google.com/privacy>
- **Firebase Crashlytics** by Google (crash reports): <https://firebase.google.com/support/privacy>

## Data storage and retention

The app saves the following on your device:

- **Weather** for the places you view, so it can be shown straight away and when you are offline. Weather saved more than 7 days ago is deleted the next time the app updates the weather.
- **Up to 5 recently viewed places** (name and coordinates). When you view a new place, the oldest one is removed.
- **The place you choose for the widget** (name and coordinates). It is deleted when you remove the last widget.

This data stays on your device and is not sent to me. If Android backup is turned on, Android may include it in the backup to your Google account, as it does for other apps. You can delete it at any time in Settings > Apps > MinWeather > Storage > Clear storage, or by uninstalling the app.

Crash reports are kept by Firebase Crashlytics for 90 days and then deleted.

## Security

All requests to OpenWeatherMap and Firebase are made over encrypted HTTPS connections.

## Your choices and rights

You can turn location access on or off at any time in your device settings (Settings > Apps > MinWeather > Permissions). You can delete the data saved on your device by clearing the app's storage or uninstalling the app.

Depending on where you live, you may have rights under applicable data protection laws, including the right to access, correct or delete personal data and to object to its processing. The only data that reaches me is crash reports, which are not linked to your name, email address, location or searches, so I usually cannot tell which reports are yours. You are still welcome to contact me with any request. You also have the right to complain to your local data protection authority.

## Changes to this policy

If this policy changes, I will update it on this page and change the effective date above.

## Contact

If you have any questions about this policy, please contact:

Mindy Hsu  
Email: mindy.software@gmail.com
