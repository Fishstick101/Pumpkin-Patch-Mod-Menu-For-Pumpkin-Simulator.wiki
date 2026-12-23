# Modding Pumpkin Simulator: Notes and Lessons

These notes come from building **Pumpkin Patch Mod Menu**, a UE4SS Lua mod for Pumpkin Simulator. They cover setup, what works, what doesn't, and known issues. Tested on **UE4SS v4.0.0**. Single player only.
## Download Mirrors for Pumpkin Patch Mod Menu

- **ModDB:** https://www.moddb.com/mods/pumpkin-patch-mod-menu
- **GitHub:** https://github.com/Fishstick101/Pumpkin-Patch-Mod-Menu-For-Pumpkin-Simulator
- **itch.io:** https://fishstick101.itch.io/pumpkin-patch-mod-menu-for-pumpkin-simulator
- **Nexus Mods:** Coming soon (pending game page approval)
- **Thunderstore:** Coming soon (game support requested for mod manager installs)

## Setup

- **Install folder:** `PumpkinSimulator\Binaries\Win64\`
- **Loader:** `dwmapi.dll` sits next to the game executable and loads `ue4ss\UE4SS.dll`.
- **Mod location:** `ue4ss\Mods\<ModName>\Scripts\main.lua`
- **Enabling a mod:** place an empty `enabled.txt` inside `ue4ss\Mods\<ModName>\`.
- **Mod list:** `ue4ss\Mods\mods.txt` should exist, even if it's empty.
- **Shared helpers:** `ue4ss\Mods\shared\UEHelpers\UEHelpers.lua`, loaded with `require("UEHelpers")`.
- **Log file:** `Win64\ue4ss\UE4SS.log`. This is the first place to check. Our mod prints `[PumpkinPatch] Ready` when it has found the player's pumpkin.
- **Settings:** `ue4ss\UE4SS-settings.ini`. We set `bUseUObjectArrayCache = false` and `EnableHotReloadSystem = 0`.

## APIs That Work

| Area | Calls |
|---|---|
| Input and timing | `RegisterKeyBind`, `LoopAsync`, `ExecuteWithDelay`, `ExecuteInGameThread` |
| Hooks | `RegisterHook("/Script/Engine.PlayerController:ClientRestart", ...)` |
| Finding objects | `FindFirstOf`, `FindAllOf`, `StaticFindObject`, `StaticConstructObject` |
| Helpers | `UEHelpers.GetWorld()`, `UEHelpers.GetPlayerController()`, `UEHelpers.GetKismetSystemLibrary()` |
| Movement | `K2_GetActorLocation`, `K2_SetActorLocation`, `K2_AddActorWorldRotation` |
| Spawning | `SpawnActor` of `/Script/Engine.StaticMeshActor`, `SetStaticMesh` (copy the player's mesh), `SetSimulatePhysics(true)` for gravity |
| Time | `WorldSettings.TimeDilation` |
| Console | `KismetSystemLibrary:ExecuteConsoleCommand(world, cmd, pc)`, for example `open World5?listen` |
| UI (UMG) | `UMG Default__WidgetBlueprintLibrary:Create(world, UserWidgetClass, pc)`, `WidgetTree`, `CanvasPanel`, `TextBlock`, `Border`, `AddToViewport`, `SetVisibility`, `SetText(FText(...))`, `SetColorAndOpacity`, `SetPosition`, `SetSize`, `SetBrushColor` |

## Things That Don't Work

- **`IsInputKeyDown`** crashes the engine. `pcall` cannot catch it. Use a timed key-grace window instead.
- **`ConsoleCommand` on PlayerController** errors. Use the `KismetSystemLibrary` route above.
- **`ReceiveDrawHUD`** never fires in this game.
- **`comp:RecreatePhysicsState()`** did not work for us.
- **`WidgetTree:ConstructWidget`** errors. Use `StaticConstructObject` for widgets.
- **`GetActorBounds`** is not in this build.
- **`label:SetFont({ Size = 13 })`** silently hides the text. Leave the default font.
- **Rocks and scatter meshes have no collision body** (`hasBody=false`). Scripts can't make them solid. A spawned sphere as a blocker gave no clear result.

## Multiplayer Findings

- `open World5?listen` successfully hosts a session.
- A second client joining caused "Couldn't spawn player", and the host was sent back to the main menu.
- Replication test on the host's pumpkin: `auth=true replicated=false`.
- Multiplayer is not supported by this mod. It was not pursued further.

## The Player Character

- **Player pawn:** the log reports the player as `BP_WorldPlayer_C`, with `CharacterMovement` present. The game's own movement is not used for the rolling pumpkin.
- **Rolling pumpkin:** the mod finds the pumpkin mesh at startup. It looks for `StaticMeshActor_1`, or falls back to the nearest static mesh within 600 units of the camera. A `[PumpkinPatch] Ready` line in the log means it was found.
- **Movement:** the mod moves the pumpkin actor directly with `K2_SetActorLocation`, and turns it with `K2_AddActorWorldRotation`. Roll speed and time speed are adjustable from the menu.
- **Camera follow:** when enabled (F2), the pawn is placed behind the pumpkin at a fixed offset, about 260 units back and 100 units up.
- **Jump and gravity:** the mod applies its own jump velocity (22) and gravity. Normal gravity is 2.4, and low gravity (F8) is 0.8. Fall speed is capped at -60 normally and -20 in low gravity.
- **Pumpkin size:** the collision radius used for movement is 120 units.
- **Clones:** F5 spawns a static mesh copy of the pumpkin, with simulated physics so it falls and rests under gravity.
- **Multiplayer:** the pawn is replicated in the host session, but the pumpkin is not (`auth=true replicated=false`), so clones and movement do not sync to other players.


## Stability Notes

- `pcall` only catches Lua errors. Native engine crashes still take the game down.
- Avoid hot reload while testing. Restart the game instead.
- Set time back to 1x before changing levels. High time speed during a level change caused problems.
- Keep per-frame work small. The final mod uses a 16 ms movement loop, a 1000 ms menu refresh, and a 60 s rock scan.
- Use a level token so callbacks from an old level stop running after a level change.
- Track objects you spawned, and skip any that no longer exist.
- Reported: the game can crash when it is closed. This has not been confirmed as happening with the mod removed.

## Not Yet Verified

- **Skin changes:** `CreateDynamicMaterialInstance(0)` and `SetVectorParameterValue("Color", ...)` are written but not confirmed in-game.

## Credits

UE4SS by the UE4SS-RE team: https://github.com/UE4SS-RE/RE-UE4SS (MIT License)