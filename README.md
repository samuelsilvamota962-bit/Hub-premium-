local scriptUrl = "https://raw.githubusercontent.com/YOUR_USER/YOUR_REPO/main/premium_hub.lua"
local success, err = pcall(function()
    loadstring(game:HttpGet(scriptUrl))()
end)
if not success then
    warn("[Premium Hub] Error loading via loadstring: " .. tostring(err))
    warn("[Premium Hub] Loading local version...")
end

local Players = game:GetService("Players")
local TweenService = game:GetService("TweenService")
local RunService = game:GetService("RunService")
local Workspace = game:GetService("Workspace")
local VirtualInputManager = game:GetService("VirtualInputManager")
local UserInputService = game:GetService("UserInputService")

local player = Players.LocalPlayer

local Purple = Color3.fromRGB(125, 35, 255)
local Dark = Color3.fromRGB(13, 12, 25)
local Card = Color3.fromRGB(25, 23, 42)
local White = Color3.fromRGB(255, 255, 255)

local Delta = {
    IsMobile = false,
    HasVIM = false,
    HasKeypress = false,
    HasMouse = false,
    HasFireClick = false,
}

pcall(function() Delta.IsMobile = UserInputService.TouchEnabled and not UserInputService.KeyboardEnabled end)
pcall(function() Delta.HasVIM = (VirtualInputManager ~= nil) end)
pcall(function() Delta.HasKeypress = (keypress ~= nil) end)
pcall(function() Delta.HasMouse = (mouse1click ~= nil) end)
pcall(function() Delta.HasFireClick = (fireclickdetector ~= nil) end)

local function pressKey(key)
    if Delta.HasKeypress then
        pcall(function() keypress(key) end)
        task.wait(0.03)
        pcall(function() if keyrelease then keyrelease(key) end end)
        return
    end
    if Delta.HasVIM then
        pcall(function()
            VirtualInputManager:SendKeyEvent(true, key, false, game)
            task.wait(0.05)
            VirtualInputManager:SendKeyEvent(false, key, false, game)
        end)
    end
end

local function click()
    if Delta.HasMouse then
        pcall(function() mouse1click() end)
        return
    end
    if Delta.HasVIM then
        pcall(function()
            VirtualInputManager:SendMouseButtonEvent(0, 0, 0, true, game, 0)
            task.wait(0.05)
            VirtualInputManager:SendMouseButtonEvent(0, 0, 0, false, game, 0)
        end)
    end
end

local AntiBan = {
    Enabled = true,
    MaxWalkSpeed = 100,
    MaxJumpPower = 100,
    MaxTeleportStuds = 200,
    MaxKillsPerMinute = 15,
    KillTimestamps = {},
    LastPosition = nil,
    SuspiciousCount = 0,
    StealthMode = true,
    LastPause = tick(),
    PauseInterval = 30,
    PauseDuration = {2, 5},
    AdminDetected = false,
}

local function logSecurity(msg) print("[AntiBan] " .. msg) end

local function clampSpeed(hum)
    if hum.WalkSpeed > AntiBan.MaxWalkSpeed then hum.WalkSpeed = AntiBan.MaxWalkSpeed end
    if hum.JumpPower > AntiBan.MaxJumpPower then hum.JumpPower = AntiBan.MaxJumpPower end
end

local function checkTeleport()
    local char = player.Character
    if not char then return end
    local root = char:FindFirstChild("HumanoidRootPart")
    if not root then return end
    if AntiBan.LastPosition then
        local dist = (root.Position - AntiBan.LastPosition).Magnitude
        if dist > AntiBan.MaxTeleportStuds then
            root.CFrame = CFrame.new(AntiBan.LastPosition)
            AntiBan.SuspiciousCount = AntiBan.SuspiciousCount + 1
            logSecurity("Suspicious teleport (" .. math.floor(dist) .. "). Reverted.")
        end
    end
    AntiBan.LastPosition = root.Position
end

local function canKill()
    local now = tick()
    local recent = {}
    for _, t in ipairs(AntiBan.KillTimestamps) do
        if now - t < 60 then table.insert(recent, t) end
    end
    AntiBan.KillTimestamps = recent
    return #recent < AntiBan.MaxKillsPerMinute
end

