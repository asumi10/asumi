-- ====================================================================
-- ASUMI HUB - MM2, Arsenal & Universal Multi-Game Suite
-- ====================================================================

local Players = game:GetService("Players")
local RunService = game:GetService("RunService")
local UserInputService = game:GetService("UserInputService")
local Workspace = game:GetService("Workspace")

local LocalPlayer = Players.LocalPlayer
local Camera = Workspace.CurrentCamera

-- GUI Kutuphanesini Yukle
local library = loadstring(game:HttpGet("https://github.com/asumi10/asumi/blob/main/main.lua?raw=true"))()
local window = library:init("    ASUMI HUB", true, Enum.KeyCode.RightShift, true)

-- ==========================================
-- PERFORMANCE CACHE SYSTEM (OPTIMIZATION)
-- ==========================================
local visibilityCache = {}
local roleColorCache = {}

-- Oyuncu oyundan ciktiginda hafizayi temizle
Players.PlayerRemoving:Connect(function(player)
    visibilityCache[player] = nil
    roleColorCache[player] = nil
end)

-- ==========================================
-- SAYFA KAYDIRMA (SCROLL) DUZELTICI
-- ==========================================
local function fixScrolling()
    task.wait(1)
    local coreGui = game:GetService("CoreGui")
    local playerGui = LocalPlayer:FindFirstChild("PlayerGui")
    
    local function applyScrollFix(parent)
        if not parent then return end
        for _, desc in ipairs(parent:GetDescendants()) do
            if desc:IsA("ScrollingFrame") then
                desc.Active = true
                desc.ScrollingEnabled = true
                desc.AutomaticCanvasSize = Enum.AutomaticSize.Y
                desc.CanvasSize = UDim2.new(0, 0, 0, 0)
            end
        end
    end
    
    applyScrollFix(coreGui)
    applyScrollFix(playerGui)
end
task.spawn(fixScrolling)

-- ==========================================
-- OZEL SLIDER YARDIMCI FONKSIYONU
-- ==========================================
local function createSlider(sec, name, minVal, maxVal, defaultVal, callback)
    local marker = sec:Switch("__slider_marker__", false, function() end)
    marker.Visible = false
    local parentFrame = marker.Parent

    local sliderFrame = Instance.new("Frame")
    sliderFrame.Name = "CustomSlider_" .. name
    sliderFrame.Size = UDim2.new(0, 418, 0, 58)
    sliderFrame.BackgroundColor3 = Color3.fromRGB(30, 30, 30)
    sliderFrame.BorderSizePixel = 0
    sliderFrame.Parent = parentFrame

    local uicorner = Instance.new("UICorner")
    uicorner.CornerRadius = UDim.new(0, 6)
    uicorner.Parent = sliderFrame

    local titleLabel = Instance.new("TextLabel")
    titleLabel.Size = UDim2.new(1, -20, 0, 22)
    titleLabel.Position = UDim2.new(0, 10, 0, 6)
    titleLabel.BackgroundTransparency = 1
    titleLabel.Font = Enum.Font.GothamSemibold
    titleLabel.Text = name .. ": " .. tostring(defaultVal)
    titleLabel.TextColor3 = Color3.fromRGB(240, 240, 240)
    titleLabel.TextSize = 13
    titleLabel.TextXAlignment = Enum.TextXAlignment.Left
    titleLabel.Parent = sliderFrame

    local barBackground = Instance.new("Frame")
    barBackground.Size = UDim2.new(1, -20, 0, 14)
    barBackground.Position = UDim2.new(0, 10, 0, 34)
    barBackground.BackgroundColor3 = Color3.fromRGB(45, 45, 45)
    barBackground.BorderSizePixel = 0
    barBackground.Parent = sliderFrame

    local barCorner = Instance.new("UICorner")
    barCorner.CornerRadius = UDim.new(0, 4)
    barCorner.Parent = barBackground

    local fillBar = Instance.new("Frame")
    local defaultRatio = math.clamp((defaultVal - minVal) / (maxVal - minVal), 0, 1)
    fillBar.Size = UDim2.new(defaultRatio, 0, 1, 0)
    fillBar.BackgroundColor3 = Color3.fromRGB(180, 50, 230)
    fillBar.BorderSizePixel = 0
    fillBar.Parent = barBackground

    local fillCorner = Instance.new("UICorner")
    fillCorner.CornerRadius = UDim.new(0, 4)
    fillCorner.Parent = fillBar

    local dragging = false
    local function update(input)
        local posX = math.clamp(input.Position.X - barBackground.AbsolutePosition.X, 0, barBackground.AbsoluteSize.X)
        local ratio = posX / barBackground.AbsoluteSize.X
        local value = math.floor(minVal + (maxVal - minVal) * ratio)
        fillBar.Size = UDim2.new(ratio, 0, 1, 0)
        titleLabel.Text = name .. ": " .. tostring(value)
        callback(value)
    end

    barBackground.InputBegan:Connect(function(input)
        if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
            dragging = true
            update(input)
        end
    end)

    UserInputService.InputEnded:Connect(function(input)
        if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
            dragging = false
        end
    end)

    UserInputService.InputChanged:Connect(function(input)
        if dragging and (input.UserInputType == Enum.UserInputType.MouseMovement or input.UserInputType == Enum.UserInputType.Touch) then
            update(input)
        end
    end)
