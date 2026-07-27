local Players = game:GetService("Players")
local UserInputService = game:GetService("UserInputService")
local RunService = game:GetService("RunService")

local player = Players.LocalPlayer
if not player then return end

local PlayerGui = player:WaitForChild("PlayerGui", 10)
if not PlayerGui then return end

pcall(function()
	local old = PlayerGui:FindFirstChild("ADK_DELTA")
	if old then old:Destroy() end
end)

local Purple = Color3.fromRGB(168, 85, 247)
local PurpleGlow = Color3.fromRGB(192, 132, 252)
local Red = Color3.fromRGB(239, 68, 68)
local White = Color3.fromRGB(255, 255, 255)
local Gray = Color3.fromRGB(160, 160, 175)
local Dark = Color3.fromRGB(40, 35, 55)
local Background = Color3.fromRGB(18, 15, 28)
local CardColor = Color3.fromRGB(28, 24, 40)

local function GetPointsBetween(a, b, n)
	local t = {}
	for i = 0, n do table.insert(t, a:Lerp(b, i/n)) end
	return t
end

local PlatformPositions = {
	Vector3.new(285.22, 3.54, -650.44),
	Vector3.new(271.42, 3.54, -649.49),
	Vector3.new(277.62, 3.54, -655.23),
	Vector3.new(270.49, 3.54, -661.06),
	Vector3.new(284.90, 3.54, -661.01)
}
for _, p in ipairs(GetPointsBetween(Vector3.new(267.66, 4.54, -613.53), Vector3.new(267.50, 4.54, -643.18), 6)) do
	table.insert(PlatformPositions, p)
end
for _, p in ipairs(GetPointsBetween(Vector3.new(278.79, 7.04, -604.85), Vector3.new(277.47, 7.04, -579.93), 6)) do
	table.insert(PlatformPositions, p)
end
table.insert(PlatformPositions, Vector3.new(249.09, 7.04, -559.06))
table.insert(PlatformPositions, Vector3.new(260.37, 7.04, -557.95))
table.insert(PlatformPositions, Vector3.new(271.16, 7.04, -559.99))
table.insert(PlatformPositions, Vector3.new(274.91, 7.04, -569.27))
table.insert(PlatformPositions, Vector3.new(241.65, 7.04, -565.34))
for _, p in ipairs(GetPointsBetween(Vector3.new(240.06, 7.04, -579.54), Vector3.new(239.72, 7.04, -604.95), 6)) do
	table.insert(PlatformPositions, p)
end

local LongPlatforms = {
	{Position = Vector3.new(218.82, 11.20, -849.79), Size = Vector3.new(31.5, 1, 6)},
	{Position = Vector3.new(243.29, 11.48, -856.03), Size = Vector3.new(13, 1, 6)}
}

local platformTransparency = 0.45

-- GUI
local ScreenGui = Instance.new("ScreenGui")
ScreenGui.Name = "ADK_DELTA"
ScreenGui.ResetOnSpawn = false
ScreenGui.ZIndexBehavior = Enum.ZIndexBehavior.Sibling
ScreenGui.DisplayOrder = 999
ScreenGui.IgnoreGuiInset = true
ScreenGui.Parent = PlayerGui

local Main = Instance.new("Frame")
Main.Size = UDim2.new(0, 300, 0, 400)
Main.Position = UDim2.new(0.5, -150, 0.5, -200)
Main.BackgroundColor3 = Background
Main.BackgroundTransparency = 0.12
Main.BorderSizePixel = 0
Main.ClipsDescendants = true
Main.Parent = ScreenGui
Instance.new("UICorner", Main).CornerRadius = UDim.new(0, 16)
local ms = Instance.new("UIStroke", Main)
ms.Color = Purple
ms.Thickness = 2

local TopBar = Instance.new("Frame", Main)
TopBar.Size = UDim2.new(1, 0, 0, 50)
TopBar.BackgroundColor3 = Color3.fromRGB(20, 17, 32)
TopBar.BackgroundTransparency = 0.2
TopBar.BorderSizePixel = 0
Instance.new("UICorner", TopBar).CornerRadius = UDim.new(0, 16)

