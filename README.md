# TurnipZ

Modified Mesa Turnip Vulkan driver optimizing emulation performance and stability for Adreno 650 (Snapdragon 865) and Adreno 740 (Snapdragon 8 Gen 2), with ZSR, an optional built-in upscaler. Other A6xx/A7xx GPUs should still benefit, though they remain untested and may experience smaller gains or graphical bugs.


## Performance (v0.6.0)

### Adreno 740 (Snapdragon 8 Gen 2), docked at 2x (2160p)
Same scene in each game, MrPurple T31v2 → StevenMXZ Turnip v27.0.0-R4 → TurnipZ v0.5.0 → TurnipZ v0.6.0, measured with Eden's FPS counter.

![TurnipZ v0.6.0 FPS comparison, Adreno 740 (AYN Thor)](_TurnipZ_v0.6.0_01-adreno740-fps.png)

· Mario Kart 8 Deluxe: 26.1 → 35.5 → 51.1 → 59.8 FPS (+17% vs v0.5.0)

· Super Mario Odyssey: 24.2 → 29.9 → 39.8 → 54.2 FPS (+36% vs v0.5.0)

· Zelda: Breath of the Wild: 16.2 → 19.3 → 26.2 → 29.9 FPS (+14% vs v0.5.0)

· Resident Evil Revelations: 15.6 → 18.7 → 46.7 → 53.5 FPS (+15% vs v0.5.0)

### Adreno 650 (Snapdragon 865), docked at 1.5x (1620p)
Same scene in each game, MrPurple T31v2 → StevenMXZ Turnip v27.0.0-R4 → TurnipZ v0.5.0 → TurnipZ v0.6.0, measured with Eden's FPS counter.

![TurnipZ v0.6.0 FPS comparison, Adreno 650 (Retroid Pocket 5)](_TurnipZ_v0.6.0_02-adreno650-fps.png)

· Zelda: Breath of the Wild: 15.6 → 18.1 → 26.2 → 28.1 FPS (+7% vs v0.5.0)

· Xenoblade Chronicles 2: 17.5 → 19.3 → 24.3 → 25.6 FPS (+5% vs v0.5.0)

· Mario Kart 8 Deluxe: 26.1 → 33.7 → 56.2 → 59.9 FPS (+7% vs v0.5.0)

· [1.25x docked, 1350p] Super Mario Odyssey: 28.7 → 32.5 → 50.5 → 56.8 FPS (+12% vs v0.5.0)

Why such high resolutions? They work as a stress test: I raised the resolution until none of the other three drivers reached the game's FPS limit, so the difference can be seen. At 1x, v0.6.0 runs every game shown here at its full 30 or 60 FPS.


## ZSR: TurnipZ Super Resolution
Set Eden to 0.5x and the game draws its 3D scene with only 25% of the pixels. ZSR rebuilds the full-resolution image by combining real pixels from several consecutive frames, and keeps menus and text at full resolution. It does not generate frames.

· Compared with native 1x on the same driver: 19% less GPU work and 3.8 °C cooler on average on the AYN Thor, and 26% less GPU work and 6.0 °C cooler on the Retroid Pocket 5.

· Image quality: with the camera still, 97.0% similar to native 1x on average, against 90.8% at 0.5x without ZSR (SSIM, AYN Thor captures). Native 1x still looks better, especially in motion and on moving characters.

· This is its first version, so some games may show problems I haven't seen yet.

![What is ZSR](_TurnipZ_v0.6.0_03-what-is-zsr.png)

One detail from each of eight games on the AYN Thor: 0.5x without ZSR, 0.5x with ZSR and native 1x.

![ZSR, one detail from each game (AYN Thor)](_TurnipZ_v0.6.0_15-zsr-one-detail-per-game.png)

GPU work per frame at 1080p docked, v0.5.0 at native 1x, v0.6.0 at native 1x and v0.6.0 with ZSR at 0.5x. Lower is better. Compared with v0.6.0 at native 1x, ZSR needs 9.0% to 29.1% less GPU work on the Adreno 740, and 15.4% to 37.6% less on the Adreno 650.

![GPU work per frame with ZSR, Adreno 740 (AYN Thor)](_TurnipZ_v0.6.0_13-adreno740-zsr-gpu-work.png)

![GPU work per frame with ZSR, Adreno 650 (Retroid Pocket 5)](_TurnipZ_v0.6.0_14-adreno650-zsr-gpu-work.png)