local function registerKill() table.insert(AntiBan.KillTimestamps, tick()) end
local function humanDelay(min, max) task.wait(math.random(min * 1000, max * 1000) / 1000) end

local function checkPause()
    local now = tick()
    if now - AntiBan.LastPause > AntiBan.PauseInterval then
        local pause = math.random(AntiBan.PauseDuration[1], AntiBan.PauseDuration[2])
        logSecurity("Humanized pause of " .. pause .. "s")
        task.wait(pause)
        AntiBan.LastPause = tick()
    end
end

local function checkAdmins()
    for _, p in ipairs(Players:GetPlayers()) do
        if p ~= player then
            local rank = p:GetRankInGroup(0)
            if rank >= 200 then
                AntiBan.AdminDetected = true
                logSecurity("Admin detected: " .. p.Name)
                if AutoFarm and AutoFarm.Enabled then AutoFarm.Enabled = false end
                if KillAura and KillAura.Enabled then KillAura.Enabled = false end
                return
            end
        end
    end
end

local function checkRisk()
    if AntiBan.SuspiciousCount >= 3 then
        logSecurity("High risk. Shutting down everything.")
        if AutoFarm and AutoFarm.Enabled then AutoFarm.Enabled = false end
        if KillAura and KillAura.Enabled then KillAura.Enabled = false end
    end
end

task.spawn(function()
    while AntiBan.Enabled do
        local char = player.Character
        if char then
            local hum = char:FindFirstChildOfClass("Humanoid")
            if hum then clampSpeed(hum) end
        end
        checkTeleport()
        checkAdmins()
        checkRisk()
        checkPause()
        task.wait(0.5)
    end
end)

local gui = Instance.new("ScreenGui")
gui.Name = "PremiumHub"
gui.ResetOnSpawn = false
gui.Parent = player:WaitForChild("PlayerGui")

local main = Instance.new("Frame")
if Delta.IsMobile then
    main.Size = UDim2.new(1, -20, 1, -20)
    main.Position = UDim2.new(0, 10, 0, 10)
else
    main.Size = UDim2.new(0, 750, 0, 460)
    main.Position = UDim2.new(0.5, -375, 0.5, -230)
end
main.BackgroundColor3 = Dark
main.BorderSizePixel = 0
main.Parent = gui
Instance.new("UICorner", main).CornerRadius = UDim.new(0, 16)

local stroke = Instance.new("UIStroke")
stroke.Color = Purple
stroke.Thickness = 2
stroke.Parent = main

local top = Instance.new("Frame")
top.Size = UDim2.new(1, 0, 0, 55)
top.BackgroundColor3 = Color3.fromRGB(20, 15, 38)
top.BorderSizePixel = 0
top.Parent = main

local title = Instance.new("TextLabel")
title.Size = UDim2.new(0.7, 0, 1, 0)
title.Position = UDim2.new(0, 18, 0, 0)
title.BackgroundTransparency = 1
title.Text = "👑 PREMIUM HUB"
title.TextColor3 = White
title.TextSize = 22
title.Font = Enum.Font.GothamBold
title.TextXAlignment = Enum.TextXAlignment.Left
title.Parent = top

local close = Instance.new("TextButton")
close.Size = UDim2.new(0, 45, 0, 45)
close.Position = UDim2.new(1, -55, 0, 5)
close.Text = "X"
close.TextSize = 22
close.TextColor3 = White
close.BackgroundColor3 = Color3.fromRGB(100, 25, 130)
close.Parent = top
Instance.new("UICorner", close).CornerRadius = UDim.new(0, 8)

local sidebar = Instance.new("Frame")
if Delta.IsMobile then
    sidebar.Size = UDim2.new(0, 140, 1, -65)
else
    sidebar.Size = UDim2.new(0, 175, 1, -65)
end
sidebar.Position = UDim2.new(0, 0, 0, 60)
sidebar.BackgroundColor3 = Color3.fromRGB(18, 16, 32)
sidebar.BorderSizePixel = 0
sidebar.Parent = main

local menuLayout = Instance.new("UIListLayout")
menuLayout.Padding = UDim.new(0, 9)
menuLayout.HorizontalAlignment = Enum.HorizontalAlignment.Center
menuLayout.Parent = sidebar

local menuPadding = Instance.new("UIPadding")
menuPadding.PaddingTop = UDim.new(0, 15)
menuPadding.Parent = sidebar

