# TurnipZ

Modified Mesa Turnip Vulkan driver focused on boosting emulation performance and stability on Adreno GPUs: tuned for the Adreno 650 (Snapdragon 865) and, since v0.5.0, the Adreno 740 (Snapdragon 8 Gen 2); Other A6xx and A7xx GPUs should work but are untested.



## Performance (v0.5.0)

### Adreno 740: AYN Thor (Snapdragon 8 Gen 2), docked at 1.5x (1620p)
Same scene in each game, v0.3.0 → v0.4.0 → v0.5.0, measured with Eden's FPS counter.

![TurnipZ v0.5.0 FPS comparison, Adreno 740 (AYN Thor)](_TurnipZ_v0.5.0_4Games_FPS_Thor_Adreno740.png)

· Zelda: Breath of the Wild: 25.0 → 25.6 → 30.0 FPS (+20.0% vs v0.3.0)

· Super Mario Odyssey: 51.8 → 52.4 → 59.9 FPS (+15.6% vs v0.3.0)

· [3x docked, 3240p] Super Smash Bros. Ultimate: 30.6 → 31.2 → 45.6 FPS (+49.0% vs v0.3.0)

· Splatoon 2: 51.8 → 53.7 → 59.9 FPS (+15.6% vs v0.3.0)

### Adreno 650: Retroid Pocket 5 (Snapdragon 865), docked at 1.25x (1350p)
Same scene in each game, v0.3.0 → v0.4.0 → v0.5.0, measured with Eden's FPS counter.

![TurnipZ v0.5.0 FPS comparison, Adreno 650 (Retroid Pocket 5)](_TurnipZ_v0.5.0_4Games_FPS_RP5_Adreno650.png)

· Zelda: Breath of the Wild: 25.6 → 26.2 → 29.3 FPS (+14.5% vs v0.3.0)

· Super Mario Odyssey: 48.1 → 52.5 → 59.9 FPS (+24.5% vs v0.3.0)

· [2x docked, 2160p] Super Smash Bros. Ultimate: 47.4 → 49.9 → 58.1 FPS (+22.6% vs v0.3.0)

· Splatoon 2: 43.1 → 43.7 → 48.7 FPS (+13.0% vs v0.3.0)


## Device Compatibility

**Status Legend:**
🟢🟢 Optimal | 🟢 Compatible | 🟡 Secondary support or needs more testing | 🟠 Lightly tested; Titles may exhibit rendering glitches | 🔴 Unsupported or broken

Primarily developed for the **Adreno A6xx** architecture, with secondary support for **A7xx**.

| Status | Support Tier | GPU Architecture | Target SoCs / Examples | Verified Handhelds & Devices |
| :---: | :--- | :--- | :--- | :--- |
| 🟢🟢 | **Primary (Tested)** | **Adreno 650** & **Adreno 740** | Snapdragon 865, 865+, 870 & Snapdragon 8 gen 2 | Retroid Pocket 5, RP Mini, RP Flip 2, Ayn Thor, Ayn Odin 2, RP 6, RP Nova 
| 🟡 | **Secondary** | **Adreno A6xx & Adreno A7xx (Gen 1/2)** | Snapdragon 845, 855, 860, 888, 7c+, Snapdragon 8 Gen 1/2, 7+ Gen 2
| 🟠 | **Secondary** | **Adreno A7xx (Gen 3 / G3x)** | Snapdragon 8 Gen 3, 8s Gen 3, G3x Gen 2
| 🔴 | **Unsupported** | **Adreno A8xx  / Others** | Snapdragon 8 Elite, SD 835, Mali, Xclipse

### Emulator Compatibility

| Status | Emulator |
| :---: | :--- |
| 🟢🟢 | **Eden / Eden Nightly**
| 🟢 | **Citron / Other Yuzu Forks, HakuX**
| 🟠 | **DroidDeck, Vita3k, WatermelonDS, WinNative, ARMMSX2, ARMSX3, Cemu, Dolphin**
| 🔴 | **Winlator, Gamehub, Other Windows Compatibility Layers**

## FAQ
What is the recommended setup?
It was validated on Eden v0.2.0-rc2 and Eden Nightly on the Retroid Pocket 5 (Snapdragon 865, GPU overclocked to 905 MHz, stock is 587 MHz) and on the AYN Thor (Snapdragon 8 Gen 2, stock GPU clock, up to 680 MHz). Devices with lower clocks or less raw power will see proportionally lower performance. Some games may still need specific emulator settings, a custom resolution or other workarounds. That is separate from the driver.

Does it work on other devices?
It is built for the Adreno 650 (Retroid Pocket 5, Retroid Pocket Mini, Retroid Pocket Flip 2, AYN Thor Lite) and the Adreno 740 (AYN Thor [all iterations and versions, except Lite], Retroid Pocket 6, Retroid Pocket Nova, AYN Odin 2 [all iterations and versions]). It was tested on the Retroid Pocket 5 and the AYN Thor; the other devices share the same GPU and should behave the same. Other Adreno 6XX and 7XX GPUs (e.g. 618, 640, 660, 722, 730, 750) should see some benefits too, but they weren't tested for v0.5.0 and may show graphical glitches or performance issues that the Adreno 650 and 740 won't have.

How do I report crashes or visual glitches?
First, please try other Turnip drivers, a different resolution and the latest version of Eden (or your emulator). Some problems come from the emulator or happen with every Turnip driver. If the problem only happens with TurnipZ, open an issue on GitHub with a description, the game, the scene, your device and a screenshot.

## Credits
Thanks to the Mesa project, the freedreno/Turnip developers, StevenMXZ, the Eden team, Weab-chan, K11MCH1, MrPurple666, The412Banner, nckstwrt, the NetherSX2-Turnip team, Tranquility6789, libadrenotools, HomuHomu833 and chaotic-cx.

Analysis and code changes were AI-assisted (Claude by Anthropic).

