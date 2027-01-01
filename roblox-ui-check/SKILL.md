---
name: roblox-ui-check
description: Checks a Roblox game's UI on computer, phone and tablet screens through Roblox Studio MCP tools. Simulates each device, takes screenshots, and measures the live UI for buttons that are cut off, overlapping, too small to tap, under the notch or on top of the jump button, and for text that does not fit. Use whenever the user asks to check, test or fix a Roblox HUD, menu, shop, inventory or button on mobile, tablet, iPad or PC, says the UI looks wrong or broken on some screen, or has just finished building UI.
---

# Roblox UI check

UI is usually built on one computer screen, then breaks on a phone. Screenshots alone miss small faults and measurements alone miss ugly ones, so use both on every device.

Reply in the user's language, in plain words.

Tool names below are from the Roblox Studio MCP server. If yours are named differently, use the equivalents. If `list_roblox_skills` offers a device simulator skill, load it: it has the current simulator API and the full steps for restoring Studio's settings.

## 1. Prepare

- Pick the place with `list_roblox_studios` and check `get_studio_state`. If the user is in a playtest, ask before stopping it.
- Decide which screens to check. If the user named one, check that. Otherwise check the HUD plus the main menus, and say which you chose.
- Read `StarterGui.ScreenOrientation`. Skip portrait if the game is landscape only, and the reverse.
- Save the simulator state before changing it, using [references/devices.md](references/devices.md).

## 2. Check each device

Use at least these, chosen from the live device list as [references/devices.md](references/devices.md) explains:

1. **Computer:** a normal desktop or laptop size
2. **Small phone:** the smallest phone in the list, where most faults appear
3. **Phone with a notch:** a recent iPhone
4. **Tablet:** a recent iPad, which is squarer than the others

Start Play, because many games build their UI with scripts. Then for each device:

1. Switch to it and wait for the layout to settle.
2. Open the screen the way a player would, with `user_mouse_input`. Click by instance path, because screenshot pixels and viewport coordinates can differ in scale.
3. Take a `screen_capture` of the `Client` view and look at it.
4. Run the script in [references/ui-audit.md](references/ui-audit.md) on `Client`.
5. Compare the two. Report a measured issue only if the screenshot or the code backs it up, and look for what the script cannot see: contrast, crowding, empty space, covered panels.

UI that adapts only once at startup can look wrong after a live switch but fine for a real player. If a layout looks broken, stop and start Play again with that device already active before you report it.

## 3. Report

Lead with the answer: which devices are fine and which are not. Then use a table with one row per issue, worst first:

| Device | Screen | Problem | Fix |
|---|---|---|---|

Order by harm to the player: cannot press or close something, cannot read something, then looks untidy. Give the object's path so it can be found.

Finish with what was not checked. The simulator shows size, shape and safe areas. It does not prove how the game feels on a real phone: finger reach, speed, the on-screen keyboard.

## 4. Fix, only if asked

If the user asked only for a check, stop at the report and offer to fix.

Before editing, copy the ScreenGui or script into a dated folder in `ServerStorage`, or use the `roblox-safe-edit` skill if it is installed. Make the smallest change that works:

| Problem | Usual fix |
|---|---|
| Cut off on small screens | Use Scale instead of Offset for size and position, with `AnchorPoint` on the edge it belongs to |
| Too big or too small across devices | `UIScale` or `UISizeConstraint` with sensible limits |
| Shape stretches on tablets | `UIAspectRatioConstraint` |
| Items pile up | `UIListLayout` with `Wraps`, or `UIGridLayout` in a `ScrollingFrame` |
| Under the notch | `ScreenInsets = DeviceSafeInsets` on the ScreenGui, with full-screen backgrounds in a separate ScreenGui |
| Hard to tap | At least 44 px on the shortest side, with space between buttons |
| On the jump button or thumbstick | Move it, or hide the movement controls while a full-screen menu is open |
| Text does not fit | Widen the box or wrap the text. Use `TextScaled` with a `UITextSizeConstraint` so it cannot become tiny |

Do not detect phones by screen size or `TouchEnabled` to choose button prompts, because a computer can have a touchscreen. Use `UserInputService.PreferredInput`.

Then repeat step 2 on **every** device, not only the one that was broken: a phone fix often breaks the computer layout.

## 5. Put Studio back

Stop Play if you started it, and restore the simulator as in [references/devices.md](references/devices.md). Tell the user about any setting you could not restore.

If you changed the place, say whether it is saved. Save only when the user asks, and never publish on your own.
