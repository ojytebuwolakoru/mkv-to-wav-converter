# MKV to WAV Converter

Extract WAV audio from an MKV file using Audio Extractor for Chrome. Export a supported Matroska soundtrack as stereo, 16-bit PCM while keeping its source sample rate. Select the full audio or define a time range to prepare a clip for an editor that accepts WAV.

Download: https://chromewebstore.google.com/detail/audio-extractor-from-vide/gihfgfnkcmnlcockcjnackjddblpocjk?utm_source=github

[![Alt text](https://developer.chrome.com/static/docs/webstore/branding/image/HRs9MPufa1J1h5glNhut.png)](https://chromewebstore.google.com/detail/audio-extractor-from-vide/gihfgfnkcmnlcockcjnackjddblpocjk?utm_source=github)

## WAV clips from MKV recordings

An MKV recording can hold useful speech, reference audio, or a recorded performance alongside its picture. Converting that soundtrack to WAV is convenient when you intend to arrange, cut, or mix the audio in another application.

The extension decodes the selected track and writes 16-bit PCM. This creates an uncompressed editing file from the existing soundtrack. The source audio's quality and the selected track determine what you hear in the result.

For a lecture, choose a concise passage that stands on its own. For an interview, include a little time around the answer so the next edit has comfortable boundaries. A short range also helps keep the uncompressed output within the file-size budget.

## Select the correct source recording

Matroska files can contain multiple language tracks and multichannel sound. The converter automatically uses the track marked as default, or the first audio track if none is marked. The exported WAV is stereo. Check the default track before relying on a particular language or commentary channel for your project.

## Extract MKV audio as WAV

1. Install Audio Extractor, then open the workspace from Chrome's toolbar.
2. Select **Choose a video** and open a local MKV file.
3. Choose **WAV**. The quality control displays **Uncompressed**.
4. Optionally select **Extract a time range** and set start and end in seconds.
5. Select **Extract audio** and wait for the completed WAV download.

A video preview depends on Chrome's ability to play the codecs inside the MKV. The extraction engine has its own decoding support. If preview playback is unavailable, the audio can still be eligible for extraction.

## Uncompressed size estimates

These estimates assume stereo, 16-bit output and use decimal megabytes.

| Export length | At 44.1 kHz | At 48 kHz |
|---|---:|---:|
| 30 seconds | About 5.3 MB | About 5.8 MB |
| 2 minutes | About 21.2 MB | About 23 MB |
| 5 minutes | About 52.9 MB | About 57.6 MB |

Long WAV exports can grow quickly. The output limit is **256 MiB**, and the entire input video must be within **128 MiB**. The converter processes one local file at a time. After installing the extension, you can extract audio offline because the engine is bundled and the chosen video stays on your device.

**[Open Audio Extractor in the Chrome Web Store](https://chromewebstore.google.com/detail/audio-extractor-from-vide/gihfgfnkcmnlcockcjnackjddblpocjk?utm_source=github)**