end

-- ==========================================
-- BOLUMLER VE ARAYUZ
-- ==========================================
window:Divider("Oyunlar ve Menu")
local mm2Sec = window:Section("Murder Mystery 2")
local arsenalSec = window:Section("Arsenal")
local universalSec = window:Section("Universal")
local playerSec = window:Section("Player")
mm2Sec:Select()

-- ==========================================
-- DURUM DEGISKENLERI
-- ==========================================
-- MM2 Degiskenleri
local espEnabled = false
local aimlockEnabled = false
local knifeAuraEnabled = false
local aimlockTargetPart = "Head"
local aimlockKey = Enum.KeyCode.E
local aimlockKeyType = "KeyCode"
local isAimlockKeyPressed = false
local listeningForKey = false

-- Arsenal Degiskenleri
local arsenalEspEnabled = false
local arsenalTeamCheck = true
local arsenalAimbotEnabled = false
local arsenalAimPart = "Head"
local arsenalAimKey = Enum.KeyCode.E
local arsenalAimKeyType = "KeyCode"
local isArsenalAimKeyPressed = false
local listeningForArsenalKey = false

-- Universal Degiskenleri
local universalEspEnabled = false
local universalAimbotEnabled = false
local universalAimPart = "Head"
local universalAimKey = Enum.KeyCode.E
local universalAimKeyType = "KeyCode"
local isUniversalAimKeyPressed = false
local listeningForUniversalKey = false

-- ==========================================
-- YARDIMCI METODLAR (TAKIM & GORUNURLUK KONTROLU)
-- ==========================================
local function isEnemy(player)
    if not player.Team or not LocalPlayer.Team then return true end
    return player.Team ~= LocalPlayer.Team
end

-- Duvar Arkasi Kontrolu
local function isCharacterVisible(character)
    if not LocalPlayer.Character or not character then return false end
    local targetPart = character:FindFirstChild("Head") or character:FindFirstChild("HumanoidRootPart")
    if not targetPart then return false end

    local origin = Camera.CFrame.Position
    local destination = targetPart.Position
    local direction = destination - origin

    local raycastParams = RaycastParams.new()
    raycastParams.FilterDescendantsInstances = {LocalPlayer.Character, character}
    raycastParams.FilterType = Enum.RaycastFilterType.Exclude

    local raycastResult = Workspace:Raycast(origin, direction, raycastParams)
    return raycastResult == nil
end

-- MM2 Rol Rengi Bulucu
local function getPlayerRoleColor(player)
    if not player or not player.Character then return Color3.fromRGB(40, 255, 80) end
    
    local character = player.Character
    local backpack = player:FindFirstChild("Backpack")
    
    if character:FindFirstChild("Knife") or (backpack and backpack:FindFirstChild("Knife")) then
        return Color3.fromRGB(255, 40, 40)
    elseif character:FindFirstChild("Gun") or character:FindFirstChild("Revolver") or (backpack and (backpack:FindFirstChild("Gun") or backpack:FindFirstChild("Revolver"))) then
        return Color3.fromRGB(40, 120, 255)
    end
    
    return Color3.fromRGB(40, 255, 80)
