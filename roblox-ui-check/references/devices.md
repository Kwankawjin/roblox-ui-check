# Simulating devices

`StudioDeviceSimulatorService` controls Studio's Device Simulator. Call it with `execute_luau` on `Edit` when not playing, or `Client` during Play. Changing devices from `Server` fails.

If the service is missing in the user's Studio, ask them to pick the device from the Device Simulator on the toolbar, then carry on with the screenshot and the audit.

## Save the current state

Run on `Edit` before the first switch, and keep the output.

```lua
local sim = game:GetService("StudioDeviceSimulatorService")
local rendering = settings().Rendering
local device = sim:GetDeviceAsync()
local out = { "device=" .. device,
	"edit quality=" .. tostring(rendering.EditQualityLevel),
	"play quality=" .. tostring(rendering.QualityLevel) }
if device ~= "default" then
	table.insert(out, "resolution=" .. tostring(sim:GetResolutionAsync()))
	local ok, orientation = pcall(function() return sim:GetOrientationAsync() end)
	table.insert(out, "orientation=" .. (ok and tostring(orientation) or "none"))
end
return table.concat(out, "\n")
```

`default` means no device is being simulated.

## List the devices

The list changes between Studio versions, so read it instead of guessing IDs.

```lua
local sim = game:GetService("StudioDeviceSimulatorService")
local out = {}
for _, id in ipairs(sim:GetDeviceListAsync()) do
	local info = sim:GetDeviceInfoAsync(id)
	table.insert(out, string.format("%s | %s | %s | %dx%d%s", id, info.Name, info.DeviceForm.Name,
		info.Width, info.Height, info.IsCustom and " | custom" or ""))
end
return table.concat(out, "\n")
```

Skip custom devices unless the user asks for them. The smallest phone is the one with the lowest height in landscape. Check the name as well as the form: TVs can be listed as `Tablet`.

## Switch

Replace the ID with one from the list.

```lua
local sim = game:GetService("StudioDeviceSimulatorService")
sim:SetDeviceAsync("iphone_17_pro")
task.wait(1)
return tostring(sim:GetOrientationAsync()) .. " " .. tostring(sim:GetResolutionAsync())
```

Phones and tablets share one stored orientation. Write down the value returned by the **first** switch to a phone or tablet: that is the user's own setting. To change it (phones and tablets only, others give an error):

```lua
local sim = game:GetService("StudioDeviceSimulatorService")
sim:SetOrientationAsync(Enum.ScreenOrientation.LandscapeRight) -- or Portrait
task.wait(1)
return tostring(sim:GetResolutionAsync())
```

Check that the returned size is the device you wanted before trusting a screenshot. It stays in landscape form even in portrait, so for the real shape read the first line of the audit. Do not use `Camera.ViewportSize` for this: on phones it can be smaller than the screen, because it leaves out the notch area.

## Restore

1. If you changed the orientation, set the user's value back while a phone or tablet is still active.
2. If the saved device was `default`, call `sim:StopSimulationAsync()`. Otherwise call `sim:SetDeviceAsync(<saved id>)`.
3. Run the save script again and compare. Switching devices can also change graphics quality, so report any difference to the user.
