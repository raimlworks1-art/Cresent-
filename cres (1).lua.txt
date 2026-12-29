-- Cresent UI library v3
-- Icons: Lucide asset IDs as published in dawid-scripts/Fluent (src/Icons.lua)

local Players = game:GetService("Players")
local HttpService = game:GetService("HttpService")
local RunService = game:GetService("RunService")
local TweenService = game:GetService("TweenService")
local UserInputService = game:GetService("UserInputService")

local Cresent = { Version = "10.0" }


local ICONS = {
	home = 10723407389, info = 10723415903, settings = 10734950309, user = 10747373176,
	users = 10747373426, x = 10747384394, minus = 10734896206, check = 10709790644,
	["chevron-down"] = 10709790948, bell = 10709775704, keyboard = 10723416765,
	sliders = 10734963400, code = 10709810463, monitor = 10734896881,
	smartphone = 10734963940, clock = 10709805144, wifi = 10747382504,
	activity = 10709752035, hash = 10723405975, play = 10734923549,
	power = 10734930466, eye = 10723346959, sword = 10734975486,
	shield = 10734951847, zap = 10723345749, star = 10734966248,
	search = 10734943674, ["map-pin"] = 10734886004, palette = 10734910430,
	sun = 10734974297, moon = 10734897102, edit = 10734883598,
	music = 10734905958, pause = 10734919336, shuffle = 10734953451,
	["skip-back"] = 10734961526, ["skip-forward"] = 10734961809,
	["repeat"] = 10734933966, ["repeat-1"] = 10734933826, ["volume-2"] = 10747375679,
	["grip-vertical"] = 10723405236, ["volume-x"] = 10747375880,
	circle = 10709798174, trash = 10747362393,
	["chevron-left"] = 10709791281, copy = 10709812159, plus = 10734924532,
	["alert-triangle"] = 10709753149, link = 10723426722, rocket = 10734934585, heart = 10723406885,
	["chevron-right"] = 10709791437,
}


-- The full Lucide set, loaded from Fluent's published list. Falls back to ICONS above.
local ICON_SOURCE = "https://github.com/dawid-scripts/Fluent/raw/refs/heads/master/src/Icons.lua"
local FULL = {}
pcall(function()
	local assets = loadstring(game:HttpGet(ICON_SOURCE))().assets
	if type(assets) == "table" then FULL = assets end
end)

function Cresent:GetIcons()
	local seen, names = {}, {}
	for key in pairs(FULL) do
		local short = string.gsub(key, "^lucide%-", "")
		seen[short] = true
		table.insert(names, short)
	end
	for key in pairs(ICONS) do
		if not seen[key] and next(FULL) == nil then table.insert(names, key) end
	end
	table.sort(names)
	return names
end

local THEMES = {
	Midnight = {
		Background = Color3.fromRGB(11, 14, 26), Element = Color3.fromRGB(21, 26, 44),
		Hover = Color3.fromRGB(30, 37, 61), Stroke = Color3.fromRGB(45, 54, 86),
		Text = Color3.fromRGB(232, 236, 250), Muted = Color3.fromRGB(136, 147, 184),
		Accent = Color3.fromRGB(122, 162, 255), OnAccent = Color3.fromRGB(8, 12, 30),
	},
	Ocean = {
		Background = Color3.fromRGB(8, 20, 24), Element = Color3.fromRGB(15, 33, 39),
		Hover = Color3.fromRGB(22, 46, 54), Stroke = Color3.fromRGB(35, 68, 78),
		Text = Color3.fromRGB(228, 246, 248), Muted = Color3.fromRGB(128, 168, 176),
		Accent = Color3.fromRGB(72, 214, 204), OnAccent = Color3.fromRGB(4, 28, 28),
	},
	Amethyst = {
		Background = Color3.fromRGB(18, 12, 28), Element = Color3.fromRGB(32, 22, 48),
		Hover = Color3.fromRGB(45, 31, 66), Stroke = Color3.fromRGB(66, 47, 94),
		Text = Color3.fromRGB(242, 234, 252), Muted = Color3.fromRGB(166, 145, 196),
		Accent = Color3.fromRGB(179, 136, 255), OnAccent = Color3.fromRGB(22, 8, 42),
	},
	Rose = {
		Background = Color3.fromRGB(26, 13, 19), Element = Color3.fromRGB(43, 23, 32),
		Hover = Color3.fromRGB(59, 32, 44), Stroke = Color3.fromRGB(86, 49, 65),
		Text = Color3.fromRGB(252, 236, 242), Muted = Color3.fromRGB(196, 146, 164),
		Accent = Color3.fromRGB(255, 154, 190), OnAccent = Color3.fromRGB(40, 6, 18),
	},
	Dark = {
		Background = Color3.fromRGB(8, 8, 9), Element = Color3.fromRGB(20, 20, 22),
		Hover = Color3.fromRGB(30, 30, 33), Stroke = Color3.fromRGB(42, 42, 46),
		Text = Color3.fromRGB(244, 244, 246), Muted = Color3.fromRGB(138, 138, 146),
		Accent = Color3.fromRGB(255, 255, 255), OnAccent = Color3.fromRGB(0, 0, 0),
	},
	Light = {
		Background = Color3.fromRGB(253, 253, 253), Element = Color3.fromRGB(241, 241, 243),
		Hover = Color3.fromRGB(231, 231, 234), Stroke = Color3.fromRGB(214, 214, 219),
		Text = Color3.fromRGB(12, 12, 14), Muted = Color3.fromRGB(108, 108, 116),
		Accent = Color3.fromRGB(0, 0, 0), OnAccent = Color3.fromRGB(255, 255, 255),
	},
}

local function make(class, props, children)
	local obj = Instance.new(class)
	for key, value in pairs(props or {}) do
		if key ~= "Parent" then obj[key] = value end
	end
	for _, child in ipairs(children or {}) do child.Parent = obj end
	if props and props.Parent then obj.Parent = props.Parent end
	return obj
end

local function corner(r)
	return make("UICorner", { CornerRadius = UDim.new(0, r or 10) })
end

local function round()
	return make("UICorner", { CornerRadius = UDim.new(1, 0) })
end

local function tween(obj, props, time, style, direction)
	TweenService:Create(obj, TweenInfo.new(time or 0.2, style or Enum.EasingStyle.Quint,
		direction or Enum.EasingDirection.Out), props):Play()
end

local function fire(callback, ...)
	if callback then task.spawn(callback, ...) end
end

local function blank(value)
	if value == nil or value == false then return true end
	if type(value) ~= "string" then return false end
	local v = string.lower((string.match(value, "^%s*(.-)%s*$")))
	return v == "" or v == "none" or v == "nil"
end

local function assetUrl(value)
	if blank(value) then return nil end
	if type(value) == "number" then return "rbxassetid://" .. value end
	if string.find(value, "^rbx") then return value end
	local key = string.gsub(value, "^lucide%-", "")
	if FULL["lucide-" .. key] then return FULL["lucide-" .. key] end
	if ICONS[key] then return "rbxassetid://" .. ICONS[key] end
	warn("Cresent: unknown icon '" .. value .. "'")
	return "rbxassetid://" .. ICONS.circle
end

local function getGuiParent()
	local ok, hidden = pcall(function() return gethui() end)
	if ok and typeof(hidden) == "Instance" then return hidden end
	local coreOk, core = pcall(function()
		local service = game:GetService("CoreGui")
		local probe = Instance.new("Folder")
		probe.Parent = service
		probe:Destroy()
		return service
	end)
	if coreOk then return core end
	return Players.LocalPlayer:WaitForChild("PlayerGui")
end

-- The moon is built from two smooth shapes, so it stays sharp at any size.
-- "backdrop" is the colour behind it, used to carve out the crescent.
local function drawLogo(parent, size, position, asset, backdrop)
	if asset then
		return make("ImageLabel", {
			Image = assetUrl(asset), BackgroundTransparency = 1, ScaleType = Enum.ScaleType.Fit,
			Size = UDim2.fromOffset(size, size), Position = position, Parent = parent,
		})
	end
	local holder = make("Frame", {
		BackgroundTransparency = 1, Size = UDim2.fromOffset(size, size), Position = position, Parent = parent,
	})
	local moon = make("Frame", {
		Size = UDim2.fromScale(1, 1), BackgroundColor3 = Color3.new(1, 1, 1), BorderSizePixel = 0, Parent = holder,
	}, {
		round(),
		make("UIGradient", {
			Color = ColorSequence.new({
				ColorSequenceKeypoint.new(0, Color3.fromRGB(253, 178, 208)),
				ColorSequenceKeypoint.new(0.5, Color3.fromRGB(204, 140, 219)),
				ColorSequenceKeypoint.new(1, Color3.fromRGB(150, 100, 218)),
			}),
		}),
	})
	local cut = make("Frame", {
		AnchorPoint = Vector2.new(0.5, 0.5), Position = UDim2.fromScale(0.612, 0.414),
		Size = UDim2.fromScale(0.798, 0.867), BackgroundColor3 = backdrop, BorderSizePixel = 0,
		ZIndex = 2, Parent = holder,
	}, { round() })
	return holder, moon, cut
end