end

-- ==========================================
-- BACKEND CALCULATION LOOP (THROTTLING)
-- ==========================================
task.spawn(function()
    while true do
        task.wait(0.1)
        for _, player in ipairs(Players:GetPlayers()) do
            if player ~= LocalPlayer and player.Character then
                local char = player.Character
                
                -- Arsenal Gorunurluk Verisi
                if arsenalEspEnabled or arsenalAimbotEnabled then
                    visibilityCache[player] = isCharacterVisible(char)
                end
                
                -- MM2 Rol Verisi
                if espEnabled then
                    roleColorCache[player] = getPlayerRoleColor(player)
                end
            end
        end
    end
end)

-- ==========================================
-- 1. WALLHACK (ESP) RENDERING
-- ==========================================
RunService.RenderStepped:Connect(function()
    for _, player in ipairs(Players:GetPlayers()) do
        if player ~= LocalPlayer and player.Character then
            local char = player.Character
            
            -- MM2 ESP Isleme
            local mm2Highlight = char:FindFirstChild("AsumiESP")
            if espEnabled then
                local roleColor = roleColorCache[player] or Color3.fromRGB(40, 255, 80)
                if not mm2Highlight then
                    mm2Highlight = Instance.new("Highlight")
                    mm2Highlight.Name = "AsumiESP"
                    mm2Highlight.DepthMode = Enum.HighlightDepthMode.AlwaysOnTop
                    mm2Highlight.FillTransparency = 0.5
                    mm2Highlight.OutlineTransparency = 0
                    mm2Highlight.Parent = char
                end
                mm2Highlight.FillColor = roleColor
                mm2Highlight.OutlineColor = roleColor
            else
                if mm2Highlight then mm2Highlight:Destroy() end
            end

            -- Arsenal ESP Isleme
            local arsenalHighlight = char:FindFirstChild("ArsenalESP")
            if arsenalEspEnabled then
                local show = true
                if arsenalTeamCheck and not isEnemy(player) then
                    show = false
                end

                if show then
                    if not arsenalHighlight then
                        arsenalHighlight = Instance.new("Highlight")
                        arsenalHighlight.Name = "ArsenalESP"
                        arsenalHighlight.DepthMode = Enum.HighlightDepthMode.AlwaysOnTop
                        arsenalHighlight.FillTransparency = 0.5
                        arsenalHighlight.OutlineTransparency = 0
                        arsenalHighlight.Parent = char
                    end
                    
                    local isVisible = visibilityCache[player]
                    local espColor = isVisible and Color3.fromRGB(40, 255, 80) or Color3.fromRGB(255, 40, 40)

                    arsenalHighlight.FillColor = espColor
                    arsenalHighlight.OutlineColor = espColor
                else
                    if arsenalHighlight then arsenalHighlight:Destroy() end
                end
            else
                if arsenalHighlight then arsenalHighlight:Destroy() end
            end

            -- Universal ESP Isleme (Takim Bagimsiz - Herkesi Cizer)
            local universalHighlight = char:FindFirstChild("UniversalESP")
            if universalEspEnabled then
                if not universalHighlight then
                    universalHighlight = Instance.new("Highlight")
                    universalHighlight.Name = "UniversalESP"
                    universalHighlight.DepthMode = Enum.HighlightDepthMode.AlwaysOnTop
                    universalHighlight.FillTransparency = 0.5
                    universalHighlight.OutlineTransparency = 0
                    universalHighlight.FillColor = Color3.fromRGB(180, 50, 230)
                    universalHighlight.OutlineColor = Color3.fromRGB(255, 255, 255)
                    universalHighlight.Parent = char
                end
            else
                if universalHighlight then universalHighlight:Destroy() end
            end
        end
    end
end)