local content = Instance.new("ScrollingFrame")
content.Size = UDim2.new(1, -(Delta.IsMobile and 155 or 190), 1, -75)
content.Position = UDim2.new(0, (Delta.IsMobile and 150 or 185), 0, 65)
content.BackgroundTransparency = 1
content.BorderSizePixel = 0
content.ScrollBarThickness = 4
content.ScrollBarImageColor3 = Purple
content.CanvasSize = UDim2.new(0, 0, 0, 0)
content.Parent = main

local layout = Instance.new("UIListLayout")
layout.Padding = UDim.new(0, 12)
layout.Parent = content

local padding = Instance.new("UIPadding")
padding.PaddingTop = UDim.new(0, 10)
padding.PaddingLeft = UDim.new(0, 10)
padding.PaddingRight = UDim.new(0, 10)
padding.Parent = content

layout:GetPropertyChangedSignal("AbsoluteContentSize"):Connect(function()
    content.CanvasSize = UDim2.new(0, 0, 0, layout.AbsoluteContentSize.Y + 25)
end)

local function createCard(text)
    local card = Instance.new("Frame")
    card.Size = UDim2.new(1, -10, 0, 55)
    card.BackgroundColor3 = Card
    card.BorderSizePixel = 0
    card.Parent = content
    Instance.new("UICorner", card).CornerRadius = UDim.new(0, 10)

    local name = Instance.new("TextLabel")
    name.Size = UDim2.new(0.65, 0, 1, 0)
    name.Position = UDim2.new(0, 15, 0, 0)
    name.BackgroundTransparency = 1
    name.Text = text
    name.TextColor3 = White
    name.Font = Enum.Font.GothamBold
    name.TextSize = Delta.IsMobile and 14 or 16
    name.TextXAlignment = Enum.TextXAlignment.Left
    name.Parent = card
    return card
end

local function createToggle(card, callback)
    local enabled = false
    local button = Instance.new("TextButton")
    button.Size = UDim2.new(0, 75, 0, 32)
    button.Position = UDim2.new(1, -85, 0.5, -16)
    button.BackgroundColor3 = Color3.fromRGB(65, 60, 80)
    button.Text = "OFF"
    button.TextColor3 = White
    button.Font = Enum.Font.GothamBold
    button.TextSize = 13
    button.Parent = card
    Instance.new("UICorner", button).CornerRadius = UDim.new(1, 0)

    button.MouseButton1Click:Connect(function()
        enabled = not enabled
        button.Text = enabled and "ON" or "OFF"
        local color = enabled and Purple or Color3.fromRGB(65, 60, 80)
        TweenService:Create(button, TweenInfo.new(0.2), {BackgroundColor3 = color}):Play()
        if callback then callback(enabled) end
    end)
end

local AutoFarm = { Enabled = false, LoopThread = nil, CurrentNPC = nil, State = "Idle" }
local Combat = { ComboIndex = 0, SkillCooldowns = {} }
local Flight = { ActiveTween = nil, LastTarget = nil }

local function flyTo(targetPos)
    local char = player.Character
    if not char then return end
    local root = char:FindFirstChild("HumanoidRootPart")
    if not root then return end
    local hum = char:FindFirstChildOfClass("Humanoid")
    if hum then hum.PlatformStand = true end

    if Flight.ActiveTween then Flight.ActiveTween:Cancel() Flight.ActiveTween = nil end

    local dist = (targetPos - root.Position).Magnitude
    if dist < 1 then return end

    local duration = math.clamp(dist / 80, 0.5, 2)
    local goal = CFrame.new(targetPos + Vector3.new(0, 3, 0))
    local tweenInfo = TweenInfo.new(duration, Enum.EasingStyle.Quad, Enum.EasingDirection.Out, 0, false, 0)

    local tween = TweenService:Create(root, tweenInfo, {CFrame = goal})
    Flight.ActiveTween = tween
    Flight.LastTarget = targetPos

    tween.Completed:Connect(function(playbackState)
        if Flight.ActiveTween == tween then Flight.ActiveTween = nil end
        if playbackState == Enum.PlaybackState.Completed then Flight.LastTarget = nil end
    end)

    tween:Play()
end

