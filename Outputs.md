# Clipboard, notes, and files

## Where text goes


| Output | Result |
| --- | --- |
| Copy to clipboard | Replaces the clipboard with the transcript. Paste it yourself wherever you want it. |
| Save a new note | Creates a new `.md` file in the chosen notes folder, with a timestamp and unique suffix. Existing notes are not overwritten. |
| Append to file | Adds the transcript and two newlines to the selected file. Creates the file if needed; preserves existing contents. |

Notes default to `~/Documents/ZK Dictate`. **Choose Notes Folder…** accepts any
folder, including an Obsidian vault. It changes where future notes go; it does not
move existing notes. Append mode requires choosing an output file before starting.
When choosing an existing output file, macOS may ask about replacing it. ZK
Dictate uses the selected path to append text; it does not erase that file.

You cannot change the output, sound cues, or destination while recording,
transcribing, or waiting to retry a failed transcription. Retry sends text to
the destination chosen for that recording.

To use **Record Key…**, stop dictation first. If audio is waiting for retry,
stopping discards it.

The latest transcript stays visible in the app:

- **Copy Transcript** copies it again.
- **Save Transcript as Note** creates another note in the current notes folder,
  regardless of the selected automatic output mode. Repeating this creates separate notes.
- **Clear** clears the displayed transcript, not your clipboard or saved files.

Copy, Save, and Clear do nothing while recording or transcribing. If saving fails,
the text stays visible so you can copy it or try saving again.

If a new recording produces no text, the previous transcript remains on screen.
The transcript display has no history and is empty after relaunch. Optional
clipboard backups can temporarily retain earlier copied transcripts. Files you saved and text you copied are separate from this display.

---

Source: [feature guide](https://github.com/NeejWeej/zkdictate/blob/main/docs/features.md).