-- ==========================================
-- 2. TUS DINLEYICI VE ALICI SISTEMI
-- ==========================================
UserInputService.InputBegan:Connect(function(input, gameProcessed)
    -- MM2 Tus Secimi
    if listeningForKey then
        if input.UserInputType == Enum.UserInputType.Keyboard then
            aimlockKey = input.KeyCode
            aimlockKeyType = "KeyCode"
            listeningForKey = false
            window:TempNotify("Tus Atandi", "Yeni MM2 Aimlock Tusu: " .. input.KeyCode.Name, "rbxassetid://12608259004")
            return
        elseif input.UserInputType == Enum.UserInputType.MouseButton2 then
            aimlockKey = Enum.UserInputType.MouseButton2
            aimlockKeyType = "UserInputType"
            listeningForKey = false
            window:TempNotify("Tus Atandi", "Yeni MM2 Aimlock Tusu: Sag Tik", "rbxassetid://12608259004")
            return
        end
    end

    -- Arsenal Tus Secimi
    if listeningForArsenalKey then
        if input.UserInputType == Enum.UserInputType.Keyboard then
            arsenalAimKey = input.KeyCode
            arsenalAimKeyType = "KeyCode"
            listeningForArsenalKey = false
            window:TempNotify("Tus Atandi", "Yeni Arsenal Aimbot Tusu: " .. input.KeyCode.Name, "rbxassetid://12608259004")
            return
        elseif input.UserInputType == Enum.UserInputType.MouseButton2 then
            arsenalAimKey = Enum.UserInputType.MouseButton2
            arsenalAimKeyType = "UserInputType"
            listeningForArsenalKey = false
            window:TempNotify("Tus Atandi", "Yeni Arsenal Aimbot Tusu: Sag Tik", "rbxassetid://12608259004")
            return
        end
    end

    -- Universal Tus Secimi
    if listeningForUniversalKey then
        if input.UserInputType == Enum.UserInputType.Keyboard then
            universalAimKey = input.KeyCode
            universalAimKeyType = "KeyCode"
            listeningForUniversalKey = false
            window:TempNotify("Tus Atandi", "Yeni Universal Aimbot Tusu: " .. input.KeyCode.Name, "rbxassetid://12608259004")
            return
        elseif input.UserInputType == Enum.UserInputType.MouseButton2 then
            universalAimKey = Enum.UserInputType.MouseButton2
            universalAimKeyType = "UserInputType"
            listeningForUniversalKey = false
            window:TempNotify("Tus Atandi", "Yeni Universal Aimbot Tusu: Sag Tik", "rbxassetid://12608259004")
            return
        end
    end

    if gameProcessed then return end

    -- MM2 Tus Kontrolu
    if aimlockKeyType == "KeyCode" and input.KeyCode == aimlockKey then
        isAimlockKeyPressed = true
    elseif aimlockKeyType == "UserInputType" and input.UserInputType == aimlockKey then
        isAimlockKeyPressed = true
    end

    -- Arsenal Tus Kontrolu
    if arsenalAimKeyType == "KeyCode" and input.KeyCode == arsenalAimKey then
        isArsenalAimKeyPressed = true
    elseif arsenalAimKeyType == "UserInputType" and input.UserInputType == arsenalAimKey then
        isArsenalAimKeyPressed = true
    end

    -- Universal Tus Kontrolu
    if universalAimKeyType == "KeyCode" and input.KeyCode == universalAimKey then
        isUniversalAimKeyPressed = true
    elseif universalAimKeyType == "UserInputType" and input.UserInputType == universalAimKey then
        isUniversalAimKeyPressed = true
    end
end)

UserInputService.InputEnded:Connect(function(input)
    -- MM2
    if aimlockKeyType == "KeyCode" and input.KeyCode == aimlockKey then
        isAimlockKeyPressed = false
    elseif aimlockKeyType == "UserInputType" and input.UserInputType == aimlockKey then
        isAimlockKeyPressed = false
    end

    -- Arsenal
    if arsenalAimKeyType == "KeyCode" and input.KeyCode == arsenalAimKey then
        isArsenalAimKeyPressed = false
    elseif arsenalAimKeyType == "UserInputType" and input.UserInputType == arsenalAimKey then
        isArsenalAimKeyPressed = false
    end

    -- Universal
    if universalAimKeyType == "KeyCode" and input.KeyCode == universalAimKey then
        isUniversalAimKeyPressed = false
    elseif universalAimKeyType == "UserInputType" and input.UserInputType == universalAimKey then
        isUniversalAimKeyPressed = false
    end
end)

