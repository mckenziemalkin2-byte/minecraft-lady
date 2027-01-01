# Mira • Lantern Trails 1.8.1
A Fabric companion for Minecraft Java 26.3. Mira is a 27-year-old cartographer with a copper braid, a teal bikini and an optional nude skin and a fondness for impossible maps.

## Start
In Prism Launcher choose Add Instance → Import, then select Mira-Prism-26.3.zip. Use Java 25. The pack includes Fabric API and the mod. For an existing Fabric 0.20.1 instance with Fabric API 0.170.0+26.3, add just Mira-26.3.jar to its mods folder. Back up existing worlds before adding mods.

Enter a world and type **/mira call**. Walk a few blocks to give her room. Right-click Mira to open her menu. Choose the 18+ option once if you are an adult and want to see the nine position buttons. Choose a position to start immediately. Sneak and right-click toggles waiting. No cheats needed.

| Command after /mira | Effect |
| --- | --- |
| call, follow, wait, dismiss | Recall her, travel, stay put, or leave. Use call after changing dimensions or if she gets stuck. |
| talk | Hear a line from Mira's travel journal. |
| gift | Give the item in your main hand. Poppies and apples add one heart, emeralds and amethyst shards add two, diamonds add three. Maximum six. |
| hug | Available immediately. At three, Mira also restores half a heart every ten seconds within five blocks. |
| romance | Optional 18+ setting, off by default. Choose adult to opt in. Use friends to turn it off. |
| date | Choose an optional riverside or hilltop story. |
| stay | Open the position menu after opting in. |

## In-world animations

Stand on flat ground with two clear blocks on each side. /mira hug and /mira kiss have their own paired poses. For the optional adult interaction, enable romance with /mira adult if you are 18 or older. Right-click Mira to choose Mira on top (facing your head), Missionary, Standing, Reverse, Seated, Side cuddle, From behind, Lap or Prone. These work at zero hearts without a date. Use the outfit button to change between the nude skin and bikini. Your local outfit preference is stored in config/mira-outfit.txt.

The mod uses the player model and skin Minecraft has loaded for you. The camera switches to third person. Press V and choose First person for the pose camera or Third person to orbit. F5 also cycles the normal camera modes. Mouse movement changes the view. Hold Sneak to stop. The pose camera hides your own head and item overlay, uses offsets for close poses and checks for walls. Extreme sizes, tight spaces and looking directly into a model can cause clipping. All poses loop without a timer. Press V while playing to switch positions without stopping. Drag Speed from 0.25× to 3× while the pose runs. Click 1× to reset. Speed carries over to the next pose during the same session. The server sends the speed and elapsed animation time to eligible observers. Click Resume or press Escape to return to the current loop. Sneak or the Stop button ends the pose for everyone. Rebind V under Controls → Key Binds → Miscellaneous → Mira • Switch position. Moving away, riding, sleeping, dying or losing the companion ends the session. Armor, capes and held items are hidden visually during the pose. Your inventory stays intact.

Mira has a custom 3D bust and hips with spring motion on both outfits. Other player skins retain their normal shape. The animation uses Minecraft’s rigid limbs and skin layers. The world continues running and hitboxes stay at the actual entity positions. Uneven terrain and tight rooms can cause clipping. Dates are still told through chat.

Travel uses straight-line following with a catch-up teleport. Each player has their own companion. Dismiss her before removing the mod.

## Body controls

While a pose is playing, press V. Outside a pose, right-click Mira and choose Body sliders. Drag Bust size, Hip size and Penis size between 50% and 180%. Bust jiggle and Hip jiggle each range from 0% (off) to 200%. Reset all restores all five defaults. The More button returns to the other actions.

The server saves settings per owner and applies them again when Mira is recalled. Nearby modded clients receive updates as you adjust them. Each viewer keeps their own outfit selection. The nude outfit includes additional pixel details. An adult player attachment follows the initiating avatar only during opted-in adult poses. Its color samples the avatar's arm texture, which can vary with custom skins.

## Multiplayer

Install the same Mira 1.8.1 JAR and Fabric API 0.170.0+26.3 on the Fabric 26.3 server and on each client. Replace earlier versions. Restart the server and clients. The Prism ZIP is for clients. For a LAN world the host’s instance runs the server.

Nearby players within 48 blocks who have both entities loaded can see hugs and kisses. For the adult interaction, observers aged 18+ must also enable /mira adult. Use /mira friends to turn it off. Each viewer chooses the outfit locally. These are per-player settings. Nearby players joining an animation see the current pose, and only the initiating player gets a camera change. Sneaking ends the paired animation for everyone.

## Build on Windows
Start a Minecraft 26.3 Fabric instance once in Prism Launcher with Fabric Loader 0.20.1 and Fabric API 0.170.0+26.3 installed. Use Prism's Java 25 JDK. Run ./build.ps1 in PowerShell from the source folder. Pass -Prism and -Api for custom data and Fabric API paths. The prebuilt texture is included. Run java Skin.java to regenerate Mira’s texture before rebuilding.
