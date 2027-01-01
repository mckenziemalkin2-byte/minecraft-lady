# Mira • Lantern Trails 1.2.0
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
| stay | At six hearts after a date, choose yes within 20 seconds for a 12-second in-world 3D interaction, or cancel. |

## In-world animations

Stand on flat ground with two clear blocks on each side. /mira hug and /mira kiss have their own paired poses. For the optional adult interaction, enable romance with /mira adult if you are 18 or older. Reach six hearts, choose /mira date, then /mira stay and /mira yes. Two diamonds will take you from zero to six hearts.

The mod uses the player model and skin Minecraft has loaded for you. The camera switches to third person. Move the mouse to orbit and hold Sneak to stop. Walking away, changing camera view, or taking damage also interrupts the animation. Armor, capes and held items are hidden visually during the pose. Your inventory stays intact.

The interaction uses Minecraft’s rigid limbs and skin layers. Other players do not see the paired animation. The world continues running and hitboxes stay at the actual entity positions. Uneven terrain and tight rooms can cause clipping. Dates are still told through chat.

Travel uses straight-line following with a catch-up teleport. The mod is designed for single-player. For multiplayer, use the same mod and dependencies on the server and clients. Each player has their own companion. Dismiss her before removing the mod.

## Build on Windows
Start a Minecraft 26.3 Fabric instance once in Prism Launcher with Fabric Loader 0.20.1 and Fabric API 0.170.0+26.3 installed. Use Prism's Java 25 JDK. Run ./build.ps1 in PowerShell from the source folder. Pass -Prism and -Api for custom data and Fabric API paths. The prebuilt texture is included. Run java Skin.java to regenerate Mira’s texture before rebuilding.
