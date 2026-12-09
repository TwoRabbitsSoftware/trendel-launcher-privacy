# Trendel Launcher — Privacy Policy

*Effective: 3 December 2026*  
*Applies to: Trendel Launcher, which was called Orbit Launcher until 10 December 2026, version 0.2.162 and later, until this page says otherwise.*

Trendel Launcher ("Trendel") is a home screen for Android phones. It is built to work on your phone and to leave you
alone. This page says what Trendel can see, why, and what leaves your phone.

## Our promise

- **No tracking.** Trendel builds no profile of you and sends us nothing on its own. Your app use stays on your
  phone: if you allow Usage access, Trendel reads it there only to show your recent apps.
- **No ads.** Trendel shows none and contains no advertising code.
- **No analytics.** Trendel contains no analytics code and sends no usage statistics to anyone. What the weather
  service keeps, and the crash report you may choose to send, are described below.
- **No account.** There is nothing to sign up for, so Trendel never asks who you are.
- **No subscription.** This version of Trendel sells nothing inside the app.
- **No crash reporting service.** A crash report reaches the developer only if you decide to send it yourself.

## The one thing that leaves your phone

There is one exception, and it stays off until you allow it: **weather**.

- Trendel itself sends **one kind of request** over the internet: a weather forecast request to Open-Meteo, with
  your approximate position. It does this only after you have allowed approximate location. To show a place name
  with the forecast, Trendel also asks Android's own place-name service (see **Weather** below).
- If you never allow approximate location, Trendel sends nothing over the internet.

## Everything else stays with you

- Your app list, contacts, calendar, what is playing, how you use your apps and all your settings are read and
  kept **on your phone**. Trendel does not send them anywhere.
- When you choose to hand something to another app (a web search, a message, a crash report you decide to send),
  that app handles it under its own policy. Trendel does not send it for you.

## What Trendel asks for, and why

Trendel holds eleven permissions: ten Android permissions and one that a code library adds for Trendel's own use.
Contacts, calendar and location are each asked when you first use the part of Trendel that needs them. Usage access
and notification access are switched on by you in Android's settings. If you say no, that part of Trendel does not
work and the rest of Trendel still does.

