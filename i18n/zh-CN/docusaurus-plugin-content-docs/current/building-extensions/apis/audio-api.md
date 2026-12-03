---
title: Audio API
sidebar_position: 4
---

# Audio API

Bilup 通过 scratch-audio 引擎播放声音。[非沙箱扩展](/building-extensions/unsandboxed)通过 `util.runtime.audioEngine` 访问它（等价于 `Scratch.vm.runtime.audioEngine`）。

该引擎建立在浏览器的 [Web Audio API](https://developer.mozilla.org/en-US/docs/Web/API/Web_Audio_API) 之上。在某些浏览器上（尤其是移动版 Safari），音频上下文会一直挂起，直到用户与页面交互。

```js
playSomething(args, util) {
  const audioEngine = util.runtime.audioEngine;
  if (!audioEngine) return; // headless or not ready
  // ...
}
```

## AudioEngine

| 成员 | 说明 |
|:--|:--|
| `audioEngine.currentTime` | 音频时间轴上的当前位置（秒）。 |
| `audioEngine.inputNode` | 所有内容都连接到的主 `GainNode`。 |
| `audioEngine.EFFECT_NAMES` | 支持的特效名称：`{ pitch: 'pitch', pan: 'pan' }`。 |
| `audioEngine.decodeSoundPlayer(sound)` | 把音频数据解码为 `SoundPlayer`。返回一个 Promise。`sound` 是 `{ data: ArrayBuffer }`。 |
| `audioEngine.createEffectChain()` | 创建用于音高/声道处理的 `EffectChain`。 |
| `audioEngine.createBank()` | 创建 `SoundBank`（角色管理自己声音的方式）。 |
| `audioEngine.getLoudness()` | 当前麦克风响度，0 到 100。首次调用会请求麦克风权限。 |

## SoundPlayer

由 `decodeSoundPlayer` 创建。播放一个声音。

```js
const player = await audioEngine.decodeSoundPlayer({ data: arrayBuffer });
player.connect(audioEngine); // route to output
player.play();
player.once('stop', () => { /* finished */ });
player.stop(); // stops with a short fade
```

| 成员 | 说明 |
|:--|:--|
| `player.play()` | 开始播放。 |
| `player.stop()` | 以短暂淡出停止。 |
| `player.stopImmediately()` | 停止，不做淡出。 |
| `player.connect(target)` | 接入引擎或特效链。 |
| `player.isPlaying` | 当前是否正在播放。 |
| `player.on('play' / 'stop', fn)` | 播放事件。 |
| `player.dispose()` | 用完后释放资源。 |

## EffectChain

对经过它的任何内容应用特效。链携带 `pitch`、`pan` 和 `volume`；`audioEngine.EFFECT_NAMES` 只声明前两个，但 `chain.set('volume', ...)` 的工作方式相同。

```js
const chain = audioEngine.createEffectChain();
chain.set('pitch', 120); // +1 octave (10 units = 1 semitone)
chain.set('pan', -100);  // full left

player.connect(chain);
chain.connect(audioEngine);
```

| 成员 | 说明 |
|:--|:--|
| `chain.set('pitch', value)` | 音高，以每半音 10 为单位。 |
| `chain.set('pan', value)` | 声道，从 -100（左）到 100（右）。 |
| `chain.set('volume', value)` | 以百分比表示的音量，`100` 表示不变。 |
| `chain.clear()` | 重置特效。 |
| `chain.connect(target)` | 接入引擎或另一个节点。 |
| `chain.dispose()` | 释放资源。 |

## 播放角色自己的声音

每个角色在 `util.target.sprite.soundBank` 处有一个声音库，它会应用该角色的特效来播放声音：

```js
playFirstSound(args, util) {
  const target = util.target;
  const sound = target.sprite.sounds[0];
  if (sound && target.sprite.soundBank) {
    target.sprite.soundBank.playSound(target, sound.soundId);
  }
}
```

## 麦克风响度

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

## 另见

- [VM API](/building-extensions/apis/vm-api)
- [Scratch 对象 API](/building-extensions/apis/scratch-api)