local Logo = Instance.new("Frame", TopBar)
Logo.Size = UDim2.new(0, 32, 0, 32)
Logo.Position = UDim2.new(0, 14, 0.5, -16)
Logo.BackgroundColor3 = Purple
Logo.BorderSizePixel = 0
Instance.new("UICorner", Logo).CornerRadius = UDim.new(0, 9)

local LogoText = Instance.new("TextLabel", Logo)
LogoText.Size = UDim2.new(1, 0, 1, 0)
LogoText.BackgroundTransparency = 1
LogoText.Text = "A"
LogoText.Font = Enum.Font.GothamBlack
LogoText.TextSize = 16
LogoText.TextColor3 = White

local Title = Instance.new("TextLabel", TopBar)
Title.Size = UDim2.new(0, 140, 1, 0)
Title.Position = UDim2.new(0, 54, 0, 0)
Title.BackgroundTransparency = 1
Title.Text = "ADK DELTA"
Title.Font = Enum.Font.GothamBlack
Title.TextSize = 17
Title.TextColor3 = White
Title.TextXAlignment = Enum.TextXAlignment.Left

local MinBtn = Instance.new("TextButton", TopBar)
MinBtn.Size = UDim2.new(0, 30, 0, 30)
MinBtn.Position = UDim2.new(1, -72, 0.5, -15)
MinBtn.BackgroundColor3 = Dark
MinBtn.Text = "−"
MinBtn.Font = Enum.Font.GothamBold
MinBtn.TextSize = 18
MinBtn.TextColor3 = Gray
MinBtn.AutoButtonColor = false
Instance.new("UICorner", MinBtn).CornerRadius = UDim.new(0, 8)

local CloseBtn = Instance.new("TextButton", TopBar)
CloseBtn.Size = UDim2.new(0, 30, 0, 30)
CloseBtn.Position = UDim2.new(1, -36, 0.5, -15)
CloseBtn.BackgroundColor3 = Dark
CloseBtn.Text = "×"
CloseBtn.Font = Enum.Font.GothamBold
CloseBtn.TextSize = 18
CloseBtn.TextColor3 = Red
CloseBtn.AutoButtonColor = false
Instance.new("UICorner", CloseBtn).CornerRadius = UDim.new(0, 8)

local TabFrame = Instance.new("Frame", Main)
TabFrame.Size = UDim2.new(1, -20, 0, 32)
TabFrame.Position = UDim2.new(0, 10, 0, 55)
TabFrame.BackgroundTransparency = 1

local TabMain = Instance.new("TextButton", TabFrame)
TabMain.Size = UDim2.new(0.33, -4, 1, 0)
TabMain.BackgroundColor3 = Purple
TabMain.Text = "MAIN"
TabMain.Font = Enum.Font.GothamBold
TabMain.TextSize = 12
TabMain.TextColor3 = White
TabMain.AutoButtonColor = false
Instance.new("UICorner", TabMain).CornerRadius = UDim.new(0, 8)

local TabPvP = Instance.new("TextButton", TabFrame)
TabPvP.Size = UDim2.new(0.33, -4, 1, 0)
TabPvP.Position = UDim2.new(0.33, 4, 0, 0)
TabPvP.BackgroundColor3 = Dark
TabPvP.Text = "PVP"
TabPvP.Font = Enum.Font.GothamBold
TabPvP.TextSize = 12
TabPvP.TextColor3 = Gray
TabPvP.AutoButtonColor = false
Instance.new("UICorner", TabPvP).CornerRadius = UDim.new(0, 8)

local TabAuto = Instance.new("TextButton", TabFrame)
TabAuto.Size = UDim2.new(0.33, -4, 1, 0)
TabAuto.Position = UDim2.new(0.66, 4, 0, 0)
TabAuto.BackgroundColor3 = Dark
TabAuto.Text = "AUTO JJs"
TabAuto.Font = Enum.Font.GothamBold
TabAuto.TextSize = 12
TabAuto.TextColor3 = Gray
TabAuto.AutoButtonColor = false
Instance.new("UICorner", TabAuto).CornerRadius = UDim.new(0, 8)

