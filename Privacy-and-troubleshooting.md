# Privacy and troubleshooting

## Errors, retry, and privacy


If you released the dictation key and transcription fails, the app keeps that
recording in memory. **Retry Transcription** reloads the same model and tries the
same audio again. Stop, quit, sleep, or leaving your macOS user session discards
that audio. A successful transcription clears it too.

If the transcription service fails while you are still recording, that unfinished
recording is discarded. If no audio is waiting to be transcribed, **Retry** just
restarts the service.

The app does not save audio files or log audio or transcript content. Recordings
stay in memory while recording or waiting for retry. Text goes to the display
and your chosen clipboard or file output.

The app saves your preferences in
`~/Library/Application Support/ZK Dictate/settings.json` and keeps downloaded
models on disk for reuse. A small local diagnostic file contains permission
status, the app path, process ID, and check time. It contains no recordings or
transcripts.

Microphone and Input Monitoring approvals apply to the app. Rebuilding a locally
signed app can require reapproval even at the same path. If Input Monitoring looks
enabled but the hotkey fails after an update, remove the old entry, add
`~/Applications/ZK Dictate.app` again, and restart the app.

The installed app currently uses the downloaded source folder's Python environment.
Keep that folder in place. A portable, standalone app download is not yet provided.

---

Source: [feature guide](https://github.com/NeejWeej/zkdictate/blob/main/docs/features.md).