-- ==========================================
-- 3. AIMBOT / AIMLOCK SIRA VE HEDEFLEME MOTORU
-- ==========================================
-- MM2 Kilitlenme Dongusu
local function getClosestPlayerToMouse()
    local mousePos = UserInputService:GetMouseLocation()
    local closestPlayer = nil
    local shortestDist = math.huge

    for _, player in ipairs(Players:GetPlayers()) do
        if player ~= LocalPlayer and player.Character and player.Character:FindFirstChild("Humanoid") and player.Character.Humanoid.Health > 0 then
            local part = player.Character:FindFirstChild(aimlockTargetPart)
            if part then
                local screenPos, onScreen = Camera:WorldToViewportPoint(part.Position)
                if onScreen then
                    local dist = (Vector2.new(screenPos.X, screenPos.Y) - mousePos).Magnitude
                    if dist < shortestDist then
                        shortestDist = dist
                        closestPlayer = player
                    end
                end
            end
        end
    end
    return closestPlayer
end

RunService.RenderStepped:Connect(function()
    if aimlockEnabled and isAimlockKeyPressed then
        local target = getClosestPlayerToMouse()
        if target and target.Character and target.Character:FindFirstChild(aimlockTargetPart) then
            Camera.CFrame = CFrame.new(Camera.CFrame.Position, target.Character[aimlockTargetPart].Position)
        end
    end
end)

-- ARSENAL AIMBOT ALGORITMASI (Dondurulmus durum)
local function getClosestArsenalEnemy()
    local mousePos = UserInputService:GetMouseLocation()
    
    local visibleEnemies = {}
    local obstructedEnemies = {}

    for _, player in ipairs(Players:GetPlayers()) do
        if player ~= LocalPlayer and player.Character and player.Character:FindFirstChild("Humanoid") and player.Character.Humanoid.Health > 0 then
            if not arsenalTeamCheck or isEnemy(player) then
                local part = player.Character:FindFirstChild(arsenalAimPart)
                if part then
                    local screenPos, onScreen = Camera:WorldToViewportPoint(part.Position)
                    if onScreen then
                        local dist = (Vector2.new(screenPos.X, screenPos.Y) - mousePos).Magnitude
                        local data = {Player = player, TargetPart = part, Distance = dist}

                        local isVisible = visibilityCache[player]
                        if isVisible then
                            table.insert(visibleEnemies, data)
                        else
                            table.insert(obstructedEnemies, data)
                        end
                    end
                end
            end
        end
    end

    local function sortByDistance(a, b)
        return a.Distance < b.Distance
    end
    table.sort(visibleEnemies, sortByDistance)
    table.sort(obstructedEnemies, sortByDistance)

    if #visibleEnemies > 0 then
        return visibleEnemies[1].Player, visibleEnemies[1].TargetPart
    end

    if #obstructedEnemies > 0 then
        return obstructedEnemies[1].Player, obstructedEnemies[1].TargetPart
    end

    return nil, nil
end

RunService.RenderStepped:Connect(function()
    if arsenalAimbotEnabled and isArsenalAimKeyPressed then
        local target, part = getClosestArsenalEnemy()
        if target and part then
            Camera.CFrame = CFrame.new(Camera.CFrame.Position, part.Position)
        end
    end
end)

-- UNIVERSAL AIMBOT ALGORITMASI (Takim Bagimsiz)
local function getClosestUniversalPlayer()
    local mousePos = UserInputService:GetMouseLocation()
    local closestPlayer = nil
    local shortestDist = math.huge

    for _, player in ipairs(Players:GetPlayers()) do
        if player ~= LocalPlayer and player.Character and player.Character:FindFirstChild("Humanoid") and player.Character.Humanoid.Health > 0 then
            local part = player.Character:FindFirstChild(universalAimPart)
            if part then
                local screenPos, onScreen = Camera:WorldToViewportPoint(part.Position)
                if onScreen then
                    local dist = (Vector2.new(screenPos.X, screenPos.Y) - mousePos).Magnitude
                    if dist < shortestDist then
                        shortestDist = dist
                        closestPlayer = player
                    end
                end
            end
        end
    end
    return closestPlayer
