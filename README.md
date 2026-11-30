# TurnipZ

Modified Mesa Turnip Vulkan driver focused on boosting emulation performance and stability on Adreno GPUs: tuned for the Adreno 650 (Snapdragon 865) and, since v0.5.0, the Adreno 740 (Snapdragon 8 Gen 2); Other A6xx and A7xx GPUs should work but are untested.

## FAQ

**Status Legend:**
🟢🟢 Optimal | 🟢 Compatible | 🟡 Secondary support or needs more testing | 🟠 Lightly tested; Titles may exhibit rendering glitches. | 🔴 Unsupported or broken

### Device Compatibility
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

## Credits

Thanks to the Mesa project, the freedreno/Turnip developers, StevenMXZ, the Eden team, Weab-chan, K11MCH1, MrPurple666, The412Banner, nckstwrt, the NetherSX2-Turnip team, Tranquility6789, libadrenotools, HomuHomu833 and chaotic-cx.

Analysis and code changes were AI-assisted (Claude by Anthropic).

