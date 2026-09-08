# Recording and keys

## Choose your dictation key

The default key is **Right Command**. To change it:

1. Stop dictation, then click **Record Key…**.
2. Press one key: Command, Option, Control, Shift, or F1–F20. Left and right
   modifier keys are separate choices.
3. The app saves the key and shows its name. Start dictation again when ready.

Press **Escape**, click **Cancel**, or switch to another app to cancel without
changing your key.

Letters, numbers, Space, punctuation, arrow/navigation keys, Caps Lock, and
Fn/Globe by itself cannot be used. If you press one, the app keeps waiting for a
supported key. It saves the first valid key immediately, so press only the key
you want. Shortcuts with multiple keys are not supported.

The function-key row may control brightness or volume instead of sending an
F-key. Depending on your keyboard settings, you may need to hold Fn to use an
F-key; only the F-key is saved as your choice.

Your dictation key still works normally in other apps. ZK Dictate does not block
system shortcuts or change your keyboard settings.

You can choose a key before granting Input Monitoring. Using it to dictate while
other apps are focused still needs that permission. Choosing a key never starts
recording.

## When a recording is kept or discarded

- **Hold to record; release to transcribe.** There is no toggle-to-record mode.
- **Hold for at least 1.5 seconds.** This measures how long the key is held, not
  how long you spoke. Shorter recordings are discarded without transcription.
- **Release other modifiers before starting.** A dictation key pressed while another
  Command, Option, Control, or Shift key is held does not start recording.
- **Pressing another key means the recording will be discarded.** For example,
  holding Right Command and pressing C will discard the recording. The microphone
  stays on until you release the dictation key; then the audio is thrown away.
  Pressing or releasing another Command, Option, Control, or Shift key also marks
  the recording for discard.
- **Letting go of a letter key is different from pressing it.** If you were already
  holding A before recording started, releasing A does not discard the recording.
  Pressing A after recording starts does. The same applies to other keys that
  are not modifiers.
- **Only one recording or transcription runs at a time.** You cannot start the
  next recording while the previous one is transcribing.
- **Ten minutes is the recording limit.** At that limit, the app stops recording
  and discards the audio. It does not save a partial transcript.
- **Close folder and file pickers before dictating.** The dictation key is ignored
  while one of those dialogs is open.
- **If macOS interrupts keyboard monitoring, the recording is cancelled.** The app
  tries to resume monitoring, but the interrupted recording is discarded.

While recording, the status says **Recording** and the menu-bar label becomes
**● ZK**.

With **Sound cues** enabled, a sound plays when recording starts and when you
release the dictation key. The release sound also plays for discarded recordings;
it does not mean text was saved. Stopping, quitting, or other interruptions may
end a recording without a sound.

If no speech is recognized, the app shows **No speech detected**. Models can make
mistakes, including producing text from silence. Review transcripts, especially
names and unusual terms.

## Pause, stop, sleep, and quit

| Action | What happens |
| --- | --- |
| Pause | Disables new recordings while keeping the model loaded. Resume makes dictation available again. Available when ready and not recording/transcribing. |
| Stop Dictation | Turns off recording, unloads the model, and discards audio waiting for retry. The latest displayed transcript remains. |
| Close the window / Quit | Quits the app and stops recording and its worker. The menu-bar item does not keep it running. |
| Mac sleeps / you switch out of your macOS user session | Stops dictation and discards audio waiting for retry. Start dictation again when you return. Switching between ordinary apps does not stop dictation. |
| Minimize the window | Keeps the session running. The ZK menu can show the window, stop dictation, or quit. |

Only one app instance runs at a time.

---

Source: [feature guide](https://github.com/NeejWeej/zkdictate/blob/main/docs/features.md).
