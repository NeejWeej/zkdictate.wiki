# Models and offline use

## Models and offline use

The **Model** menu offers:

| Model | Weight download | Behavior |
| --- | --- | --- |
| Whisper Turbo | About 1.61 GB | Standard model with 16-bit floating-point weights. |
| Whisper Turbo (8-bit, Default) | About 864 MB | Quantized version of the same model, with smaller weights. Speed and accuracy may differ. |

The default is **Whisper Turbo (8-bit, Default)**. The app remembers the model you
choose. To switch models, click **Stop Dictation**, choose a model, and start again.

If a failed transcription is waiting for retry, stopping discards that recording.
Retry it before switching models if you want to keep it.

Each model downloads from Hugging Face the first time you use it. The app uses
specific, tested model versions and keeps the downloaded files on your Mac.
Afterward, it loads them without an internet connection. Deleting those files
means downloading the model again.

Models run on your Mac using MLX. Audio is never sent to a transcription service.
Setup and the first download of each model require internet.

If a model takes more than 10 minutes to download or load, the app stops trying
and offers **Retry**. If transcription takes more than 2 minutes, it stops and
offers **Retry Transcription** for the same recording.

---

Source: [feature guide](https://github.com/NeejWeej/zkdictate/blob/main/docs/features.md).
