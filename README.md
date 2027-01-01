# Mira • Lantern Trails 1.1.0
A Fabric companion for Minecraft Java 26.3. Mira is a 27-year-old cartographer with a copper braid, a teal coat and a fondness for impossible maps.

## Start
In Prism Launcher choose Add Instance → Import, then select Mira-Prism-26.3.zip. Use Java 25. The pack includes Fabric API and the mod. For an existing Fabric 0.20.1 instance with Fabric API 0.170.0+26.3, add just Mira-26.3.jar to its mods folder. Back up existing worlds before adding mods.

Enter a world and type **/mira call**. Walk a few blocks to give her room. Type **/mira** or right-click Mira, then press T to click the chat choices. Sneak and right-click toggles waiting. No cheats needed.

| Command after /mira | Effect |
| --- | --- |
| call, follow, wait, dismiss | Recall her, travel, stay put, or leave. Use call after changing dimensions or if she gets stuck. |
| talk | Hear a line from Mira's travel journal. |
| gift | Give the item in your main hand. Poppies and apples add one heart, emeralds and amethyst shards add two, diamonds add three. Maximum six. |
| hug | Available at two hearts. At three, Mira also restores half a heart every ten seconds within five blocks. |
| romance | Optional 18+ setting, off by default. Choose adult to opt in. Use friends to turn it off. |
| date | At four hearts, choose a riverside or hilltop story. Kiss becomes available after starting a date. |
| stay | At six hearts after a date, choose yes within 20 seconds for a 12-second animated scene, or cancel. |

Dates, hugs and kisses use text and heart particles. The optional 18+ stay scene shows Mira and a fixed adult partner in a pixel-art bedroom animation. It plays locally after /mira yes with the HUD enabled. The world continues running. Choose a safe spot. Hold Sneak to skip. Taking damage also ends playback. Travel uses straight-line following with a catch-up teleport. The mod is designed for single-player. For multiplayer, use the same mod and dependencies on the server and clients. Each player has their own companion. Dismiss her before removing the mod.

## Build on Windows
Start a Minecraft 26.3 Fabric instance once in Prism Launcher with Fabric Loader 0.20.1 and Fabric API 0.170.0+26.3 installed. Use Prism's Java 25 JDK. Run ./build.ps1 in PowerShell from the source folder. Pass -Prism and -Api for custom data and Fabric API paths. The prebuilt texture is included. Run java Skin.java to regenerate the skin and java Lantern.java to render the three animation sheets before rebuilding.


