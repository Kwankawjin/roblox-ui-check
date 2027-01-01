# UI audit script

Run with `execute_luau` on the `Client` datamodel during Play, once per device and per open screen. It only reads the UI and changes nothing.

```lua
local MAX_LINES = 40
local MIN_TOUCH = 44 -- pixels, smallest comfortable tap size
local MIN_TEXT = 12 -- pixels, line height of roughly TextSize 8

local GuiService = game:GetService("GuiService")
local UserInputService = game:GetService("UserInputService")
local playerGui = game:GetService("Players").LocalPlayer.PlayerGui
local touch = UserInputService.TouchEnabled

-- AbsolutePosition and GetInsetArea share the same origin.
local screen = GuiService:GetInsetArea(Enum.ScreenInsets.None)
local safe = GuiService:GetInsetArea(Enum.ScreenInsets.DeviceSafeInsets)

local issues, buttons, checked = {}, {}, 0
local function pathOf(object)
	return string.sub(object:GetFullName(), #playerGui:GetFullName() + 2)
end
local function add(rank, kind, object, detail)
	table.insert(issues, { rank = rank, text = kind .. " | " .. pathOf(object) .. " | " .. detail })
end
local function rectOf(object)
	local p, s = object.AbsolutePosition, object.AbsoluteSize
	return { x0 = p.X, y0 = p.Y, x1 = p.X + s.X, y1 = p.Y + s.Y }
end
local function fromRect(r)
	return { x0 = r.Min.X, y0 = r.Min.Y, x1 = r.Max.X, y1 = r.Max.Y }
end
local function cut(a, b)
	return { x0 = math.max(a.x0, b.x0), y0 = math.max(a.y0, b.y0), x1 = math.min(a.x1, b.x1), y1 = math.min(a.y1, b.y1) }
end
local function area(r)
	return math.max(0, r.x1 - r.x0) * math.max(0, r.y1 - r.y0)
end
local screenRect, safeRect = fromRect(screen), fromRect(safe)

-- clip: the area where this object can be seen. scrolls: inside a ScrollingFrame.
local function visit(object, clip, scrolls, gui)
	if object:IsA("GuiObject") then
		if not object.Visible or (object:IsA("CanvasGroup") and object.GroupTransparency >= 1) then
			return
		end
		checked += 1
		if checked % 1000 == 0 then
			task.wait()
		end
		local rect = rectOf(object)
		local full = area(rect)
		local isButton = object:IsA("GuiButton") and object.Active
		local hasText = (object:IsA("TextLabel") or object:IsA("TextButton") or object:IsA("TextBox"))
			and object.Text ~= "" and object.TextTransparency < 1
		local backdrop = full >= area(screenRect) * 0.6

		if full > 0 and (isButton or hasText) and not backdrop then
			local seen = cut(rect, clip)
			local ratio = area(seen) / full
			if ratio < 0.98 and not scrolls then
				add(isButton and 1 or 2, "CUT OFF", object, string.format("%d%% visible", ratio * 100))
			elseif isButton and not scrolls and area(cut(rect, safeRect)) / full < 0.98 then
				add(1, "UNDER NOTCH", object, "outside the device safe area")
			end
			if ratio > 0 and hasText then
				if not object.TextFits then
					add(2, "TEXT CUT", object, string.format("%q", string.sub(object.Text, 1, 30)))
				elseif object.TextBounds.Y > 0 and object.TextBounds.Y < MIN_TEXT then
					add(3, "TINY TEXT", object, string.format("%.0f px high", object.TextBounds.Y))
				end
			end
			if ratio > 0 and isButton then
				local w, h = object.AbsoluteSize.X, object.AbsoluteSize.Y
				if touch and math.min(w, h) < MIN_TOUCH then
					add(2, "SMALL BUTTON", object, string.format("%.0fx%.0f px", w, h))
				end
				table.insert(buttons, { object = object, rect = seen, gui = gui })
			end
		end

		if object:IsA("ScrollingFrame") then
			scrolls = true
		end
		if object.ClipsDescendants then
			clip = cut(clip, rect)
		end
	end
	for _, child in ipairs(object:GetChildren()) do
		if child:IsA("GuiObject") or child:IsA("Folder") then
			visit(child, clip, scrolls, gui)
		end
	end
end

for _, gui in ipairs(playerGui:GetChildren()) do
	if gui:IsA("ScreenGui") and gui.Enabled and gui.Name ~= "TouchGui" then
		visit(gui, screenRect, false, gui)
	end
end

-- Roblox's own jump button and thumbstick. The thumb area around the stick is
-- large and invisible, so buttons there are only counted in one line.
local controls, thumbArea, inThumbArea = {}, nil, {}
local touchGui = playerGui:FindFirstChild("TouchGui")
if touch and touchGui and touchGui.Enabled then
	for _, item in ipairs(touchGui:GetDescendants()) do
		if item:IsA("GuiObject") and item.Visible then
			if item.Name == "JumpButton" or item.Name == "ThumbstickStart" or item.Name == "ThumbstickFrame" then
				table.insert(controls, item)
			elseif item.Name == "DynamicThumbstickFrame" then
				thumbArea = rectOf(item)
			end
		end
	end
end

for i, a in ipairs(buttons) do
	local areaA = area(a.rect)
	for _, control in ipairs(controls) do
		if area(cut(a.rect, rectOf(control))) > areaA * 0.1 then
			add(1, "ON TOUCH CONTROLS", a.object, control.Name)
		end
	end
	if thumbArea and area(cut(a.rect, thumbArea)) > areaA * 0.5 then
		table.insert(inThumbArea, a.object.Name)
	end
	for j = i + 1, #buttons do
		local b = buttons[j]
		if a.gui == b.gui and not a.object:IsAncestorOf(b.object) and not b.object:IsAncestorOf(a.object) then
			local smaller = math.min(areaA, area(b.rect))
			if smaller > 0 and area(cut(a.rect, b.rect)) > smaller * 0.15 then
				add(1, "BUTTONS OVERLAP", a.object, "with " .. pathOf(b.object))
			end
		end
	end
	if i % 50 == 0 then
		task.wait()
	end
end

table.sort(issues, function(x, y)
	if x.rank ~= y.rank then
		return x.rank < y.rank
	end
	return x.text < y.text
end)
local out = { string.format("screen %.0fx%.0f | touch %s | input %s | %d objects, %d buttons | %d issues",
	screen.Width, screen.Height, tostring(touch), UserInputService.PreferredInput.Name, checked, #buttons, #issues) }
for i = 1, math.min(#issues, MAX_LINES) do
	table.insert(out, issues[i].text)
end
if #issues > MAX_LINES then
	table.insert(out, "... " .. (#issues - MAX_LINES) .. " more")
end
if #inThumbArea > 0 then
	table.insert(out, "NOTE | in the thumbstick area: " .. table.concat(inThumbArea, ", ", 1, math.min(#inThumbArea, 8)))
end
return table.concat(out, "\n")
```

## Reading the result

Each line is a lead, not a verdict. Confirm it in the screenshot before reporting it.

| Line | Meaning | Often harmless when |
|---|---|---|
| `CUT OFF` | Part of a button or text is outside the screen or its frame | It is sliding in, or a closed panel is parked off screen |
| `UNDER NOTCH` | A button sits outside the device safe area | Only a decorative edge is outside |
| `BUTTONS OVERLAP` | Two buttons in one ScreenGui share space | One is an invisible click area on purpose |
| `ON TOUCH CONTROLS` | A button covers the jump button or the thumbstick | The game hides movement controls on that screen |
| `TEXT CUT` | The text does not fit its box | Never for text players must read |
| `SMALL BUTTON` | Under 44 px on a touch device | A larger parent is the real button |
| `TINY TEXT` | The text is under 12 px high, line spacing included | It is decoration |
| `NOTE` | Buttons in the large area where a thumb can start moving the character | They are far from the stick or rarely used |

The script does not see: images with text in them, contrast, rotated objects (it uses the unrotated box), BillboardGui and SurfaceGui, a button covered by a panel in another ScreenGui, or items scrolled out of view. Use the screenshots for these.