local ScrollMain = Instance.new("ScrollingFrame", Main)
ScrollMain.Size = UDim2.new(1, 0, 1, -95)
ScrollMain.Position = UDim2.new(0, 0, 0, 92)
ScrollMain.BackgroundTransparency = 1
ScrollMain.BorderSizePixel = 0
ScrollMain.ScrollBarThickness = 4
ScrollMain.ScrollBarImageColor3 = Purple
ScrollMain.CanvasSize = UDim2.new(0, 0, 0, 280)
ScrollMain.Visible = true

local ScrollPvP = Instance.new("ScrollingFrame", Main)
ScrollPvP.Size = UDim2.new(1, 0, 1, -95)
ScrollPvP.Position = UDim2.new(0, 0, 0, 92)
ScrollPvP.BackgroundTransparency = 1
ScrollPvP.BorderSizePixel = 0
ScrollPvP.ScrollBarThickness = 4
ScrollPvP.ScrollBarImageColor3 = Purple
ScrollPvP.CanvasSize = UDim2.new(0, 0, 0, 260)
ScrollPvP.Visible = false

local ScrollAuto = Instance.new("ScrollingFrame", Main)
ScrollAuto.Size = UDim2.new(1, 0, 1, -95)
ScrollAuto.Position = UDim2.new(0, 0, 0, 92)
ScrollAuto.BackgroundTransparency = 1
ScrollAuto.BorderSizePixel = 0
ScrollAuto.ScrollBarThickness = 4
ScrollAuto.ScrollBarImageColor3 = Purple
ScrollAuto.CanvasSize = UDim2.new(0, 0, 0, 180)
ScrollAuto.Visible = false

local function CreateCard(parent, y, icon, title, desc)
	local card = Instance.new("Frame", parent)
	card.Size = UDim2.new(1, -24, 0, 68)
	card.Position = UDim2.new(0, 12, 0, y)
	card.BackgroundColor3 = CardColor
	card.BackgroundTransparency = 0.15
	card.BorderSizePixel = 0
	Instance.new("UICorner", card).CornerRadius = UDim.new(0, 12)
	local st = Instance.new("UIStroke", card)
	st.Color = Purple
	st.Thickness = 1
	st.Transparency = 0.5

	local iconF = Instance.new("Frame", card)
	iconF.Size = UDim2.new(0, 32, 0, 32)
	iconF.Position = UDim2.new(0, 12, 0.5, -16)
	iconF.BackgroundColor3 = Purple
	iconF.BackgroundTransparency = 0.15
	iconF.BorderSizePixel = 0
	Instance.new("UICorner", iconF).CornerRadius = UDim.new(0, 9)

	local iconL = Instance.new("TextLabel", iconF)
	iconL.Size = UDim2.new(1, 0, 1, 0)
	iconL.BackgroundTransparency = 1
	iconL.Text = icon
	iconL.Font = Enum.Font.GothamBold
	iconL.TextSize = 15
	iconL.TextColor3 = White

	local nameL = Instance.new("TextLabel", card)
	nameL.Size = UDim2.new(0, 140, 0, 18)
	nameL.Position = UDim2.new(0, 54, 0, 12)
	nameL.BackgroundTransparency = 1
	nameL.Text = title
	nameL.Font = Enum.Font.GothamBold
	nameL.TextSize = 13
	nameL.TextColor3 = White
	nameL.TextXAlignment = Enum.TextXAlignment.Left

	local descL = Instance.new("TextLabel", card)
	descL.Size = UDim2.new(0, 140, 0, 14)
	descL.Position = UDim2.new(0, 54, 0, 33)
	descL.BackgroundTransparency = 1
	descL.Text = desc
	descL.Font = Enum.Font.Gotham
	descL.TextSize = 11
	descL.TextColor3 = Gray
	descL.TextXAlignment = Enum.TextXAlignment.Left

	local btn = Instance.new("TextButton", card)
	btn.Size = UDim2.new(0, 76, 0, 28)
	btn.Position = UDim2.new(1, -88, 0.5, -14)
	btn.BackgroundColor3 = Purple
	btn.Text = "ATIVAR"
	btn.Font = Enum.Font.GothamBold
	btn.TextSize = 12
	btn.TextColor3 = White
	btn.AutoButtonColor = false
	Instance.new("UICorner", btn).CornerRadius = UDim.new(0, 8)
	local bs = Instance.new("UIStroke", btn)
	bs.Color = PurpleGlow
	bs.Thickness = 1.2

	return btn, bs