function Cresent:CreateWindow(config)
	config = config or {}
	if blank(config.Logo) then config.Logo = nil end
	local title = config.Title or "Cresent"
	local toggleKey = config.ToggleKey or Enum.KeyCode.RightShift
	local theme = table.clone(THEMES[config.Theme or "Dark"] or THEMES.Dark)
	local noPaint = {} -- "all" skips a whole subtree, "self" only the object
	local touch = UserInputService.TouchEnabled and not UserInputService.KeyboardEnabled
	local ROW = touch and 42 or 38
	local player = Players.LocalPlayer
	local connections = {}
	local Window = {}
	local Music
	local mini, miniTitle, miniPrevious, miniPlay, miniPlayIcon, miniNext

	local function fire(callback, ...)
		if not callback then return end
		task.spawn(function(...)
			local ok, problem = pcall(callback, ...)
			if not ok then
				warn("Cresent callback error: " .. tostring(problem))
				if Window.Notify then
					Window:Notify({ Title = "Script error", Content = tostring(problem), Icon = "alert-triangle", Duration = 6 })
				end
			end
		end, ...)
	end

	local locked = false
	if config.KeySystem then
		local ks = config.KeySystem
		local list = ks.Keys or ks.Key
		if type(list) ~= "table" then list = { list } end
		for _, k in ipairs(list) do
			if not blank(k) then locked = true end
		end
		if not blank(ks.KeyUrl) or ks.Validate then locked = true end
		if not locked then warn("Cresent: KeySystem has no Key, so the menu opens without one.") end
	end
	local function keyFile()
		return "Cresent_" .. (string.gsub(title, "[^%w_%-]", "_")) .. "_key.txt"
	end
	local capturing, closing = false, false

	local function connect(signal, fn)
		local c = signal:Connect(fn)
		table.insert(connections, c)
		return c
	end

	local parent = getGuiParent()
	local old = parent:FindFirstChild("Cresent_" .. title)
	if old then old:Destroy() end

	local gui = make("ScreenGui", {
		Name = "Cresent_" .. title, ResetOnSpawn = false, DisplayOrder = 100,
		ZIndexBehavior = Enum.ZIndexBehavior.Sibling, Parent = parent,
	})
	gui.Destroying:Connect(function()
		for _, c in ipairs(connections) do c:Disconnect() end
		table.clear(connections)
	end)

	local function screenSize()
		local s = gui.AbsoluteSize
		if s.X > 0 and s.Y > 0 then return s end
		return workspace.CurrentCamera.ViewportSize
	end

	local function text(props)
		local base = {
			BackgroundTransparency = 1, Font = Enum.Font.BuilderSansMedium,
			TextColor3 = theme.Text, TextSize = 15,
			TextXAlignment = Enum.TextXAlignment.Left,
			TextTruncate = Enum.TextTruncate.AtEnd,
		}
		for k, v in pairs(props) do base[k] = v end
		return make("TextLabel", base)
	end

	local function button(props, radius)
		local base = {
			BackgroundColor3 = theme.Element, AutoButtonColor = false, BorderSizePixel = 0,
			Text = "", Font = Enum.Font.BuilderSansMedium, TextColor3 = theme.Text, TextSize = 15,
			ClipsDescendants = true,
		}
		for k, v in pairs(props) do base[k] = v end
		return make("TextButton", base, { corner(radius) })
	end

	local function logo(parentObj, size, position)
		local made, moon, carved = drawLogo(parentObj, size, position, config.Logo, theme.Background)
		if moon then noPaint[moon] = "self" end
		return made, carved
	end

	local function icon(name, parentObj, position, size, color)
		return make("ImageLabel", {
			Image = assetUrl(name), BackgroundTransparency = 1, ScaleType = Enum.ScaleType.Fit, ImageColor3 = color or theme.Text,
			Position = position, Size = UDim2.fromOffset(size or 18, size or 18), Parent = parentObj,
		})
	end

	local function outline(obj, color)
		return make("UIStroke", {
			Color = color or theme.Stroke, ApplyStrokeMode = Enum.ApplyStrokeMode.Border, Parent = obj,
		})
	end

	-- A silver highlight that travels around a border
	local sheens = {}
	local function sheenColors()
		return ColorSequence.new({
			ColorSequenceKeypoint.new(0, theme.Stroke),
			ColorSequenceKeypoint.new(0.5, theme.Accent),
			ColorSequenceKeypoint.new(1, theme.Stroke),
		})
	end
	local function sheen(obj)
		local stroke = outline(obj, Color3.new(1, 1, 1))
		stroke.Thickness = 1.5
		noPaint[stroke] = "all"
		local gradient = make("UIGradient", {
			Color = sheenColors(),
			Parent = stroke,
		})
		table.insert(sheens, gradient)
	end
	local angle = 0
	connect(RunService.Heartbeat, function(dt)
		angle = (angle + dt * 45) % 360
		for _, g in ipairs(sheens) do g.Rotation = angle end
	end)

	-- One drag handler for mouse and touch. A drag only starts when the press begins on the
	-- handle, and only one thing can be dragged at a time.
	local held = nil
	local function drag(handle, onStart, onMove, onEnd)
		local active
		local function mouse(input, kind)
			return active.UserInputType == Enum.UserInputType.MouseButton1 and input.UserInputType == kind
		end
		connect(handle.InputBegan, function(input)
			local t = input.UserInputType
			if t ~= Enum.UserInputType.MouseButton1 and t ~= Enum.UserInputType.Touch then return end
			if held or input.UserInputState ~= Enum.UserInputState.Begin then return end
			if onStart(input) == false then return end
			active, held = input, handle
		end)
		connect(UserInputService.InputChanged, function(input)
			if active and (input == active or mouse(input, Enum.UserInputType.MouseMovement)) then
				onMove(input)
			end
		end)
		connect(UserInputService.InputEnded, function(input)
			if active and (input == active or mouse(input, Enum.UserInputType.MouseButton1)) then
				active, held = nil, nil
				if onEnd then onEnd() end
			end
		end)
	end

	-- Window shell. Children are transparent so the rounded corners stay clean.
	local main = make("Frame", {
		AnchorPoint = Vector2.new(0.5, 0.5), Position = UDim2.fromScale(0.5, 0.5),
		BackgroundColor3 = theme.Background, BorderSizePixel = 0, ClipsDescendants = true,
		Visible = false, Active = true, Parent = gui,
	}, { corner(16) })
	sheen(main)
	local scale = make("UIScale", { Scale = 0.05, Parent = main })

	-- Hover colour and press ripple for anything clickable
	local function lively(btn, base, hover)
		btn.MouseEnter:Connect(function() tween(btn, { BackgroundColor3 = theme[hover or "Hover"] }, 0.15) end)
		btn.MouseLeave:Connect(function() tween(btn, { BackgroundColor3 = theme[base or "Element"] }, 0.25) end)
		btn.InputBegan:Connect(function(input)
			local t = input.UserInputType
			if t ~= Enum.UserInputType.MouseButton1 and t ~= Enum.UserInputType.Touch then return end
			local s = math.max(scale.Scale, 0.1)
			local at = btn.AbsolutePosition
			local dot = make("Frame", {
				AnchorPoint = Vector2.new(0.5, 0.5), BackgroundColor3 = theme.Muted,
				BackgroundTransparency = 0.7, BorderSizePixel = 0,
				Position = UDim2.fromOffset((input.Position.X - at.X) / s, (input.Position.Y - at.Y) / s),
				Size = UDim2.fromOffset(0, 0), Parent = btn,
			}, { round() })
			tween(dot, { Size = UDim2.fromOffset(260, 260), BackgroundTransparency = 1 }, 0.55)
			task.delay(0.6, function() dot:Destroy() end)
		end)
	end

	do
		local stars = {}
		if config.Stars ~= false then
			for i = 1, 30 do
				local size = i % 4 == 0 and 3 or 2
				stars[i] = make("Frame", {
					Position = UDim2.fromScale((i * 0.618034) % 1, (i * 0.754878) % 1), Size = UDim2.fromOffset(size, size),
					BackgroundColor3 = theme.Muted, BackgroundTransparency = 0.7, BorderSizePixel = 0, ZIndex = 0, Parent = main,
				}, { round() })
			end
		end
		local line = make("Frame", { Position = UDim2.fromOffset(0, 52), Size = UDim2.new(1, 0, 0, 2), BackgroundColor3 = Color3.new(1, 1, 1), BorderSizePixel = 0, ZIndex = 3, Parent = main })
		noPaint[line] = "all"
		local glow = make("UIGradient", {
			Color = ColorSequence.new(Color3.fromRGB(253, 178, 208), Color3.fromRGB(150, 100, 218)),
			Transparency = NumberSequence.new({ NumberSequenceKeypoint.new(0, 1), NumberSequenceKeypoint.new(0.5, 0.15), NumberSequenceKeypoint.new(1, 1) }),
			Parent = line,
		})
		local time = 0
		connect(RunService.Heartbeat, function(dt)
			if not main.Visible then return end
			time = time + dt
			glow.Offset = Vector2.new(math.sin(time * 0.7) * 0.5, 0)
			for i, star in ipairs(stars) do
				star.BackgroundTransparency = 0.65 + 0.3 * math.sin(time * 1.8 + i * 2.1)
			end
		end)
	end

	local topbar = make("Frame", { Size = UDim2.new(1, 0, 0, 52), BackgroundTransparency = 1, Active = true, Parent = main })
	logo(topbar, 28, UDim2.fromOffset(16, 12))
	local titleLabel = text({ Text = title, Font = Enum.Font.BuilderSansBold, TextSize = 17, Position = UDim2.fromOffset(56, 0), Size = UDim2.new(1, -150, 1, 0), Parent = topbar })
	local minimize = button({ Position = UDim2.new(1, -84, 0, 10), Size = UDim2.fromOffset(32, 32), Parent = topbar }, 16)
	local close = button({ Position = UDim2.new(1, -44, 0, 10), Size = UDim2.fromOffset(32, 32), Parent = topbar }, 16)
	icon("minus", minimize, UDim2.fromOffset(8, 8), 16)
	icon("x", close, UDim2.fromOffset(8, 8), 16)
	lively(minimize)
	local searchBox = make("TextBox", {
		BackgroundColor3 = theme.Element, BorderSizePixel = 0, Text = "", PlaceholderText = "Search...",
		PlaceholderColor3 = theme.Muted, TextColor3 = theme.Text, Font = Enum.Font.BuilderSans, TextSize = 13,
		ClearTextOnFocus = false, ClipsDescendants = true, Parent = topbar,
	}, { corner(15) })
	lively(close)
	make("Frame", { Position = UDim2.fromOffset(0, 52), Size = UDim2.new(1, 0, 0, 1), BackgroundColor3 = theme.Stroke, BorderSizePixel = 0, Parent = main })

	local sidebar = make("ScrollingFrame", {
		Position = UDim2.fromOffset(0, 53), BackgroundTransparency = 1, BorderSizePixel = 0,
		ScrollBarThickness = 0, CanvasSize = UDim2.new(), Parent = main,
	})
	local profile, profileName, profileUser
	if config.Profile ~= false and player then
		profile = make("Frame", { BackgroundTransparency = 1, Parent = main })
		make("Frame", { Size = UDim2.new(1, 0, 0, 1), BackgroundColor3 = theme.Stroke, BorderSizePixel = 0, Parent = profile })
		make("ImageLabel", {
			Image = "rbxthumb://type=AvatarHeadShot&id=" .. tostring(player.UserId) .. "&w=150&h=150",
			Position = UDim2.fromOffset(12, 11), Size = UDim2.fromOffset(34, 34),
			BackgroundColor3 = theme.Element, BorderSizePixel = 0, Parent = profile,
		}, { round() })
		profileName = text({ Text = player.DisplayName, TextSize = 14, Position = UDim2.fromOffset(54, 11), Size = UDim2.new(1, -60, 0, 17), Parent = profile })
		profileUser = text({ Text = "@" .. tostring(player.Name), TextSize = 12, TextColor3 = theme.Muted, Position = UDim2.fromOffset(54, 28), Size = UDim2.new(1, -60, 0, 16), Parent = profile })
	end
	if config.Music and config.Music.MiniPlayer ~= false then
		mini = make("Frame", { BackgroundTransparency = 1, Parent = main })
		make("Frame", { Size = UDim2.new(1, 0, 0, 1), BackgroundColor3 = theme.Stroke, BorderSizePixel = 0, Parent = mini })
		miniTitle = text({ Text = "Nothing playing", TextSize = 13, TextXAlignment = Enum.TextXAlignment.Center, Position = UDim2.fromOffset(8, 5), Size = UDim2.new(1, -16, 0, 18), Parent = mini })
		local function miniButton(x, iconName)
			local b = button({ Position = UDim2.new(0.5, x, 1, -32), Size = UDim2.fromOffset(28, 26), BackgroundColor3 = theme.Element, Parent = mini }, 8)
			return b, icon(iconName, b, UDim2.fromOffset(7, 6), 14)
		end
		miniPrevious = miniButton(-48, "skip-back")
		miniPlay, miniPlayIcon = miniButton(-14, "play")
		miniNext = miniButton(20, "skip-forward")
	end
	local categories, sideCount = {}, 0
	local divider = make("Frame", { BackgroundColor3 = theme.Stroke, BorderSizePixel = 0, Parent = main })
	local indicator = make("Frame", { Position = UDim2.fromOffset(8, 10), BackgroundColor3 = theme.Element, BorderSizePixel = 0, Parent = sidebar }, { corner(9) })
	local accentBar = make("Frame", { Position = UDim2.new(0, 0, 0.5, -9), Size = UDim2.fromOffset(3, 18), BackgroundColor3 = Color3.new(1, 1, 1), BorderSizePixel = 0, Parent = indicator }, {
		round(), make("UIGradient", { Rotation = 90, Color = ColorSequence.new(Color3.fromRGB(253, 178, 208), Color3.fromRGB(150, 100, 218)) }),
	})
	noPaint[accentBar] = "all"

	local opener = button({ Visible = false, BackgroundColor3 = theme.Background, Size = UDim2.fromOffset(52, 52), Parent = gui }, 26)
	opener.ClipsDescendants = false
	sheen(opener)
	logo(opener, 32, UDim2.fromOffset(10, 10))
	local openerScale = make("UIScale", { Scale = 0, Parent = opener })

	-- Auto scale: pick a design size for the orientation, then fit it to the screen
	local tabs, current = {}, nil
	local designW, designH, fit = 660, 430, 1
	local autoFit = 1
	local userScale = 1
	local flags, records = {}, {}
	local applySearch
	local sideW = 148
	local offset = Vector2.new(0, 0) -- window offset from the screen centre
	local openerAt
	local isOpen, token = false, 0

	local function clampOffset(v)
		local s = screenSize()
		local lx = math.max(0, (s.X - designW * fit) / 2)
		local ly = math.max(0, (s.Y - designH * fit) / 2)
		return Vector2.new(math.clamp(v.X, -lx, lx), math.clamp(v.Y, -ly, ly))
	end

	local function home()
		local s = screenSize()
		return UDim2.fromOffset(math.floor(s.X / 2 + offset.X + 0.5), math.floor(s.Y / 2 + offset.Y + 0.5))
	end

	local function placeOpener(x, y)
		local s = screenSize()
		openerAt = Vector2.new(math.clamp(x, 0, math.max(0, s.X - 52)), math.clamp(y, 0, math.max(0, s.Y - 52)))
		-- anchored at its centre so it can grow and shrink in place
		opener.AnchorPoint = Vector2.new(0.5, 0.5)
		opener.Position = UDim2.fromOffset(openerAt.X + 26, openerAt.Y + 26)
	end

	local toastScale

	function applySearch()
		for holder, r in pairs(records) do
			holder.Visible = r.shown and not (r.section and r.section.closed)
		end
	end

	local function layout()
		local s = screenSize()
		local portrait = s.Y > s.X
		if portrait then
			designW, designH = 400, 600
		elseif touch then
			designW, designH = 600, 350
		else
			designW, designH = 660, 430
		end
		local auto = math.min(s.X * 0.94 / designW, s.Y * 0.94 / designH)
		local limit = math.min(s.X * 0.98 / designW, s.Y * 0.98 / designH)
		autoFit = math.clamp(auto, 0.45, 1.25)
		fit = math.clamp(math.min(autoFit * userScale, limit), 0.4, 1.5)
		fit = math.floor(fit * designW / 2 + 0.5) * 2 / designW
		sideW = portrait and 58 or 156
		local searchW = portrait and 120 or 180
		searchBox.Size = UDim2.fromOffset(searchW, 30)
		searchBox.Position = UDim2.new(1, -94 - searchW, 0, 11)
		titleLabel.Size = UDim2.new(1, -160 - searchW, 1, 0)
		offset = clampOffset(offset)
		main.Size = UDim2.fromOffset(designW, designH)
		local foot = (profile and 56 or 0) + (mini and 58 or 0)
		if mini then
			mini.Position = UDim2.new(0, 0, 1, -foot)
			mini.Size = UDim2.fromOffset(sideW, 58)
			miniTitle.Visible, miniPrevious.Visible, miniNext.Visible = not portrait, not portrait, not portrait
		end
		sidebar.Size = UDim2.new(0, sideW, 1, -53 - foot)
		if profile then
			profile.Position = UDim2.new(0, 0, 1, -56)
			profile.Size = UDim2.fromOffset(sideW, 56)
			profileName.Visible, profileUser.Visible = not portrait, not portrait
		end
		for _, c in ipairs(categories) do c.label.Visible = not portrait end
		divider.Position = UDim2.fromOffset(sideW, 53)
		divider.Size = UDim2.new(0, 1, 1, -53)
		indicator.Size = UDim2.fromOffset(sideW - 16, ROW)
		for _, t in ipairs(tabs) do
			t.button.Size = UDim2.fromOffset(sideW - 16, ROW)
			t.label.Visible = not portrait
			t.page.Position = UDim2.fromOffset(sideW + 1, 53)
			t.page.Size = UDim2.new(1, -sideW - 1, 1, -53)
		end
		if isOpen then
			scale.Scale = fit
			main.Position = home()
		end
		if toastScale then toastScale.Scale = math.min(fit, 1) end
		placeOpener(openerAt and openerAt.X or 14, openerAt and openerAt.Y or s.Y * 0.3)
	end
	layout()
	connect(gui:GetPropertyChangedSignal("AbsoluteSize"), layout)

	-- Hide: the window flies into the moon button. Show: it flies back out.
	function Window:SetOpen(open)
		if closing or open == isOpen or (open and locked) then return end
		isOpen = open
		token = token + 1
		local mine = token
		local s = screenSize()
		local atMoon = UDim2.new(0.5, openerAt.X + 26 - s.X / 2, 0.5, openerAt.Y + 26 - s.Y / 2)
		if open then
			main.Visible = true
			main.Position = opener.Visible and atMoon or home()
			tween(openerScale, { Scale = 0 }, 0.2)
			tween(main, { Position = home() }, 0.45)
			tween(scale, { Scale = fit }, 0.45, Enum.EasingStyle.Back)
			task.delay(0.2, function()
				if token == mine then opener.Visible = false end
			end)
		else
			tween(main, { Position = atMoon }, 0.35, Enum.EasingStyle.Quint, Enum.EasingDirection.InOut)
			tween(scale, { Scale = 0.05 }, 0.35, Enum.EasingStyle.Quint, Enum.EasingDirection.InOut)
			task.delay(0.33, function()
				if token ~= mine then return end
				main.Visible = false
				opener.Visible = true
				tween(openerScale, { Scale = 1 }, 0.35, Enum.EasingStyle.Back)
			end)
		end
	end

	-- 1 is the automatic size; 0.8 is smaller, 1.15 is larger
	function Window:SetSize(multiplier)
		local before = scale.Scale
		userScale = math.clamp(multiplier, 0.7, 1.3)
		layout()
		if isOpen then
			scale.Scale = before
			tween(scale, { Scale = fit }, 0.35, Enum.EasingStyle.Back)
		end
	end

	function Window:SetTitle(value)
		titleLabel.Text = value
	end

	Window.Flags = flags

	local function configFile(name)
		return "Cresent_" .. (string.gsub(title .. "_" .. (name or "default"), "[^%w_%-]", "_")) .. ".json"
	end

	-- Saves every control that has a Flag. Needs an environment with writefile/readfile.
	local function collect()
		local data = {}
		for flag, api in pairs(flags) do
			local v = api:Get()
			if typeof(v) == "Color3" then
				v = { color = v:ToHex() }
			elseif typeof(v) == "EnumItem" then
				v = { key = v.Name }
			end
			data[flag] = v
		end
		return data
	end

	local function apply(data)
		local function one(flag, v)
			local api = flags[flag]
			if not api then return end
			pcall(function()
				if type(v) == "table" and v.color then
					api:Set(Color3.fromHex(v.color))
				elseif type(v) == "table" and v.key then
					api:Set(Enum.KeyCode[v.key])
				else
					api:Set(v)
				end
			end)
		end
		-- the theme goes first so it does not paint over a saved accent
		if data.cresent_theme then one("cresent_theme", data.cresent_theme) end
		for flag, v in pairs(data) do
			if flag ~= "cresent_theme" then one(flag, v) end
		end
	end

	function Window:SaveConfig(name)
		if type(writefile) ~= "function" then return false end
		return (pcall(function() writefile(configFile(name), HttpService:JSONEncode(collect())) end))
	end

	function Window:LoadConfig(name)
		if type(readfile) ~= "function" then return false end
		local ok, data = pcall(function() return HttpService:JSONDecode(readfile(configFile(name))) end)
		if not ok or type(data) ~= "table" then return false end
		apply(data)
		return true
	end

	function Window:DeleteConfig(name)
		if type(delfile) ~= "function" then return false end
		return (pcall(delfile, configFile(name)))
	end

	-- Settings as text, so they can be shared
	function Window:ExportConfig()
		return HttpService:JSONEncode(collect())
	end

	function Window:ImportConfig(value)
		local ok, data = pcall(function() return HttpService:JSONDecode(value) end)
		if not ok or type(data) ~= "table" then return false end
		apply(data)
		return true
	end

	-- Change the highlight colour while the menu is open
	local accentToken = 0
	function Window:SetAccent(color)
		accentToken = accentToken + 1
		local mine = accentToken
		task.delay(0.1, function()
			if mine ~= accentToken or closing then return end
			for _, key in ipairs({ "Background", "Element", "Hover", "Stroke", "Text", "Muted" }) do
				if theme[key] == color then color = color:Lerp(Color3.new(0.5, 0.5, 0.5), 0.02) end
			end
			local bright = 0.299 * color.R + 0.587 * color.G + 0.114 * color.B > 0.6
			self:SetTheme({ Accent = color, OnAccent = bright and Color3.fromRGB(3, 3, 4) or Color3.fromRGB(254, 254, 253) })
		end)
	end

	-- Close: fold up to the title bar, then shrink away
	function Window:Destroy()
		if closing then return end
		closing = true
		for _, callback in ipairs(closers) do fire(callback) end
		opener.Visible = false
		tween(main, { Size = UDim2.fromOffset(designW, 52) }, 0.3)
		task.delay(0.25, function()
			tween(scale, { Scale = 0.05 }, 0.25, Enum.EasingStyle.Back, Enum.EasingDirection.In)
		end)
		task.delay(0.52, function() gui:Destroy() end)
	end

	local startInput, startOffset, dragging
	local positionLocked = false
	local function over(obj, p)
		local at, size = obj.AbsolutePosition, obj.AbsoluteSize
		return p.X >= at.X and p.X <= at.X + size.X and p.Y >= at.Y and p.Y <= at.Y + size.Y
	end
	drag(topbar, function(input)
		local p = input.Position
		if positionLocked or not isOpen or closing or over(searchBox, p) or over(minimize, p) or over(close, p) then
			return false
		end
		startInput, startOffset, dragging = p, offset, false
	end, function(input)
		local d = input.Position - startInput
		if not dragging and d.Magnitude < 6 then return end
		dragging = true
		offset = clampOffset(Vector2.new(startOffset.X + d.X, startOffset.Y + d.Y))
		tween(main, { Position = home() }, 0.12, Enum.EasingStyle.Sine)
	end)

	function Window:LockPosition(on)
		positionLocked = on == true
	end

	function Window:ResetPosition()
		offset = Vector2.new(0, 0)
		if isOpen then tween(main, { Position = home() }, 0.4) end
	end

	local openInput, openFrom, moved
	drag(opener, function(input)
		openInput, openFrom, moved = input.Position, openerAt, false
	end, function(input)
		local d = input.Position - openInput
		if d.Magnitude > 8 then moved = true end
		if moved then placeOpener(openFrom.X + d.X, openFrom.Y + d.Y) end
	end, function()
		if not moved then Window:SetOpen(true) end
	end)

	connect(minimize.Activated, function() Window:SetOpen(false) end)
	connect(UserInputService.InputBegan, function(input, processed)
		if not processed and not capturing and input.KeyCode == toggleKey then
			Window:SetOpen(not isOpen)
		end
	end)

	-- Notifications slide in, show time left, and slide out
	local toasts = make("Frame", {
		AnchorPoint = Vector2.new(1, touch and 0 or 1),
		Position = UDim2.new(1, -12, touch and 0 or 1, touch and 12 or -12),
		Size = UDim2.new(0, 260, 1, -24), BackgroundTransparency = 1, Parent = gui,
	}, {
		make("UIListLayout", {
			Padding = UDim.new(0, 8), SortOrder = Enum.SortOrder.LayoutOrder,
			VerticalAlignment = touch and Enum.VerticalAlignment.Top or Enum.VerticalAlignment.Bottom,
		}),
	})
	toastScale = make("UIScale", { Scale = math.min(fit, 1), Parent = toasts })

	function Window:Notify(opts)
		if closing or not gui.Parent then return end
		local content = opts.Content or ""
		local styles = {
			success = { "check", Color3.fromRGB(80, 210, 130) },
			warning = { "alert-triangle", Color3.fromRGB(255, 190, 70) },
			error = { "x", Color3.fromRGB(255, 95, 95) },
		}
		local style = styles[opts.Type or ""]
		local choices = opts.Buttons or {}
		local extra = #choices > 0 and 34 or 0
		local height = 40 + math.clamp(math.ceil(#content / 30), 1, 3) * 16 + extra
		local duration = opts.Duration or 4
		local slot = make("Frame", { Size = UDim2.new(1, 0, 0, height), BackgroundTransparency = 1, Parent = toasts })
		local card = button({ Position = UDim2.fromScale(1.15, 0), Size = UDim2.fromScale(1, 1), BackgroundColor3 = theme.Background, Parent = slot }, 12)
		outline(card)
		icon(not blank(opts.Icon) and opts.Icon or style and style[1] or "bell", card, UDim2.fromOffset(12, 12), 18, style and style[2])
		if style then
			local stripe = make("Frame", { Position = UDim2.new(0, 3, 0, 10), Size = UDim2.new(0, 3, 1, -20), BackgroundColor3 = style[2], BorderSizePixel = 0, Parent = card }, { round() })
			noPaint[stripe] = "all"
		end
		text({ Text = opts.Title or "Notice", Font = Enum.Font.BuilderSansBold, Position = UDim2.fromOffset(40, 11), Size = UDim2.new(1, -50, 0, 18), Parent = card })
		text({
			Text = content, TextColor3 = theme.Muted, TextSize = 13, TextWrapped = true,
			TextYAlignment = Enum.TextYAlignment.Top, Position = UDim2.fromOffset(40, 31),
			Size = UDim2.new(1, -50, 1, -36 - extra), Parent = card,
		})
		local timer = make("Frame", { Position = UDim2.new(0, 12, 1, -4), Size = UDim2.new(1, -24, 0, 2), BackgroundColor3 = theme.Accent, BorderSizePixel = 0, Parent = card })
		tween(card, { Position = UDim2.fromScale(0, 0) }, 0.45)
		tween(timer, { Size = UDim2.fromOffset(0, 2) }, duration, Enum.EasingStyle.Linear)
		local gone = false
		local function dismiss()
			if gone then return end
			gone = true
			tween(card, { Position = UDim2.fromScale(1.15, 0) }, 0.3, Enum.EasingStyle.Quint, Enum.EasingDirection.In)
			task.delay(0.32, function() slot:Destroy() end)
		end
		card.Activated:Connect(dismiss)
		for i, choice in ipairs(choices) do
			local b = button({ Text = choice.Text, TextSize = 13, Position = UDim2.new((i - 1) / #choices, 10, 1, -36), Size = UDim2.new(1 / #choices, -16, 0, 26), Parent = card }, 8)
			b.Activated:Connect(function()
				dismiss()
				fire(choice.Callback)
			end)
		end
		task.delay(duration, dismiss)
	end

	local overlay

	function Window:Popup(opts)
		if closing then return end
		self:SetOpen(true)
		if overlay then overlay:Destroy() end
		local shade = button({ Size = UDim2.fromScale(1, 1), BackgroundColor3 = Color3.new(0, 0, 0), BackgroundTransparency = 1, ZIndex = 10, Parent = main }, 16)
		overlay = shade
		local box = make("Frame", {
			AnchorPoint = Vector2.new(0.5, 0.5), Position = UDim2.fromScale(0.5, 0.5),
			Size = UDim2.fromOffset(320, opts.Input and 208 or 164), BackgroundColor3 = theme.Background, Parent = shade,
		}, { corner(14) })
		outline(box)
		local boxScale = make("UIScale", { Scale = 0.6, Parent = box })
		tween(shade, { BackgroundTransparency = 0.3 }, 0.25)
		tween(boxScale, { Scale = 1 }, 0.35, Enum.EasingStyle.Back)
		text({ Text = opts.Title or "Confirm", Font = Enum.Font.BuilderSansBold, TextSize = 16, Position = UDim2.fromOffset(18, 14), Size = UDim2.new(1, -36, 0, 22), Parent = box })
		text({
			Text = opts.Content or "", TextColor3 = theme.Muted, TextWrapped = true,
			TextYAlignment = Enum.TextYAlignment.Top, Position = UDim2.fromOffset(18, 44),
			Size = UDim2.new(1, -36, 0, opts.Input and 56 or 58), Parent = box,
		})
		local field
		if opts.Input then
			field = make("TextBox", {
				Position = UDim2.fromOffset(18, 108), Size = UDim2.new(1, -36, 0, 36), Text = opts.Default or "",
				PlaceholderText = opts.Placeholder or "Type here", PlaceholderColor3 = theme.Muted,
				TextColor3 = theme.Text, BackgroundColor3 = theme.Element, BorderSizePixel = 0,
				Font = Enum.Font.BuilderSans, TextSize = 15, ClearTextOnFocus = false, Parent = box,
			}, { corner(9) })
		end
		local choices = opts.Buttons or { { Text = "OK" } }
		local used = false
		for i, choice in ipairs(choices) do
			local primary = i == #choices
			local base = primary and theme.Accent or theme.Element
			local b = button({
				Text = choice.Text, Position = UDim2.new((i - 1) / #choices, 9, 1, -52),
				Size = UDim2.new(1 / #choices, -18, 0, 38), BackgroundColor3 = base,
				TextColor3 = primary and theme.OnAccent or theme.Text, Parent = box,
			})
			lively(b, primary and "Accent" or "Element", primary and "Muted" or "Hover")
			b.Activated:Connect(function()
				if used then return end
				used = true
				tween(shade, { BackgroundTransparency = 1 }, 0.2)
				tween(boxScale, { Scale = 0 }, 0.2, Enum.EasingStyle.Back, Enum.EasingDirection.In)
				task.delay(0.22, function()
					shade:Destroy()
					fire(choice.Callback, field and field.Text)
				end)
			end)
		end
	end

	-- A pop-up that asks for text
	function Window:Prompt(opts)
		self:Popup({
			Title = opts.Title, Content = opts.Content, Input = true,
			Placeholder = opts.Placeholder, Default = opts.Default,
			Buttons = { { Text = "Cancel" }, { Text = "OK", Callback = opts.Callback } },
		})
	end

	connect(close.Activated, function()
		Window:Popup({
			Title = "Close " .. title .. "?",
			Content = "This unloads the menu. Use the minus button to hide it instead.",
			Buttons = { { Text = "Cancel" }, { Text = "Close", Callback = function() Window:Destroy() end } },
		})
	end)

	local function placeTabs()
		local ordered = {}
		for _, t in ipairs(tabs) do table.insert(ordered, t) end
		for _, c in ipairs(categories) do table.insert(ordered, c) end
		table.sort(ordered, function(a, b) return a.order < b.order end)
		local y = 10
		for _, item in ipairs(ordered) do
			if item.button then
				item.y = y
				item.button.Position = UDim2.fromOffset(8, y)
				y = y + ROW + 6
			else
				item.label.Position = UDim2.fromOffset(14, y)
				y = y + 24
			end
		end
		sidebar.CanvasSize = UDim2.fromOffset(0, y + 6)
		if current then indicator.Position = UDim2.fromOffset(8, current.y) end
	end

	-- A small heading between groups of tabs
	function Window:Category(value)
		sideCount = sideCount + 1
		local label = text({ Text = value, TextColor3 = theme.Muted, TextSize = 12, Size = UDim2.fromOffset(130, 20), Parent = sidebar })
		table.insert(categories, { order = sideCount, label = label })
		placeTabs()
		layout()
	end

	local function selectTab(tab)
		local changed = current ~= tab
		current = tab
		tween(indicator, { Position = UDim2.fromOffset(8, tab.y) }, 0.35)
		for _, t in ipairs(tabs) do
			local on = t == tab
			t.page.Visible = on
			tween(t.label, { TextColor3 = on and theme.Text or theme.Muted }, 0.25)
			tween(t.icon, { ImageColor3 = on and theme.Text or theme.Muted }, 0.25)
			if on and changed then
				tween(t.icon, { Size = UDim2.fromOffset(24, 24), Position = UDim2.new(0, 10, 0.5, -12) }, 0.14)
				task.delay(0.15, function()
					tween(t.icon, { Size = UDim2.fromOffset(20, 20), Position = UDim2.new(0, 12, 0.5, -10) }, 0.25, Enum.EasingStyle.Back)
				end)
			end
		end
		applySearch()
		task.delay(0.5, tab.measure)
		if changed then
			tab.page.Position = UDim2.fromOffset(sideW + 1, 77)
			tween(tab.page, { Position = UDim2.fromOffset(sideW + 1, 53) }, 0.35)
		end
	end

	function Window:Tab(name, iconName, sortOrder)
		local tabButton = button({ BackgroundTransparency = 1, ZIndex = 2, Parent = sidebar })
		local list = make("UIListLayout", { Padding = UDim.new(0, 7), SortOrder = Enum.SortOrder.LayoutOrder })
		if not sortOrder then sideCount = sideCount + 1 end
		local tab = {
			builtin = (sortOrder or 0) >= 996,
			order = sortOrder or sideCount, y = 10, button = tabButton,
			icon = icon(blank(iconName) and "circle" or iconName, tabButton, UDim2.new(0, 12, 0.5, -10), 20, theme.Muted),
			label = text({ Text = name, TextColor3 = theme.Muted, Position = UDim2.fromOffset(40, 0), Size = UDim2.new(1, -44, 1, 0), Parent = tabButton }),
			page = make("ScrollingFrame", {
				BackgroundTransparency = 1, BorderSizePixel = 0, ScrollBarThickness = 2,
				ScrollBarImageColor3 = theme.Muted, ScrollingDirection = Enum.ScrollingDirection.Y,
				CanvasSize = UDim2.new(), Visible = false, Parent = main,
			}, {
				list,
				make("UIPadding", {
					PaddingTop = UDim.new(0, 10), PaddingBottom = UDim.new(0, 10),
					PaddingLeft = UDim.new(0, 12), PaddingRight = UDim.new(0, 12),
				}),
			}),
		}
		local page = tab.page
		-- measured by hand, because automatic canvas sizing misbehaves under UIScale
		function tab.measure()
			if scale.Scale > 0.2 then
				page.CanvasSize = UDim2.fromOffset(0, list.AbsoluteContentSize.Y / scale.Scale + 20)
			end
		end
		list:GetPropertyChangedSignal("AbsoluteContentSize"):Connect(tab.measure)
		table.insert(tabs, tab)
		connect(tabButton.Activated, function() selectTab(tab) end)
		placeTabs()
		layout()
		if not current or (current.builtin and not tab.builtin) then selectTab(tab) else selectTab(current) end

		local Tab = {}
		local order = 0
		local slideDrag
		local section
		local badge = text({ Text = "", Visible = false, TextSize = 11, TextXAlignment = Enum.TextXAlignment.Center, BackgroundTransparency = 0, BackgroundColor3 = theme.Stroke, AnchorPoint = Vector2.new(1, 0), Position = UDim2.new(1, -4, 0, 4), Size = UDim2.fromOffset(20, 14), ZIndex = 3, Parent = tabButton })
		make("UICorner", { CornerRadius = UDim.new(1, 0), Parent = badge })

		function Tab:Select() selectTab(tab) end
		function Tab:SetName(value) tab.label.Text = value end
		function Tab:SetIcon(value) tab.icon.Image = assetUrl(value) end
		function Tab:SetBadge(value)
			badge.Visible = value ~= nil
			badge.Text = value ~= nil and tostring(value) or ""
		end

		local function row(height, class)
			order = order + 1
			local holder = make(class or "Frame", {
				Size = UDim2.new(1, 0, 0, height or ROW), BackgroundColor3 = theme.Element,
				BorderSizePixel = 0, LayoutOrder = order, ClipsDescendants = true, Parent = page,
			}, { corner(10) })
			if class == "TextButton" then
				holder.Text = ""
				holder.AutoButtonColor = false
				lively(holder)
			end
			records[holder] = { name = "", shown = true, tab = tab, section = section }
			if (height or ROW) > 30 then
				make("UIStroke", { Color = theme.Stroke, Transparency = 0.45, ApplyStrokeMode = Enum.ApplyStrokeMode.Border, Parent = holder })
			end
			return holder
		end

		local function tall(opts)
			return not blank(opts.Desc) and 16 or 0
		end

		-- Adds SetVisible, SetName, Destroy and config flags to every control
		local function finish(api, holder, label, opts)
			local cover
			function api:SetLocked(on, reason)
				if not records[holder] then return end
				records[holder].locked = on == true
				if cover then cover:Destroy(); cover = nil end
				if on then
					cover = make("TextButton", {
						Text = reason or "Locked", AutoButtonColor = false, BorderSizePixel = 0,
						BackgroundColor3 = theme.Background, BackgroundTransparency = 0.12,
						TextColor3 = theme.Muted, Font = Enum.Font.BuilderSansMedium, TextSize = 14,
						Size = UDim2.fromScale(1, 1), ZIndex = 20, Parent = holder,
					}, { corner(8) })
				end
			end
			function api:SetVisible(v)
				if records[holder] then records[holder].shown = v; applySearch() end
			end
			function api:SetName(n)
				if records[holder] then records[holder].name = n; label.Text = n end
			end
			function api:Destroy()
				records[holder] = nil
				if opts.Flag then flags[opts.Flag] = nil end
				holder:Destroy()
			end
			if opts.Flag then flags[opts.Flag] = api end
			return api
		end

		local function heading(holder, opts, width)
			local x = 14
			if not blank(opts.Icon) then
				icon(opts.Icon, holder, UDim2.fromOffset(12, (ROW + tall(opts) - 18) / 2), 18)
				x = 40
			end
			local record = records[holder] or records[holder.Parent]
			record.name = opts.Name
			if not blank(opts.Desc) then
				text({ Text = opts.Desc, TextColor3 = theme.Muted, TextSize = 12, Position = UDim2.fromOffset(x, 25), Size = UDim2.new(width or 0.6, -x, 0, 16), Parent = holder })
			end
			return text({
				Text = opts.Name, Position = UDim2.fromOffset(x, not blank(opts.Desc) and 6 or 0),
				Size = UDim2.new(width or 0.6, -x, 0, not blank(opts.Desc) and 20 or ROW), Parent = holder,
			})
		end

		-- Tap a heading to fold the controls under it
		function Tab:Section(str)
			section = nil
			local holder = row(28, "TextButton")
			holder.BackgroundTransparency = 1
			records[holder].name = str
			text({ Text = str, Font = Enum.Font.BuilderSansBold, TextSize = 15, Position = UDim2.fromOffset(2, 0), Size = UDim2.new(1, -30, 1, 0), Parent = holder })
			local state = { closed = false, arrow = icon("chevron-down", holder, UDim2.new(1, -22, 0.5, -7), 14, theme.Muted) }
			connect(holder.Activated, function()
				state.closed = not state.closed
				tween(state.arrow, { Rotation = state.closed and -90 or 0 }, 0.25)
				applySearch()
			end)
			section = state
		end

		function Tab:Paragraph(opts)
			local body = opts.Content or ""
			local lines = math.clamp(math.ceil(#body / 40), 1, 6)
			local holder = row(38 + lines * 16)
			records[holder].name = opts.Title
			local titleText = text({ Text = opts.Title, Font = Enum.Font.BuilderSansBold, Position = UDim2.fromOffset(14, 10), Size = UDim2.new(1, -28, 0, 16), Parent = holder })
			local label = text({
				Text = body, TextColor3 = theme.Muted, TextSize = 13, TextWrapped = true,
				TextYAlignment = Enum.TextYAlignment.Top, Position = UDim2.fromOffset(14, 30),
				Size = UDim2.new(1, -28, 1, -36), Parent = holder,
			})
			return finish({ Set = function(_, v)
				label.Text = v
				holder.Size = UDim2.new(1, 0, 0, 38 + math.clamp(math.ceil(#v / 40), 1, 6) * 16)
			end }, holder, titleText, {})
		end

		function Tab:Stat(opts)
			local holder = row(ROW + tall(opts))
			local name = heading(holder, opts, 0.5)
			local value = text({
				Text = tostring(opts.Value or "..."), TextColor3 = theme.Muted,
				TextXAlignment = Enum.TextXAlignment.Right,
				Position = UDim2.fromScale(0.5, 0), Size = UDim2.new(0.5, -14, 1, 0), Parent = holder,
			})
			return finish({ Set = function(_, v) value.Text = tostring(v) end }, holder, name, opts)
		end

		function Tab:Button(opts)
			local holder = row(ROW + tall(opts), "TextButton")
			local name = heading(holder, opts, 1)
			icon("chevron-right", holder, UDim2.new(1, -28, 0.5, -7), 14, theme.Muted)
			if opts.Hold then
				local fill = make("Frame", { Size = UDim2.fromScale(0, 1), BackgroundColor3 = theme.Accent, BackgroundTransparency = 0.82, BorderSizePixel = 0, Parent = holder }, { corner(8) })
				local press, start = 0, nil
				local function release()
					press = press + 1
					tween(fill, { Size = UDim2.fromScale(0, 1) }, 0.2)
				end
				drag(holder, function(input)
					if records[holder] and records[holder].locked then return false end
					press = press + 1
					local mine = press
					start = input.Position
					tween(fill, { Size = UDim2.fromScale(1, 1) }, opts.Hold, Enum.EasingStyle.Linear)
					task.delay(opts.Hold, function()
						if press == mine then
							release()
							fire(opts.Callback)
						end
					end)
				end, function(input)
					if (input.Position - start).Magnitude > 12 then press = press + 1; tween(fill, { Size = UDim2.fromScale(0, 1) }, 0.2) end
				end, release)
			end
			connect(holder.Activated, function()
				if opts.Hold then return end
				if opts.Confirm then
					Window:Popup({ Title = opts.Name, Content = opts.Confirm, Buttons = {
						{ Text = "Cancel" }, { Text = "Confirm", Callback = opts.Callback },
					} })
				else
					fire(opts.Callback)
				end
			end)
			return finish({}, holder, name, opts)
		end

		function Tab:Toggle(opts)
			local holder = row(ROW + tall(opts), "TextButton")
			local name = heading(holder, opts, 0.75)
			local state = opts.Default == true
			local pill = make("Frame", { Position = UDim2.new(1, -56, 0.5, -11), Size = UDim2.fromOffset(44, 22), BorderSizePixel = 0, Parent = holder }, { round() })
			local knob = make("Frame", { Size = UDim2.fromOffset(16, 16), BorderSizePixel = 0, Parent = pill }, { round() })
			local function render()
				tween(pill, { BackgroundColor3 = state and theme.Accent or theme.Stroke }, 0.25)
				tween(knob, {
					Position = UDim2.fromOffset(state and 25 or 3, 3),
					BackgroundColor3 = state and theme.OnAccent or theme.Text,
				}, 0.3, Enum.EasingStyle.Back)
			end
			render()
			local api = {}
			function api:Set(v)
				state = v == true
				render()
				fire(opts.Callback, state)
			end
			function api:Get() return state end
			connect(holder.Activated, function() api:Set(not state) end)
			return finish(api, holder, name, opts)
		end

		function Tab:Slider(opts)
			local min, max, step = opts.Min or 0, opts.Max or 100, opts.Increment or 1
			local value = math.clamp(opts.Default or min, min, max)
			local holder = row(ROW + 20 + tall(opts))
			local name = heading(holder, opts, 0.7)
			local readout = text({ TextXAlignment = Enum.TextXAlignment.Right, Position = UDim2.new(1, -94, 0, 0), Size = UDim2.fromOffset(80, ROW), Parent = holder })
			local bar = make("Frame", { Position = UDim2.new(0, 16, 1, -15), Size = UDim2.new(1, -32, 0, 5), BackgroundColor3 = theme.Stroke, BorderSizePixel = 0, Parent = holder }, { round() })
			local fill = make("Frame", { BackgroundColor3 = theme.Accent, BorderSizePixel = 0, Parent = bar }, { round() })
			local knob = make("Frame", { AnchorPoint = Vector2.new(0.5, 0.5), Size = UDim2.fromOffset(13, 13), BackgroundColor3 = theme.Accent, BorderSizePixel = 0, Parent = bar }, { round() })
			local hit = make("TextButton", { Text = "", BackgroundTransparency = 1, Position = UDim2.new(0, 8, 1, -28), Size = UDim2.new(1, -16, 0, 28), Parent = holder })
			local function render()
				local alpha = max > min and (value - min) / (max - min) or 0
				tween(fill, { Size = UDim2.fromScale(alpha, 1) }, 0.12)
				tween(knob, { Position = UDim2.fromScale(alpha, 0.5) }, 0.12)
				readout.Text = tostring(math.floor(value * 1000 + 0.5) / 1000) .. (opts.Suffix or "")
			end
			render()
			local api = {}
			function api:Set(v)
				v = math.clamp(min + math.floor((v - min) / step + 0.5) * step, min, max)
				if v ~= value then
					value = v
					render()
					fire(opts.Callback, value)
				end
			end
			function api:Get() return value end
			slideDrag(holder, hit, bar, function()
				tween(knob, { Size = UDim2.fromOffset(19, 19) }, 0.2, Enum.EasingStyle.Back)
			end, function(alpha)
				api:Set(min + (max - min) * alpha)
			end, function()
				tween(knob, { Size = UDim2.fromOffset(13, 13) }, 0.2)
			end)
			return finish(api, holder, name, opts)
		end

		function Tab:Dropdown(opts)
			local multi = opts.Multi == true
			local H = ROW + tall(opts)
			local holder = row(H)
			local header = button({ Size = UDim2.new(1, 0, 0, H), Parent = holder })
			lively(header)
			local name = heading(header, opts, 0.5)
			local shown = text({
				TextColor3 = theme.Muted, TextXAlignment = Enum.TextXAlignment.Right,
				Position = UDim2.fromScale(0.5, 0), Size = UDim2.new(0.5, -38, 1, 0), Parent = header,
			})
			local arrow = icon("chevron-down", header, UDim2.new(1, -30, 0.5, -8), 16, theme.Muted)
			local list = make("ScrollingFrame", {
				Position = UDim2.fromOffset(6, H + 4), BackgroundTransparency = 1, BorderSizePixel = 0,
				ScrollBarThickness = 2, CanvasSize = UDim2.new(), Parent = holder,
			}, { make("UIListLayout", { Padding = UDim.new(0, 4), SortOrder = Enum.SortOrder.LayoutOrder }) })

			local options, chosen, marks, open = {}, {}, {}, false
			local rows, render = {}, nil
			local find = make("TextBox", {
				Position = UDim2.fromOffset(6, H + 4), Size = UDim2.new(1, -12, 0, ROW - 10), Text = "",
				PlaceholderText = "Search options", PlaceholderColor3 = theme.Muted, TextColor3 = theme.Text,
				BackgroundColor3 = theme.Background, BorderSizePixel = 0, Font = Enum.Font.BuilderSans,
				TextSize = 14, ClearTextOnFocus = false, Visible = false, Parent = holder,
			}, { corner(8) })
			local function value()
				local result = {}
				for _, o in ipairs(options) do
					if chosen[o] then table.insert(result, o) end
				end
				if multi then return result end
				return result[1]
			end
			function render()
				local names = {}
				for _, o in ipairs(options) do
					if chosen[o] then table.insert(names, tostring(o)) end
					if marks[o] then tween(marks[o], { ImageTransparency = chosen[o] and 0 or 1 }, 0.2) end
				end
				shown.Text = #names > 0 and table.concat(names, ", ") or "None"
				local searching = opts.Search or #options > 6
				local extra = searching and ROW - 6 or 0
				local q, visible = string.lower(find.Text), 0
				for option, button_ in pairs(rows) do
					button_.Visible = q == "" or string.find(string.lower(tostring(option)), q, 1, true) ~= nil
					if button_.Visible then visible = visible + 1 end
				end
				local listHeight = math.min(#options * (ROW - 2), 140)
				find.Visible = searching
				list.Position = UDim2.fromOffset(6, H + 4 + extra)
				list.Size = UDim2.new(1, -12, 0, listHeight)
				list.CanvasSize = UDim2.fromOffset(0, visible * (ROW - 2))
				tween(holder, { Size = UDim2.new(1, 0, 0, open and H + extra + listHeight + 8 or H) }, 0.3)
				tween(arrow, { Rotation = open and 180 or 0 }, 0.3)
			end

			local api = {}
			-- multi dropdowns take a list, single ones take one value
			function api:Set(v)
				chosen = {}
				if multi then
					for _, o in ipairs(v or {}) do chosen[o] = true end
				elseif v ~= nil then
					chosen[v] = true
				end
				render()
				fire(opts.Callback, value())
			end
			function api:Get() return value() end
			function api:Refresh(newOptions)
				options, marks, rows = newOptions or {}, {}, {}
				for _, child in ipairs(list:GetChildren()) do
					if child:IsA("TextButton") then child:Destroy() end
				end
				for i, option in ipairs(options) do
					local b = button({ LayoutOrder = i, BackgroundColor3 = theme.Background, Size = UDim2.new(1, -4, 0, ROW - 6), Parent = list }, 8)
					lively(b, "Background")
					text({ Text = tostring(option), Position = UDim2.fromOffset(12, 0), Size = UDim2.new(1, -42, 1, 0), Parent = b })
					rows[option] = b
					marks[option] = icon("check", b, UDim2.new(1, -26, 0.5, -7), 14)
					b.Activated:Connect(function()
						if multi then
							chosen[option] = not chosen[option] or nil
						else
							chosen, open = { [option] = true }, false
						end
						render()
						fire(opts.Callback, value())
					end)
				end
				render()
			end

			if multi then
				for _, o in ipairs(opts.Default or {}) do chosen[o] = true end
			elseif opts.Default ~= nil then
				chosen[opts.Default] = true
			end
			api:Refresh(opts.Options)
			connect(find:GetPropertyChangedSignal("Text"), function() render() end)
			connect(header.Activated, function()
				open = not open
				render()
			end)
			return finish(api, holder, name, opts)
		end

		function Tab:Textbox(opts)
			local holder = row(ROW + tall(opts))
			local name = heading(holder, opts, 0.45)
			local box = make("TextBox", {
				Position = UDim2.new(0.45, 0, 0, 6), Size = UDim2.new(0.55, -8, 1, -12),
				BackgroundColor3 = theme.Background, TextColor3 = theme.Text,
				PlaceholderText = opts.Placeholder or "Type here", PlaceholderColor3 = theme.Muted,
				Text = opts.Default or "", Font = Enum.Font.BuilderSans, TextSize = 14,
				ClearTextOnFocus = false, ClipsDescendants = true, Parent = holder,
			}, { corner(8) })
			local edge = outline(box)
			connect(box.Focused, function() tween(edge, { Color = theme.Accent }) end)
			connect(box.FocusLost, function(enter)
				tween(edge, { Color = theme.Stroke })
				fire(opts.Callback, box.Text, enter)
			end)
			return finish({
				Get = function() return box.Text end,
				Set = function(_, v) box.Text = tostring(v); fire(opts.Callback, box.Text, false) end,
			}, holder, name, opts)
		end

		-- With no keyboard, tapping the keybind button runs its action instead
		function Tab:Keybind(opts)
			local holder = row(ROW + tall(opts))
			local name = heading(holder, opts, 0.6)
			local key, listening = opts.Default, false
			local function label()
				if touch then return "Tap to run" end
				return key and key.Name or "None"
			end
			local b = button({
				Text = label(), BackgroundColor3 = theme.Background, TextSize = 13,
				Position = UDim2.new(1, -112, 0, 6), Size = UDim2.new(0, 104, 1, -12), Parent = holder,
			}, 8)
			lively(b, "Background")
			connect(b.Activated, function()
				if touch then
					fire(opts.Callback, key)
				else
					listening, capturing = true, true
					b.Text = "Press a key"
				end
			end)
			connect(UserInputService.InputBegan, function(input, processed)
				if not holder.Parent then return end
				if listening and input.UserInputType == Enum.UserInputType.Keyboard then
					listening, capturing = false, false
					key = input.KeyCode ~= Enum.KeyCode.Backspace and input.KeyCode or nil
					b.Text = label()
					fire(opts.Changed, key)
				elseif not processed and not capturing and not locked and key and input.KeyCode == key then
					fire(opts.Callback, key)
				end
			end)
			return finish({
				Get = function() return key end,
				Set = function(_, v) key = v; b.Text = label(); fire(opts.Changed, key) end,
			}, holder, name, opts)
		end

		function Tab:Divider()
			local holder = row(1)
			holder.BackgroundColor3 = theme.Stroke
		end

		function Tab:Progress(opts)
			local holder = row(ROW + 14 + tall(opts))
			local name = heading(holder, opts, 0.7)
			local readout = text({ TextColor3 = theme.Muted, TextXAlignment = Enum.TextXAlignment.Right, Position = UDim2.new(1, -94, 0, 0), Size = UDim2.fromOffset(80, ROW), Parent = holder })
			local bar = make("Frame", { Position = UDim2.new(0, 14, 1, -13), Size = UDim2.new(1, -28, 0, 6), BackgroundColor3 = theme.Stroke, BorderSizePixel = 0, Parent = holder }, { round() })
			local fill = make("Frame", { Size = UDim2.fromScale(0, 1), BackgroundColor3 = theme.Accent, BorderSizePixel = 0, Parent = bar }, { round() })
			local value = 0
			local api = {}
			function api:Set(v)
				value = math.clamp(v, 0, 100)
				tween(fill, { Size = UDim2.fromScale(value / 100, 1) }, 0.4)
				readout.Text = math.floor(value + 0.5) .. "%"
			end
			function api:Get() return value end
			api:Set(opts.Value or 0)
			return finish(api, holder, name, opts)
		end

		function Tab:Segmented(opts)
			local options = opts.Options
			local count = math.max(#options, 1)
			local holder = row(ROW * 2 - 4 + tall(opts))
			local name = heading(holder, opts, 1)
			local strip = make("Frame", { Position = UDim2.new(0, 10, 1, -ROW + 2), Size = UDim2.new(1, -20, 0, ROW - 10), BackgroundColor3 = theme.Background, BorderSizePixel = 0, Parent = holder }, { corner(9) })
			local pill = make("Frame", { Size = UDim2.new(1 / count, -6, 1, -6), Position = UDim2.new(0, 3, 0, 3), BackgroundColor3 = theme.Accent, BorderSizePixel = 0, Parent = strip }, { corner(7) })
			local selected, labels = opts.Default or options[1], {}
			local function render()
				for i, option in ipairs(options) do
					local on = option == selected
					if on then tween(pill, { Position = UDim2.new((i - 1) / count, 3, 0, 3) }, 0.3) end
					tween(labels[i], { TextColor3 = on and theme.OnAccent or theme.Muted }, 0.2)
				end
			end
			local api = {}
			function api:Set(v)
				if not table.find(options, v) then return end
				selected = v
				render()
				fire(opts.Callback, v)
			end
			function api:Get() return selected end
			for i, option in ipairs(options) do
				local b = make("TextButton", {
					Text = tostring(option), BackgroundTransparency = 1, Font = Enum.Font.BuilderSansMedium,
					TextSize = 13, TextColor3 = theme.Muted, ZIndex = 2,
					Position = UDim2.fromScale((i - 1) / count, 0), Size = UDim2.fromScale(1 / count, 1), Parent = strip,
				})
				labels[i] = b
				connect(b.Activated, function() api:Set(option) end)
			end
			render()
			return finish(api, holder, name, opts)
		end

		function Tab:ColorPicker(opts)
			local H = ROW + tall(opts)
			local holder = row(H)
			local header = button({ Size = UDim2.new(1, 0, 0, H), Parent = holder })
			lively(header)
			local name = heading(header, opts, 0.7)
			local swatch = make("Frame", { Position = UDim2.new(1, -50, 0.5, -11), Size = UDim2.fromOffset(36, 22), BorderSizePixel = 0, Parent = header }, { corner(7) })
			outline(swatch)
			noPaint[swatch] = "all"

			local function area(y, height)
				return make("TextButton", {
					Text = "", AutoButtonColor = false, BorderSizePixel = 0, BackgroundColor3 = Color3.new(1, 1, 1),
					Position = UDim2.fromOffset(12, H + y), Size = UDim2.new(1, -24, 0, height), Parent = holder,
				}, { corner(7) })
			end
			local square = area(6, 110)
			noPaint[square] = "all"
			local function shade(color, rotation, from, to)
				make("Frame", { Size = UDim2.fromScale(1, 1), BackgroundColor3 = color, BorderSizePixel = 0, Parent = square }, {
					corner(7), make("UIGradient", { Rotation = rotation, Transparency = NumberSequence.new(from, to) }),
				})
			end
			shade(Color3.new(1, 1, 1), 0, 0, 1)
			shade(Color3.new(0, 0, 0), 90, 1, 0)
			local cursor = make("Frame", { AnchorPoint = Vector2.new(0.5, 0.5), Size = UDim2.fromOffset(12, 12), BackgroundTransparency = 1, ZIndex = 3, Parent = square }, { round() })
			make("UIStroke", { Color = Color3.new(1, 1, 1), Thickness = 2, Parent = cursor })

			local hueBar = area(124, 16)
			noPaint[hueBar] = "all"
			local keys = {}
			for i = 0, 6 do
				table.insert(keys, ColorSequenceKeypoint.new(i / 6, Color3.fromHSV(i / 6, 1, 1)))
			end
			make("UIGradient", { Color = ColorSequence.new(keys), Parent = hueBar })
			local marker = make("Frame", { AnchorPoint = Vector2.new(0.5, 0.5), Size = UDim2.fromOffset(6, 22), BackgroundColor3 = Color3.new(1, 1, 1), BorderSizePixel = 0, Parent = hueBar }, { round() })
			make("UIStroke", { Color = Color3.new(0, 0, 0), Parent = marker })

			local hex = make("TextBox", {
				Position = UDim2.fromOffset(12, H + 148), Size = UDim2.new(1, -24, 0, 30),
				BackgroundColor3 = theme.Background, BorderSizePixel = 0, TextColor3 = theme.Text,
				Font = Enum.Font.Code, TextSize = 14, ClearTextOnFocus = false, Parent = holder,
			}, { corner(8) })

			local h, s, v = (opts.Default or Color3.new(1, 1, 1)):ToHSV()
			local open = false
			local function render(notify)
				local color = Color3.fromHSV(h, s, v)
				swatch.BackgroundColor3 = color
				square.BackgroundColor3 = Color3.fromHSV(h, 1, 1)
				cursor.Position = UDim2.fromScale(s, 1 - v)
				marker.Position = UDim2.fromScale(h, 0.5)
				hex.Text = "#" .. string.upper(color:ToHex())
				if notify then fire(opts.Callback, color) end
			end
			render(false)

			local function alpha(input, target, axis)
				return math.clamp((input.Position[axis] - target.AbsolutePosition[axis]) / math.max(target.AbsoluteSize[axis], 1), 0, 1)
			end
			local function dragger(target, apply)
				drag(target, function(input)
					if records[holder] and records[holder].locked then return false end
					page.ScrollingEnabled = false
					apply(input)
				end, apply, function()
					page.ScrollingEnabled = true
				end)
			end
			dragger(square, function(input)
				s, v = alpha(input, square, "X"), 1 - alpha(input, square, "Y")
				render(true)
			end)
			dragger(hueBar, function(input)
				h = alpha(input, hueBar, "X")
				render(true)
			end)

			local api = {}
			function api:Set(color)
				h, s, v = color:ToHSV()
				render(true)
			end
			function api:Get() return Color3.fromHSV(h, s, v) end
			connect(hex.FocusLost, function()
				local ok, color = pcall(Color3.fromHex, hex.Text)
				if ok then api:Set(color) else render(false) end
			end)
			connect(header.Activated, function()
				open = not open
				tween(holder, { Size = UDim2.new(1, 0, 0, open and H + 186 or H) }, 0.3)
			end)
			return finish(api, holder, name, opts)
		end

		function Tab:Label(opts)
			local holder = row(ROW + tall(opts))
			local name = heading(holder, opts, 1)
			name.TextColor3 = theme.Muted
			return finish({ Set = function(_, v) name.Text = v end }, holder, name, opts)
		end

		function Tab:ButtonRow(opts)
			local holder = row(ROW)
			holder.BackgroundTransparency = 1
			local names, count = {}, math.max(#opts.Buttons, 1)
			for i, item in ipairs(opts.Buttons) do
				table.insert(names, item.Name)
				local b = button({ Position = UDim2.new((i - 1) / count, i == 1 and 0 or 3, 0, 0), Size = UDim2.new(1 / count, -4, 1, 0), Parent = holder })
				lively(b)
				local hasIcon = not blank(item.Icon)
				if hasIcon then icon(item.Icon, b, UDim2.new(0, 10, 0.5, -8), 16) end
				text({ Text = item.Name, TextSize = 13, TextXAlignment = Enum.TextXAlignment.Center, Position = UDim2.fromOffset(hasIcon and 26 or 4, 0), Size = UDim2.new(1, hasIcon and -30 or -8, 1, 0), Parent = b })
				connect(b.Activated, function() fire(item.Callback) end)
			end
			records[holder].name = table.concat(names, " ")
		end

		function Tab:Code(opts)
			local source = opts.Code or ""
			local _, breaks = string.gsub(source, "\n", "")
			local holder = row(46 + math.min(breaks + 1, 12) * 15)
			records[holder].name = opts.Title or "Code"
			text({ Text = opts.Title or "Code", Font = Enum.Font.BuilderSansBold, Position = UDim2.fromOffset(14, 8), Size = UDim2.new(1, -60, 0, 22), Parent = holder })
			local copy = button({ Position = UDim2.new(1, -38, 0, 6), Size = UDim2.fromOffset(30, 26), BackgroundColor3 = theme.Background, Parent = holder }, 7)
			lively(copy, "Background")
			icon("copy", copy, UDim2.fromOffset(7, 5), 16)
			local label = text({
				Text = source, Font = Enum.Font.Code, TextSize = 13, TextColor3 = theme.Muted,
				TextYAlignment = Enum.TextYAlignment.Top, Position = UDim2.fromOffset(14, 36),
				Size = UDim2.new(1, -28, 1, -42), Parent = holder,
			})
			connect(copy.Activated, function()
				local ok = Window:Copy(source)
				Window:Notify({ Title = ok and "Copied" or "Copy not supported", Icon = "copy", Duration = 2 })
			end)
			return { Set = function(_, v) source = v; label.Text = v end }
		end

		function Tab:Stepper(opts)
			local min, max, step = opts.Min or 0, opts.Max or 10, opts.Increment or 1
			local value = math.clamp(opts.Default or min, min, max)
			local holder = row(ROW + tall(opts))
			local name = heading(holder, opts, 0.55)
			local function side(x, iconName)
				local b = button({ Position = UDim2.new(1, x, 0.5, -13), Size = UDim2.fromOffset(28, 26), BackgroundColor3 = theme.Background, Parent = holder }, 8)
				lively(b, "Background")
				icon(iconName, b, UDim2.fromOffset(7, 6), 14)
				return b
			end
			local less, more = side(-112, "minus"), side(-36, "plus")
			local readout = text({ TextXAlignment = Enum.TextXAlignment.Center, Position = UDim2.new(1, -82, 0, 0), Size = UDim2.new(0, 44, 1, 0), Parent = holder })
			readout.Text = tostring(value)
			local api = {}
			function api:Set(v)
				v = math.clamp(v, min, max)
				if v == value then return end
				value = v
				readout.Text = tostring(value)
				fire(opts.Callback, value)
			end
			function api:Get() return value end
			connect(less.Activated, function() api:Set(value - step) end)
			connect(more.Activated, function() api:Set(value + step) end)
			return finish(api, holder, name, opts)
		end

		-- Sliders: a mouse press slides at once; a finger must move sideways (or tap),
		-- so scrolling the page never changes a value by accident.
		function slideDrag(holder, hit, bar, onBegin, onAlpha, onDone)
			local mode, origin
			local function alpha(x)
				return math.clamp((x - bar.AbsolutePosition.X) / math.max(bar.AbsoluteSize.X, 1), 0, 1)
			end
			local function begin()
				mode = "slide"
				page.ScrollingEnabled = false
				onBegin(alpha(origin.X))
				onAlpha(alpha(origin.X))
			end
			drag(hit, function(input)
				if records[holder] and records[holder].locked then return false end
				origin, mode = input.Position, "wait"
				if input.UserInputType == Enum.UserInputType.MouseButton1 then begin() end
			end, function(input)
				if mode == "wait" then
					local d = input.Position - origin
					if math.abs(d.X) > 6 and math.abs(d.X) >= math.abs(d.Y) then
						begin()
					elseif math.abs(d.Y) > 6 then
						mode = "scroll"
					end
				end
				if mode == "slide" then onAlpha(alpha(input.Position.X)) end
			end, function()
				if mode == "wait" then begin() end
				mode = nil
				page.ScrollingEnabled = true
				onDone()
			end)
		end

		function Tab:RangeSlider(opts)
			local min, max, step = opts.Min or 0, opts.Max or 100, opts.Increment or 1
			local default = opts.Default or { min, max }
			local low, high = math.clamp(default[1], min, max), math.clamp(default[2], min, max)
			local holder = row(ROW + 20 + tall(opts))
			local name = heading(holder, opts, 0.65)
			local readout = text({ TextXAlignment = Enum.TextXAlignment.Right, Position = UDim2.new(1, -134, 0, 0), Size = UDim2.fromOffset(120, ROW), Parent = holder })
			local bar = make("Frame", { Position = UDim2.new(0, 16, 1, -15), Size = UDim2.new(1, -32, 0, 5), BackgroundColor3 = theme.Stroke, BorderSizePixel = 0, Parent = holder }, { round() })
			local fill = make("Frame", { BackgroundColor3 = theme.Accent, BorderSizePixel = 0, Parent = bar }, { round() })
			local function newKnob()
				return make("Frame", { AnchorPoint = Vector2.new(0.5, 0.5), Size = UDim2.fromOffset(14, 14), BackgroundColor3 = theme.Accent, BorderSizePixel = 0, ZIndex = 2, Parent = bar }, { round() })
			end
			local first, second = newKnob(), newKnob()
			local hit = make("TextButton", { Text = "", BackgroundTransparency = 1, Position = UDim2.new(0, 8, 1, -28), Size = UDim2.new(1, -16, 0, 28), Parent = holder })
			local function ratio(v)
				return max > min and (v - min) / (max - min) or 0
			end
			local function render()
				local a, b = ratio(low), ratio(high)
				tween(first, { Position = UDim2.fromScale(a, 0.5) }, 0.1)
				tween(second, { Position = UDim2.fromScale(b, 0.5) }, 0.1)
				tween(fill, { Position = UDim2.fromScale(a, 0), Size = UDim2.fromScale(b - a, 1) }, 0.1)
				readout.Text = low .. " - " .. high .. (opts.Suffix or "")
			end
			render()
			local function snap(v)
				return math.clamp(min + math.floor((v - min) / step + 0.5) * step, min, max)
			end
			local api = {}
			function api:Set(range)
				low, high = snap(math.min(range[1], range[2])), snap(math.max(range[1], range[2]))
				render()
				fire(opts.Callback, low, high)
			end
			function api:Get() return { low, high } end
			local lower
			slideDrag(holder, hit, bar, function(a)
				lower = math.abs(a - ratio(low)) <= math.abs(a - ratio(high))
			end, function(a)
				local v = snap(min + (max - min) * a)
				if lower then v = math.min(v, high) else v = math.max(v, low) end
				if v ~= (lower and low or high) then
					if lower then low = v else high = v end
					render()
					fire(opts.Callback, low, high)
				end
			end, function() end)
			return finish(api, holder, name, opts)
		end

		-- Full player card with visualizer, seek bar, controls and playlist
		function Tab:MusicPlayer()
			local function clock(seconds)
				return string.format("%d:%02d", math.floor(seconds / 60), math.floor(seconds % 60))
			end
			local card = row(236)
			records[card].name = "music player"
			local disc = make("Frame", { Position = UDim2.fromOffset(14, 14), Size = UDim2.fromOffset(80, 80), BackgroundColor3 = theme.Background, BorderSizePixel = 0, Parent = card }, { round() })
			sheen(disc)
			logo(disc, 46, UDim2.fromOffset(17, 17))
			local songName = text({ Text = "Nothing playing", Font = Enum.Font.BuilderSansBold, TextSize = 17, Position = UDim2.fromOffset(108, 14), Size = UDim2.new(1, -122, 0, 22), Parent = card })
			local status = text({ Text = "", TextColor3 = theme.Muted, TextSize = 13, Position = UDim2.fromOffset(108, 36), Size = UDim2.new(1, -122, 0, 16), Parent = card })
			local strip = make("Frame", { Position = UDim2.fromOffset(108, 56), Size = UDim2.new(1, -122, 0, 36), BackgroundTransparency = 1, Parent = card })
			local bars = {}
			for i = 1, 28 do
				bars[i] = make("Frame", { AnchorPoint = Vector2.new(0, 1), Position = UDim2.new((i - 1) / 28, 1, 1, 0), Size = UDim2.new(1 / 28, -3, 0, 3), BackgroundColor3 = Color3.new(1, 1, 1), BorderSizePixel = 0, Parent = strip }, {
					make("UIGradient", { Rotation = 90, Color = ColorSequence.new(Color3.fromRGB(253, 178, 208), Color3.fromRGB(150, 100, 218)) }),
				})
				noPaint[bars[i]] = "all"
			end

			local function track(y, x, width)
				local bar = make("Frame", { Position = UDim2.new(0, x, 0, y), Size = UDim2.new(1, width, 0, 5), BackgroundColor3 = theme.Stroke, BorderSizePixel = 0, Parent = card }, { round() })
				local fill = make("Frame", { Size = UDim2.fromScale(0, 1), BackgroundColor3 = theme.Accent, BorderSizePixel = 0, Parent = bar }, { round() })
				local hit = make("TextButton", { Text = "", BackgroundTransparency = 1, Position = UDim2.new(0, x, 0, y - 10), Size = UDim2.new(1, width, 0, 25), Parent = card })
				return bar, fill, hit
			end
			local seekBar, seekFill, seekHit = track(108, 14, -28)
			local elapsed = text({ Text = "0:00", TextColor3 = theme.Muted, TextSize = 12, Position = UDim2.fromOffset(14, 118), Size = UDim2.fromOffset(60, 14), Parent = card })
			local length = text({ Text = "0:00", TextColor3 = theme.Muted, TextSize = 12, TextXAlignment = Enum.TextXAlignment.Right, Position = UDim2.new(1, -74, 0, 118), Size = UDim2.fromOffset(60, 14), Parent = card })
			local seeking = false
			slideDrag(card, seekHit, seekBar, function() seeking = true end, function(a)
				seekFill.Size = UDim2.fromScale(a, 1)
				Music:Seek(a)
			end, function() seeking = false end)

			local function control(x, size, iconName, accent)
				local base = accent and theme.Accent or theme.Background
				local b = button({ Position = UDim2.new(0.5, x, 0, 156 - size / 2), Size = UDim2.fromOffset(size, size), BackgroundColor3 = base, Parent = card }, size / 2)
				lively(b, accent and "Accent" or "Background", accent and "Muted" or "Hover")
				local image = icon(iconName, b, UDim2.fromOffset(size / 2 - 8, size / 2 - 8), 16, accent and theme.OnAccent or theme.Text)
				return b, image
			end
			local shuffle, shuffleIcon = control(-116, 32, "shuffle")
			local previous = control(-72, 36, "skip-back")
			local play, playIcon = control(-24, 48, "play", true)
			local following = control(36, 36, "skip-forward")
			local loop, loopIcon = control(84, 32, "repeat")
			connect(shuffle.Activated, function() Music:SetShuffle(not Music.Shuffle) end)
			connect(previous.Activated, function() Music:Previous() end)
			connect(play.Activated, function() Music:Toggle() end)
			connect(following.Activated, function() Music:Next() end)
			connect(loop.Activated, function()
				Music:SetLoop(Music.Loop == "All" and "One" or Music.Loop == "One" and "Off" or "All")
			end)

			local mute = button({ Position = UDim2.fromOffset(8, 196), Size = UDim2.fromOffset(28, 28), BackgroundTransparency = 1, Parent = card }, 8)
			local muteIcon = icon("volume-2", mute, UDim2.fromOffset(6, 6), 16, theme.Muted)
			connect(mute.Activated, function() Music:ToggleMute() end)
			local volumeBar, volumeFill, volumeHit = track(208, 40, -54)
			slideDrag(card, volumeHit, volumeBar, function() end, function(a) Music:SetVolume(a) end, function() end)

			-- Search Roblox's audio library from inside the menu
			local searchCard = row(ROW + 12)
			records[searchCard].name = "search songs"
			local query = make("TextBox", {
				Position = UDim2.fromOffset(8, 6), Size = UDim2.new(1, -56, 0, ROW), BackgroundColor3 = theme.Background, BorderSizePixel = 0,
				Text = "", PlaceholderText = "Search songs", PlaceholderColor3 = theme.Muted, TextColor3 = theme.Text,
				Font = Enum.Font.BuilderSans, TextSize = 15, ClearTextOnFocus = false, ClipsDescendants = true, Parent = searchCard,
			}, { corner(8) })
			local go = button({ Position = UDim2.new(1, -44, 0, 6), Size = UDim2.fromOffset(36, ROW), BackgroundColor3 = theme.Accent, Parent = searchCard }, 8)
			lively(go, "Accent", "Muted")
			icon("search", go, UDim2.fromOffset(10, ROW / 2 - 8), 16, theme.OnAccent)
			local results = make("ScrollingFrame", { Position = UDim2.fromOffset(8, ROW + 12), Size = UDim2.new(1, -16, 0, 176), BackgroundTransparency = 1, BorderSizePixel = 0, ScrollBarThickness = 2, CanvasSize = UDim2.new(), Parent = searchCard }, {
				make("UIListLayout", { Padding = UDim.new(0, 4), SortOrder = Enum.SortOrder.LayoutOrder }),
			})
			local searching = 0
			local function search()
				if query.Text == "" then
					searching = searching + 1
					tween(searchCard, { Size = UDim2.new(1, 0, 0, ROW + 12) }, 0.25)
					return
				end
				searching = searching + 1
				local mine = searching
				task.spawn(function()
					for _, child in ipairs(results:GetChildren()) do
						if not child:IsA("UIListLayout") then child:Destroy() end
					end
					tween(searchCard, { Size = UDim2.new(1, 0, 0, ROW + 196) }, 0.3)
					local wait_ = text({ Text = "Searching...", TextColor3 = theme.Muted, TextXAlignment = Enum.TextXAlignment.Center, Size = UDim2.new(1, 0, 0, 30), Parent = results })
					local found, reason = Music:Search(query.Text)
					if mine ~= searching or not searchCard.Parent then return end
					if not found or #found == 0 then
						wait_.Text = reason or "No songs found."
						return
					end
					wait_:Destroy()
					results.CanvasSize = UDim2.fromOffset(0, #found * 46)
					for i, song in ipairs(found) do
						local b = button({ LayoutOrder = i, Size = UDim2.new(1, -4, 0, 42), BackgroundColor3 = theme.Background, Parent = results }, 8)
						lively(b, "Background")
						text({ Text = tostring(song.Name), TextSize = 14, Position = UDim2.fromOffset(10, 4), Size = UDim2.new(1, -52, 0, 18), Parent = b })
						local seconds = math.floor(song.Duration or 0)
						text({ Text = tostring(song.Artist or "Unknown") .. "  |  " .. string.format("%d:%02d", math.floor(seconds / 60), seconds % 60), TextColor3 = theme.Muted, TextSize = 12, Position = UDim2.fromOffset(10, 22), Size = UDim2.new(1, -52, 0, 16), Parent = b })
						local add = button({ Position = UDim2.new(1, -36, 0.5, -15), Size = UDim2.fromOffset(30, 30), Parent = b }, 15)
						icon("plus", add, UDim2.fromOffset(8, 8), 14)
						b.Activated:Connect(function() Music:PlayNow(song) end)
						add.Activated:Connect(function()
							Music:Add(song)
							Window:Notify({ Title = "Added", Content = tostring(song.Name), Icon = "music", Duration = 2 })
						end)
					end
				end)
			end
			connect(go.Activated, search)
			connect(query.FocusLost, function(enter) if enter then search() end end)

			local listHolder = row(ROW)
			records[listHolder].name = "playlist"
			local list = make("ScrollingFrame", { Position = UDim2.fromOffset(6, 6), Size = UDim2.new(1, -12, 1, -12), BackgroundTransparency = 1, BorderSizePixel = 0, ScrollBarThickness = 2, CanvasSize = UDim2.new(), Parent = listHolder }, {
				make("UIListLayout", { Padding = UDim.new(0, 4), SortOrder = Enum.SortOrder.LayoutOrder }),
			})
			local shownKey
			local drawList
			function drawList()
				local parts = { tostring(Music.Index) }
				for _, t in ipairs(Music.Tracks) do table.insert(parts, tostring(t.Name)) end
				local key = table.concat(parts, "|")
				if key == shownKey then return end
				shownKey = key
				for _, child in ipairs(list:GetChildren()) do
					if not child:IsA("UIListLayout") then child:Destroy() end
				end
				local count = #Music.Tracks
				listHolder.Size = UDim2.new(1, 0, 0, math.clamp(count, 1, 4) * (ROW - 2) + 12)
				list.CanvasSize = UDim2.fromOffset(0, count * (ROW - 2))
				if count == 0 then
					text({ Text = "No songs yet. Add one below.", TextColor3 = theme.Muted, TextXAlignment = Enum.TextXAlignment.Center, Size = UDim2.new(1, 0, 0, ROW - 6), Parent = list })
				end
				for i, t in ipairs(Music.Tracks) do
					local on = i == Music.Index
					local b = button({ LayoutOrder = i, Size = UDim2.new(1, -4, 0, ROW - 6), BackgroundColor3 = on and theme.Hover or theme.Background, Parent = list }, 8)
					lively(b, on and "Hover" or "Background")
					icon(on and "play" or "music", b, UDim2.new(0, 10, 0.5, -7), 14, on and theme.Text or theme.Muted)
					text({ Text = tostring(t.Name), TextColor3 = on and theme.Text or theme.Muted, Position = UDim2.fromOffset(32, 0), Size = UDim2.new(1, -96, 1, 0), Parent = b })
					local grip = button({ Position = UDim2.new(1, -60, 0.5, -13), Size = UDim2.fromOffset(28, 26), BackgroundTransparency = 1, Parent = b }, 8)
					icon("grip-vertical", grip, UDim2.fromOffset(7, 6), 14, theme.Muted)
					grip.InputBegan:Connect(function(input)
						local kind = input.UserInputType
						if held or input.UserInputState ~= Enum.UserInputState.Begin then return end
						if kind ~= Enum.UserInputType.MouseButton1 and kind ~= Enum.UserInputType.Touch then return end
						held = grip
						page.ScrollingEnabled, list.ScrollingEnabled = false, false
						b.BackgroundColor3 = theme.Stroke
						local startY, target = input.Position.Y, i
						local moving, ending
						moving = UserInputService.InputChanged:Connect(function(now)
							if now == input or (kind == Enum.UserInputType.MouseButton1 and now.UserInputType == Enum.UserInputType.MouseMovement) then
								local step = (ROW - 2) * math.max(scale.Scale, 0.1)
								target = math.clamp(i + math.floor((now.Position.Y - startY) / step + 0.5), 1, #Music.Tracks)
								for _, other in ipairs(list:GetChildren()) do
									if other:IsA("TextButton") then
										other.BackgroundColor3 = other.LayoutOrder == target and theme.Stroke or theme.Background
									end
								end
								status.Text = "Move to position " .. target
							end
						end)
						ending = UserInputService.InputEnded:Connect(function(now)
							if now == input or (kind == Enum.UserInputType.MouseButton1 and now.UserInputType == kind) then
								moving:Disconnect()
								ending:Disconnect()
								held = nil
								page.ScrollingEnabled, list.ScrollingEnabled = true, true
								shownKey = nil
								Music:Move(i, target)
								drawList()
							end
						end)
					end)
					local remove = button({ Position = UDim2.new(1, -30, 0.5, -12), Size = UDim2.fromOffset(24, 24), BackgroundTransparency = 1, Parent = b }, 12)
					icon("x", remove, UDim2.fromOffset(6, 6), 12, theme.Muted)
					b.Activated:Connect(function() Music:Play(i) end)
					remove.Activated:Connect(function() Music:Remove(i) end)
				end
			end

			Music:OnChanged(function()
				if not card.Parent then return end
				local current = Music:Current()
				songName.Text = current and current.Name or "Nothing playing"
				status.Text = current and (current.Artist or Music.Status) or "Pick a song"
				playIcon.Image = assetUrl(Music.Playing and "pause" or "play")
				shuffleIcon.ImageColor3 = Music.Shuffle and theme.Text or theme.Stroke
				loopIcon.Image = assetUrl(Music.Loop == "One" and "repeat-1" or "repeat")
				loopIcon.ImageColor3 = Music.Loop == "Off" and theme.Stroke or theme.Text
				volumeFill.Size = UDim2.fromScale(Music.Volume, 1)
				muteIcon.Image = assetUrl(Music.Volume > 0 and "volume-2" or "volume-x")
				drawList()
			end)

			local time = 0
			connect(RunService.Heartbeat, function(dt)
				if not page.Visible or not main.Visible then return end
				time = time + dt
				local sound = Music.Sound
				local loud = Music.Playing and math.clamp((sound.PlaybackLoudness or 0) / 350, 0, 1) or 0
				for i, bar in ipairs(bars) do
					local wave = math.abs(math.sin(time * 5 + i * 0.55) * math.cos(time * 2.3 + i * 0.27))
					local height = 3 + loud * (8 + 25 * wave)
					bar.Size = UDim2.new(1 / 28, -3, 0, height)
				end
				local total = sound.TimeLength or 0
				local position = sound.TimePosition or 0
				elapsed.Text, length.Text = clock(position), clock(total)
				if not seeking then
					seekFill.Size = UDim2.fromScale(total > 0 and math.clamp(position / total, 0, 1) or 0, 1)
				end
			end)

			self:Textbox({
				Name = "Add song", Icon = "music", Placeholder = "Audio ID or link",
				Callback = function(value, entered)
					value = string.match(value, "^%s*(.-)%s*$")
					if not entered or value == "" then return end
					local _, entry = Music:Add(value)
					if not entry then return end
					Window:Notify({ Title = "Added", Content = entry.Name, Icon = "music", Duration = 2 })
				end,
			})
			self:ButtonRow({ Buttons = {
				{ Name = "Speed", Icon = "activity", Callback = function()
					local following_ = { [1] = 1.25, [1.25] = 1.5, [1.5] = 0.75, [0.75] = 1 }
					Music:SetSpeed(following_[Music.Speed] or 1)
					Window:Notify({ Title = "Speed " .. Music.Speed .. "x", Icon = "activity", Duration = 1.5 })
				end },
				{ Name = "Save list", Icon = "check", Callback = function()
					Window:Notify({ Title = Music:SaveList() and "Playlist saved" or "Saving not supported", Icon = "music", Duration = 2 })
				end },
				{ Name = "Load list", Icon = "clock", Callback = function()
					Window:Notify({ Title = Music:LoadList() and "Playlist loaded" or "No saved playlist", Icon = "music", Duration = 2 })
				end },
			} })
			self:Textbox({
				Name = "Playlist link", Icon = "link", Placeholder = "Paste a list link",
				Callback = function(value, entered)
					if not entered or value == "" then return end
					task.spawn(function()
						local added, reason = Music:Fetch(value)
						Window:Notify({ Title = added .. " songs added", Content = reason or "", Icon = "music", Duration = 3 })
					end)
				end,
			})
			self:Segmented({
				Name = "Sound", Options = { "Normal", "Bass", "Vocal", "Soft", "Echo" }, Default = "Normal",
				Callback = function(value) Music:SetEffect(value) end,
			})
			self:Segmented({
				Name = "Sleep timer", Options = { "Off", "15 min", "30 min", "60 min" }, Default = "Off",
				Callback = function(value) Music:SetSleep(tonumber(string.match(value, "%d+")) or 0) end,
			})
			self:ButtonRow({ Buttons = {
				{ Name = "Mix list", Icon = "shuffle", Callback = function() Music:ShuffleList() end },
				{ Name = "Folder", Icon = "search", Callback = function()
					local added, reason = Music:LoadFolder("songs")
					Window:Notify({ Title = added .. " songs added", Content = reason or "From the songs folder.", Icon = "music", Duration = 3 })
				end },
				{ Name = "Clear", Icon = "trash", Callback = function() Music:Clear() end },
			} })
		end

		-- Everyone in the server, with search. Tap a row to copy the username.
		function Tab:PlayerList()
			local holder = row(286)
			records[holder].name = "players"
			local heading_ = text({ Text = "Players", Font = Enum.Font.BuilderSansBold, Position = UDim2.fromOffset(14, 8), Size = UDim2.new(1, -28, 0, 20), Parent = holder })
			local query = make("TextBox", { Position = UDim2.fromOffset(10, 34), Size = UDim2.new(1, -20, 0, 30), BackgroundColor3 = theme.Background, BorderSizePixel = 0, Text = "", PlaceholderText = "Find a player", PlaceholderColor3 = theme.Muted, TextColor3 = theme.Text, Font = Enum.Font.BuilderSans, TextSize = 14, ClearTextOnFocus = false, Parent = holder }, { corner(8) })
			local list = make("ScrollingFrame", { Position = UDim2.fromOffset(8, 72), Size = UDim2.new(1, -16, 1, -80), BackgroundTransparency = 1, BorderSizePixel = 0, ScrollBarThickness = 2, CanvasSize = UDim2.new(), Parent = holder }, {
				make("UIListLayout", { Padding = UDim.new(0, 4), SortOrder = Enum.SortOrder.LayoutOrder }),
			})
			local friends = {}
			local function draw()
				if not holder.Parent then return end
				for _, child in ipairs(list:GetChildren()) do
					if not child:IsA("UIListLayout") then child:Destroy() end
				end
				local q, shown = string.lower(query.Text), 0
				local everyone = Players:GetPlayers()
				heading_.Text = "Players (" .. #everyone .. ")"
				for _, who in ipairs(everyone) do
					local match = q == "" or string.find(string.lower(who.DisplayName .. " " .. who.Name), q, 1, true)
					if match then
						shown = shown + 1
						local b = button({ LayoutOrder = shown, Size = UDim2.new(1, -4, 0, 44), BackgroundColor3 = theme.Background, Parent = list }, 9)
						lively(b, "Background")
						make("ImageLabel", { Image = "rbxthumb://type=AvatarHeadShot&id=" .. who.UserId .. "&w=150&h=150", Position = UDim2.fromOffset(6, 5), Size = UDim2.fromOffset(34, 34), BackgroundColor3 = theme.Element, BorderSizePixel = 0, Parent = b }, { round() })
						text({ Text = who.DisplayName, TextSize = 14, Position = UDim2.fromOffset(48, 5), Size = UDim2.new(1, -120, 0, 18), Parent = b })
						text({ Text = "@" .. who.Name, TextSize = 12, TextColor3 = theme.Muted, Position = UDim2.fromOffset(48, 23), Size = UDim2.new(1, -120, 0, 16), Parent = b })
						local tag = who == player and "You" or (friends[who.UserId] and "Friend" or "")
						local since = Window.Activity.Since[who.UserId]
						local minutes = since and math.floor((os.time() - since) / 60) or 0
						text({ Text = tag ~= "" and tag or (minutes .. " min"), TextSize = 12, TextColor3 = theme.Muted, TextXAlignment = Enum.TextXAlignment.Right, Position = UDim2.new(1, -70, 0, 0), Size = UDim2.new(0, 60, 1, 0), Parent = b })
						b.Activated:Connect(function()
							local copied = Window:Copy(who.Name)
							Window:Notify({ Title = who.DisplayName, Content = copied and "Username copied." or ("@" .. who.Name), Icon = "user", Duration = 3 })
						end)
					end
				end
				list.CanvasSize = UDim2.fromOffset(0, shown * 48)
			end
			connect(query:GetPropertyChangedSignal("Text"), draw)
			Window.Activity:OnChanged(draw)
			-- friend checks call Roblox, so they run in the background
			local function lookUp(who)
				if not player or who == player then return end
				task.spawn(function()
					local ran, result = pcall(function() return player:IsFriendsWith(who.UserId) end)
					if ran and result then
						friends[who.UserId] = true
						draw()
					end
				end)
			end
			for _, who in ipairs(Players:GetPlayers()) do lookUp(who) end
			connect(Players.PlayerAdded, lookUp)
		end

		function Tab:ActivityLog()
			local holder = row(190)
			records[holder].name = "activity log"
			text({ Text = "Recent activity", Font = Enum.Font.BuilderSansBold, Position = UDim2.fromOffset(14, 8), Size = UDim2.new(1, -28, 0, 20), Parent = holder })
			local list = make("ScrollingFrame", { Position = UDim2.fromOffset(10, 32), Size = UDim2.new(1, -20, 1, -40), BackgroundTransparency = 1, BorderSizePixel = 0, ScrollBarThickness = 2, CanvasSize = UDim2.new(), Parent = holder }, {
				make("UIListLayout", { Padding = UDim.new(0, 2), SortOrder = Enum.SortOrder.LayoutOrder }),
			})
			Window.Activity:OnChanged(function()
				if not holder.Parent then return end
				for _, child in ipairs(list:GetChildren()) do
					if not child:IsA("UIListLayout") then child:Destroy() end
				end
				local log = Window.Activity.Log
				list.CanvasSize = UDim2.fromOffset(0, #log * 22)
				if #log == 0 then
					text({ Text = "Nobody has joined or left yet.", TextColor3 = theme.Muted, TextSize = 13, Size = UDim2.new(1, 0, 0, 20), Parent = list })
				end
				for i, entry in ipairs(log) do
					text({ Text = entry.Time .. "   " .. entry.Name .. (entry.Joined and " joined" or " left"), LayoutOrder = i, TextSize = 13, TextColor3 = entry.Joined and theme.Text or theme.Muted, Size = UDim2.new(1, -4, 0, 20), Parent = list })
				end
			end)
		end

		-- Live bar graph. Push values yourself, or give Sample to fill it automatically.
		function Tab:Graph(opts)
			local COUNT = 40
			local holder = row(112)
			records[holder].name = opts.Name
			text({ Text = opts.Name, Font = Enum.Font.BuilderSansBold, Position = UDim2.fromOffset(14, 8), Size = UDim2.new(0.6, 0, 0, 20), Parent = holder })
			local readout = text({ Text = "", TextColor3 = theme.Muted, TextXAlignment = Enum.TextXAlignment.Right, Position = UDim2.new(0.6, 0, 0, 8), Size = UDim2.new(0.4, -14, 0, 20), Parent = holder })
			local strip = make("Frame", { Position = UDim2.fromOffset(12, 36), Size = UDim2.new(1, -24, 1, -46), BackgroundTransparency = 1, Parent = holder })
			local bars, values = {}, {}
			for i = 1, COUNT do
				bars[i] = make("Frame", { AnchorPoint = Vector2.new(0, 1), Position = UDim2.new((i - 1) / COUNT, 1, 1, 0), Size = UDim2.new(1 / COUNT, -2, 0, 2), BackgroundColor3 = theme.Accent, BackgroundTransparency = 0.7 - 0.7 * i / COUNT, BorderSizePixel = 0, Parent = strip })
			end
			local api = {}
			function api:Push(value)
				table.insert(values, value)
				if #values > COUNT then table.remove(values, 1) end
				local top = opts.Max or 1
				for _, v in ipairs(values) do top = math.max(top, v) end
				for i = 1, COUNT do
					local v = values[#values - COUNT + i]
					tween(bars[i], { Size = UDim2.new(1 / COUNT, -2, v and math.clamp(v / top, 0, 1) or 0, 2) }, 0.25)
				end
				readout.Text = tostring(math.floor(value * 10 + 0.5) / 10) .. (opts.Suffix or "")
			end
			if opts.Sample then
				local elapsed = 0
				connect(RunService.Heartbeat, function(dt)
					elapsed = elapsed + dt
					if elapsed < (opts.Interval or 0.5) or not holder.Parent then return end
					elapsed = 0
					local ran, value = pcall(opts.Sample)
					if ran and type(value) == "number" then api:Push(value) end
				end)
			end
			return finish(api, holder, holder, opts)
		end

		-- A small log window: Console:Print("text", "warn" or "error")
		function Tab:Console(opts)
			opts = opts or {}
			local holder = row(opts.Height or 160)
			records[holder].name = opts.Name or "Console"
			text({ Text = opts.Name or "Console", Font = Enum.Font.BuilderSansBold, Position = UDim2.fromOffset(14, 8), Size = UDim2.new(1, -60, 0, 20), Parent = holder })
			local clear = button({ Position = UDim2.new(1, -36, 0, 6), Size = UDim2.fromOffset(28, 24), BackgroundColor3 = theme.Background, Parent = holder }, 7)
			lively(clear, "Background")
			icon("trash", clear, UDim2.fromOffset(7, 5), 14, theme.Muted)
			local list = make("ScrollingFrame", { Position = UDim2.fromOffset(10, 34), Size = UDim2.new(1, -20, 1, -42), BackgroundColor3 = theme.Background, BorderSizePixel = 0, ScrollBarThickness = 2, CanvasSize = UDim2.new(), Parent = holder }, {
				corner(8), make("UIListLayout", { SortOrder = Enum.SortOrder.LayoutOrder }),
			})
			local lines, count = {}, 0
			local api = {}
			function api:Print(value, kind)
				count = count + 1
				local color = kind == "error" and Color3.fromRGB(255, 100, 100) or kind == "warn" and Color3.fromRGB(255, 200, 80) or theme.Muted
				local line = text({ Text = "  " .. os.date("%H:%M:%S") .. "  " .. tostring(value), Font = Enum.Font.Code, TextSize = 13, TextColor3 = color, LayoutOrder = count, Size = UDim2.new(1, -4, 0, 18), Parent = list })
				table.insert(lines, line)
				if #lines > 60 then table.remove(lines, 1):Destroy() end
				list.CanvasSize = UDim2.fromOffset(0, #lines * 18)
				list.CanvasPosition = Vector2.new(0, #lines * 18)
			end
			function api:Clear()
				for _, line in ipairs(lines) do line:Destroy() end
				lines = {}
				list.CanvasSize = UDim2.new()
			end
			connect(clear.Activated, function() api:Clear() end)
			return finish(api, holder, holder, opts)
		end

		-- Greeting, avatar, live numbers and a performance graph
		function Tab:Dashboard()
			local hero = row(92)
			records[hero].name = "dashboard"
			make("ImageLabel", { Image = "rbxthumb://type=AvatarHeadShot&id=" .. tostring(player and player.UserId or 1) .. "&w=150&h=150", Position = UDim2.fromOffset(14, 14), Size = UDim2.fromOffset(64, 64), BackgroundColor3 = theme.Background, BorderSizePixel = 0, Parent = hero }, { round() })
			local hour = tonumber(os.date("%H")) or 12
			local greeting = hour < 12 and "Good morning" or hour < 18 and "Good afternoon" or "Good evening"
			text({ Text = greeting, TextColor3 = theme.Muted, TextSize = 14, Position = UDim2.fromOffset(92, 14), Size = UDim2.new(1, -106, 0, 18), Parent = hero })
			text({ Text = player and player.DisplayName or "Player", Font = Enum.Font.BuilderSansBold, TextSize = 22, Position = UDim2.fromOffset(92, 33), Size = UDim2.new(1, -106, 0, 26), Parent = hero })
			local ks = config.KeySystem
			local note = "Press the minus button to hide the menu."
			if ks and ks.SaveKey and ks.ExpireHours then
				note = "Saved key lasts " .. ks.ExpireHours .. " hours."
			end
			text({ Text = note, TextColor3 = theme.Muted, TextSize = 12, Position = UDim2.fromOffset(92, 61), Size = UDim2.new(1, -106, 0, 16), Parent = hero })

			local tiles = row(120)
			tiles.BackgroundTransparency = 1
			records[tiles].name = "server stats"
			local values = {}
			for i, info in ipairs({ { "FPS", "activity" }, { "Ping", "wifi" }, { "Players", "users" }, { "Session", "clock" } }) do
				local column, line = (i - 1) % 2, math.floor((i - 1) / 2)
				local tile = make("Frame", { Position = UDim2.new(column * 0.5, column * 3, 0, line * 62), Size = UDim2.new(0.5, -3, 0, 56), BackgroundColor3 = theme.Element, BorderSizePixel = 0, Parent = tiles }, { corner(10) })
				outline(tile)
				icon(info[2], tile, UDim2.fromOffset(12, 18), 20, theme.Muted)
				text({ Text = info[1], TextColor3 = theme.Muted, TextSize = 12, Position = UDim2.fromOffset(42, 8), Size = UDim2.new(1, -48, 0, 16), Parent = tile })
				values[i] = text({ Text = "...", Font = Enum.Font.BuilderSansBold, TextSize = 19, Position = UDim2.fromOffset(42, 26), Size = UDim2.new(1, -48, 0, 22), Parent = tile })
			end
			local graph = self:Graph({ Name = "Frame rate", Max = 60, Suffix = " fps" })
			local frames, elapsed, total = 0, 0, 0
			connect(RunService.Heartbeat, function(dt)
				frames, elapsed, total = frames + 1, elapsed + dt, total + dt
				if elapsed < 0.5 then return end
				local rate = math.floor(frames / elapsed + 0.5)
				frames, elapsed = 0, 0
				graph:Push(rate)
				values[1].Text = tostring(rate)
				values[2].Text = player and (math.floor(player:GetNetworkPing() * 1000) .. " ms") or "n/a"
				values[3].Text = tostring(#Players:GetPlayers())
				values[4].Text = string.format("%d:%02d", math.floor(total / 60), math.floor(total % 60))
			end)

			local buttons = {
				{ Name = "Hide menu", Icon = "eye", Callback = function() Window:SetOpen(false) end },
				{ Name = "Copy job ID", Icon = "copy", Callback = function()
					local copied = Window:Copy(game.JobId)
					Window:Notify({ Title = copied and "Job ID copied" or "Copy not supported", Type = copied and "success" or "warning" })
				end },
			}
			local discord = config.Discord or (ks and ks.Discord)
			if not blank(discord) then
				table.insert(buttons, { Name = "Discord", Icon = "users", Callback = function()
					Window:Copy(discord)
					Window:Notify({ Title = "Discord invite", Content = discord, Icon = "users", Duration = 8 })
				end })
			end
			self:ButtonRow({ Buttons = buttons })
		end

		return Tab
	end

	-- Small draggable bar with the title, FPS and ping
	local mark, markText
	function Window:SetWatermark(on)
		if on and not mark then
			mark = button({ AnchorPoint = Vector2.new(0.5, 0), Position = UDim2.new(0.5, 0, 0, 8), Size = UDim2.fromOffset(250, 30), BackgroundColor3 = theme.Background, Parent = gui }, 15)
			sheen(mark)
			logo(mark, 18, UDim2.fromOffset(12, 6))
			markText = text({ Text = title, TextSize = 13, Position = UDim2.fromOffset(38, 0), Size = UDim2.new(1, -46, 1, 0), Parent = mark })
			local start, from
			drag(mark, function(input)
				start, from = input.Position, mark.Position
			end, function(input)
				local d = input.Position - start
				mark.Position = UDim2.new(from.X.Scale, from.X.Offset + d.X, from.Y.Scale, from.Y.Offset + d.Y)
			end)
		end
		if mark then mark.Visible = on == true end
	end
	do
		local frames, elapsed = 0, 0
		connect(RunService.Heartbeat, function(dt)
			frames, elapsed = frames + 1, elapsed + dt
			if elapsed < 0.5 then return end
			if mark and mark.Visible then
				local ping = player and math.floor(player:GetNetworkPing() * 1000) or 0
				markText.Text = title .. "  |  " .. math.floor(frames / elapsed + 0.5) .. " fps  |  " .. ping .. " ms"
			end
			frames, elapsed = 0, 0
		end)
	end

	-- Key system. It runs on the player's device, so treat it as a gate, not as security.
	local function checkKey(value)
		local ks = config.KeySystem
		value = string.match(tostring(value or ""), "^%s*(.-)%s*$")
		if value == "" then return false, "Enter a key first." end
		if ks.Validate then
			local ran, valid, message = pcall(ks.Validate, value)
			if not ran then return false, "Could not check the key. Try again." end
			return valid == true, message
		end
		local keys = ks.Keys or ks.Key or {}
		if type(keys) ~= "table" then keys = { keys } end
		for _, k in ipairs(keys) do
			if not blank(k) and value == k then return true end
		end
		if not blank(ks.KeyUrl) then
			local ran, body = pcall(function() return game:HttpGet(ks.KeyUrl) end)
			if not ran then return false, "Could not reach the key list." end
			for line in string.gmatch(body, "[^\r\n]+") do
				if string.match(line, "^%s*(.-)%s*$") == value then return true end
			end
		end
		return false, "That key is not valid."
	end

	local function savedKey()
		local ks = config.KeySystem
		if not ks.SaveKey or type(readfile) ~= "function" then return nil end
		local ran, data = pcall(readfile, keyFile())
		if not ran then return nil end
		local value, stamp = string.match(data, "^([^\n]*)\n?(%d*)")
		if ks.ExpireHours and os.time() - (tonumber(stamp) or 0) > ks.ExpireHours * 3600 then return nil end
		return value
	end

	-- Put a link next to any of these names in KeySystem and it gets its own button
	local SERVICES = {
		{ "Linkvertise", "Linkvertise", "link", { 255, 130, 45 } },
		{ "Lootlabs", "Lootlabs", "star", { 255, 205, 70 } },
		{ "Workink", "Work.ink", "activity", { 90, 210, 130 } },
		{ "Platoboost", "Platoboost", "zap", { 90, 170, 255 } },
		{ "Rekonise", "Rekonise", "check", { 180, 130, 255 } },
		{ "Sub2Unlock", "Sub2Unlock", "bell", { 255, 90, 90 } },
		{ "SocialUnlock", "Social Unlock", "users", { 255, 120, 190 } },
		{ "Discord", "Discord", "users", { 110, 125, 245 } },
		{ "YouTube", "YouTube", "play", { 255, 60, 60 } },
		{ "Telegram", "Telegram", "wifi", { 60, 175, 230 } },
		{ "Pastebin", "Pastebin", "code", { 80, 200, 200 } },
		{ "GitHub", "GitHub", "code", { 200, 200, 205 } },
		{ "Website", "Website", "search", { 235, 235, 240 } },
	}

	local function showKey(onUnlock)
		local ks = config.KeySystem
		local providers = {}
		for _, service in ipairs(SERVICES) do
			local link = ks[service[1]]
			if type(link) == "string" and not blank(link) then
				table.insert(providers, { Name = service[2], Link = link, Icon = service[3], Color = Color3.fromRGB(service[4][1], service[4][2], service[4][3]) })
			end
		end
		for _, extra in ipairs(ks.Providers or {}) do
			if not blank(extra.Link) then table.insert(providers, extra) end
		end
		if not blank(ks.Link) then table.insert(providers, { Name = "Get key", Link = ks.Link }) end

		local columns = #providers > 4 and 3 or math.max(1, math.min(2, #providers))
		local rows = math.ceil(#providers / columns)
		local gridHeight = math.min(rows, 3) * 46
		local width, height = columns == 3 and 460 or 380, 232 + gridHeight
		local card = make("Frame", { AnchorPoint = Vector2.new(0.5, 0.5), Position = UDim2.fromScale(0.5, 0.5), Size = UDim2.fromOffset(width, height), BackgroundColor3 = theme.Background, Active = true, Parent = gui }, { corner(20) })
		sheen(card)
		local s = screenSize()
		local cardScale = make("UIScale", { Scale = 0.5, Parent = card })
		tween(cardScale, { Scale = math.min(1.15, s.X * 0.94 / width, s.Y * 0.94 / height) }, 0.55, Enum.EasingStyle.Back)
		logo(card, 38, UDim2.fromOffset(18, 16))
		text({ Text = ks.Title or title, Font = Enum.Font.BuilderSansBold, TextSize = 21, Position = UDim2.fromOffset(68, 14), Size = UDim2.new(1, -118, 0, 24), Parent = card })
		text({ Text = ks.Note or "Get your key, then paste it here.", TextColor3 = theme.Muted, TextSize = 14, Position = UDim2.fromOffset(68, 39), Size = UDim2.new(1, -86, 0, 18), Parent = card })
		local x = button({ Position = UDim2.new(1, -44, 0, 14), Size = UDim2.fromOffset(30, 30), Parent = card }, 15)
		lively(x)
		icon("x", x, UDim2.fromOffset(7, 7), 16)

		local input = make("TextBox", {
			Position = UDim2.fromOffset(18, 70), Size = UDim2.new(1, -36, 0, 46), BackgroundColor3 = theme.Element,
			BorderSizePixel = 0, Text = "", PlaceholderText = "Paste your key", PlaceholderColor3 = theme.Muted,
			TextColor3 = theme.Text, Font = Enum.Font.Code, TextSize = 16, ClearTextOnFocus = false, ClipsDescendants = true, Parent = card,
		}, { corner(12) })
		local edge = outline(input)
		connect(input.Focused, function() tween(edge, { Color = theme.Accent }) end)
		local note = text({ Text = "", TextColor3 = theme.Muted, TextSize = 13, TextXAlignment = Enum.TextXAlignment.Center, Position = UDim2.fromOffset(18, 120), Size = UDim2.new(1, -36, 0, 18), Parent = card })
		local unlock = button({ Position = UDim2.fromOffset(18, 142), Size = UDim2.new(1, -36, 0, 46), BackgroundColor3 = theme.Accent, Text = "Unlock", TextSize = 17, Font = Enum.Font.BuilderSansBold, TextColor3 = theme.OnAccent, Parent = card }, 12)
		lively(unlock, "Accent", "Muted")
		text({ Text = #providers > 0 and "Get your key from" or "", TextColor3 = theme.Muted, TextSize = 12, TextXAlignment = Enum.TextXAlignment.Center, Position = UDim2.fromOffset(18, 196), Size = UDim2.new(1, -36, 0, 16), Parent = card })

		local grid = make("ScrollingFrame", { Position = UDim2.fromOffset(14, 218), Size = UDim2.new(1, -28, 0, gridHeight), BackgroundTransparency = 1, BorderSizePixel = 0, ScrollBarThickness = 2, CanvasSize = UDim2.fromOffset(0, rows * 46), Parent = card })
		for i, provider in ipairs(providers) do
			local column, line = (i - 1) % columns, math.floor((i - 1) / columns)
			local get = button({ Position = UDim2.new(column / columns, 4, 0, line * 46), Size = UDim2.new(1 / columns, -8, 0, 40), Parent = grid }, 10)
			lively(get)
			local stripe = make("Frame", { Position = UDim2.new(0, 0, 0.5, -10), Size = UDim2.fromOffset(3, 20), BackgroundColor3 = provider.Color or theme.Accent, BorderSizePixel = 0, Parent = get }, { round() })
			noPaint[stripe] = "all"
			icon(blank(provider.Icon) and "link" or provider.Icon, get, UDim2.new(0, 12, 0.5, -8), 16, provider.Color)
			text({ Text = provider.Name, TextSize = 14, Position = UDim2.fromOffset(36, 0), Size = UDim2.new(1, -40, 1, 0), Parent = get })
			connect(get.Activated, function()
				local copied = Window:Copy(provider.Link)
				note.Text = copied and (provider.Name .. " link copied") or (provider.Name .. " link is in the notice")
				Window:Notify({ Title = provider.Name, Content = provider.Link, Icon = "link", Duration = 10 })
			end)
		end

		local busy, tries, waitUntil = false, 0, 0
		local function submit()
			if busy then return end
			if os.time() < waitUntil then
				note.Text = "Too many tries. Wait " .. (waitUntil - os.time()) .. " seconds."
				return
			end
			busy = true
			note.Text = "Checking..."
			task.spawn(function()
				local value = input.Text
				local valid, message = checkKey(value)
				if closing or not card.Parent then return end
				if valid then
					if ks.SaveKey and type(writefile) == "function" then
						pcall(writefile, keyFile(), (string.match(value, "^%s*(.-)%s*$")) .. "\n" .. os.time())
					end
					note.Text = "Key accepted"
					unlock.Text = "Welcome"
					task.delay(0.6, function()
						if closing then return end
						locked = false
						card:Destroy()
						fire(ks.OnUnlock)
						onUnlock()
					end)
				else
					busy = false
					tries = tries + 1
					if tries >= (ks.MaxAttempts or 5) then
						tries, waitUntil = 0, os.time() + (ks.Cooldown or 30)
					end
					note.Text = message or "Wrong key."
					input.Text = ""
					for i, offsetX in ipairs({ -12, 10, -6, 0 }) do
						task.delay((i - 1) * 0.06, function() tween(card, { Position = UDim2.new(0.5, offsetX, 0.5, 0) }, 0.06) end)
					end
				end
			end)
		end
		connect(x.Activated, function() Window:Destroy() end)
		connect(unlock.Activated, submit)
		connect(input.FocusLost, function(enter)
			tween(edge, { Color = theme.Stroke })
			if enter then submit() end
		end)
	end

	local function opened()
		if closing then return end
		Window:SetOpen(true)
		local music = type(config.Music) == "table" and config.Music or {}
		if music.Widget then Window:SetMusicWidget(true) end
		if music.AutoPlay then Music:Play(1) end
		if config.AutoSave then
			task.delay(1.5, function()
				Window:LoadConfig(config.ConfigName)
				local elapsed = 0
				connect(RunService.Heartbeat, function(dt)
					elapsed = elapsed + dt
					if elapsed >= 3 and not closing then
						elapsed = 0
						Window:SaveConfig(config.ConfigName)
					end
				end)
			end)
		end
	end

	local function reveal()
		if config.Watermark then Window:SetWatermark(true) end
		if not locked then
			opened()
			return
		end
		task.spawn(function()
			local saved = savedKey()
			if saved and checkKey(saved) then
				locked = false
				fire(config.KeySystem.OnUnlock)
				opened()
			else
				showKey(opened)
			end
		end)
	end

	-- Music engine. Tracks are { Name, Id }, { Name, Url } or { Name, File }.
	do
		local sound = make("Sound", { Name = "CresentMusic", Volume = 0.5, Looped = false, Parent = game:GetService("SoundService") })
		gui.Destroying:Connect(function() sound:Destroy() end)
		Music = { Tracks = {}, Index = 0, Volume = 0.5, Loop = "All", Shuffle = false, Playing = false, Status = "Nothing playing", Sound = sound }
		local listeners, token = {}, 0

		local function changed()
			for _, listener in ipairs(listeners) do listener() end
		end
		function Music:OnChanged(listener)
			table.insert(listeners, listener)
			listener()
		end
		function Music:Current()
			return self.Tracks[self.Index]
		end

		local function hash(value)
			local h = 5381
			for i = 1, #value do h = (h * 33 + string.byte(value, i)) % 2147483647 end
			return h
		end
		local function resolve(track)
			if track.Id then
				return "rbxassetid://" .. tostring(string.match(tostring(track.Id), "%d+"))
			end
			if type(getcustomasset) ~= "function" then
				return nil, "Links and files are not supported here. Use an audio Id."
			end
			if track.File then return getcustomasset(track.File) end
			if track.Url then
				local extension = string.match(string.lower(track.Url), "%.ogg") and ".ogg" or ".mp3"
				local file = "Cresent_song_" .. hash(track.Url) .. extension
				if not isfile(file) then writefile(file, game:HttpGet(track.Url)) end
				return getcustomasset(file)
			end
			return nil, "This track has no Id, Url or File."
		end

		local function fail(message)
			Music.Playing, Music.Status = false, "Couldn't play"
			changed()
			Window:Notify({ Title = "Music", Content = message, Icon = "music", Duration = 6 })
		end

		function Music:Play(index)
			if #self.Tracks == 0 then return end
			self.Index = ((index or math.max(self.Index, 1)) - 1) % #self.Tracks + 1
			token = token + 1
			local mine, track = token, self.Tracks[self.Index]
			sound:Stop()
			self.Playing, self.Status = true, "Loading..."
			changed()
			task.spawn(function()
				local ok, asset, reason = pcall(resolve, track)
				if mine ~= token or closing then return end
				if not ok or not asset then
					fail(reason or "That song could not be downloaded.")
					return
				end
				sound.SoundId = asset
				sound.TimePosition = 0
				if Music.FadeTime > 0 then
					sound.Volume = 0
					tween(sound, { Volume = Music.Volume }, Music.FadeTime, Enum.EasingStyle.Linear)
				end
				sound:Play()
				if not self.Playing then sound:Pause() end
				self.Status = "Now playing"
				changed()
				task.delay(8, function()
					if mine == token and not closing and not sound.IsLoaded then
						fail("Couldn't load. The audio may be private or removed.")
					end
				end)
			end)
		end
		function Music:Pause()
			self.Playing = false
			sound:Pause()
			changed()
		end
		function Music:Toggle()
			if self.Playing then
				self:Pause()
			elseif sound.IsPaused and self.Index > 0 then
				self.Playing = true
				sound:Resume()
				changed()
			else
				self:Play()
			end
		end
		function Music:Stop()
			token = token + 1
			sound:Stop()
			self.Playing, self.Status = false, "Stopped"
			changed()
		end
		function Music:Next(automatic)
			local count = #self.Tracks
			if count == 0 then return end
			if self.Shuffle and count > 1 then
				local pick = math.random(1, count - 1)
				if pick >= self.Index then pick = pick + 1 end
				self:Play(pick)
			elseif automatic and self.Loop == "Off" and self.Index >= count then
				self:Stop()
			else
				self:Play(self.Index + 1)
			end
		end
		function Music:Previous()
			if sound.TimePosition > 3 then sound.TimePosition = 0 else self:Play(self.Index - 1) end
		end
		function Music:SetVolume(value)
			self.Volume = math.clamp(value, 0, 1)
			tween(sound, { Volume = self.Volume }, 0.1)
			changed()
		end
		function Music:Seek(alpha)
			if sound.TimeLength > 0 then sound.TimePosition = math.clamp(alpha, 0, 1) * sound.TimeLength end
		end
		function Music:SetShuffle(on)
			self.Shuffle = on == true
			changed()
		end
		function Music:SetLoop(mode) -- "All", "One" or "Off"
			self.Loop = mode
			changed()
		end
		function Music:Remove(index)
			if not self.Tracks[index] then return end
			if index == self.Index then
				self:Stop()
				self.Index = 0
			elseif index < self.Index then
				self.Index = self.Index - 1
			end
			table.remove(self.Tracks, index)
			changed()
		end

		function Music:Move(from, to)
			local count = #self.Tracks
			if not self.Tracks[from] or count < 2 then return end
			to = math.clamp(to, 1, count)
			local current = self.Tracks[self.Index]
			table.insert(self.Tracks, to, table.remove(self.Tracks, from))
			self.Index = current and table.find(self.Tracks, current) or 0
			changed()
		end
		function Music:SetSpeed(value)
			self.Speed = math.clamp(value, 0.5, 2)
			sound.PlaybackSpeed = self.Speed
			changed()
		end
		function Music:ToggleMute()
			if self.Volume > 0 then
				self.Before = self.Volume
				self:SetVolume(0)
			else
				self:SetVolume(self.Before or 0.5)
			end
		end
		Music.Speed = 1
		local listFile = "Cresent_playlist_" .. (string.gsub(title, "[^%w_%-]", "_")) .. ".json"
		function Music:SaveList()
			if type(writefile) ~= "function" then return false end
			return (pcall(function() writefile(listFile, game:GetService("HttpService"):JSONEncode(self.Tracks)) end))
		end
		function Music:LoadList()
			if type(readfile) ~= "function" then return false end
			local ran, data = pcall(function() return game:GetService("HttpService"):JSONDecode(readfile(listFile)) end)
			if not ran or type(data) ~= "table" then return false end
			self:Stop()
			self.Tracks, self.Index = data, 0
			changed()
			return true
		end

		-- Smart add: an ID, a link, a file path, or a table with Name, Id, Url, File, Artist
		local function toTrack(value)
			if type(value) == "table" then
				local track = {
					Name = value.Name or value.name, Artist = value.Artist or value.artist,
					Id = value.Id or value.id, Url = value.Url or value.url, File = value.File or value.file,
				}
				for key, field in pairs(track) do
					if blank(field) then track[key] = nil end
				end
				if track.Id or track.Url or track.File then return track end
				return nil
			end
			local s = string.match(tostring(value or ""), "^%s*(.-)%s*$")
			if string.match(s, "^https?://") then
				return { Name = string.match(s, "([^/%?]+)%??[^/]*$"), Url = s }
			end
			if string.match(string.lower(s), "%.mp3$") or string.match(string.lower(s), "%.ogg$") then
				return { Name = string.match(s, "([^/\\]+)$"), File = s }
			end
			local id = string.match(s, "^%d+$") or string.match(s, "rbxassetid://(%d+)")
			if id then return { Id = id } end
			return nil
		end

		-- Name and creator of a Roblox audio
		function Music:GetInfo(id)
			local ran, info = pcall(function()
				return game:GetService("MarketplaceService"):GetProductInfo(tonumber(id))
			end)
			if not ran or type(info) ~= "table" then return nil end
			return { Name = info.Name, Artist = info.Creator and info.Creator.Name, Id = tonumber(id) }
		end

		function Music:Add(value)
			local track = toTrack(value)
			if not track then return nil end
			local needsName = track.Id and not track.Name
			track.Name = track.Name or (track.Id and ("Audio " .. tostring(track.Id))) or "Song"
			table.insert(self.Tracks, track)
			changed()
			if needsName then
				task.spawn(function()
					local info = Music:GetInfo(track.Id)
					if info and info.Name then
						track.Name, track.Artist = info.Name, track.Artist or info.Artist
						changed()
					end
				end)
			end
			return #self.Tracks, track
		end
		function Music:AddMany(list)
			local added = 0
			for _, value in ipairs(list or {}) do
				if self:Add(value) then added = added + 1 end
			end
			return added
		end
		function Music:PlayNow(value)
			local index = self:Add(value)
			if index then self:Play(index) end
			return index
		end
		function Music:Find(query)
			local q = string.lower(tostring(query))
			for i, track in ipairs(self.Tracks) do
				if string.find(string.lower(tostring(track.Name)), q, 1, true) then return i, track end
			end
			return nil
		end
		function Music:PlayByName(query)
			local i = self:Find(query)
			if i then self:Play(i) end
			return i ~= nil
		end
		function Music:GetTracks() return self.Tracks end
		function Music:GetPosition() return sound.TimePosition or 0 end
		function Music:GetDuration() return sound.TimeLength or 0 end
		function Music:Clear()
			self:Stop()
			self.Tracks, self.Index = {}, 0
			changed()
		end
		function Music:ShuffleList()
			local current = self.Tracks[self.Index]
			for i = #self.Tracks, 2, -1 do
				local j = math.random(1, i)
				self.Tracks[i], self.Tracks[j] = self.Tracks[j], self.Tracks[i]
			end
			self.Index = current and table.find(self.Tracks, current) or 0
			changed()
		end

		-- Search Roblox's audio library. Returns results, or nil and a reason. Yields.
		function Music:Search(keyword, limit)
			local ran, results = pcall(function()
				local assets = game:GetService("AssetService")
				local params = Instance.new("AudioSearchParams")
				params.SearchKeyword = tostring(keyword)
				local ok, pages = pcall(function() return assets:SearchAudioAsync(params) end)
				if not ok then pages = assets:SearchAudio(params) end
				local found = {}
				for _, audio in ipairs(pages:GetCurrentPage()) do
					table.insert(found, { Name = audio.Title, Artist = audio.Artist, Id = audio.Id, Duration = audio.Duration })
					if #found >= (limit or 20) then break end
				end
				return found
			end)
			if not ran then return nil, "Song search is not available here." end
			return results
		end

		-- Add songs from an online list: JSON, or one "Name | id or link" per line. Yields.
		function Music:Fetch(url)
			local ran, body = pcall(function() return game:HttpGet(url) end)
			if not ran then return 0, "Could not download the list." end
			if string.match(body, "^%s*%[") then
				local ok, list = pcall(function() return game:GetService("HttpService"):JSONDecode(body) end)
				if ok and type(list) == "table" then return self:AddMany(list) end
				return 0, "That list is not valid JSON."
			end
			local added = 0
			for line in string.gmatch(body, "[^\r\n]+") do
				local name, source = string.match(line, "^%s*(.-)%s*|%s*(.-)%s*$")
				local track = toTrack(source or line)
				if track then
					if name and name ~= "" then track.Name = name end
					self:Add(track)
					added = added + 1
				end
			end
			return added
		end

		-- Add every mp3 and ogg in a workspace folder
		function Music:LoadFolder(path)
			if type(listfiles) ~= "function" then return 0, "Folders are not supported here." end
			local ran, files = pcall(listfiles, path or "")
			if not ran then return 0, "Folder not found." end
			local added = 0
			for _, file in ipairs(files) do
				local lower = string.lower(file)
				if string.match(lower, "%.mp3$") or string.match(lower, "%.ogg$") then
					self:Add({ Name = string.match(file, "([^/\\]+)%.%w+$"), File = file })
					added = added + 1
				end
			end
			return added
		end

		-- Sound presets: "Normal", "Bass", "Vocal", "Soft", "Echo"
		local effect
		Music.Effect = "Normal"
		function Music:SetEffect(name)
			if effect then effect:Destroy(); effect = nil end
			local bands = { Bass = { 9, 0, -2 }, Vocal = { -6, 5, 1 }, Soft = { -2, -3, -10 } }
			if bands[name] then
				effect = make("EqualizerSoundEffect", { LowGain = bands[name][1], MidGain = bands[name][2], HighGain = bands[name][3], Parent = sound })
			elseif name == "Echo" then
				effect = make("EchoSoundEffect", { Delay = 0.25, Feedback = 0.35, WetLevel = -8, Parent = sound })
			else
				name = "Normal"
			end
			self.Effect = name
			changed()
		end

		local sleepToken = 0
		function Music:SetSleep(minutes)
			sleepToken = sleepToken + 1
			local mine = sleepToken
			if not minutes or minutes <= 0 then return end
			task.delay(minutes * 60, function()
				if mine == sleepToken and not closing then
					Music:Pause()
					Window:Notify({ Title = "Sleep timer", Content = "Music paused.", Icon = "clock" })
				end
			end)
		end

		Music.FadeTime = 0.8
		function Music:SetFade(seconds)
			self.FadeTime = math.max(0, seconds or 0)
		end

		-- Events: "TrackChanged", "StateChanged", "VolumeChanged"
		function Music:On(event, callback)
			local readers = {
				TrackChanged = function() return Music:Current() end,
				StateChanged = function() return Music.Playing end,
				VolumeChanged = function() return Music.Volume end,
			}
			local read = readers[event]
			if not read then return false end
			local last = read()
			table.insert(listeners, function()
				local now = read()
				if now ~= last then
					last = now
					fire(callback, now)
				end
			end)
			return true
		end

		connect(sound.Ended, function()
			if Music.Loop == "One" then
				sound.TimePosition = 0
				sound:Play()
			else
				Music:Next(true)
			end
		end)
		Window.Music = Music
	end

	if mini then
		connect(miniPrevious.Activated, function() Music:Previous() end)
		connect(miniPlay.Activated, function() Music:Toggle() end)
		connect(miniNext.Activated, function() Music:Next() end)
		Music:OnChanged(function()
			local track = Music:Current()
			miniTitle.Text = track and track.Name or "Nothing playing"
			miniPlayIcon.Image = assetUrl(Music.Playing and "pause" or "play")
		end)
	end

	-- Floating music player that can be dragged anywhere, even while the menu is hidden
	do
		local widget
		function Window:SetMusicWidget(on)
			if on and not widget and Music then
				widget = make("Frame", { Position = UDim2.fromOffset(12, 12), Size = UDim2.fromOffset(272, 78), BackgroundColor3 = theme.Background, BorderSizePixel = 0, Active = true, Parent = gui }, { corner(16) })
				sheen(widget)
				local disc = make("Frame", { Position = UDim2.fromOffset(10, 13), Size = UDim2.fromOffset(52, 52), BackgroundColor3 = theme.Background, BorderSizePixel = 0, Parent = widget }, { round() })
				outline(disc)
				logo(disc, 30, UDim2.fromOffset(11, 11))
				local songName = text({ Text = "Nothing playing", TextSize = 14, Position = UDim2.fromOffset(72, 8), Size = UDim2.new(1, -106, 0, 18), Parent = widget })
				local hide = button({ Position = UDim2.new(1, -30, 0, 6), Size = UDim2.fromOffset(22, 22), BackgroundTransparency = 1, Parent = widget }, 11)
				icon("x", hide, UDim2.fromOffset(5, 5), 12, theme.Muted)
				local function control(x, iconName)
					local b = button({ Position = UDim2.fromOffset(x, 32), Size = UDim2.fromOffset(34, 28), Parent = widget }, 9)
					lively(b)
					return b, icon(iconName, b, UDim2.fromOffset(10, 7), 14)
				end
				local previous = control(72, "skip-back")
				local play, playIcon = control(112, "play")
				local following = control(152, "skip-forward")
				local timeText = text({ Text = "0:00", TextColor3 = theme.Muted, TextSize = 12, TextXAlignment = Enum.TextXAlignment.Right, Position = UDim2.new(1, -74, 0, 37), Size = UDim2.fromOffset(62, 18), Parent = widget })
				local bar = make("Frame", { Position = UDim2.new(0, 72, 1, -10), Size = UDim2.new(1, -86, 0, 3), BackgroundColor3 = theme.Stroke, BorderSizePixel = 0, Parent = widget }, { round() })
				local fill = make("Frame", { Size = UDim2.fromScale(0, 1), BackgroundColor3 = theme.Accent, BorderSizePixel = 0, Parent = bar }, { round() })
				connect(previous.Activated, function() Music:Previous() end)
				connect(play.Activated, function() Music:Toggle() end)
				connect(following.Activated, function() Music:Next() end)
				connect(hide.Activated, function() Window:SetMusicWidget(false) end)
				local start, from, moving
				drag(widget, function(input)
					start, from, moving = input.Position, widget.Position, false
				end, function(input)
					local d = input.Position - start
					if not moving and d.Magnitude < 8 then return end
					moving = true
					local s = screenSize()
					widget.Position = UDim2.fromOffset(math.clamp(from.X.Offset + d.X, 0, math.max(0, s.X - 272)), math.clamp(from.Y.Offset + d.Y, 0, math.max(0, s.Y - 78)))
				end)
				Music:OnChanged(function()
					local track = Music:Current()
					songName.Text = track and track.Name or "Nothing playing"
					playIcon.Image = assetUrl(Music.Playing and "pause" or "play")
				end)
				connect(RunService.Heartbeat, function()
					if not widget.Visible then return end
					local sound = Music.Sound
					local total, position = sound.TimeLength or 0, sound.TimePosition or 0
					fill.Size = UDim2.fromScale(total > 0 and math.clamp(position / total, 0, 1) or 0, 1)
					timeText.Text = string.format("%d:%02d", math.floor(position / 60), math.floor(position % 60))
				end)
			end
			if widget then widget.Visible = on == true end
		end
	end

	-- Player activity: who joined or left since the menu loaded
	do
		local activity = { Log = {}, Since = {}, Notify = false }
		local listeners = {}
		function activity:OnChanged(listener)
			table.insert(listeners, listener)
			listener()
		end
		local function changed()
			for _, listener in ipairs(listeners) do listener() end
		end
		local function record(who, joined)
			activity.Since[who.UserId] = joined and os.time() or nil
			table.insert(activity.Log, 1, { Name = who.DisplayName, User = who.Name, Joined = joined, Time = os.date("%H:%M") })
			if #activity.Log > 40 then table.remove(activity.Log) end
			if activity.Notify then
				Window:Notify({ Title = who.DisplayName, Content = joined and "joined the server" or "left the server", Icon = "users", Duration = 3 })
			end
			changed()
		end
		for _, who in ipairs(Players:GetPlayers()) do activity.Since[who.UserId] = os.time() end
		connect(Players.PlayerAdded, function(who) record(who, true) end)
		connect(Players.PlayerRemoving, function(who)
			record(who, false)
			-- the list still contains the leaving player during this event
			task.delay(0.1, changed)
		end)
		Window.Activity = activity
	end

	-- Search every tab at once: pick a result to jump straight to it
	do
		local panel = make("ScrollingFrame", {
			AnchorPoint = Vector2.new(1, 0), Position = UDim2.new(1, -94, 0, 46), Size = UDim2.fromOffset(250, 0),
			BackgroundColor3 = theme.Background, BorderSizePixel = 0, ScrollBarThickness = 2, CanvasSize = UDim2.new(),
			Visible = false, ZIndex = 8, Active = true, Parent = main,
		}, { corner(12), make("UIListLayout", { Padding = UDim.new(0, 3), SortOrder = Enum.SortOrder.LayoutOrder }), make("UIStroke", { Color = theme.Stroke }) })

		local function jump(holder, record)
			searchBox.Text = ""
			panel.Visible = false
			if record.section then record.section.closed = false; record.section.arrow.Rotation = 0 end
			selectTab(record.tab)
			applySearch()
			task.delay(0.4, function()
				if not holder.Parent then return end
				local page = record.tab.page
				local y = (holder.AbsolutePosition.Y - page.AbsolutePosition.Y) / math.max(scale.Scale, 0.1) + page.CanvasPosition.Y - 10
				tween(page, { CanvasPosition = Vector2.new(0, math.max(0, y)) }, 0.35)
				local flash = make("UIStroke", { Color = theme.Accent, Thickness = 2, ApplyStrokeMode = Enum.ApplyStrokeMode.Border, Parent = holder })
				tween(flash, { Transparency = 1 }, 1.4, Enum.EasingStyle.Quad, Enum.EasingDirection.In)
				task.delay(1.5, function() flash:Destroy() end)
			end)
		end

		connect(searchBox:GetPropertyChangedSignal("Text"), function()
			for _, child in ipairs(panel:GetChildren()) do
				if child:IsA("TextButton") or child:IsA("TextLabel") then child:Destroy() end
			end
			local q = string.lower(searchBox.Text)
			if q == "" then
				panel.Visible = false
				return
			end
			local found = {}
			for holder, record in pairs(records) do
				if record.shown and record.name ~= "" and string.find(string.lower(record.name), q, 1, true) then
					table.insert(found, { holder = holder, record = record })
				end
			end
			table.sort(found, function(a, b) return a.record.name < b.record.name end)
			local total = math.min(#found, 12)
			for i = 1, total do
				local item = found[i]
				local b = button({ LayoutOrder = i, Size = UDim2.new(1, -4, 0, 42), BackgroundColor3 = theme.Background, ZIndex = 8, Parent = panel }, 9)
				lively(b, "Background")
				text({ Text = item.record.name, TextSize = 14, Position = UDim2.fromOffset(12, 4), Size = UDim2.new(1, -20, 0, 18), Parent = b })
				text({ Text = item.record.tab.label.Text, TextSize = 12, TextColor3 = theme.Muted, Position = UDim2.fromOffset(12, 22), Size = UDim2.new(1, -20, 0, 16), Parent = b })
				b.Activated:Connect(function() jump(item.holder, item.record) end)
			end
			if total == 0 then
				text({ Text = "Nothing found", TextColor3 = theme.Muted, TextXAlignment = Enum.TextXAlignment.Center, Size = UDim2.new(1, 0, 0, 36), Parent = panel })
			end
			panel.Visible = true
			panel.CanvasSize = UDim2.fromOffset(0, total * 45)
			panel.Size = UDim2.fromOffset(250, math.clamp(total * 45, 36, 230))
		end)

		-- Ctrl + K jumps to the search box
		connect(UserInputService.InputBegan, function(input)
			if input.KeyCode == Enum.KeyCode.K and UserInputService:IsKeyDown(Enum.KeyCode.LeftControl) and isOpen then
				searchBox:CaptureFocus()
			end
		end)
	end

	-- Drag the bottom right corner to resize
	do
		local grip = make("TextButton", { AnchorPoint = Vector2.new(1, 1), Position = UDim2.fromScale(1, 1), Size = UDim2.fromOffset(26, 26), BackgroundTransparency = 1, Text = "", ZIndex = 9, Parent = main })
		for _, dot in ipairs({ { 16, 8 }, { 12, 12 }, { 16, 12 }, { 8, 16 }, { 12, 16 }, { 16, 16 } }) do
			make("Frame", { Position = UDim2.fromOffset(dot[1], dot[2]), Size = UDim2.fromOffset(2, 2), BackgroundColor3 = theme.Muted, BorderSizePixel = 0, Parent = grip })
		end
		local center
		drag(grip, function()
			if positionLocked or not isOpen then return false end
			center = main.AbsolutePosition + main.AbsoluteSize / 2
		end, function(input)
			local factor = math.max((input.Position.X - center.X) / (designW / 2), (input.Position.Y - center.Y) / (designH / 2))
			userScale = math.clamp(factor / autoFit, 0.7, 1.3)
			layout()
		end)
	end

	if config.Dashboard ~= false then
		Window:Tab("Dashboard", "monitor", 0):Dashboard()
	end

	if config.InfoTab ~= false then
		local Info = Window:Tab("Info", "info", 1000)
		Info:Paragraph({ Title = title, Content = config.Description or "Made with the Cresent UI library." })
		Info:Stat({ Name = "User", Icon = "user", Value = player and player.DisplayName or "Studio" })
		local fps = Info:Stat({ Name = "FPS", Icon = "activity" })
		local ping = Info:Stat({ Name = "Ping", Icon = "wifi" })
		local count = Info:Stat({ Name = "Players", Icon = "users" })
		local uptime = Info:Stat({ Name = "Open for", Icon = "clock" })
		Info:Stat({ Name = "Place ID", Icon = "hash", Value = game.PlaceId })
		Info:Stat({ Name = "Version", Icon = "code", Value = Cresent.Version })

		local frames, elapsed, total = 0, 0, 0
		connect(RunService.Heartbeat, function(dt)
			frames, elapsed, total = frames + 1, elapsed + dt, total + dt
			if elapsed < 0.5 then return end
			fps:Set(math.floor(frames / elapsed + 0.5))
			ping:Set(player and (math.floor(player:GetNetworkPing() * 1000) .. " ms") or "n/a")
			count:Set(#Players:GetPlayers())
			uptime:Set(string.format("%d:%02d", math.floor(total / 60), math.floor(total % 60)))
			frames, elapsed = 0, 0
		end)
	end

	if config.ConfigTab ~= false then
		local Config = Window:Tab("Config", "sliders", 999)
		Config:Section("Interface")
		Config:Segmented({
			Name = "Window size", Options = { "Small", "Normal", "Large" }, Default = "Normal",
			Callback = function(v) Window:SetSize(({ Small = 0.8, Normal = 1, Large = 1.15 })[v]) end,
		})
		if not touch then
			Config:Keybind({
				Name = "Show / hide key", Default = toggleKey,
				Changed = function(k) if k then toggleKey = k end end,
			})
		end
		Config:Dropdown({
			Name = "Theme", Icon = "palette", Flag = "cresent_theme", Default = config.Theme or "Dark",
			Options = { "Dark", "Light", "Midnight", "Ocean", "Amethyst", "Rose" },
			Callback = function(v) Window:SetTheme(v) end,
		})
		Config:ColorPicker({
			Name = "Accent color", Icon = "palette", Flag = "cresent_accent", Default = theme.Accent,
			Callback = function(color) Window:SetAccent(color) end,
		})
		Config:Toggle({
			Name = "Watermark", Icon = "activity", Flag = "cresent_watermark", Default = config.Watermark == true,
			Callback = function(v) Window:SetWatermark(v) end,
		})
		Config:Toggle({ Name = "Lock position", Icon = "shield", Flag = "cresent_lock", Callback = function(v) Window:LockPosition(v) end })
		Config:Button({ Name = "Center window", Icon = "monitor", Callback = function() Window:ResetPosition() end })
		if config.Music then
			Config:Toggle({
				Name = "Floating player", Icon = "music", Flag = "cresent_widget",
				Default = type(config.Music) == "table" and config.Music.Widget == true,
				Callback = function(v) Window:SetMusicWidget(v) end,
			})
		end
		Config:Section("Profiles")
		local function report(ok, good)
			Window:Notify({ Title = ok and good or "Not available", Content = ok and "Done." or "No saved file, or file access is not supported here.", Type = ok and "success" or "warning" })
		end
		local profileBox = Config:Textbox({ Name = "Profile name", Icon = "edit", Default = config.ConfigName or "default" })
		Config:ButtonRow({ Buttons = {
			{ Name = "Save", Icon = "check", Callback = function() report(Window:SaveConfig(profileBox.Get()), "Saved") end },
			{ Name = "Load", Icon = "clock", Callback = function() report(Window:LoadConfig(profileBox.Get()), "Loaded") end },
			{ Name = "Delete", Icon = "trash", Callback = function() report(Window:DeleteConfig(profileBox.Get()), "Deleted") end },
		} })
		Config:ButtonRow({ Buttons = {
			{ Name = "Export", Icon = "copy", Callback = function() report(Window:Copy(Window:ExportConfig()), "Settings copied") end },
			{ Name = "Import", Icon = "plus", Callback = function()
				Window:Prompt({ Title = "Import settings", Placeholder = "Paste settings text", Callback = function(value)
					report(Window:ImportConfig(value), "Imported")
				end })
			end },
		} })
		Config:Button({ Name = "Unload UI", Icon = "power", Callback = function() Window:Destroy() end })
	end

	if config.Music then
		local settings = type(config.Music) == "table" and config.Music or {}
		Music:AddMany(settings.Tracks)
		if not blank(settings.Playlist) then task.spawn(function() Music:Fetch(settings.Playlist) end) end
		Music:SetVolume(settings.Volume or 0.5)
		if settings.Tab ~= false then
			Window:Tab("Music", "music", 997):MusicPlayer()
		end
	end

	if config.PlayersTab ~= false then
		local People = Window:Tab("Players", "users", 998)
		People:Toggle({ Name = "Join and leave alerts", Icon = "bell", Flag = "cresent_alerts", Callback = function(v) Window.Activity.Notify = v end })
		People:PlayerList()
		People:ActivityLog()
	end

	-- Loading screen: the moon waxes into view while the bar fills
	if config.Intro == false then
		reveal()
	else
		local card = make("Frame", {
			AnchorPoint = Vector2.new(0.5, 0.5), Position = UDim2.fromScale(0.5, 0.5),
			Size = UDim2.fromOffset(300, 236), BackgroundColor3 = theme.Background,
			BorderSizePixel = 0, Parent = gui,
		}, { corner(20) })
		sheen(card)
		local cardScale = make("UIScale", { Scale = 0.6, Parent = card })
		tween(cardScale, { Scale = math.min(fit, 1) }, 0.6, Enum.EasingStyle.Back)

		local stars = {}
		for i, spot in ipairs({ { 36, 34 }, { 70, 92 }, { 232, 30 }, { 262, 84 }, { 214, 112 }, { 48, 128 } }) do
			stars[i] = make("Frame", { Position = UDim2.fromOffset(spot[1], spot[2]), Size = UDim2.fromOffset(3, 3), BackgroundColor3 = theme.Accent, BorderSizePixel = 0, Parent = card }, { round() })
		end
		local mark, cut = logo(card, 86, UDim2.fromOffset(107, 26))
		if cut then
			cut.Position, cut.Size = UDim2.fromScale(0.5, 0.5), UDim2.fromScale(1.02, 1.02)
			tween(cut, { Position = UDim2.fromScale(0.612, 0.414), Size = UDim2.fromScale(0.798, 0.867) }, 1.2, Enum.EasingStyle.Quart, Enum.EasingDirection.InOut)
		end
		local orbit = make("Frame", { AnchorPoint = Vector2.new(0.5, 0.5), Size = UDim2.fromOffset(6, 6), BackgroundColor3 = theme.Accent, BorderSizePixel = 0, ZIndex = 3, Parent = card }, { round() })
		local time = 0
		local spin = RunService.Heartbeat:Connect(function(dt)
			time = time + dt
			orbit.Position = UDim2.fromOffset(150 + math.cos(time * 3.2) * 58, 69 + math.sin(time * 3.2) * 58)
			for i, star in ipairs(stars) do
				star.BackgroundTransparency = 0.5 + 0.45 * math.sin(time * 4 + i * 1.7)
			end
		end)
		table.insert(connections, spin)

		text({ Text = config.LoadingTitle or title, Font = Enum.Font.BuilderSansBold, TextSize = 22, TextXAlignment = Enum.TextXAlignment.Center, Position = UDim2.fromOffset(20, 138), Size = UDim2.new(1, -40, 0, 26), Parent = card })
		local status = text({ Text = config.LoadingText or "Starting", TextColor3 = theme.Muted, TextSize = 14, TextXAlignment = Enum.TextXAlignment.Center, Position = UDim2.fromOffset(20, 166), Size = UDim2.new(1, -40, 0, 18), Parent = card })
		local track = make("Frame", { Position = UDim2.fromOffset(40, 200), Size = UDim2.new(1, -80, 0, 4), BackgroundColor3 = theme.Stroke, BorderSizePixel = 0, Parent = card }, { round() })
		local fill = make("Frame", { Size = UDim2.fromScale(0, 1), BackgroundColor3 = theme.Accent, BorderSizePixel = 0, Parent = track }, { round() })

		local function step(at, amount, message)
			task.delay(at, function()
				if closing then return end
				status.Text = message
				tween(fill, { Size = UDim2.fromScale(amount, 1) }, 0.5, Enum.EasingStyle.Quart)
			end)
		end
		step(0.15, 0.3, config.LoadingText or "Loading icons")
		step(0.75, 0.7, config.LoadingText or "Building the window")
		step(1.4, 1, "Ready")
		task.delay(2.0, function()
			tween(cardScale, { Scale = 0 }, 0.35, Enum.EasingStyle.Back, Enum.EasingDirection.In)
		end)
		task.delay(2.36, function()
			spin:Disconnect()
			card:Destroy()
			if not closing then reveal() end
		end)
	end

	return Window
end

return Cresent