local function stopFlight()
    if Flight.ActiveTween then Flight.ActiveTween:Cancel() Flight.ActiveTween = nil end
    Flight.LastTarget = nil
    local char = player.Character
    if char then
        local hum = char:FindFirstChildOfClass("Humanoid")
        if hum then hum.PlatformStand = false end
    end
end

local function isEnemyNPC(model)
    if not model:IsA("Model") then return false end
    if model == player.Character then return false end
    if Players:GetPlayerFromCharacter(model) then return false end
    local hum = model:FindFirstChildOfClass("Humanoid")
    if not hum then return false end
    if hum.Health <= 0 then return false end
    if model:FindFirstChild("Owner") then return false end
    return true
end

local function getPlayerLevel()
    local ls = player:FindFirstChild("leaderstats")
    if ls then
        for _, child in ipairs(ls:GetChildren()) do
            if child.Name:lower():match("level") or child.Name:lower():match("lvl") then
                return tonumber(child.Value) or 1
            end
        end
    end
    return 1
end

local function getNPCLevel(model)
    local hum = model:FindFirstChildOfClass("Humanoid")
    if hum and hum:GetAttribute("Level") then return hum:GetAttribute("Level") end
    if hum then return hum.MaxHealth end
    return 0
end

local function findBestNPC()
    local char = player.Character
    if not char then return nil end
    local root = char:FindFirstChild("HumanoidRootPart")
    if not root then return nil end
    local maxLevel = getPlayerLevel() + 5
    local best, bestScore = nil, math.huge
    for _, obj in ipairs(Workspace:GetDescendants()) do
        if isEnemyNPC(obj) then
            local lvl = getNPCLevel(obj)
            if lvl <= maxLevel then
                local npcRoot = obj:FindFirstChild("HumanoidRootPart")
                if npcRoot then
                    local dist = (npcRoot.Position - root.Position).Magnitude
                    local score = dist - lvl * 0.5
                    if score < bestScore then bestScore = score best = obj end
                end
            end
        end
    end
    return best
end

local function tryTakeQuest()
    for _, obj in ipairs(game:GetDescendants()) do
        if obj:IsA("RemoteEvent") or obj:IsA("RemoteFunction") then
            local n = obj.Name:lower()
            if n:match("quest") or n:match("mission") or n:match("accept") then
                pcall(function()
                    if obj:IsA("RemoteEvent") then obj:FireServer() else obj:InvokeServer() end
                end)
                return true
            end
        end
    end
    return false
end

local OriginalSize = nil
local function enableHitbox()
    local char = player.Character
    if not char then return end
    local root = char:FindFirstChild("HumanoidRootPart")
    if not root then return end
    if not OriginalSize then OriginalSize = root.Size end
    root.Size = Vector3.new(20, 20, 20)
    root.Transparency = 0.7
    root.CanCollide = false
end

local function disableHitbox()
    local char = player.Character
    if not char then return end
    local root = char:FindFirstChild("HumanoidRootPart")
    if not root then return end
    if OriginalSize then root.Size = OriginalSize end
    root.Transparency = 1
    OriginalSize = nil
end

local function attackNPC(npc)
    local char = player.Character
    if not char then return end
    local hum = char:FindFirstChildOfClass("Humanoid")
    if not hum then return end

    local tool = char:FindFirstChildOfClass("Tool")
    if not tool then
        local bp = player:FindFirstChild("Backpack")
        if bp then
            local found = bp:FindFirstChildOfClass("Tool")
            if found then pcall(function() hum:EquipTool(found) end) end
        end
    end

    local root = char:FindFirstChild("HumanoidRootPart")
    local npcRoot = npc:FindFirstChild("HumanoidRootPart")
    if root and npcRoot then
        root.CFrame = CFrame.lookAt(root.Position, Vector3.new(npcRoot.Position.X, root.Position.Y, npcRoot.Position.Z))
    end

    Combat.ComboIndex = Combat.ComboIndex + 1
    if Combat.ComboIndex > 4 then Combat.ComboIndex = 1 end

    click()

    local t = char:FindFirstChildOfClass("Tool")
    if t then pcall(function() t:Activate() end) end

    for _, key in ipairs({"Z", "X", "C", "V", "F"}) do
        local shouldUse = (key == "Z" and Combat.ComboIndex % 2 == 0)
            or (key == "X" and Combat.ComboIndex % 3 == 0)
            or (key == "C" and Combat.ComboIndex == 4)
            or (key == "V" and Combat.ComboIndex == 1)
            or (key == "F" and Combat.ComboIndex == 2)
        if shouldUse then
            local now = tick()
            if not Combat.SkillCooldowns[key] or now >= Combat.SkillCooldowns[key] then
                Combat.SkillCooldowns[key] = now + 8
                pressKey(key)
            end
        end
    end

    if Delta.HasFireClick then
        for _, d in ipairs(npc:GetDescendants()) do
            if d:IsA("ClickDetector") then pcall(function() fireclickdetector(d) end) end
        end
    end

    for _, r in ipairs(npc:GetDescendants()) do
        if r:IsA("RemoteEvent") and (r.Name:lower():match("hit") or r.Name:lower():match("damage") or r.Name:lower():match("attack")) then
            pcall(function() r:FireServer(npc) end)
        end
    end

    if AntiBan.Enabled and AntiBan.StealthMode then humanDelay(0.5, 1.2) end