end

-- MAIN
local Toggle1, S1 = CreateCard(ScrollMain, 8, "▣", "Criar Plataformas", "Plataformas do EB")
local Toggle2, S2 = CreateCard(ScrollMain, 86, "👻", "Noclip Forte", "Atravessa tudo")

-- Transparência
local Card3 = Instance.new("Frame", ScrollMain)
Card3.Size = UDim2.new(1, -24, 0, 68)
Card3.Position = UDim2.new(0, 12, 0, 164)
Card3.BackgroundColor3 = CardColor
Card3.BackgroundTransparency = 0.15
Card3.BorderSizePixel = 0
Instance.new("UICorner", Card3).CornerRadius = UDim.new(0, 12)
Instance.new("UIStroke", Card3).Color = Purple

local Icon3 = Instance.new("Frame", Card3)
Icon3.Size = UDim2.new(0, 32, 0, 32)
Icon3.Position = UDim2.new(0, 12, 0.5, -16)
Icon3.BackgroundColor3 = Purple
Icon3.BackgroundTransparency = 0.15
Icon3.BorderSizePixel = 0
Instance.new("UICorner", Icon3).CornerRadius = UDim.new(0, 9)

local Icon3T = Instance.new("TextLabel", Icon3)
Icon3T.Size = UDim2.new(1, 0, 1, 0)
Icon3T.BackgroundTransparency = 1
Icon3T.Text = "👁"
Icon3T.Font = Enum.Font.GothamBold
Icon3T.TextSize = 14
Icon3T.TextColor3 = White

local Name3 = Instance.new("TextLabel", Card3)
Name3.Size = UDim2.new(0, 120, 0, 18)
Name3.Position = UDim2.new(0, 54, 0, 12)
Name3.BackgroundTransparency = 1
Name3.Text = "Transparência"
Name3.Font = Enum.Font.GothamBold
Name3.TextSize = 13
Name3.TextColor3 = White
Name3.TextXAlignment = Enum.TextXAlignment.Left

local TransValue = Instance.new("TextLabel", Card3)
TransValue.Size = UDim2.new(0, 60, 0, 14)
TransValue.Position = UDim2.new(0, 54, 0, 34)
TransValue.BackgroundTransparency = 1
TransValue.Text = "45%"
TransValue.Font = Enum.Font.Gotham
TransValue.TextSize = 12
TransValue.TextColor3 = Gray
TransValue.TextXAlignment = Enum.TextXAlignment.Left

local MinusBtn = Instance.new("TextButton", Card3)
MinusBtn.Size = UDim2.new(0, 34, 0, 26)
MinusBtn.Position = UDim2.new(1, -86, 0.5, -13)
MinusBtn.BackgroundColor3 = Dark
MinusBtn.Text = "−"
MinusBtn.Font = Enum.Font.GothamBold
MinusBtn.TextSize = 16
MinusBtn.TextColor3 = White
MinusBtn.AutoButtonColor = false
Instance.new("UICorner", MinusBtn).CornerRadius = UDim.new(0, 7)