end

RunService.RenderStepped:Connect(function()
    if universalAimbotEnabled and isUniversalAimKeyPressed then
        local target = getClosestUniversalPlayer()
        if target and target.Character and target.Character:FindFirstChild(universalAimPart) then
            Camera.CFrame = CFrame.new(Camera.CFrame.Position, target.Character[universalAimPart].Position)
        end
    end
end)

-- ==========================================
-- 4. AGRESYF MM2 KATIL BICAK AURA
-- ==========================================
local lastAuraUpdate = 0
RunService.Heartbeat:Connect(function()
    local now = os.clock()
    if now - lastAuraUpdate < 0.05 then return end
    lastAuraUpdate = now

    if knifeAuraEnabled and LocalPlayer.Character and LocalPlayer.Character:FindFirstChild("HumanoidRootPart") then
        local char = LocalPlayer.Character
        local hrp = char.HumanoidRootPart
        local knife = char:FindFirstChild("Knife") or (LocalPlayer:FindFirstChild("Backpack") and LocalPlayer.Backpack:FindFirstChild("Knife"))
        
        if knife then
            if knife.Parent ~= char then knife.Parent = char end
            local handle = knife:FindFirstChild("Handle")
            if handle then
                for _, target in ipairs(Players:GetPlayers()) do
                    if target ~= LocalPlayer and target.Character and target.Character:FindFirstChild("HumanoidRootPart") and target.Character:FindFirstChild("Humanoid") and target.Character.Humanoid.Health > 0 then
                        local targetHRP = target.Character.HumanoidRootPart
                        local dist = (targetHRP.Position - hrp.Position).Magnitude
                        if dist <= 18 then
                            knife:Activate()
                            if firetouchinterest then
                                firetouchinterest(targetHRP, handle, 0)
                                firetouchinterest(targetHRP, handle, 1)
                            end
                        end
                    end
                end
            end
        end
    end
end)

-- ==========================================
-- MURDER MYSTERY 2 SEKMESI ARAYUZU
-- ==========================================
mm2Sec:Divider("Katil Mekanikleri")

mm2Sec:Switch("Katil Bicak Aura (Kill Aura)", false, function(state)
    knifeAuraEnabled = state
end)

mm2Sec:Divider("Gorsel ve Hedefleme (ESP ve Aimlock)")

mm2Sec:Switch("Wallhack (Rol ESP)", false, function(state)
    espEnabled = state
    if not state then
        for _, player in ipairs(Players:GetPlayers()) do
            if player.Character and player.Character:FindFirstChild("AsumiESP") then
                player.Character.AsumiESP:Destroy()
            end
        end
    end
end)

mm2Sec:Switch("Aimlock (Kilitlenme)", false, function(state)
    aimlockEnabled = state
end)

mm2Sec:Label("Aimlock Kilit Bolgesi Sec:")

mm2Sec:Button("Hedef: Kafa (Head)", function()
    aimlockTargetPart = "Head"
    window:TempNotify("Hedef Secildi", "Aimlock artik Kafaya kilitlenecek.", "rbxassetid://12608259004")
end)

mm2Sec:Button("Hedef: Govde (Torso)", function()
    aimlockTargetPart = "HumanoidRootPart"
    window:TempNotify("Hedef Secildi", "Aimlock artik Govdeye kilitlenecek.", "rbxassetid://12608259004")
end)

mm2Sec:Divider("Aimbot Tus Ayari")

mm2Sec:Button("Ozel Tus Ata (Tiklayip Tusa Basin)", function()
    listeningForKey = true
    window:TempNotify("Tus Bekleniyor", "Klavyeden bir tusa veya Sag Tik'a basin.", "rbxassetid://12608259004")
end)

