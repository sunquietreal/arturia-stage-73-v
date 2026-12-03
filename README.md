<h1 align="center">Arturia Stage 73 V - Electric Piano Instrument Plugin for Windows 10/11</h1>

<p align="center"><i>Arturia Stage 73 V is a software recreation of the classic tine electric piano, rebuilt through physical modelling rather than samples. It is aimed at producers, keyboard players, and composers who want that recognizable bell-like electric piano tone inside a DAW on Windows.</i></p>

<p align="center"><img src="https://img.shields.io/badge/Status-Active-2b8a3e?style=flat" alt="Status Active">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0a65c2?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-8957e5?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-4c9a2a?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026.1-7c3aed?style=flat" alt="Version 2026.1"></p>

<p align="center"><img src="./assets/cover.png" alt="Arturia Stage 73 V on Windows, reference page banner" width="100%"></p>

<p align="center">
  <a href="https://sunquietreal.github.io/arturia-stage-73-v/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Arturia Stage 73 V

Arturia Stage 73 V is an electric piano instrument plugin made by Arturia that models the mechanics of a tine-based electric piano rather than replaying recorded samples. Unlike sample libraries that capture a fixed set of notes and velocities, it computes the behavior of the tines, the pickup, and the amplifier circuit in real time, so the response changes with how hard and how long you play.

The plugin was built for studio recording and live performance on Windows 10 and 11, and it runs as a VST, VST3, or AAX instrument inside a digital audio workstation. On a typical machine it sits alongside your other virtual instruments and effects, receives MIDI from a controller or a piano roll, and outputs audio into the same mixer you already use, so no separate host application is needed.

## Requirements

| Spec | Minimum | Recommended |
|------|---------|-------------|
| OS | Windows 10 (64-bit) | Windows 11 (64-bit) |
| CPU | Intel Core i5 or AMD equivalent | Intel Core i7 or AMD Ryzen 7 |
| RAM | 4 GB | 8 GB or more |
| GPU or network | No dedicated GPU required; internet needed for activation | Internet connection for Arturia Software Center updates |
| Storage | 1 GB free for plugin and presets | 2 GB free on a fast SSD |
| Plugin formats | VST3, VST2, or AAX host | 64-bit DAW with VST3 support |

## What It Does

* Models the tine, tone bar, and pickup of an electric piano in real time as you play.
* Responds to velocity and aftertouch so harder playing produces a brighter, more bell-like attack.
* Runs the signal through a vintage-style preamp and EQ section with adjustable bass, mid, and treble.
* Adds a built-in phaser and chorus that can be switched in independently of the piano itself.
* Loads and saves presets through the Arturia preset browser, organized by style and character.
* Receives MIDI from any connected keyboard or from your DAW's piano roll.
* Balances CPU load against detail with a quality setting for tracking versus mixing.

## Why It's Useful

Sample-based electric pianos sound convincing at the velocities the developer recorded, but they can feel stiff when you dig in or play softly between those layers. Physical modelling sidesteps that by calculating each note from the mechanics up, so a gentle phrase and a hard funk chord come from the same engine and respond smoothly. If you have ever felt a sampled piano fight you on a take, this is the kind of instrument that stops doing that.

The built-in preamp, EQ, phaser, and chorus mean you can get a usable electric piano sound without chaining three or four separate plugins. That matters when you are sketching ideas quickly or when your CPU is already loaded with other instruments. You open one plugin, pick a preset, and the tone is close enough to record.

It also removes the risk of a broken sample path. Because the sound is generated rather than streamed from a library, there are no missing audio files, no re-linking after a project moves between machines, and no waiting for a large library to load when you open a session.

## Getting Started

1. Install the plugin through the Arturia Software Center, then log in with your Arturia account to activate the license.
2. Open your DAW on Windows and add Arturia Stage 73 V as an instrument on a new MIDI track.
3. In the plugin window, click the preset browser and load a preset such as a clean DI or an amped cabinet tone.
4. Play a few notes on your MIDI keyboard or draw notes in the piano roll, and adjust the velocity curve in the plugin's settings if the response feels too soft or too sharp.
5. Turn the preamp drive and EQ knobs while you play to hear how the tone changes, then save your own preset with the Save button.

## Common Tasks

**Dial in a warm ballad tone.** Load a preset from the clean or DI category, lower the preamp drive, and roll off the treble slightly. Add a touch of chorus if you want width without obvious modulation.

**Get a gritty funk sound.** Raise the preamp drive until the tone starts to break up, boost the mids, and switch on the phaser with a slow rate. Play with a hard velocity to bring out the tine attack.

**Record a MIDI part and tweak it later.** Arm a MIDI track, record your performance, then adjust velocity in the piano roll. The modelling engine recalculates the sound from the new velocities, so edits stay musical.

**Use it live without a laptop strain.** Set the quality control to a lower setting for live use, pick a preset you trust, and map the drive and chorus bypass to your controller's knobs so you can adjust on stage.

## FAQ

### Does Arturia Stage 73 V need a separate sample library installed?

No. The instrument generates its sound through physical modelling, so there is no multi-gigabyte sample library to download or keep track of. The installer includes the plugin and its presets.

### Can I use Arturia Stage 73 V without a MIDI keyboard?

Yes. You can play it from your DAW's piano roll or draw notes directly into a MIDI clip. A MIDI controller makes velocity response easier to feel, but it is not required to get sound.

### How many instances can I run in one project?

That depends on your CPU and the quality setting you choose. Most machines handle several instances comfortably at the default setting; if you hear dropouts, lower the quality control or freeze tracks you have finished.

### Does the plugin include a standalone version?

Arturia Stage 73 V runs as a plugin inside a DAW. Arturia's installer may also provide a standalone version depending on the release, which you can use to audition presets without opening a project.

## Notes

Arturia Stage 73 V is a product of Arturia. Stage 73, electric piano names, and related marks belong to their respective owners. This page is an informational guide and is not affiliated with or endorsed by Arturia.