| Permission | What Trendel uses it for | Does it leave your phone? |
|---|---|---|
| Internet | The weather forecast from Open-Meteo. | Yes: your approximate position goes to Open-Meteo (see **Weather**). |
| Approximate location | Finding the place for the weather forecast: on the home clock when you turn on "Weather on the clock", and for the weather answer in the app drawer's search. | Yes, as approximate position only (see **Weather**). |
| Contacts (read) | Finding people when you search, the contact slices you put on the wheel, contact photos, and "people in meetings". | No. |
| Calendar (read) | The calendar answers in the app drawer's search: your next event, your agenda and upcoming events (up to 24 events over the next 14 days). "People in meetings" matches the people invited to your upcoming events with your contacts. | No. |
| Usage access (switched on in Android's settings) | The ring of recent apps on the wheel, and recent apps in the drawer's search. | No. |
| Set wallpaper | Setting your phone's home and lock screen wallpaper to Trendel's wallpaper, only if you choose "Trendel may set it". | No. |
| Set an alarm | Opening your clock app's screen for a new alarm or timer from the drawer's search. You confirm there; Trendel sets no alarm itself. | No. |
| Vibrate | Haptic feedback. | No. |
| Expand status bar | Opening Android's notification shade when you swipe down on the home screen. | No. |
| Request uninstall | Passing your request to uninstall an app to Android, which asks you to confirm. | No. |
| Trendel's own receiver permission (`DYNAMIC_RECEIVER_NOT_EXPORTED_PERMISSION`) | Added by the AndroidX library so that messages inside Trendel cannot be sent by other apps. | No. |

Trendel does **not** ask for the Phone permission and never places a call itself. Calling a contact opens your
dialer with the number filled in, and you press call there. A contact's video-call button appears only when
WhatsApp or Google Meet has added a video-call entry to that contact. Tapping it asks Android to open that entry,
and that app starts the call.

### Now Playing and notification access

Trendel's Now Playing card shows what music or video is playing and lets you control it. To see that, Android
requires notification access. Trendel uses it **only** to ask Android which media is playing. It does not read,
keep or send the content of your notifications.

Notification access needs two separate steps from you. First you turn on **Now Playing access** in Trendel's
settings. Then you allow notification access for Trendel in Android's own settings. Until you do both, Trendel has no
notification access at all. What is playing stays on your phone.

## Weather

The weather on the home clock and in the drawer's search comes from **Open-Meteo** (open-meteo.com).

- **What is sent:** your approximate position, rounded to two decimal places of latitude and longitude, in a
  forecast request over an encrypted (HTTPS) connection. Like any internet request, it also reaches Open-Meteo from
  your phone's internet address (its IP address). Trendel sends no name, account or device identifier with it.
- **When:** only after you have allowed approximate location. Trendel asks for it when you turn on **Weather on the
  clock**, or when you tap the offer to show weather in the drawer's search. With weather on the clock, Trendel
  asks for a new forecast every 30 minutes while the home screen is in use; a forecast less than 30 minutes old is
  reused rather than asked for again. The weather answer in the drawer's search has its own switch, **Network
  sources** in App Drawer · Functional; weather on the clock has its own switch.
- **Place name:** to show the name of your town, Trendel asks Android's built-in place-name service (the Geocoder)
  for the same rounded position. On many phones that service is run by Google or by your phone's maker and may use
  the internet. Trendel does not choose that service.
- **What Trendel keeps:** the forecast and the place name are held in your phone's memory while Trendel runs and are
  not saved to storage.
- **What Open-Meteo keeps:** Open-Meteo is a separate company. It decides for itself what it does with the
  requests it receives (its terms call it "an independent data controller"). For its free service, its terms say it keeps web server
  logs for troubleshooting that "may contain sensitive information such as geographical coordinates", deletes them
  after 90 days, and does not share them with any third party. Read its terms at https://open-meteo.com/en/terms.
- **The place-name service** is part of your phone, not of Trendel; what it keeps is up to whoever runs it on your
  phone.

## What stays on your phone

- **Your settings and layout**, and the sounds you import, are kept in Trendel's private storage on your phone. Trendel
  turns off Android's cloud backup and device-to-device transfer for its data, so Android does not copy it to your
  Google account or to a new phone.
- **Crash records:** if Trendel stops unexpectedly, it keeps a short technical record on your phone: when it happened,
  the reason Android gives, and the program trace. It keeps at most five, for up to 30 days. Trendel does not put
  your contacts, calendar or messages in them.
- **Exported layouts:** if you export your wheel layout, the file goes where you choose to save it.

## When you hand something to another app

These happen only when you tap them, and the other app handles the data under its own policy:
- **Web search** passes your search words to your phone's search app or browser.
- **Contact actions** (call, message, email, WhatsApp, Viber, video) open that app with the contact's number,
  address or entry.
- **Links** you put on the wheel open in your browser.
- **Rate Trendel** opens the Play Store.
- **Crash report:** under **Guide & About**, when Trendel has a crash record, you can **Share crash report** with an
  app you pick, or **Send to developer**, which opens an email draft in your own email app. The report holds Trendel's
  version, your Android version, your phone model and the crash records described above. Nothing is sent until you
  send it yourself.

## Deleting your data

Uninstalling Trendel, or clearing its storage in Android's settings, deletes everything Trendel keeps on your phone.
The app keeps nothing about you anywhere else.

If you send the developer a crash report by email, the developer keeps it for 90 days and deletes it sooner if
you ask at the address below.

## Children

Trendel is a general app and is not designed for children.

## Purchases

This version of Trendel sells nothing inside the app, and it has no subscription.

## Changes to this policy

If this policy changes, the new version is published at this same address with a new effective date, and the
change is mentioned in the release notes.

## Contact

Questions about privacy: **TwoRabbitsSoftware@outlook.com**