local PlusBtn = Instance.new("TextButton", Card3)
PlusBtn.Size = UDim2.new(0, 34, 0, 26)
PlusBtn.Position = UDim2.new(1, -46, 0.5, -13)
PlusBtn.BackgroundColor3 = Dark
PlusBtn.Text = "+"
PlusBtn.Font = Enum.Font.GothamBold
PlusBtn.TextSize = 16
PlusBtn.TextColor3 = White
PlusBtn.AutoButtonColor = false
Instance.new("UICorner", PlusBtn).CornerRadius = UDim.new(0, 7)

-- PVP
local ToggleHitbox, SH = CreateCard(ScrollPvP, 8, "⚔", "Hitbox", "Expande o corpo")
local ToggleESP, SE = CreateCard(ScrollPvP, 86, "👁", "ESP", "Corpo roxo")
local ToggleFOV, SF = CreateCard(ScrollPvP, 164, "📷", "FOV", "FOV 120")

-- AUTO JJs
local LoadBtn = Instance.new("TextButton", ScrollAuto)
LoadBtn.Size = UDim2.new(1, -24, 0, 50)
LoadBtn.Position = UDim2.new(0, 12, 0, 20)
LoadBtn.BackgroundColor3 = Purple
LoadBtn.Text = "CARREGAR AUTO JJs"
LoadBtn.Font = Enum.Font.GothamBold
LoadBtn.TextSize = 15
LoadBtn.TextColor3 = White
LoadBtn.AutoButtonColor = false
Instance.new("UICorner", LoadBtn).CornerRadius = UDim.new(0, 10)

local StatusAuto = Instance.new("TextLabel", ScrollAuto)
StatusAuto.Size = UDim2.new(1, -24, 0, 30)
StatusAuto.Position = UDim2.new(0, 12, 0, 85)
StatusAuto.BackgroundTransparency = 1
StatusAuto.Text = "Status: Não carregado"
StatusAuto.Font = Enum.Font.Gotham
StatusAuto.TextSize = 13
StatusAuto.TextColor3 = Gray
StatusAuto.TextXAlignment = Enum.TextXAlignment.Left

-- Tabs
TabMain.MouseButton1Click:Connect(function()
	TabMain.BackgroundColor3 = Purple
	TabMain.TextColor3 = White
	TabPvP.BackgroundColor3 = Dark
	TabPvP.TextColor3 = Gray
	TabAuto.BackgroundColor3 = Dark
	TabAuto.TextColor3 = Gray
	ScrollMain.Visible = true
	ScrollPvP.Visible = false
	ScrollAuto.Visible = false
end)

TabPvP.MouseButton1Click:Connect(function()
	TabPvP.BackgroundColor3 = Purple
	TabPvP.TextColor3 = White
	TabMain.BackgroundColor3 = Dark
	TabMain.TextColor3 = Gray
	TabAuto.BackgroundColor3 = Dark
	TabAuto.TextColor3 = Gray
	ScrollMain.Visible = false
	ScrollPvP.Visible = true
	ScrollAuto.Visible = false
end)

TabAuto.MouseButton1Click:Connect(function()
	TabAuto.BackgroundColor3 = Purple
	TabAuto.TextColor3 = White
	TabMain.BackgroundColor3 = Dark
	TabMain.TextColor3 = Gray
	TabPvP.BackgroundColor3 = Dark
	TabPvP.TextColor3 = Gray
	ScrollMain.Visible = false
	ScrollPvP.Visible = false
	ScrollAuto.Visible = true
end)

-- Estados
local platformsActive, spawned = false, {}
local noclipActive, noclipConn = false, nil
local hitboxActive, hitboxSize, originals = false, 2.0, {}
local espActive, highlights = false, {}
local fovActive, oldFOV = false, 70

local FloatIcon = Instance.new("TextButton")
FloatIcon.Size = UDim2.new(0, 54, 0, 54)
FloatIcon.Position = UDim2.new(0, 18, 0.5, -27)
FloatIcon.BackgroundColor3 = Purple
FloatIcon.Text = "A"
FloatIcon.Font = Enum.Font.GothamBlack
FloatIcon.TextSize = 20
FloatIcon.TextColor3 = White
FloatIcon.Visible = false
FloatIcon.Parent = ScreenGui
Instance.new("UICorner", FloatIcon).CornerRadius = UDim.new(1, 0)
Instance.new("UIStroke", FloatIcon).Color = PurpleGlow

