# neohud

**Version 0.9.0**

neohud shows one audio file as a wall of technical charts, in the style of a science-fiction control screen. Every chart comes from the audio. Nothing moves at random.

neohud is one HTML file. It has no libraries and makes no network calls, so it works fully offline. It works on a phone and on a computer, and the layout changes to fit the screen.

## Start

1. Download `neohud-v0.9.0.html`.
2. Open the file in a browser (Chrome, Safari, Edge or Firefox).
3. Push **Open audio file**, or drop a file on the window. You can also use a video file. neohud uses only its audio.
4. neohud analyses the full file. This takes some seconds. Then the file plays.

The file stays on your device. neohud does not send it anywhere.

## Use

- **Scroll** to see all the panels. The page has 8 sections and no end: after the last section, the first section comes again.
- **The numbers on the right edge** go to each section.
- **Tap a panel** to show it at full size. Tap it again to go back.
- **The seek bar** shows the parts of the song as grey blocks.
- **Follow** moves the page to the next section each time the music goes into a new part. If you scroll, Follow stops.
- **Reseed** gives a new arrangement of the panels. The same file always starts with the same arrangement.

Panels that show time have an accent line at the current position. Data to the right of that line has not played yet.

## The sections

| Section | What it shows |
|---|---|
| 01 Overview | The full track, the spectrum, the waveform, levels, loudness, a table of all values, an hourglass and a meter bank |
| 02 Rhythm | Tempo, bars and beats, a bar radar, a step grid, beat orbits, onsets, a pendulum wave, a tempo map and beat candles |
| 03 Harmonic | The key on the circle of fifths, chroma, a chromagram, the pitch, chords, a chord network and a tonal trajectory |
| 04 Spectral | A terrain fly-through, a ridge plot, a spectrogram, third-octave bands, macro bands, spectral features, an energy flow and a vortex street |
| 05 Volumetric | 3D panels: a band city, a contour mountain, chroma voxels, an onset constellation, band columns and a spectral sphere |
| 06 Dynamics / Stereo | An oscilloscope, a stereo field, phase, amplitude, peak and RMS, loudness history, a stereo rose, stereo by band and field lines |
| 07 Structure | A self-similarity matrix, a novelty curve, the song parts with letters, repeats, section similarity and level by section |
| 08 Telemetry | An event log, parallel coordinates, a feature network, an onset barcode and a matrix code |

Small tiles fill the empty spaces. Each tile shows one value with a 4-second trace.

## Keys

| Key | Action |
|---|---|
| Space | Play or pause |
| Left / Right | Move 5 seconds |
| 1 – 8 | Go to a section |
| L | Loop on or off |
| M | Mute on or off |
| F | Follow on or off |
| Q | Render quality: AUTO, HIGH or LOW |
| Esc | Close full size or the help window |

On a phone, the lock screen controls play, pause and move through the track.

## Speed

In AUTO quality, neohud watches the frame rate. If the frames are slow, the heavy panels first redraw at half rate. If that is not sufficient, neohud lowers the render resolution. When the frames are fast again, the quality goes back up. The RENDER field in the top strip shows the current setting.

## What neohud measures

- **Spectrum:** 8 window sizes from 256 to 32768 samples, blended by frequency, as in neoaudioscope.
- **Loudness:** momentary, short-term and integrated loudness and the loudness range, to the ITU-R BS.1770 method.
- **Rhythm:** onsets in three bands, the tempo, the beats and the first beat of each bar. The bar count assumes 4 beats in each bar.
- **Harmony:** 12 pitch classes, the pitch of the strongest note, the key and one chord for each beat.
- **Stereo:** correlation, width and balance, also for each third-octave band.
- **Structure:** the parts of the song, from a comparison of each beat with all the other beats.

## Limits

- Tempo, key, chords and song parts are estimates. Music with no steady beat, with many instruments or with unusual chords can give wrong values.
- The pitch follows the strongest note. In a full mix, this is often the bass or the kick drum.
- The maximum file length is 30 minutes, because the full decoded file stays in memory.
- The charts follow the sound that you hear, also with Bluetooth headphones. Some browsers do not report the output delay. Then the charts can be a little early.

## Version history

### 0.9.0
- The page has no end. After section 08, section 01 comes again, without a seam. The numbers on the right edge go to each section by the shortest way. Follow always moves forward.
- The top strip is taller, so the bottom of the values is not cut off. On a phone, it has two rows of 35 pixels.

### 0.8.0
- A short start sequence when the page opens. Tap or press a key to skip it.
- A wipe shows the panels after the start sequence and after each analysis.
- Before you load a file, a slow scan line moves down the screen and the status shows STANDBY.
- The analysis box shows each step of the analysis.
- Keys 1 – 8 go to the sections.
- Lock screen and media key controls.
- A page icon.
- With "reduce motion" set on the device, there is no start sequence, wipe or scan line.

### 0.7.0
- Automatic quality: half-rate heavy panels and a lower resolution on slow devices.
- The Q key and the RENDER field.
- The live spectrum runs less often when its panel is not on screen.
- A phone address bar that shows or hides no longer resets the panels.

### 0.6.0
- New panels: hourglass, meter bank, beat candles, energy flow, vortex street, event log, parallel coordinates, feature network, barcode and matrix code.
- The Telemetry section.
- On a phone, the top strip has two rows.
- The header of the current section stays at the top while you scroll.

### 0.5.0
- The Volumetric section with six 3D panels.

### 0.4.0
- Song structure: self-similarity matrix, novelty, song parts with letters.
- The Structure section, song parts on the seek bar and Follow.

### 0.3.0
- Pitch, chroma, key and chords.
- The Harmonic section and stereo values for each band.

### 0.2.0
- Onsets, tempo, beats and bars.
- The Rhythm section.

### 0.1.0
- First version: file analysis, the adaptive spectrum, levels, loudness, the vector font and the panel layout.
