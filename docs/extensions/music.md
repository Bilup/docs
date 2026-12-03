---
title: Music
sidebar_position: 5
---

# Music

The **Music** extension adds instrument and drum blocks, plus tempo controls. It is bundled with the editor, uses audio samples stored inside the editor, and works offline. It is the same extension, with the same IDs and block text, as the one in Scratch.

Load it from **Add Extension** and choose **Music**.

## Blocks

| Block | Type | What it does |
| --- | --- | --- |
| `play drum [DRUM] for [BEATS] beats` | command | Plays a percussion sound, then continues after the given duration |
| `rest for [BEATS] beats` | command | Waits without playing anything |
| `play note [NOTE] for [BEATS] beats` | command | Plays a MIDI note on the current instrument |
| `set instrument to [INSTRUMENT]` | command | Chooses the instrument used by *play note* |
| `set tempo to [TEMPO]` | command | Sets the tempo in beats per minute |
| `change tempo by [TEMPO]` | command | Adds to the current tempo |
| `tempo` | reporter | Reports the current tempo |

Both menus accept reporters as well as the dropdown, so the drum and instrument numbers can be computed.

### Drums and instruments

There are 18 drums, numbered from `(1) Snare Drum` to `(18) Cuica`, including bass drum, cymbals, hi-hats, tambourine, claves, cowbell, triangle, bongo, conga and guiro.

There are 21 instruments, from `(1) Piano` to `(21) Synth Pad`, including electric piano, organ, guitars, bass, pizzicato, cello, trombone, clarinet, saxophone, flutes, bassoon, choir, vibraphone, music box, steel drum and marimba.

### Note values

*Play note* takes a MIDI note number. The piano-key editor in the block picks one for you; middle C is 60 and each step of 1 is a semitone. Values outside 0–130 are clamped.

## Tempo, beats and state

A beat is a fraction of a minute defined by the tempo: at the default 60 BPM one beat is one second, at 120 BPM it is half a second. Durations are clamped to 0–100 beats, and the tempo is clamped to 20–500 BPM.

The instrument is stored per sprite, so two sprites can play different instruments at once. The tempo is stored on the stage, so a *set tempo* block in any sprite changes playback speed for every sprite. Both values are saved with the project.

A duration of 0 behaves differently per block: *play drum ... for 0 beats* still plays the drum, while *play note ... for 0 beats* is silent. This matches Scratch.

## Tips

- The default limits allow 30 sounds to play at once. With *Remove Miscellaneous Limits* enabled there is no such cap, which is useful for dense music but heavier on the CPU.
- Long chords are easier with several sprites, one per voice, each with its own instrument.
- Percussion ignores the instrument setting; only *play note* uses it.
- The blocks wait for their duration, so putting them in a `repeat` loop builds a sequence without extra timing blocks.

## See also

- [Sound blocks](/blocks/sound)
- [Extensions Overview](/extensions/overview)
- [Remove Limits](/advanced/remove-limits)
