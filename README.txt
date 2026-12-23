Gujarati TTS - test build 1.0
=============================

What this is
------------
A Gujarati text to speech app for Android, made to work as a real speech engine, so TalkBack and other
apps can use it, not only the app's own screen.

- Gujarati is spoken on the phone by a small open model (Indic Tiny TTS, Gujarati, CC BY 4.0).
- English is handed to whichever speech engine you choose in the settings.
- After the one time model download it works with no internet.

Which file to install
---------------------
Three builds, same app, pick one:

- GujaratiTTS-1.0-bundled.apk (95.9 MB) - the voice is inside the APK. Install and it works, no
  download at all. Best voice quality of the three, since the model is full precision.
- GujaratiTTS-1.0-bundled-int8.apk (27.5 MB) - same, with a smaller quantised voice. Sounds like the
  same speech (checked by running recognition on it) and is a little faster. Use this one if 95 MB is
  too much to transfer.
- GujaratiTTS-1.0.apk (6.6 MB) - smallest, but it downloads the 91 MB voice on first run.

Install
-------
1. Copy GujaratiTTS-1.0.apk to the phone.
2. Open it. Android will ask to allow installs from this source; allow it, then Install.
3. Open "Gujarati TTS" from the app list.

First run
---------
1. Tap "Settings".
2. Under "Speech model" tap the button. With a bundled build it says "Install voice (included in the
   app, no internet)" and just copies the voice out of the APK. With the small build it says
   "Download voice (91 MB)" and needs internet once. Either way each file is checked against its
   checksum before it is used.
3. Under "English engine", choose the engine that should speak English, usually "Speech Services by
   Google". If it is not installed, English will use the system default.

Using it with TalkBack
----------------------
1. Open Android Settings > Accessibility > Text to speech output.
2. Choose "Gujarati TTS (Indic Tiny)" as the preferred engine.
3. Set the speech rate there if you like; TalkBack's own rate is also respected.

The engine reports Gujarati and English voices. Gujarati text is spoken by the model on the phone;
English is passed to the engine you picked.

Using the app screen
--------------------
- Type or paste Gujarati in the big text box, tap "Speak".
- "Female voice" / "Male voice" changes the voice.
- The speed slider changes the speed; 1.0 is the model's natural speed.
- "Stop" stops immediately.

Checking the speed on your phone
--------------------------------
Settings > "Run speed self test" makes two sentences without playing them and says how long it took,
how many times faster than real time that is, and how many milliseconds until the first sound. That is
the number for this phone; it is worth running once after the download.

What it does not do
-------------------
- It does not speak English with the Gujarati model: the model only knows Gujarati.
- Pitch control is not supported.
- Very long texts are split into sentences, which is what makes speech start quickly.
- If the model is not downloaded yet, the engine still speaks: it hands Gujarati text to the chosen
  engine as well, and says once that the Gujarati voice is missing.

Voice model credit
------------------
Indic Tiny TTS, Gujarati (sulabhkatiyar/indic-tiny-tts-gujarati), CC BY 4.0, run on the phone with
ONNX Runtime.
