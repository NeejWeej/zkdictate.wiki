# Getting started

Requires an Apple Silicon Mac running macOS 14 or newer.

## Install

1. Open the [source repository](https://github.com/NeejWeej/zkdictate), choose **Code → Download ZIP**, then unzip it into a folder you’ll keep.
2. Double-click **Install.command**. It installs the required tools, builds the app, and opens it. If Apple’s developer tools need installing, finish that prompt and run the installer again.
3. Allow **Microphone** and **Input Monitoring** for **ZK Dictate**. Restart the app if macOS asks.

You’ll find the app in `~/Applications/ZK Dictate.app`. Keep the downloaded folder
in place—the app uses its Python environment.

You can also run `bash install.sh` from the downloaded folder.

## Start dictation

Allow Microphone and Input Monitoring for ZK Dictate, choose an output, and click
**Start Dictation**. Input Monitoring lets the hotkey work while another app is
focused. Microphone access is used only during a recording.

Wait for **Ready**, then hold your dictation key to speak. Starting dictation
loads the model but leaves the microphone off until you hold the key.

If you press the key while the model is loading or transcribing, nothing is
recorded. Release it and press it again after **Ready** appears.

Choose **Copy to clipboard**, **Save a new note**, or **Append to file**.
Hold **Right Command** for at least 1.5 seconds while speaking, then release.

To change the key or learn why a recording might be discarded, see
[Recording and keys](Recording).

The default is 8-bit Whisper Turbo. See [Models](Models) for downloads and offline use.
