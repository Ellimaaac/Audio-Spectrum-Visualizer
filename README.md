<h1 align="center">Audio Spectrum Visualizer – Music Player</h1>
<div align="center">
  <img src="img/screens.png" width="800" >
  <h4 align="center">
  </h4>
</div>

---

<h4 align="center">
  <a href="#features">Features</a>
  <span> | </span>
  <a href="#interface-overview">Interface</a>
  <span> | </span>
  <a href="#settings">Settings</a>
  <span> | </span>
  <a href="#audio-files-supported">Files Supported</a>
  <span> | </span>
  <a href="#spectrum">FX</a>
  <span> | </span>
  <a href="#spectrum">Equalizer</a>
  <span> | </span>
  <a href="#keyboard-shortcuts">Shortcuts</a>
  <span> | </span>
  <a href="#os-build">OS-Build</a>
  <span> | </span>
  <a href="#demo">Demo</a>
  <span> | </span>
  <a href="#references">References</a>
  <span> | </span>
</h4>

---


A desktop **music player with a real-time audio spectrum visualizer**.
The project focuses on combining audio playback with a clean interface and live visual feedback based on the currently playing sound.

The spectrum reacts live to the currently playing audio.

## Features

- Native stereo playback for stereo files, with mono file support.
- Real-time frequency spectrum and overview waveform.
- Expandable music library with list and cover-art grid views.
- Full track names with multiline labels in grid view.
- Recursive search across the music library.
- Theme-colored highlighting of the current track, including Rainbow mode.
- Direct right-click access to technical audio information without changing the playing track.
- Play, pause, stop, seek, previous/next track, shuffle and repeat modes.
- Volume, playback speed and fade-in/out controls.
- 10-band equalizer, 15 audio effects and 8 built-in FX presets.
- Background preloading of eligible upcoming tracks.
- Persistent settings, last-track restoration and playback position memory.
- English and French interface, color themes and fullscreen mode.

## Interface Overview

- **Left panel**: music library, folder navigation, search and grid/list toggle.
- **Top area**: color themes, equalizer, FX, settings and application information.
- **Center panel**: track title, optional waveform and real-time spectrum analyzer.
- **Bottom bar**: playback controls, seeking, shuffle, repeat, volume and speed.

## Music Library

Choose a music folder or load an individual audio file. Drag the divider between the library and the visualizer to resize the sidebar. The width can be remembered between sessions.

Switch between list and grid views using the button beside the search field. Grid view displays embedded cover art when available, with fallback icons for folders and tracks. The current track is highlighted using the active theme color, making it easier to locate during playback.

### Audio Information

Right-click a track in either view to open its information window directly. Playback does not need to be stopped or switched to that track.

Available fields depend on the file and decoder:

- File name, path, size and duration.
- Format, codec, sample rate, channel count and channel layout.
- Bit depth and bitrate when reported.
- Embedded title, artist, album, date, track number and genre when available.
- Playback sample rate and channels for the currently loaded track.

## Settings

The **Settings** panel allows you to customize the player’s behavior, appearance, audio engine, and spectrum visualization.  
User preferences are saved and restored on the next application launch.

### General

| Option    | Description |
|----------|-------------|
| Language | Select the application language from the available options. |
| Theme    | Choose a color theme for the interface. **Rainbow speed** controls the animation speed when using a dynamic/rainbow theme. |

### Startup

Configure how the application behaves on launch:

- **Autoplay on start**: Automatically start playback when the app opens.
- **Resume last track**: Reload the last played track.
- **Remember playback position**: Continue playback from the exact position where it was stopped.

### Interface

| Option | Description |
|------|-------------|
| UI scale | Adjust the global interface scaling. |
| Library opened on start | Automatically open the music library panel on startup. |
| Remember sidebar width | Restore the sidebar width between sessions. |

### Music Folder

- Select the default folder used to scan and load local music files.
- The music library updates based on the selected directory.

### Audio

| Option | Description |
|------|-------------|
| Default volume | Initial volume level on startup. |
| Fade in/out (ms) | Smooth audio transitions when starting or stopping playback. |
| Audio output | Select the audio output device. |
| Buffer size | Adjust audio buffering for stability versus responsiveness. |
| Latency | Choose the desired latency mode. |
| Sample rate | Use the audio file’s sample rate or force a specific value. |

