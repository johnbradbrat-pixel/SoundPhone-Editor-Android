# SoundPhone-Editor-Android
A native Android editor for SoundFont (SF2) banks, with its own sound engine. No WebView, no internet, no account.**


| Undo history | about 60 steps per bank, not kept in drafts |

Known gaps: SFe extension generators, the sample EQ tab, the Natural Release / Spread / Drum Map tools, editing the fields of an existing
modulator (you can add and delete), a Light theme, and stereo pairs on WAV import (stereo files are mixed to mono). The default modulator
list shows the 10 modulators of the SF2.04 specification unless the bank has a `DMOD` chunk.


The checks cover SF2 reading and writing (including damaged files), the zone tools, clipboard, drafts, sample replacement, the
synthesizer (pitch, envelopes, filter, velocity, pan, pitch bend, sustain pedal, exclusive classes, MIDI file timing) and the color
palette. They do not cover the Android user interface.

## FAQ

**Why does the app have no internet permission?** Everything runs on the device. It never uploads your files.

**Where are my drafts?** In the app's private storage (`files/drafts`). Clearing the app's data or uninstalling it deletes them, so save
important work to an `.sf2` file.

**I only hear a basic sound / no sound.** Check the volume and the *Audio Engine* setting. If BASSMIDI could not load, the app uses the
built-in synth automatically (the About dialog shows the active engine).

**Can I use a bank with thousands of samples?** Yes, but the bank is loaded into memory. Very large banks need a device with enough RAM.

**Why a debug APK?** The workflow builds debug APKs so that it works without a signing key. Add your own signing configuration for releases.

## Credits and licenses

- **SoundPhone Editor** is based on, and ports ideas and algorithms (layout, generator table, Auto Loop, bank checks, tools) from,
  **[SpessaFont](https://github.com/spessasus/SpessaFont)** by **Spessasus**, licensed under the **Apache License 2.0**. This project is an
  independent native Android application and is not affiliated with or endorsed by Spessasus.
- The Android code in this folder is released under the **Apache License 2.0** (see [LICENSE](LICENSE)).
- **BASS** and **BASSMIDI** are © Un4seen Developments, free for non-commercial use; see `third_party/bass/` and
  [un4seen.com](https://www.un4seen.com).
- Icons use path data from Google's **Material Design icons** (Apache License 2.0).

## Paglalarawan sa Filipino

**SoundPhone Editor** ay isang native na Android app para mag-edit at gumawa ng SoundFont (`.sf2`). Gumagana ito nang buo sa phone o
tablet mo, walang internet at walang WebView. Puwede kang mag-import ng WAV, bumuo ng instrument at preset, mag-set ng loop sa waveform,
patugtugin ang resulta sa piano o sa MIDI file, at mag-save ng `.sf2` na gumagana sa ibang player.

- Maraming bank na nakabukas sa mga tab, na may copy at paste sa pagitan nila.
- Kusang nase-save ang hindi pa na-save na gawa bilang **draft**, kaya mababalik mo ito kahit naisara na ang app.
- May **Replace sample**, **Auto Loop**, **Key Curve**, **Split Zones**, at **Problems** na listahan.
- Black ang default na theme na may blue na accent; mapipili mo ang kulay. May layout para sa tablet.

Para sa APK: i-push ang repo sa GitHub, buksan ang **Actions** tab, patakbuhin ang **Build Android APK**, at i-download ang artifact.