mm2Sec:Button("Varsayilan Tus: E Tusu", function()
    aimlockKey = Enum.KeyCode.E
    aimlockKeyType = "KeyCode"
end)

mm2Sec:Button("Varsayilan Tus: Sag Tik (Mouse 2)", function()
    aimlockKey = Enum.UserInputType.MouseButton2
    aimlockKeyType = "UserInputType"
end)

-- ==========================================
-- ARSENAL SEKMESI ARAYUZU (DONDURULMUS)
-- ==========================================
arsenalSec:Divider("Arsenal Gorsel Ayarlar")

arsenalSec:Switch("Wallhack (Düsman ESP)", false, function(state)
    arsenalEspEnabled = state
    if not state then
        for _, player in ipairs(Players:GetPlayers()) do
            if player.Character and player.Character:FindFirstChild("ArsenalESP") then
                player.Character.ArsenalESP:Destroy()
            end
        end
    end
end)

arsenalSec:Switch("Takim Kontrolu (Team Check)", true, function(state)
    arsenalTeamCheck = state
end)

arsenalSec:Divider("Arsenal Kilitlenme (Aimbot)")

arsenalSec:Switch("Aimbot (Kilitlenme)", false, function(state)
    arsenalAimbotEnabled = state
end)

arsenalSec:Label("Aimbot Kilit Bolgesi Sec:")

arsenalSec:Button("Aimbot Hedef: Kafa (Head)", function()
    arsenalAimPart = "Head"
    window:TempNotify("Hedef Secildi", "Arsenal Aimbot artik Kafaya kilitlenecek.", "rbxassetid://12608259004")
end)

arsenalSec:Button("Aimbot Hedef: Govde (Torso)", function()
    arsenalAimPart = "HumanoidRootPart"
    window:TempNotify("Hedef Secildi", "Arsenal Aimbot artik Govdeye kilitlenecek.", "rbxassetid://12608259004")
end)

arsenalSec:Divider("Aimbot Tus Ayarlari")

arsenalSec:Button("Ozel Tus Ata (Aimbot Icin)", function()
    listeningForArsenalKey = true
    window:TempNotify("Tus Bekleniyor", "Arsenal Aimbot icin klavyeden bir tusa veya Sag Tik'a basin.", "rbxassetid://12608259004")
end)

arsenalSec:Button("Varsayilan: E Tusu", function()
    arsenalAimKey = Enum.KeyCode.E
    arsenalAimKeyType = "KeyCode"
end)

arsenalSec:Button("Varsayilan: Sag Tik (Mouse 2)", function()
    arsenalAimKey = Enum.UserInputType.MouseButton2
    arsenalAimKeyType = "UserInputType"
end)

-- ==========================================
-- UNIVERSAL SEKMESI ARAYUZU (YENI)
-- ==========================================
universalSec:Divider("Genel Gorsel Ayarlar")

universalSec:Switch("Herkesi Cizen ESP (Universal)", false, function(state)
    universalEspEnabled = state
    if not state then
        for _, player in ipairs(Players:GetPlayers()) do
            if player.Character and player.Character:FindFirstChild("UniversalESP") then
                player.Character.UniversalESP:Destroy()
            end
        end
    end
end)

universalSec:Divider("Genel Kilitlenme (Aimbot)")

universalSec:Switch("Aimbot (Kilitlenme)", false, function(state)
    universalAimbotEnabled = state
end)

universalSec:Label("Aimbot Kilit Bolgesi Sec:")

universalSec:Button("Aimbot Hedef: Kafa (Head)", function()
    universalAimPart = "Head"
    window:TempNotify("Hedef Secildi", "Aimbot artik Kafaya kilitlenecek.", "rbxassetid://12608259004")
end)

universalSec:Button("Aimbot Hedef: Govde (Torso)", function()
    universalAimPart = "HumanoidRootPart"
    window:TempNotify("Hedef Secildi", "Aimbot artik Govdeye kilitlenecek.", "rbxassetid://12608259004")
end)

universalSec:Divider("Aimbot Tus Ayari")

