# Audio Equalizer

SKSE plugin that processes Skyrim's final audio mix in real time: an 8-band parametric EQ, spectral balance toward pink noise and automatic gain compensation, with a window in SKSE Menu Framework.

## Features

- 8-band parametric EQ: bell, low and high shelf, low and high pass (12 to 96 dB/oct), double-precision filters matched to analog curves up to 20 kHz, zero latency; Q 1 is the standard width (Butterworth for cuts)
- Live spectrum of the processed output
- Balance: zero-latency spectral balance toward a pink noise curve over 19 half-octave bands (cuts up to 12 dB, boosts up to 9 dB)
- Auto gain: compensates the level change of the EQ (estimated from its curve) and of Balance (from the measured band levels)
- Input and output gain with peak meters (on a stereo device they show the stereo peak your speakers get), a zero-latency limiter at -1 dBFS at the end of the chain
- Click-free bypass; parameter changes glide over 35 ms

## Requirements

- Skyrim Special Edition, Anniversary Edition or VR (built for SE, AE and VR, tested on 1.7.104; not tested in VR)
- [SKSE](https://skse.silverlock.org/)
- [Address Library for SKSE Plugins](https://www.nexusmods.com/skyrimspecialedition/mods/32444)
- [SKSE Menu Framework](https://www.nexusmods.com/skyrimspecialedition/mods/118580)

## Usage

Press F4 in game, or open Audio Equalizer in the SKSE Menu Framework menu, where the key and the window size (200% for 4K screens) can be changed. Save Preset writes all settings to `Data/SKSE/Plugins/AudioEqualizer.ini`.

## How it works

An XAPO effect on the game's XAudio2 mastering voice processes every sound the game plays, including sounds and music added by mods. Order: Balance, EQ, auto gain, limiter.

## Building

Visual Studio 2022 with CMake and vcpkg (`VCPKG_ROOT` set). Run `BuildRelease.bat`; CommonLibSSE-NG and spdlog are fetched into `extern/`. The package is written to `dist/`.

## License

Audio Equalizer
Copyright (C) 2026 Draugrath

This program is free software: you can redistribute it and/or modify it under the terms of the GNU General Public
License as published by the Free Software Foundation, either version 3 of the License, or (at your option) any later
version.

This program is distributed in the hope that it will be useful, but WITHOUT ANY WARRANTY; without even the implied
warranty of MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE. See the GNU General Public License for more details.

You should have received a copy of the GNU General Public License along with this program (LICENSE). If not, see
<https://www.gnu.org/licenses/>.

GPL-3.0-or-later with the exceptions in [EXCEPTIONS.md](EXCEPTIONS.md). See [THIRD_PARTY_NOTICES.txt](THIRD_PARTY_NOTICES.txt) for third-party licenses.