local function SetToggle(btn, stroke, on)
	btn.Text = on and "DESATIVAR" or "ATIVAR"
	btn.BackgroundColor3 = on and Red or Purple
	stroke.Color = on and Red or PurpleGlow
end

-- Plataformas
Toggle1.MouseButton1Click:Connect(function()
	platformsActive = not platformsActive
	SetToggle(Toggle1, S1, platformsActive)
	if platformsActive then
		for _, pos in ipairs(PlatformPositions) do
			local p = Instance.new("Part")
			p.Size = Vector3.new(6, 1, 6)
			p.Anchored = true
			p.CanCollide = true
			p.Material = Enum.Material.SmoothPlastic
			p.Color = Color3.fromRGB(20, 20, 20)
			p.Transparency = platformTransparency
			p.Position = pos
			p.Parent = workspace
			table.insert(spawned, p)
		end
		for _, d in ipairs(LongPlatforms) do
			local p = Instance.new("Part")
			p.Size = d.Size
			p.Anchored = true
			p.CanCollide = true
			p.Material = Enum.Material.SmoothPlastic
			p.Color = Color3.fromRGB(20, 20, 20)
			p.Transparency = platformTransparency
			p.Position = d.Position
			p.Parent = workspace
			table.insert(spawned, p)
		end
	else
		for _, p in ipairs(spawned) do if p then p:Destroy() end end
		table.clear(spawned)
	end
end)

MinusBtn.MouseButton1Click:Connect(function()
	platformTransparency = math.clamp(platformTransparency - 0.05, 0, 1)
	TransValue.Text = math.floor(platformTransparency * 100) .. "%"
	for _, p in ipairs(spawned) do if p then p.Transparency = platformTransparency end end
end)

PlusBtn.MouseButton1Click:Connect(function()
	platformTransparency = math.clamp(platformTransparency + 0.05, 0, 1)
	TransValue.Text = math.floor(platformTransparency * 100) .. "%"
	for _, p in ipairs(spawned) do if p then p.Transparency = platformTransparency end end
end)

-- Noclip
Toggle2.MouseButton1Click:Connect(function()
	noclipActive = not noclipActive
	SetToggle(Toggle2, S2, noclipActive)
	if noclipActive then
		noclipConn = RunService.Stepped:Connect(function()
			local c = player.Character
			if c then
				for _, p in pairs(c:GetDescendants()) do
					if p:IsA("BasePart") then p.CanCollide = false end
				end
			end
		end)
	else
		if noclipConn then noclipConn:Disconnect() end
	end
end)

-- Hitbox
ToggleHitbox.MouseButton1Click:Connect(function()
	hitboxActive = not hitboxActive
	SetToggle(ToggleHitbox, SH, hitboxActive)
	if hitboxActive then
		for _, plr in ipairs(Players:GetPlayers()) do
			if plr \~= player and plr.Character then
				if not originals[plr] then originals[plr] = {} end
				for _, n in ipairs({"HumanoidRootPart", "UpperTorso", "LowerTorso", "Head", "Torso"}) do
					local p = plr.Character:FindFirstChild(n)
					if p and p:IsA("BasePart") then
						if not originals[plr][n] then originals[plr][n] = p.Size end
						p.Size = originals[plr][n] * hitboxSize
					end
				end
			end
		end
	else
		for plr, data in pairs(originals) do
			if plr.Character then
				for n, s in pairs(data) do
					local p = plr.Character:FindFirstChild(n)
					if p then p.Size = s end
				end
			end
		end
		table.clear(originals)
	end
end)

