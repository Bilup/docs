---
title: Audio API
sidebar_position: 4
---

# Audio API

Bilup 透過 scratch-audio 引擎播放音效。[非沙箱擴充功能](/building-extensions/unsandboxed)透過 `util.runtime.audioEngine` 存取它（等價於 `Scratch.vm.runtime.audioEngine`）。

該引擎建立在瀏覽器的 [Web Audio API](https://developer.mozilla.org/en-US/docs/Web/API/Web_Audio_API) 之上。在某些瀏覽器上（尤其是行動版 Safari），音訊上下文會一直懸置，直到使用者與頁面互動。

```js
playSomething(args, util) {
  const audioEngine = util.runtime.audioEngine;
  if (!audioEngine) return; // headless or not ready
  // ...
}
```

## AudioEngine

| 成員 | 說明 |
|:--|:--|
| `audioEngine.currentTime` | 音訊時間軸上的目前位置（秒）。 |
| `audioEngine.inputNode` | 所有內容都連接到的主 `GainNode`。 |
| `audioEngine.EFFECT_NAMES` | 支援的特效名稱：`{ pitch: 'pitch', pan: 'pan' }`。 |
| `audioEngine.decodeSoundPlayer(sound)` | 把音訊資料解碼為 `SoundPlayer`。傳回一個 Promise。`sound` 是 `{ data: ArrayBuffer }`。 |
| `audioEngine.createEffectChain()` | 建立用於音高/聲道處理的 `EffectChain`。 |
| `audioEngine.createBank()` | 建立 `SoundBank`（角色管理自己音效的方式）。 |
| `audioEngine.getLoudness()` | 目前麥克風響度，0 到 100。首次呼叫會請求麥克風許可權。 |

## SoundPlayer

由 `decodeSoundPlayer` 建立。播放一個音效。

```js
const player = await audioEngine.decodeSoundPlayer({ data: arrayBuffer });
player.connect(audioEngine); // route to output
player.play();
player.once('stop', () => { /* finished */ });
player.stop(); // stops with a short fade
```

| 成員 | 說明 |
|:--|:--|
| `player.play()` | 開始播放。 |
| `player.stop()` | 以短暫淡出停止。 |
| `player.stopImmediately()` | 停止，不做淡出。 |
| `player.connect(target)` | 接入引擎或特效鏈。 |
| `player.isPlaying` | 目前是否正在播放。 |
| `player.on('play' / 'stop', fn)` | 播放事件。 |
| `player.dispose()` | 用完後釋放資源。 |

## EffectChain

對經過它的任何內容套用特效。鏈攜帶 `pitch`、`pan` 和 `volume`；`audioEngine.EFFECT_NAMES` 只宣告前兩個，但 `chain.set('volume', ...)` 的運作方式相同。

```js
const chain = audioEngine.createEffectChain();
chain.set('pitch', 120); // +1 octave (10 units = 1 semitone)
chain.set('pan', -100);  // full left

player.connect(chain);
chain.connect(audioEngine);
```

| 成員 | 說明 |
|:--|:--|
| `chain.set('pitch', value)` | 音高，以每半音 10 為單位。 |
| `chain.set('pan', value)` | 聲道，從 -100（左）到 100（右）。 |
| `chain.set('volume', value)` | 以百分比表示的音量，`100` 表示不變。 |
| `chain.clear()` | 重設特效。 |
| `chain.connect(target)` | 接入引擎或另一個節點。 |
| `chain.dispose()` | 釋放資源。 |

## 播放角色自己的音效

每個角色在 `util.target.sprite.soundBank` 處有一個音效庫，它會套用該角色的特效來播放音效：

```js
playFirstSound(args, util) {
  const target = util.target;
  const sound = target.sprite.sounds[0];
  if (sound && target.sprite.soundBank) {
    target.sprite.soundBank.playSound(target, sound.soundId);
  }
}
```

## 麥克風響度

```js
getMic(args, util) {
  const audioEngine = util.runtime.audioEngine;
  try {
    return audioEngine.getLoudness(); // 0 to 100
  } catch (e) {
    return 0; // permission denied or no microphone
  }
}
```

## 另見

- [VM API](/building-extensions/apis/vm-api)
- [Scratch 物件 API](/building-extensions/apis/scratch-api)
