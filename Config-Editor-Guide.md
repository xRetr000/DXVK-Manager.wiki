<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Config Editor Guide</h1>
<p>DXVK reads its runtime settings from a file called <code>dxvk.conf</code>, placed in the same folder as the game's executable. Normally you'd create and edit this by hand in a text editor — the Config Editor tab does it for you through a GUI, and auto-loads whatever settings a game already has.</p>
<p>Switch to the <strong>Config Editor</strong> tab (next to Install) after selecting a game folder. Settings are grouped into four sections.</p>
<h2>Rendering</h2>

Setting | What it does
-- | --
HUD Display | Shows an in-game overlay. Off disables it, FPS shows just frame rate, Full shows frame rate, frame time, GPU load, and more, Custom lets you type a specific comma-separated list of stats (e.g. fps,frametimes,gpuload)
Tear-Free (VSync) | Controls whether frames wait for vertical sync. Auto lets DXVK decide, On/Off force the behavior


<h2>Saving</h2>
<p>Click <strong>Save Config</strong> to write these settings to <code>dxvk.conf</code> in the game folder — this creates the file if it doesn't already exist. <strong>Reset</strong> reverts every field back to DXVK's defaults without saving.</p>
<h2>When to Change These</h2>
<p>For most games, the defaults work fine and DXVK just needs to be installed. Reach for the Config Editor when:</p>
<ul>
<li>A game stutters noticeably on shader compilation — try enabling async</li>
<li>You're on a GPU with limited VRAM and seeing crashes — try capping Max VRAM</li>
<li>You want a frame rate cap for thermal or battery reasons</li>
<li>You're debugging a rendering issue and need DXVK's log output</li>
</ul>
<p>Check <a href="https://www.pcgamingwiki.com/">PCGamingWiki</a> for game-specific recommendations — some games have known quirks that specific DXVK settings work around.</p></body></html><!--EndFragment-->
</body>
</html># Config Editor Guide

DXVK reads its runtime settings from a file called `dxvk.conf`, placed in the same folder as the game's executable. Normally you'd create and edit this by hand in a text editor — the Config Editor tab does it for you through a GUI, and auto-loads whatever settings a game already has.

Switch to the **Config Editor** tab (next to Install) after selecting a game folder. Settings are grouped into four sections.

## Rendering

| Setting | What it does |
|---|---|
| **HUD Display** | Shows an in-game overlay. `Off` disables it, `FPS` shows just frame rate, `Full` shows frame rate, frame time, GPU load, and more, `Custom` lets you type a specific comma-separated list of stats (e.g. `fps,frametimes,gpuload`) |
| **Tear-Free (VSync)** | Controls whether frames wait for vertical sync. `Auto` lets DXVK decide, `On`/`Off` force the behavior |

## Shader Compilation

| Setting | What it does |
|---|---|
| **Enable async shader compilation** | Compiles shaders on a background thread instead of blocking rendering. Usually reduces stuttering significantly, at the cost of occasional brief visual glitches the first time a new shader is used |
| **Async Threads** | How many threads are dedicated to async compilation. `Auto` picks a sensible number based on your CPU |
| **Sync Threads** | How many threads handle synchronous (blocking) shader compilation. Also defaults to `Auto` |
| **Enable on-disk shader cache** | Saves compiled shaders to disk so they don't need recompiling on the next launch. Recommended to leave on — it speeds up subsequent loads noticeably |

## Frame Rate

| Setting | What it does |
|---|---|
| **Frame Rate Cap** | Limits the maximum frames per second. Set to `Unlimited` for no cap. Useful for reducing heat, fan noise, and power draw, especially on laptops, or for keeping frame pacing consistent |

## Memory

| Setting | What it does |
|---|---|
| **Max VRAM** | Caps the amount of video memory DXVK reports as available to the game. Set to `Unlimited` normally. Lowering this can help on GPUs with limited VRAM where a game insists on using more than is actually available, causing crashes or stutter |

## Debug

| Setting | What it does |
|---|---|
| **Log Level** | Controls how much DXVK writes to its log file: `none`, `error`, `warn`, `info`, or `debug`. Leave on `none` for normal use — higher levels are for diagnosing specific problems and can slightly affect performance |

## Saving

Click **Save Config** to write these settings to `dxvk.conf` in the game folder — this creates the file if it doesn't already exist. **Reset** reverts every field back to DXVK's defaults without saving.

## When to Change These

For most games, the defaults work fine and DXVK just needs to be installed. Reach for the Config Editor when:

- A game stutters noticeably on shader compilation — try enabling async
- You're on a GPU with limited VRAM and seeing crashes — try capping Max VRAM
- You want a frame rate cap for thermal or battery reasons
- You're debugging a rendering issue and need DXVK's log output

Check [[PCGamingWiki](https://www.pcgamingwiki.com/)](https://www.pcgamingwiki.com) for game-specific recommendations — some games have known quirks that specific DXVK settings work around.