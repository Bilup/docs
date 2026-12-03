---
title: Text to Speech
sidebar_position: 9
---

# Text to Speech

The **Text to Speech** extension makes a project speak text aloud. The speech is generated online by Scratch's speech synthesis service, so the blocks need an internet connection; the extension itself is bundled with the editor and uses the same IDs and block text as Scratch.

Load it from **Add Extension** and choose **Text to Speech**.

:::note
The library marks this extension as requiring an internet connection. It loads offline, but speech only plays while the synthesis service is reachable.
:::

## Blocks

### speak `[WORDS]`

```scratch
speak [hello]
```

Speaks the text and waits until the audio finishes before the script continues. Two *speak* blocks in a row therefore speak one after the other. The default text is `hello`, translated to the editor language where a translation exists.

### set voice to `[VOICE]`

```scratch
set voice to [alto]
```

Chooses one of five voices: **alto**, **tenor**, **squeak**, **giant** and **kitten**. Each voice is a gender plus a playback rate, so *squeak* is high and fast and *giant* is low and slow. The voice is stored per sprite, so two sprites can talk with different voices.

### set language to `[LANGUAGE]`

```scratch
set language to [English]
```

Chooses the spoken language. The menu lists 23 languages, including Arabic, Chinese (Mandarin), Danish, Dutch, English, French, German, Hindi, Icelandic, Italian, Japanese, Korean, Norwegian, Polish, Portuguese (Brazilian and European), Romanian, Russian, Spanish (European and Latin American), Swedish, Turkish and Welsh.

Unlike the voice, the language is stored on the stage, so setting it in one sprite changes it for the whole project. It is saved with the project.

## How it works

Each *speak* block sends the text, the voice and the language to the synthesis service, receives audio, and plays it through the project's sound channel. The result depends on the network: on a slow or blocked connection the block waits, then finishes without sound. Stopping the project stops any speech that is still playing.

The first *speak* in a running project waits for the request to complete, which is noticeable on a slow link. Pre-warming a phrase at the start of the project hides that delay from the player.

## Tips

- Set the language before speaking a foreign phrase. The same letters are pronounced completely differently by another language's voice.
- Use short phrases. Long paragraphs take longer to synthesise and are harder to interrupt.
- Machine voices mispronounce names and unusual spellings. Spell them phonetically in a variable if it matters.
- Speech is not recorded into the project file; every run fetches it again.
- If the project must work offline, pre-record the lines as sounds instead. See [Sounds](/editor/sounds).

## Compatibility and privacy

The block set matches Scratch, so projects using Text to Speech still open in Scratch, but they also need Scratch's own service there. The text you send leaves the browser for the synthesis service; do not put private information into a *speak* block in a shared project.

## See also

- [Translate](/extensions/translate)
- [Sound blocks](/blocks/sound)
- [Extensions Overview](/extensions/overview)