-- ESP
ToggleESP.MouseButton1Click:Connect(function()
	espActive = not espActive
	SetToggle(ToggleESP, SE, espActive)
	if espActive then
		for _, plr in ipairs(Players:GetPlayers()) do
			if plr \~= player and plr.Character then
				local hl = Instance.new("Highlight")
				hl.Adornee = plr.Character
				hl.FillColor = Purple
				hl.OutlineColor = PurpleGlow
				hl.FillTransparency = 0.55
				hl.OutlineTransparency = 0.2
				hl.DepthMode = Enum.HighlightDepthMode.AlwaysOnTop
				hl.Parent = plr.Character
				highlights[plr] = hl
			end
		end
	else
		for _, hl in pairs(highlights) do if hl then hl:Destroy() end end
		table.clear(highlights)
	end
end)

-- FOV
ToggleFOV.MouseButton1Click:Connect(function()
	fovActive = not fovActive
	SetToggle(ToggleFOV, SF, fovActive)
	local cam = workspace.CurrentCamera
	if fovActive then
		oldFOV = cam.FieldOfView
		cam.FieldOfView = 120
	else
		cam.FieldOfView = oldFOV
	end
end)

-- Auto JJs
LoadBtn.MouseButton1Click:Connect(function()
	local success, err = pcall(function()
		loadstring(game:HttpGet("https://raw.githubusercontent.com/adkkrs5-lab/Auto-jjs/refs/heads/main/README.md"))()
	end)
	if success then
		StatusAuto.Text = "Status: Carregado ✓"
		StatusAuto.TextColor3 = Color3.fromRGB(80, 255, 120)
		LoadBtn.Text = "RECARREGAR AUTO JJs"
	else
		StatusAuto.Text = "Erro ao carregar"
		StatusAuto.TextColor3 = Red
		warn(err)
	end
end)

-- Minimize / Close
MinBtn.MouseButton1Click:Connect(function()
	Main.Visible = false
	FloatIcon.Visible = true
end)

FloatIcon.MouseButton1Click:Connect(function()
	Main.Visible = true
	FloatIcon.Visible = false
end)

CloseBtn.MouseButton1Click:Connect(function()
	for _, p in ipairs(spawned) do if p then p:Destroy() end end
	if noclipConn then noclipConn:Disconnect() end
	for _, hl in pairs(highlights) do if hl then hl:Destroy() end end
	if fovActive then workspace.CurrentCamera.FieldOfView = oldFOV end
	ScreenGui:Destroy()
end)

-- Drag
local dragging, dragStart, startPos
local draggingF, dragStartF, startPosF

TopBar.InputBegan:Connect(function(i)
	if i.UserInputType == Enum.UserInputType.Touch or i.UserInputType == Enum.UserInputType.MouseButton1 then
		dragging = true
		dragStart = i.Position
		startPos = Main.Position
	end
end)
TopBar.InputEnded:Connect(function(i)
	if i.UserInputType == Enum.UserInputType.Touch or i.UserInputType == Enum.UserInputType.MouseButton1 then
		dragging = false
	end
end)

FloatIcon.InputBegan:Connect(function(i)
	if i.UserInputType == Enum.UserInputType.Touch or i.UserInputType == Enum.UserInputType.MouseButton1 then
		draggingF = true
		dragStartF = i.Position
		startPosF = FloatIcon.Position
	end
end)
FloatIcon.InputEnded:Connect(function(i)
	if i.UserInputType == Enum.UserInputType.Touch or i.UserInputType == Enum.UserInputType.MouseButton1 then
		draggingF = false
	end
end)

UserInputService.InputChanged:Connect(function(i)
	if i.UserInputType == Enum.UserInputType.Touch or i.UserInputType == Enum.UserInputType.MouseMovementif dragging then
			local d = i.Position - dragStart
			Main.Position = UDim2.new(startPos.X.Scale, startPos.X.Offset + d.X, startPos.Y.Scale, startPos.Y.Offset + d.Y)
		elseif draggingF then
			local d = i.Position - dragStartF
			FloatIcon.Position = UDim2.new(startPosF.X.Scale, startPosF.X.Offset + d.X, startPosF.Y.Scale, startPosF.Y.Offset + d.Y)
		end
	end
end)

print("[ADK DELTA] Completo com Auto JJs carregado!")
