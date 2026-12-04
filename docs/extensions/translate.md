---
title: Translate
sidebar_position: 10
---

# Translate

The **Translate** extension translates text at runtime and reports the language of the person running the project. Translation is done by an online service, so the extension needs an internet connection; the blocks themselves are bundled with the editor and keep the same IDs and text as Scratch.

Load it from **Add Extension** and choose **Translate**.

:::note
The library marks this extension as requiring an internet connection. It loads offline, but the reporter cannot translate without the server.
:::

## Blocks

### translate `[WORDS]` to `[LANGUAGE]`

```scratch
(translate [hello] to [Spanish])
```

A reporter that sends the text to the translation service and reports the result. The target language menu accepts reporters, so the destination can be computed — for example from a list of languages or from the *language* reporter.

The menu lists the languages the service supports, named in the editor's own language. Values are codes such as `en`, `es` or `zh-cn`.

### language

```scratch
(language)
```

Reports the name of the viewer's language, taken from the browser or device settings. Combine it with *translate ... to* to show text in whatever language the player uses, without asking them.

## How it behaves

The block remembers the last text and language it translated, so repeating the same call reuses that result instead of flooding the server. Text that is only digits is returned unchanged without a request.

Requests time out after 10 seconds. On a timeout or a network error the block reports the original text rather than an error, so a project stays usable offline but shows untranslated strings. The first call in a running project is the slowest.

Because the block waits for the network, a long text or a slow connection stalls the script that called it. Put translations in a "when I receive" script that runs once, store the result in a variable, and use the variable in the rest of the project.

## Tips

- Machine translation is approximate. Short, plain sentences translate far more reliably than idioms, slang or heavy punctuation.
- Translate a template and substitute names afterwards; translating a sentence with names baked in often mangles them.
- Cache results in a list keyed by the source text if a project translates many strings.
- The *language* reporter is a name, not a code. Compare it against names, or map it to a code in a list before passing it to other systems.

## Compatibility and privacy

The block set matches Scratch, so the project still opens there, where it uses Scratch's own translation service. Text sent to the translator leaves the browser; avoid translating private information in a shared project.

## See also

- [Text to Speech](/extensions/text-to-speech)
- [Operators blocks](/blocks/operators)
- [Extensions Overview](/extensions/overview)