universalSec:Button("Ozel Tus Ata (Aimbot Icin)", function()
    listeningForUniversalKey = true
    window:TempNotify("Tus Bekleniyor", "Aimbot icin klavyeden bir tusa veya Sag Tik'a basin.", "rbxassetid://12608259004")
end)

universalSec:Button("Varsayilan: E Tusu", function()
    universalAimKey = Enum.KeyCode.E
    universalAimKeyType = "KeyCode"
end)

universalSec:Button("Varsayilan: Sag Tik (Mouse 2)", function()
    universalAimKey = Enum.UserInputType.MouseButton2
    universalAimKeyType = "UserInputType"
end)

-- ==========================================
-- PLAYER BOLUMU (FLY VE FLY SPEED)
-- ==========================================
playerSec:Divider("Oyuncu Hareket")

local flying = false
local flySpeed = 50
local flyBodyVel, flyBodyGyro
local flyConnection

local function stopFlying()
    flying = false
    if flyConnection then flyConnection:Disconnect() flyConnection = nil end
    if flyBodyVel then flyBodyVel:Destroy() flyBodyVel = nil end
    if flyBodyGyro then flyBodyGyro:Destroy() flyBodyGyro = nil end
    if LocalPlayer.Character and LocalPlayer.Character:FindFirstChild("Humanoid") then
        LocalPlayer.Character.Humanoid.PlatformStand = false
    end
end

local function startFlying()
    local char = LocalPlayer.Character
    if not char then return end
    local hrp = char:FindFirstChild("HumanoidRootPart")
    local hum = char:FindFirstChild("Humanoid")
    if not hrp or not hum then return end

    flying = true
    hum.PlatformStand = true

    flyBodyVel = Instance.new("BodyVelocity")
    flyBodyVel.MaxForce = Vector3.new(100000, 100000, 100000)
    flyBodyVel.Velocity = Vector3.new(0, 0, 0)
    flyBodyVel.Parent = hrp

    flyBodyGyro = Instance.new("BodyGyro")
    flyBodyGyro.MaxTorque = Vector3.new(100000, 100000, 100000)
    flyBodyGyro.P = 12500
    flyBodyGyro.CFrame = hrp.CFrame
    flyBodyGyro.Parent = hrp

    flyConnection = RunService.RenderStepped:Connect(function()
        if not flying or not char or not hrp or not hum or hum.Health <= 0 then
            stopFlying()
            return
        end

        local moveDir = Vector3.new(0, 0, 0)
        local camCF = Camera.CFrame

        if UserInputService:IsKeyDown(Enum.KeyCode.W) then moveDir = moveDir + camCF.LookVector end
        if UserInputService:IsKeyDown(Enum.KeyCode.S) then moveDir = moveDir - camCF.LookVector end
        if UserInputService:IsKeyDown(Enum.KeyCode.A) then moveDir = moveDir - camCF.RightVector end
        if UserInputService:IsKeyDown(Enum.KeyCode.D) then moveDir = moveDir + camCF.RightVector end
        if UserInputService:IsKeyDown(Enum.KeyCode.Space) then moveDir = moveDir + Vector3.new(0, 1, 0) end
        if UserInputService:IsKeyDown(Enum.KeyCode.LeftControl) then moveDir = moveDir - Vector3.new(0, 1, 0) end

        if moveDir.Magnitude > 0 then
            flyBodyVel.Velocity = moveDir.Unit * flySpeed
        else
            flyBodyVel.Velocity = Vector3.new(0, 0, 0)
        end
        flyBodyGyro.CFrame = camCF
    end)
end

playerSec:Switch("Fly (Ucma)", false, function(state)
    if state then
        startFlying()
        window:TempNotify("Fly Aktif", "W, A, S, D, Space, LCtrl ile ucabilirsiniz.", "rbxassetid://12608259004")
    else
        stopFlying()
        window:TempNotify("Fly Kapali", "Ucus sonlandirildi.", "rbxassetid://12608259004")
    end
end)

createSlider(playerSec, "Fly Hizi", 10, 300, 50, function(val)
    flySpeed = val
end)

LocalPlayer.CharacterAdded:Connect(function()
    if flying then stopFlying() end
end)
