# Clipboard backups

## Clipboard backups


Select the **Clipboard** tab and enable **Keep clipboard backups**
if you want to undo clipboard changes. This is **off by default**. With it disabled,
copying a transcript replaces the clipboard normally and no backup is saved.

Use **Dictation** and **Clipboard** to switch tabs, or turn on **Side by side**
to keep both visible in one window. The layout is remembered across launches.
Each pane scrolls independently when the window is too short for its contents.

When enabled, the app captures the clipboard immediately before copying a
transcript, including when you click **Copy Transcript**. It keeps two choices:

| Button | Restores |
| --- | --- |
| Restore before last copy | What was on the clipboard just before our latest transcript copy. This may be the previous transcript. |
| Restore before dictation | The most recent clipboard content copied outside ZK Dictate. |

For example: copy A elsewhere, dictate twice, copy B elsewhere, then dictate.
Both buttons now restore B. Dictate once more and **before last copy** restores the
previous transcript, while **before dictation** still restores B.

The app recognizes its own copies and restores by tracking clipboard ownership
and contents. It does not decide whether something is a transcript by reading its
words. Copying identical words in another app counts as an external copy.

**Show previews** reveals a short text excerpt, an image thumbnail, or a label for
files and other content. Previews are hidden initially and when the clipboard pane
is hidden. **Hide previews when leaving the app** is on by default; turn it off
to keep previews visible when you switch to another app. This preference is saved.
Expiry, clearing backups, sleep, lock, and quitting still clear previews.
Both previews can show the same content.

### Restore without losing a newer copy

Restore is available only while the clipboard still contains our latest copy or
restore. Copying something elsewhere disables both restore buttons. A new
transcription copy can then back up that newer clipboard content.

Restoring one choice keeps the other, so you can switch between them until they
expire or something else changes the clipboard. Repeatedly copying the same
transcript while it is still on the clipboard does not replace the backups or
restart their timers.

Clipboard checks are best-effort: macOS has no atomic clipboard compare-and-replace
operation. The app checks for changes before writing and refuses stale restores,
but another app can still race with the final system write.

### Expiry and privacy

Choose **1, 5, or 15 minutes**; the default is 5. Each backup expires independently
from its capture time. More dictations and restores do not extend the original
backup's lifetime. Shortening the timeout applies to existing backups immediately.

Expiry removes the backup data and its preview. **Clear backups**, disabling the
feature, quitting, screen sleep, locking the Mac, or leaving your macOS user session
also clear the backups. **Stop Dictation** cancels an unfinished clipboard copy but
keeps existing backups until their normal expiry.

The app holds backups only in memory; it does not write them to files or logs.
Clearing them does not erase the system clipboard, your saved files, or a separate
clipboard manager's history.

Content marked private, temporary, or excluded from clipboard history is not backed
up or overwritten while backups are enabled. These markers are supplied by other
apps; unmarked sensitive text is handled like ordinary text.

### Images, files, and unusual formats

The backup preserves all readable clipboard formats and multiple clipboard items,
not just plain text or the preview. Ordinary images and rich text are supported.
Copied files are references: restoring them does not recreate a file that was
moved or deleted. An empty clipboard can also be restored.

Each backup is limited to **16 MB** of clipboard data. File promises, unavailable
formats, or a read taking more than 3 seconds are refused. The transcript remains
visible and the clipboard is left alone when a backup cannot be captured safely.
You can disable backups and click **Copy Transcript** if you prefer to replace the
clipboard without saving it. Unexpected system write failures are reported; the
app attempts to recover the previous clipboard while it still owns it.

---

Source: [feature guide](https://github.com/NeejWeej/zkdictate/blob/main/docs/features.md).