end

local function startLoop()
    if AutoFarm.LoopThread then return end
    AutoFarm.LoopThread = task.spawn(function()
        while AutoFarm.Enabled do
            if AntiBan.SuspiciousCount >= 3 or AntiBan.AdminDetected then
                logSecurity("High risk. Shutting down Auto Farm.")
                stopLoop()
                break
            end

            local char = player.Character
            if char then
                local root = char:FindFirstChild("HumanoidRootPart")
                local hum = char:FindFirstChildOfClass("Humanoid")
                if not root or not hum or hum.Health <= 0 then
                    task.wait(1)
                else
                    enableHitbox()
                    tryTakeQuest()
                    local npc = findBestNPC()
                    if npc then
                        AutoFarm.CurrentNPC = npc
                        local npcRoot = npc:FindFirstChild("HumanoidRootPart")
                        if npcRoot then
                            local dist = (npcRoot.Position - root.Position).Magnitude
                            if dist > 15 then
                                if not Flight.ActiveTween then
                                    flyTo(npcRoot.Position)
                                elseif Flight.LastTarget and (Flight.LastTarget - npcRoot.Position).Magnitude > 5 then
                                    flyTo(npcRoot.Position)
                                end
                                task.wait(0.1)
                            else
                                stopFlight()
                                attackNPC(npc)
                                task.wait(0.4)
                            end
                        end
                    else
                        stopFlight()
                    end
                end
            end
            task.wait(0.05)
        end
        stopFlight()
        disableHitbox()
        AutoFarm.CurrentNPC = nil
        AutoFarm.LoopThread = nil
    end)
end

local function stopLoop()
    AutoFarm.Enabled = false
    stopFlight()
    disableHitbox()
    AutoFarm.LoopThread = nil
end

local FruitSystem = { AutoBring = false, AutoStore = false, BringThread = nil, StoreConnection = nil }

local FruitNames = {
    "Rocket", "Spin", "Chop", "Spring", "Bomb", "Smoke", "Spike", "Flame",
    "Falcon", "Ice", "Sand", "Dark", "Diamond", "Light", "Rubber", "Barrier",
    "Ghost", "Magma", "Quake", "Buddha", "Love", "Spider", "Sound", "Phoenix",
    "Portal", "Rumble", "Pain", "Blizzard", "Gravity", "Mammoth", "T-Rex",
    "Dough", "Shadow", "Venom", "Control", "Spirit", "Dragon", "Leopard", "Kitsune",
}

local function isFruit(obj)
    if not obj:IsA("Tool") and not obj:IsA("Model") then return false end
    local n = obj.Name:lower()
    for _, fruit in ipairs(FruitNames) do
        if n:find(fruit:lower()) then return true end
    end
    return false
end

local function getAllFruits()
    local fruits = {}
    for _, obj in ipairs(Workspace:GetDescendants()) do
        if isFruit(obj) then table.insert(fruits, obj) end
    end
    return fruits
end

local function startAutoBring()
    if FruitSystem.BringThread then return end
    FruitSystem.BringThread = task.spawn(function()
        while FruitSystem.AutoBring do
            local char = player.Character
            if char then
                local root = char:FindFirstChild("HumanoidRootPart")
                if root then
                    for _, fruit in ipairs(getAllFruits()) do
                        local fruitP
