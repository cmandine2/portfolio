---
published: true
updated: 2026-12-03
summary:
  - Your journal stays on your iPhone. I run no server, ask for no account, and have no access to your journal.
  - No advertising, no ad tracking.
  - Usage statistics and crash reports (Firebase, by Google) are optional, off by default, and contain no health data and nothing from your journal.
  - Data from the Health app is only read, never modified.
  - Backup to your iCloud is optional and off until you choose it.
  - Analysis and AI run on your device.
---

## Who is responsible

Acalme (iPhone, Apple Watch and widgets) is published by Amandine Cousin, who lives with restless legs syndrome (RLS) and built the app for her own nights. Contact: [contact@amandinecousin.com](mailto:contact@amandinecousin.com).

Since I have no access to your journal or your health data (see below), I do not "collect" them in the regulatory sense: they are processed on your device, under your control. The only collection concerns usage statistics and crash reports, if you accept them.

## The data the app uses

What you enter in the app (your journal):

- bedtimes, wake-up times, awakenings, naps and times you got up;
- episodes (time, intensity, limbs affected);
- factors from your day (habits) and free-form notes;
- treatments and doses you report;
- results of the RLS severity test;
- your first and last name, if you provide them, only for the header of the sleep diary PDF.

What the app reads from Apple's Health app, with your permission, read-only:

- your sleep and your steps (to analyse your nights and spot the times you got up at night);
- optionally, your period dates and your workouts (to set them against your episodes).

The app never writes to Health. You can withdraw permission at any time in Settings › Health › Data Access & Devices.

What the app computes: the analyses of your journal, and the moon phase (calculated from the date, without location).

The app does not access your iPhone's location, your advertising identifier, your contacts or your camera.

## Where your data is stored

**On your iPhone.** The journal is saved in the app. A shared space on the same device lets the widgets display your information.

**Between your iPhone and your Apple Watch.** The markers you tap on the watch (bedtime, episodes) are sent to your iPhone over the connection built into iOS and watchOS.

**In your iCloud, only if you choose so.** On first launch, the app asks whether you want to back up your journal to your iCloud; the default answer is "This iPhone only". If you accept, the journal is copied to your private iCloud database (CloudKit), so you can get it back if you change or lose your phone. This database is tied to your Apple Account: I have no access to it. Your data there is protected by Apple in transit and on its servers. You can change your mind in Settings › Setup › "Back up to my iCloud"; the change applies at the next launch.

**The iPhone's iCloud Backup.** If you have turned on iCloud Backup for your iPhone in the iOS settings, iOS may include the app's data in that backup. It is managed by Apple, independently of the app.

## Artificial intelligence

The written summaries and answers in the Analysis tab rely, when your iPhone supports it, on the language model built into iOS (Apple Intelligence). Apple Intelligence is available on iPhone 15 Pro, iPhone 15 Pro Max, and on iPhone 16 and later models. It runs on your device: your journal is not sent to any server to produce these texts. On a device that does not offer it, the app uses rule-based texts, also generated on the device.

## Usage statistics and crash reports (optional)

To learn how the app is used and where it crashes, Acalme can use Firebase, a Google service (Google Analytics and Crashlytics). **Nothing is sent without your consent**: the question is asked on first launch, the default answer is no, and the app works exactly the same if you decline.

If you accept, this is what gets sent:

- the screens you open (Today, calendar, Analysis, Settings);
- a few actions, without their content: onboarding completed, choice of tracking with or without a watch, sleep diary exported, question asked in the Analysis tab, severity test completed;
- your equipment, as one of three values: paired Apple Watch, another watch or band, or no watch. It is inferred from whether an Apple Watch is paired and from the tracking mode you chose, never read from Health;
- technical information gathered by Firebase: device model, iOS and app versions, language, dates and durations of use, approximate location derived from the IP address;
- after a crash, a technical report: where in the code it happened and the state of the device at that moment;
- random identifiers specific to this installation, which are neither your advertising identifier nor your device identifier.

**Never sent:** your health data, your episodes, your sleep, your treatments, your test scores and answers, your notes, your name, the text of your questions.

This data is used only to fix and improve the app, on the basis of your consent. Google processes it on my behalf, possibly outside the European Union, including in the United States, with the safeguards required by the GDPR ([Privacy and Security in Firebase](https://firebase.google.com/support/privacy)).

Crash reports are kept for 90 days before their removal begins. Detailed usage data is kept for 14 months at most; aggregate statistics, which identify no one, may be kept longer.

You can change your mind at any time in Settings › "Améliorer Acalme" › "Partager mon usage de l'app" (share my app usage). Withdrawing stops collection, deletes reports not yet sent and resets the measurement identifier. "Delete all my data" also withdraws your consent.

## Sharing with third parties

I do not sell or rent any data. The only third-party measurement tool in the app is Firebase, and only with your consent (see above). The app contains no advertising and no tracking across other apps or websites.

- Exports (for example the sleep diary PDF) are created at your request; they go wherever you choose to send them, for example to your doctor.
- Some screens offer links to public medical sources (ameli, PubMed, etc.). They open in your browser, and those sites have their own rules.
- Apple handles whatever falls under its own services (App Store, TestFlight, iCloud, Health) according to its own privacy policy.

## Retention and deletion

Your data is kept for as long as you keep it in the app. You can delete entries one by one, or erase everything at once, at any time: Settings › "My data" › "Delete all my data". This is permanent. If the iCloud backup is on, the app also asks for the iCloud copy to be erased. The details of what is erased, and what is not (for example data in the Health app), are on the [support page](/en/projects/acalme/support/).

Uninstalling the app deletes the local data from the device. How long statistics and crash reports are kept is stated above. If you uninstall the app without using this button, the copy in your iCloud stays until you delete it: iOS Settings › your name › iCloud › Manage Storage › Acalme.

## Your rights

Under the GDPR, you have the right to access, rectify, erase, port, restrict and object to the processing of your data. Since your journal is on your device (and in your iCloud if you chose so), you exercise these rights directly by viewing, editing or deleting it. For statistics and crash reports, you can withdraw your consent at any time in Settings; they carry neither your name nor your email address, and I generally cannot pick yours out from the others. You can erase everything at any time in the app, without asking me (see "Retention and deletion"). For any question, write to me at [contact@amandinecousin.com](mailto:contact@amandinecousin.com). You can also lodge a complaint with the CNIL, the French data protection authority ([cnil.fr](https://www.cnil.fr)).

## Not a medical device

Acalme helps you observe and document your nights. It makes no diagnosis, recommends no treatment and does not replace the advice of a healthcare professional. Talk to your doctor before any medical decision.

## Changes

If this policy changes, the date above will be updated, and the app will let you know if the change affects how your data is used.

This is a translation; the French version is the reference.