ZSR comes in a separate package, TurnipZ-0.6.0-ZSR.zip. Its source code is published with the release: [TurnipZ-0.6.0-ZSR-source.zip](https://github.com/AlexSanz0902/turnip-sd865-z/releases/download/v0.6.0/TurnipZ-0.6.0-ZSR-source.zip).


## Device Compatibility

**Status Legend:**
🟢🟢 Optimal | 🟢 Compatible | 🟡 Secondary | 🟠 Secondary | 🔴 Unsupported

| Status | Support Tier | GPU Architecture | Target SoCs / Examples | Verified Handhelds & Devices |
| :---: | :--- | :--- | :--- | :--- |
| 🟢🟢 | **Primary (Tested)** | **Adreno 650** & **Adreno 740** | Snapdragon 865, 865+, 870 & Snapdragon 8 gen 2 | Retroid Pocket 5, RP Mini, RP Flip 2, Ayn Thor, Ayn Odin 2, RP 6, RP Nova 
| 🟡 | **Secondary** | **Adreno A6xx & Adreno A7xx (Gen 1/2)** | Snapdragon 845, 855, 860, 888, 7c+, Snapdragon 8 Gen 1/2, 7+ Gen 2
| 🟠 | **Secondary** | **Adreno A7xx (Gen 3 / G3x)** | Snapdragon 8 Gen 3, 8s Gen 3, G3x Gen 2
| 🔴 | **Unsupported** | **Adreno A8xx  / Others** | Snapdragon 8 Elite, Mali, Xclipse

### Emulator Compatibility

| Status | Emulator |
| :---: | :--- |
| 🟢🟢 | **Eden**
| 🟢 | **Citron / Other Yuzu Forks, HakuX**
| 🟠 | **DroidDeck, Vita3k, WatermelonDS, WinNative, ARMMSX2, ARMSX3, Cemu, Dolphin**
| 🔴 | **Winlator, Gamehub, Other Windows Compatibility Layers**

## FAQ
**What is the recommended setup?**

It was validated on Eden v0.2.0-rc2 on the Retroid Pocket 5 (Snapdragon 865, GPU overclocked to 905 MHz, stock is 587 MHz) and on the AYN Thor (Snapdragon 8 Gen 2, stock GPU clock, up to 680 MHz). Devices with lower clocks or less raw power will see proportionally lower performance. Some games may still need specific emulator settings, a custom resolution or other workarounds. That is separate from the driver.

**How do I use ZSR?**

Install TurnipZ-0.6.0-ZSR.zip from Eden's GPU driver manager without unzipping it, set the resolution to 0.5x (360p/540p) and start the game. At 1x or higher ZSR stays off and you get the standard driver. You can keep both packages installed and choose one per game. The README inside the package explains the rest.

**Can I use it outside of Eden or with other emulators?**

Officially, it has only been validated on Eden v0.2.0-rc2. It should work on other Switch emulators, possibly with bugs or graphical glitches. With previous versions, community members also reported some success with ArmSX2, Haku X, Azahar, GameNative and ArmSX3. Other platforms and emulators, such as Winlator, GameHub, Dolphin, etc. remain untested.

**Does it work on other devices?**

TurnipZ and ZSR are compatible with Adreno GPUs and were tested on the Adreno 650 (Retroid Pocket 5, Retroid Pocket Mini, Retroid Pocket Flip 2, AYN Thor Lite) and the Adreno 740 (AYN Thor, Retroid Pocket 6, Retroid Pocket Nova, AYN Odin 2 [all iterations and versions]). The test devices were the Retroid Pocket 5 and the AYN Thor; the others share the same GPU and should behave the same. Other Adreno 6XX and 7XX GPUs (e.g. 618, 640, 660, 722, 730, 750) should see some benefits too, but they weren't tested for v0.6.0 and may show graphical glitches or performance issues that the Adreno 650 and 740 won't have.

**How do I report crashes or visual glitches?**

First, please try other Turnip drivers, a different resolution and the latest version of Eden (or your emulator). Some problems come from the emulator or happen with every Turnip driver. If the problem only happens with TurnipZ, open an issue on GitHub with a description, the game, the scene, your device and a screenshot.

## License
TurnipZ is based on Mesa and released under the MIT license: see [LICENSE](LICENSE). ZSR is released under the GPL-3.0 license: the full text is included in its package and in its source code.

## Credits
Thanks to the Mesa project, the freedreno/Turnip developers, StevenMXZ, the Eden team, Weab-chan, K11MCH1, MrPurple666, The412Banner, nckstwrt, the NetherSX2-Turnip team, Tranquility6789, libadrenotools, HomuHomu833 and chaotic-cx.

Analysis and code changes were AI-assisted (Claude by Anthropic).

