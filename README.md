# Wuv

![The Wuv window](screenshot.png)

Wuv is an audio file editor. Open WAV, AIFF, FLAC, MP3 and AAC files, each in its own tab; select, cut, copy,
paste, fade and normalize; clean up recordings (noise reduction, click and mouth-click removal, de-essing), apply
effects and Audio Units with a live preview, chain them, and save as WAV, AIFF, FLAC, MP3 or AAC. It records too,
and finds the input you are using by itself. It is made for voice (podcasts, audiobooks, voice-over) and for
mastering songs and vocals: ready-made chains bring a recording to the loudness and peak levels distributors ask for.

**[Download the latest version](https://github.com/nyfiction/wuv-releases/releases/latest)** and pick the zip for your system under
"Assets". Each zip holds the installer, a READ ME FIRST and an illustrated Getting Started guide (PDF).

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
microphone: allow it (System Settings > Privacy & Security > Microphone changes it later).

## Windows

<!-- BEGIN windows -->
**Requirements**: Windows 11, or Windows 10 version 1809 or later, on a 64-bit PC: Intel / AMD (x64) or Arm
(Snapdragon and other Windows-on-Arm PCs) - one installer for both. Download `Wuv-<version>-Windows.zip`; it holds
the installer, a README.TXT and an illustrated User Guide (PDF).

**Installing the first time ("More info > Run anyway")**: the installer isn't signed with a paid code-signing
certificate, so Windows SmartScreen stops it the first time:

1. Unzip the download (right-click > **Extract All...**) and double-click `Wuv <version> Setup.exe`.
2. Windows says **"Windows protected your PC"**. Click **More info**, then **Run anyway**.
3. Choose **Install for me only (recommended)** (no administrator password) or **Install for all users**.
4. Follow the installer, then start Wuv from the Start menu.

On Windows, Wuv hosts VST3 plug-ins (instead of Audio Units) and records from the input you choose in File > Audio
Settings - "Windows default" follows Windows' Sound settings (there is no Auto Detect). If recording stays silent,
turn on Settings > Privacy & security > Microphone > *Let desktop apps access your microphone*.
<!-- END windows -->
