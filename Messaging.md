# Messaging

## SMS

We have done a quick port of the messaging-app from Ubuntu-Touch, source: [messaging-app](https://github.com/gemian/messaging-app).

The backend is hybris/ofono that hopefully Planet folk will have wired up to the relevant halium/android drivers.

***

As an alternative Varti suggested also looking at wammu which has an installable package in d9.

## Other messaging clients

[Telegram](TelegramFromContainer) - Some folk on Android use this as their primary SMS sending application, so it sends an SMS if the user isn't on Telegram, it has a QT based desktop app available (in debian backports), keyboard navigation is actually quite bad so that needs work too. https://github.com/telegramdesktop/tdesktop

Matrix - seems to be the new IRC, also has planetgemini:matrix.org as a chatroom so we'll need a native client for that at some point.

Signal/TextSecure - There is an electrum based desktop application available from Whisper Systems and an UBPorts branch of an application has just been adopted by a new maintainer: https://github.com/nanu-c/textsecure-qml.git