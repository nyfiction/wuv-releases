# Wuv

![The Wuv window](screenshot.png)

Wuv is an audio file editor. Open WAV, AIFF, FLAC, MP3 and AAC files, each in its own tab; select, cut, copy,
paste, fade and normalize; clean up recordings (noise reduction, click and mouth-click removal, breath reduction,
de-essing), apply effects with a live preview, chain them, and save as WAV, AIFF, FLAC, MP3 or AAC. It records too.
It is made for voice (podcasts, audiobooks, voice-over) and for mastering songs and vocals: ready-made chains bring a
recording to the loudness and peak levels distributors ask for.

**[Download the latest version](https://github.com/nyfiction/wuv-releases/releases/latest)** and pick the zip for your system under
"Assets". Each zip holds the installer, a READ ME FIRST and an illustrated Getting Started guide (PDF).
There is also a browser version: https://nyfiction.com/wuv/

Wuv is open source (MIT licence): its code is in https://github.com/nyfiction/NY, with the libraries it shares
with the other NY audio apps.

## macOS

**Requirements**: macOS 12 or later, on a Mac with Apple Silicon (M1 or later). Download
`Wuv-<version>-macOS-AppleSilicon.zip`.

**Installing the first time ("Open Anyway")**: the installer isn't signed with a paid Apple developer certificate,
so macOS stops it the first time:

1. Double-click the installer (.pkg). macOS says it "can't be opened" or that Apple "could not verify" it.
   Click **Done** (not "Move to Trash").
2. Open **System Settings > Privacy & Security** and scroll down to the **Security** section. Next to a
   note about the installer, click **Open Anyway**.
3. Confirm with your password or Touch ID, then click **Open Anyway** again.
4. Follow the installer. It asks for your Mac's password because it installs into the Applications folder.

Wuv is then in your Applications folder. The first time you record, macOS asks whether Wuv may use the
microphone: allow it (System Settings > Privacy & Security > Microphone changes it later). Audio Units are macOS only.

## Windows

**Requirements**: Windows 10 or 11, 64-bit (Intel / AMD, or Arm). Download `Wuv-<version>-Windows.zip`; one
installer covers both kinds of PC.

The installer isn't signed with a paid certificate, so Windows SmartScreen may stop it the first time: click
**More info**, then **Run anyway**. The first time you record, allow microphone access if Windows asks
(Settings > Privacy & security > Microphone changes it later).

## Licence and trademarks

Wuv is free and open source, under the MIT licence: see [LICENSE](LICENSE). The libraries inside keep their own
licences: see [THIRD-PARTY-LICENCES.txt](THIRD-PARTY-LICENCES.txt).

All product and company names (macOS, Windows, Logic Pro, VST and others) are trademarks of their owners. They are named
only to say what the software works with; NY isn't affiliated with those companies or endorsed by them.