### Spectrum

| Option | Description |
|------|-------------|
| Mode | Choose between linear or logarithmic frequency scaling. |
| Sensitivity | Adjust how strongly the spectrum reacts to audio. |
| Responsiveness | Control how quickly the spectrum updates. |
| Gamma | Modify brightness and contrast of the visualization. |
| Percentile | Normalize spectrum peaks for better visual balance. |
| Show waveform | Display the waveform alongside the spectrum analyzer. |

### Reset

- **Reset** restores all settings to their default values.
- Changes can be confirmed with **OK** or discarded with **Cancel**.

## Audio Files Supported
- WAV 
- FLAC
- OGG / Vorbis
- AIFF / AIF
- MP3
- M4A
- AAC (short loading bc of Windows)
- OPUS (short loading bc of Windows)
- WMA

Mono and stereo files are supported. Sample rates are handled automatically or can be overridden in settings. Format compatibility depends on SoundFile/libsndfile and FFmpeg availability; some compressed formats may take longer to decode.

## FX

Use the FX button to cycle effects, or open its dropdown to select an effect directly. **FX settings** provides a mix/intensity control for compatible effects.

| Effect | Description |
|---|---|
| Off | Bypass audio effects |
| Reverb | Reverberation |
| Echo | Delayed repetitions |
| Vibrato | Pitch modulation |
| Chorus | Layered modulated sound |
| Flanger | Short modulated delay |
| Tremolo | Amplitude modulation |
| Overdrive | Nonlinear saturation |
| Bitcrusher | Reduced bit depth and sampling resolution |
| Bass Boost | Enhanced low frequencies |
| Low-pass | Attenuated high frequencies |
| High-pass | Attenuated low frequencies |
| Compressor | Reduced dynamic range |
| Stereo Widener | Expanded stereo image |
| Auto Pan | Automatic left/right movement |
| Tape Saturation | Soft analog-style saturation |

### FX Presets

Available from **FX → Presets**:

| Preset | Effect |
|---|---|
| Warm Bass | Bass Boost |
| Soft Treble | Low-pass |
| Clean Voice | High-pass |
| Wide Stereo | Stereo Widener |
| Night Listening | Compressor |
| Vintage Tape | Tape Saturation |
| Dream Echo | Echo |
| Spacious Reverb | Reverb |

Presets select one effect and its mix setting. Effects are not stacked simultaneously.

## Equalizer

A built-in 10-band graphic equalizer with frequency bands from 31 Hz to 16 kHz, stereo processing, preamp and peak-limiter protection.

## Performance

- Vectorized NumPy audio interpolation and cached spectrum calculations.
- Decoded audio cache limited to three tracks and 192 MiB.
- Bounded cover-art cache and background cover extraction.
- Batched grid creation and debounced library search.
- Background metadata retrieval and periodic playback-position saving.
- Next-track preloading for files with an estimated decoded size of up to 64 MiB. Preloading is skipped in shuffle and repeat-one modes, and when the decoded size cannot be determined. This reduces loading delays but does not guarantee gapless playback.

## Keyboard Shortcuts

| Key | Function |
|---|---|
| Space | Play / pause (outside text inputs) |
| F | Toggle fullscreen |
| Esc | Exit fullscreen |
| Tab | Open / close the music library |

## OS-Build

| OS | Download |
|---|---|
| Github Release | [Here](https://github.com/Ellimaaac/Audio-Spectrum-Visualizer/releases) |
| Windows 10 or above | [Windows Build](https://github.com/Ellimaaac/Audio-Spectrum-Visualizer/releases/download/Win10%2B/Audio.Spectrum.Windows.10+.zip)  |
| Mac | [MacOS Build - previous version](https://github.com/Ellimaaac/Audio-Spectrum-Visualizer/releases/download/MacOS/AudioSpectrumVisualizer-macOS.zip)  |

Existing release links may point to older versions. See the release notes for the version and platform compatibility.


## Demo
[First Demo](vid/version1) (coming soon)

## References

  <h4>  - Inspired by <a href="https://github.com/mozhewen/spectrum">Mozhewen's spectrum</a> and the monotony of Windows Media Player.</h4>


