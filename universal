local character = player.Character or player.CharacterAdded:Wait()
local humanoid = character:FindFirstChildOfClass("Humanoid")

-- Default values
local defaultWalkSpeed = 16
local defaultJumpPower = 50

-- Current theme (default black)
local currentTheme = "black"

-- GUI Creation
local screenGui = Instance.new("ScreenGui")
screenGui.Name = "CheatGUI"
screenGui.Parent = game.CoreGui

-- Main Frame (Horizontal layout, wider for tabs on left)
local mainFrame = Instance.new("Frame")
mainFrame.Size = UDim2.new(0, 500, 0, 450)  -- Wider to accommodate left tabs
mainFrame.Position = UDim2.new(0.5, -250, 0.5, -225)
mainFrame.BackgroundColor3 = Color3.fromRGB(0, 0, 0)  -- Black
mainFrame.BackgroundTransparency = 0.1
mainFrame.BorderSizePixel = 2
mainFrame.BorderColor3 = Color3.fromRGB(255, 255, 255)  -- White border
mainFrame.Active = true
mainFrame.Draggable = true
mainFrame.Parent = screenGui

-- Rounded corners effect
local uiCorner = Instance.new("UICorner")
uiCorner.CornerRadius = UDim.new(0, 15)
uiCorner.Parent = mainFrame

-- Shadow effect for aesthetics
local shadow = Instance.new("Frame")
shadow.Size = UDim2.new(1, 10, 1, 10)
shadow.Position = UDim2.new(0, -5, 0, -5)
shadow.BackgroundColor3 = Color3.fromRGB(0, 0, 0)
shadow.BackgroundTransparency = 0.5
shadow.ZIndex = -1
shadow.Parent = mainFrame

-- Title Bar (Top)
local titleBar = Instance.new("Frame")
titleBar.Size = UDim2.new(1, 0, 0, 40)
titleBar.Position = UDim2.new(0, 0, 0, 0)
titleBar.BackgroundColor3 = Color3.fromRGB(30, 30, 30)  -- Dark gray for contrast
titleBar.BackgroundTransparency = 0.2
titleBar.Parent = mainFrame

-- Add rounded corners to titleBar
local titleBarCorner = Instance.new("UICorner")
titleBarCorner.CornerRadius = UDim.new(0, 10)
titleBarCorner.Parent = titleBar

local title = Instance.new("TextLabel")
title.Size = UDim2.new(1, 0, 1, 0)
title.BackgroundTransparency = 1
title.Text = "Kostixxxsu Script Hub v2"  -- Updated title
title.TextColor3 = Color3.fromRGB(255, 255, 255)  -- White
title.TextScaled = true
title.Font = Enum.Font.SourceSansBold  -- More beautiful bold font
title.Parent = titleBar

-- Close Button (X in title bar)
local closeButton = Instance.new("TextButton")
closeButton.Size = UDim2.new(0, 30, 0, 30)
closeButton.Position = UDim2.new(1, -35, 0, 5)
closeButton.BackgroundColor3 = Color3.fromRGB(200, 0, 0)
closeButton.Text = "X"
closeButton.TextColor3 = Color3.fromRGB(255, 255, 255)
closeButton.Font = Enum.Font.SourceSansBold
closeButton.TextScaled = true
closeButton.Parent = titleBar

local closeCorner = Instance.new("UICorner")
closeCorner.CornerRadius = UDim.new(0, 5)
closeCorner.Parent = closeButton

-- Tabs Frame (Left side, vertical) - Expanded for Troll tab
local tabsFrame = Instance.new("Frame")
tabsFrame.Size = UDim2.new(0, 120, 1, -40)  -- Left vertical tabs
tabsFrame.Position = UDim2.new(0, 0, 0, 40)
tabsFrame.BackgroundColor3 = Color3.fromRGB(50, 50, 50)  -- Gray
tabsFrame.BackgroundTransparency = 0.3
tabsFrame.Parent = mainFrame

-- Add rounded corners to tabsFrame
local tabsCorner = Instance.new("UICorner")
tabsCorner.CornerRadius = UDim.new(0, 10)
tabsCorner.Parent = tabsFrame

local mainTabButton = Instance.new("TextButton")
mainTabButton.Size = UDim2.new(1, -10, 0, 50)
mainTabButton.Position = UDim2.new(0, 5, 0, 10)
mainTabButton.BackgroundColor3 = Color3.fromRGB(80, 80, 80)  -- Active for main
mainTabButton.Text = "Main"
mainTabButton.TextColor3 = Color3.fromRGB(255, 255, 255)
mainTabButton.Font = Enum.Font.SourceSansBold  -- Beautiful font
mainTabButton.TextScaled = true
mainTabButton.Parent = tabsFrame

-- Add rounded corners to mainTabButton
local mainTabCorner = Instance.new("UICorner")
mainTabCorner.CornerRadius = UDim.new(0, 8)
mainTabCorner.Parent = mainTabButton

local settingsTabButton = Instance.new("TextButton")
settingsTabButton.Size = UDim2.new(1, -10, 0, 50)
settingsTabButton.Position = UDim2.new(0, 5, 0, 70)
settingsTabButton.BackgroundColor3 = Color3.fromRGB(50, 50, 50)  -- Inactive
settingsTabButton.Text = "Settings"
settingsTabButton.TextColor3 = Color3.fromRGB(255, 255, 255)
settingsTabButton.Font = Enum.Font.SourceSansBold  -- Beautiful font
settingsTabButton.TextScaled = true
settingsTabButton.Parent = tabsFrame

-- Add rounded corners to settingsTabButton
local settingsTabCorner = Instance.new("UICorner")
settingsTabCorner.CornerRadius = UDim.new(0, 8)
settingsTabCorner.Parent = settingsTabButton

local trollTabButton = Instance.new("TextButton")  -- New Troll tab button
trollTabButton.Size = UDim2.new(1, -10, 0, 50)
trollTabButton.Position = UDim2.new(0, 5, 0, 130)  -- Below Settings
trollTabButton.BackgroundColor3 = Color3.fromRGB(50, 50, 50)  -- Inactive
trollTabButton.Text = "Troll"
trollTabButton.TextColor3 = Color3.fromRGB(255, 255, 255)
trollTabButton.Font = Enum.Font.SourceSansBold  -- Beautiful font
trollTabButton.TextScaled = true
trollTabButton.Parent = tabsFrame

-- Add rounded corners to trollTabButton
local trollTabCorner = Instance.new("UICorner")
trollTabCorner.CornerRadius = UDim.new(0, 8)
trollTabCorner.Parent = trollTabButton

-- Content Frames (Right side)
local mainContent = Instance.new("Frame")
mainContent.Size = UDim2.new(1, -130, 1, -50)  -- Right of tabs
mainContent.Position = UDim2.new(0, 130, 0, 50)
mainContent.BackgroundTransparency = 1
mainContent.Visible = true
mainContent.Parent = mainFrame

local settingsContent = Instance.new("Frame")
settingsContent.Size = UDim2.new(1, -130, 1, -50)
settingsContent.Position = UDim2.new(0, 130, 0, 50)
settingsContent.BackgroundTransparency = 1
settingsContent.Visible = false
settingsContent.Parent = mainFrame

local trollContent = Instance.new("Frame")  -- New Troll content frame
trollContent.Size = UDim2.new(1, -130, 1, -50)
trollContent.Position = UDim2.new(0, 130, 0, 50)
trollContent.BackgroundTransparency = 1
trollContent.Visible = false
trollContent.Parent = mainFrame

-- Separator Line (Vertical between tabs and content)
local separator = Instance.new("Frame")
separator.Size = UDim2.new(0, 2, 1, -40)
separator.Position = UDim2.new(0, 120, 0, 40)
separator.BackgroundColor3 = Color3.fromRGB(255, 255, 255)
separator.Parent = mainFrame

-- Main Tab Elements (Horizontal layout in content) - Removed teleportButton
local speedButton = Instance.new("TextButton")
speedButton.Size = UDim2.new(0.45, -5, 0, 40)
speedButton.Position = UDim2.new(0.02, 0, 0, 10)
speedButton.BackgroundColor3 = Color3.fromRGB(100, 100, 100)
speedButton.Text = "Speed Boost: OFF"
speedButton.TextColor3 = Color3.fromRGB(255, 255, 255)
speedButton.Font = Enum.Font.SourceSans  -- Beautiful font
speedButton.TextScaled = true
speedButton.Parent = mainContent

-- Add rounded corners to speedButton
local speedCorner = Instance.new("UICorner")
speedCorner.CornerRadius = UDim.new(0, 8)
speedCorner.Parent = speedButton

local jumpButton = Instance.new("TextButton")
jumpButton.Size = UDim2.new(0.45, -5, 0, 40)
jumpButton.Position = UDim2.new(0.53, 0, 0, 10)
jumpButton.BackgroundColor3 = Color3.fromRGB(100, 100, 100)
jumpButton.Text = "High Jumps: OFF"
jumpButton.TextColor3 = Color3.fromRGB(255, 255, 255)
jumpButton.Font = Enum.Font.SourceSans
jumpButton.TextScaled = true
jumpButton.Parent = mainContent

-- Add rounded corners to jumpButton
local jumpCorner = Instance.new("UICorner")
jumpCorner.CornerRadius = UDim.new(0, 8)
jumpCorner.Parent = jumpButton

local infiniteButton = Instance.new("TextButton")
infiniteButton.Size = UDim2.new(0.45, -5, 0, 0, 40)
infiniteButton.Position = UDim2.new(0.02, 0, 0, 60)
infiniteButton.BackgroundColor3 = Color3.fromRGB(100, 100, 100)
infiniteButton.Text = "Infinite Jumps: OFF"
infiniteButton.TextColor3 = Color3.fromRGB(255, 255, 255)
infiniteButton.Font = Enum.Font.SourceSans
infiniteButton.TextScaled = true
infiniteButton.Parent = mainContent

-- Add rounded corners to infiniteButton
local infiniteCorner = Instance.new("UICorner")
infiniteCorner.CornerRadius = UDim.new(0, 8)
infiniteCorner.Parent = infiniteButton

local wallhackButton = Instance.new("TextButton")
wallhackButton.Size = UDim2.new(0.45, -5, 0, 40)
wallhackButton.Position = UDim2.new(0.53, 0, 0, 60)
wallhackButton.BackgroundColor3 = Color3.fromRGB(100, 100, 100)
wallhackButton.Text = "See Through Walls: OFF"
wallhackButton.TextColor3 = Color3.fromRGB(255, 255, 255)
wallhackButton.Font = Enum.Font.SourceSans
wallhackButton.TextScaled = true
wallhackButton.Parent = mainContent

-- Add rounded corners to wallhackButton
local wallhackCorner = Instance.new("UICorner")
wallhackCorner.CornerRadius = UDim.new(0, 8)
wallhackCorner.Parent = wallhackButton

local flyButton = Instance.new("TextButton")
flyButton.Size = UDim2.new(0.45, -5, 0, 40)
flyButton.Position = UDim2.new(0.02, 0, 0, 110)
flyButton.BackgroundColor3 = Color3.fromRGB(100, 100, 100)
flyButton.Text = "Fly Up Platform: OFF"
flyButton.TextColor3 = Color3.fromRGB(255, 255, 255)
flyButton.Font = Enum.Font.SourceSans
flyButton.TextScaled = true
flyButton.Parent = mainContent

-- Add rounded corners to flyButton
local flyCorner = Instance.new("UICorner")
flyCorner.CornerRadius = UDim.new(0, 8)
flyCorner.Parent = flyButton

local noclipButton = Instance.new("TextButton")  -- New Noclip button
noclipButton.Size = UDim2.new(0.45, -5, 0, 40)
noclipButton.Position = UDim2.new(0.53, 0, 0, 110)
noclipButton.BackgroundColor3 = Color3.fromRGB(100, 100, 100)
noclipButton.Text = "Noclip: OFF"
noclipButton.TextColor3 = Color3.fromRGB(255, 255, 255)
noclipButton.Font = Enum.Font.SourceSans
noclipButton.TextScaled = true
noclipButton.Parent = mainContent

-- Add rounded corners to noclipButton
local noclipCorner = Instance.new("UICorner")
noclipCorner.CornerRadius = UDim.new(0, 8)
noclipCorner.Parent = noclipButton

-- Новая кнопка ESP Player (добавлена ниже noclip, в Main вкладке)
local espButton = Instance.new("TextButton")
espButton.Size = UDim2.new(0.45, -5, 0, 40)
espButton.Position = UDim2.new(0.02, 0, 0, 160)  -- Ниже flyButton
espButton.BackgroundColor3 = Color3.fromRGB(100, 100, 100)
espButton.Text = "ESP Player: OFF"
espButton.TextColor3 = Color3.fromRGB(255, 255, 255)
espButton.Font = Enum.Font.SourceSans
espButton.TextScaled = true
espButton.Parent = mainContent

-- Add rounded corners to espButton
local espCorner = Instance.new("UICorner")
espCorner.CornerRadius = UDim.new(0, 8)
espCorner.Parent = espButton

-- Settings Tab Elements (Horizontal layout)
local fpsButton = Instance.new("TextButton")
fpsButton.Size = UDim2.new(0.45, -5, 0, 40)
fpsButton.Position = UDim2.new(0.02, 0, 0, 10)
fpsButton.BackgroundColor3 = Color3.fromRGB(100, 100, 100)
fpsButton.Text = "Increase FPS: OFF"
fpsButton.TextColor3 = Color3.fromRGB(255, 255, 255)
fpsButton.Font = Enum.Font.SourceSans
fpsButton.TextScaled = true
fpsButton.Parent = settingsContent

-- Add rounded corners to fpsButton
local fpsCorner = Instance.new("UICorner")
fpsCorner.CornerRadius = UDim.new(0, 8)
fpsCorner.Parent = fpsButton

local whiteThemeButton = Instance.new("TextButton")
whiteThemeButton.Size = UDim2.new(0.4, -5, 0, 40)
whiteThemeButton.Position = UDim2.new(0.02, 0, 0, 60)
whiteThemeButton.BackgroundColor3 = Color3.fromRGB(100, 100, 100)
whiteThemeButton.Text = "White Theme"
whiteThemeButton.TextColor3 = Color3.fromRGB(255, 255, 255)
whiteThemeButton.Font = Enum.Font.SourceSans
whiteThemeButton.TextScaled = true
whiteThemeButton.Parent = settingsContent

-- Add rounded corners to whiteThemeButton
local whiteCorner = Instance.new("UICorner")
whiteCorner.CornerRadius = UDim.new(0, 8)
whiteCorner.Parent = whiteThemeButton

local blackThemeButton = Instance.new("TextButton")
blackThemeButton.Size = UDim2.new(0.4, -5, 0, 40)
blackThemeButton.Position = UDim2.new(0.53, 0, 0, 60)
blackThemeButton.BackgroundColor3 = Color3.fromRGB(80, 80, 80)  -- Active for black
blackThemeButton.Text = "Black Theme"
blackThemeButton.TextColor3 = Color3.fromRGB(255, 255, 255)
blackThemeButton.Font = Enum.Font.SourceSans
blackThemeButton.TextScaled = true
blackThemeButton.Parent = settingsContent

-- Add rounded corners to blackThemeButton
local blackCorner = Instance.new("UICorner")
blackCorner.CornerRadius = UDim.new(0, 8)
blackCorner.Parent = blackThemeButton

-- Troll Tab Elements (Moved teleportButton here)
local teleportButton = Instance.new("TextButton")  -- Moved from Main
teleportButton.Size = UDim2.new(0.45, -5, 0, 40)
teleportButton.Position = UDim2.new(0.02, 0, 0, 10)  -- Top-left in Troll content
teleportButton.BackgroundColor3 = Color3.fromRGB(100, 100, 100)
teleportButton.Text = "Teleport to Random Player"
teleportButton.TextColor3 = Color3.fromRGB(255, 255, 255)
teleportButton.Font = Enum.Font.SourceSans
teleportButton.TextScaled = true
teleportButton.Parent = trollContent

-- Add rounded corners to teleportButton
local teleportCorner = Instance.new("UICorner")
teleportCorner.CornerRadius = UDim.new(0, 8)
teleportCorner.Parent = teleportButton

-- Новая кнопка Aimbot (добавлена ниже teleport в Troll вкладке)
local aimbotButton = Instance.new("TextButton")
aimbotButton.Size = UDim2.new(0.45, -5, 0, 40)
aimbotButton.Position = UDim2.new(0.53, 0, 0, 10)  -- Рядом с teleport
aimbotButton.BackgroundColor3 = Color3.fromRGB(100, 100, 100)
aimbotButton.Text = "Aimbot: OFF"
aimbotButton.TextColor3 = Color3.fromRGB(255, 255, 255)
aimbotButton.Font = Enum.Font.SourceSans
aimbotButton.TextScaled = true
aimbotButton.Parent = trollContent

-- Add rounded corners to aimbotButton
local aimbotCorner = Instance.new("UICorner")
aimbotCorner.CornerRadius = UDim.new(0, 8)
aimbotCorner.Parent = aimbotButton

-- Variables for toggles (added teleport, improved wallhack storage)
local speedEnabled = false
local jumpEnabled = false
local infiniteEnabled = false
local wallhackEnabled = false
local flyEnabled = false
local noclipEnabled = false
local fpsEnabled = false
local jumpConnection = nil
local platform = nil
local flyConnection = nil
local originalTransparencies = {}  -- For wallhack restoration

-- Variables to store original rendering settings for FPS boost
local originalGlobalShadows = game.Lighting.GlobalShadows
local disabledEffects = {}  -- To store disabled post effects

-- Переменные для ESP (новые)
local espEnabled = false
local espDrawings = {}  -- Таблица для хранения Drawing objects
local espConnection = nil

-- Переменные для Aimbot (новые)
local aimbotEnabled = false
local aimbotConnection = nil

-- Function to update character and reapply active cheats
local function updateCharacter()
    character = player.Character or player.CharacterAdded:Wait()
    humanoid = character:FindFirstChildOfClass("Humanoid")
    if humanoid then
        if speedEnabled then 
            humanoid.WalkSpeed = 100 
        else
            humanoid.WalkSpeed = defaultWalkSpeed
        end
        if jumpEnabled then 
            humanoid.JumpPower = 100 
        else
            humanoid.JumpPower = defaultJumpPower
        end
        if infiniteEnabled and not jumpConnection then
            jumpConnection = game:GetService("UserInputService").JumpRequest:Connect(function()
                if humanoid and infiniteEnabled then
                    humanoid:ChangeState(Enum.HumanoidStateType.Jumping)
                end
            end)
        end
        if noclipEnabled then
            for _, part in ipairs(character:GetDescendants()) do
                if part:IsA("BasePart") then
                    part.CanCollide = false
                end
            end
        end
    end
end

player.CharacterAdded:Connect(updateCharacter)

-- Функция для обновления ESP для одного игрока
local function updateESP(targetPlayer)
    if not espEnabled or targetPlayer == player then return end
    local targetCharacter = targetPlayer.Character
    if not targetCharacter then return end
    local head = targetCharacter:FindFirstChild("Head")
    if not head then return end
    
    -- Создаём или обновляем текст
    if not espDrawings[targetPlayer] then
        espDrawings[targetPlayer] = Drawing.new("Text")
        espDrawings[targetPlayer].Visible = true
        espDrawings[targetPlayer].Color = Color3.new(1, 0, 0)  -- Красный цвет для врагов
        espDrawings[targetPlayer].Size = 16
        espDrawings[targetPlayer].Outline = true
        espDrawings[targetPlayer].OutlineColor = Color3.new(0, 0, 0)
    end
    
    -- Вычисляем позицию на экране
    local screenPos = workspace.CurrentCamera:WorldToViewportPoint(head.Position + Vector3.new(0, 2, 0))  -- Над головой
    if screenPos.Z > 0 then  -- Видим ли на экране
        espDrawings[targetPlayer].Position = Vector2.new(screenPos.X, screenPos.Y)
        local distance = (head.Position - character.HumanoidRootPart.Position).Magnitude
        espDrawings[targetPlayer].Text = string.format("%s\n%.1fm", targetPlayer.Name, distance)
    else
        espDrawings[targetPlayer].Visible = false
    end
end

-- Функция для обновления всех ESP
local function updateAllESP()
    if not espEnabled then return end
    for _, targetPlayer in ipairs(game.Players:GetPlayers()) do
        updateESP(targetPlayer)
    end
end

-- Функция для очистки ESP при выходе игрока
game.Players.PlayerRemoving:Connect(function(removedPlayer)
    if espDrawings[removedPlayer] then
        espDrawings[removedPlayer]:Remove()
        espDrawings[removedPlayer] = nil
    end
end)

-- Функция для Aimbot: находит ближайшего игрока и поворачивает камеру к его голове
local function aimbotUpdate()
    if not aimbotEnabled or not character then return end
    local camera = workspace.CurrentCamera
    local closestPlayer = nil
    local closestDistance = math.huge
    
    for _, targetPlayer in ipairs(game.Players:GetPlayers()) do
        if targetPlayer ~= player and targetPlayer.Character then
            local targetHead = targetPlayer.Character:FindFirstChild("Head")
            local rootPart = character:FindFirstChild("HumanoidRootPart")
            if targetHead and rootPart then
                local distance = (targetHead.Position - rootPart.Position).Magnitude
                if distance < closestDistance then
                    closestDistance = distance
                    closestPlayer = targetPlayer
                end
            end
        end
    end
    
    if closestPlayer and closestPlayer.Character then
        local targetHead = closestPlayer.Character:FindFirstChild("Head")
        if targetHead then
            camera.CFrame = CFrame.new(camera.CFrame.Position, targetHead.Position)
        end
    end
end

-- Function to switch theme (updated for new Troll tab and content)
local function switchTheme(theme)
    currentTheme = theme
    if theme == "white" then
        mainFrame.BackgroundColor3 = Color3.fromRGB(255, 255, 255)
        mainFrame.BorderColor3 = Color3.fromRGB(0, 0, 0)
        shadow.BackgroundColor3 = Color3.fromRGB(0, 0, 0)
        shadow.BackgroundTransparency = 0.5
        titleBar.BackgroundColor3 = Color3.fromRGB(225, 225, 225)
        title.TextColor3 = Color3.fromRGB(0, 0, 0)
        closeButton.BackgroundColor3 = Color3.fromRGB(200, 0, 0)
        closeButton.TextColor3 = Color3.fromRGB(255, 255, 255)
        tabsFrame.BackgroundColor3 = Color3.fromRGB(200, 200, 200)
        separator.BackgroundColor3 = Color3.fromRGB(0, 0, 0)
        -- Tabs: Main active, Settings and Troll inactive
        mainTabButton.BackgroundColor3 = Color3.fromRGB(200, 200, 200)
        settingsTabButton.BackgroundColor3 = Color3.fromRGB(150, 150, 150)
        trollTabButton.BackgroundColor3 = Color3.fromRGB(150, 150, 150)
        -- Update buttons in main and settings
        for _, btn in ipairs(mainContent:GetChildren()) do
            if btn:IsA("TextButton") then
                if btn == speedButton and speedEnabled or btn == jumpButton and jumpEnabled or btn == infiniteButton and infiniteEnabled or btn == wallhackButton and wallhackEnabled or btn == flyButton and flyEnabled or btn == noclipButton and noclipEnabled or btn == espButton and espEnabled then  -- Добавлено espButton
                    btn.BackgroundColor3 = Color3.fromRGB(100, 100, 100)
                else
                    btn.BackgroundColor3 = Color3.fromRGB(150, 150, 150)
                end
                btn.TextColor3 = Color3.fromRGB(0, 0, 0)
            end
        end
        for _, btn in ipairs(settingsContent:GetChildren()) do
            if btn:IsA("TextButton") then
                if btn == fpsButton and fpsEnabled then
                    btn.BackgroundColor3 = Color3.fromRGB(100, 100, 100)
                else
                    btn.BackgroundColor3 = Color3.fromRGB(150, 150, 150)
                end
                btn.TextColor3 = Color3.fromRGB(0, 0, 0)
            end
        end
        -- Update buttons in troll (no toggles, so static colors)
        for _, btn in ipairs(trollContent:GetChildren()) do
            if btn:IsA("TextButton") then
                if btn == aimbotButton and aimbotEnabled then  -- Добавлено для aimbotButton
                    btn.BackgroundColor3 = Color3.fromRGB(100, 100, 100)
                else
                    btn.BackgroundColor3 = Color3.fromRGB(150, 150, 150)
                end
                btn.TextColor3 = Color3.fromRGB(0, 0, 0)
            end
        end
        whiteThemeButton.BackgroundColor3 = Color3.fromRGB(200, 200, 200)
        blackThemeButton.BackgroundColor3 = Color3.fromRGB(150, 150, 150)
    elseif theme == "black" then
        mainFrame.BackgroundColor3 = Color3.fromRGB(0, 0, 0)
        mainFrame.BorderColor3 = Color3.fromRGB(255, 255, 255)
        shadow.BackgroundColor3 = Color3.fromRGB(0, 0, 0)
        shadow.BackgroundTransparency = 0.5
        titleBar.BackgroundColor3 = Color3.fromRGB(30, 30, 30)
        title.TextColor3 = Color3.fromRGB(255, 255, 255)
        closeButton.BackgroundColor3 = Color3.fromRGB(200, 0, 0)
        closeButton.TextColor3 = Color3.fromRGB(255, 255, 255)
        tabsFrame.BackgroundColor3 = Color3.fromRGB(50, 50, 50)
        separator.BackgroundColor3 = Color3.fromRGB(255, 255, 255)
        -- Tabs: Main active, Settings and Troll inactive
        mainTabButton.BackgroundColor3 = Color3.fromRGB(80, 80, 80)
        settingsTabButton.BackgroundColor3 = Color3.fromRGB(50, 50, 50)
        trollTabButton.BackgroundColor3 = Color3.fromRGB(50, 50, 50)
        for _, btn in ipairs(mainContent:GetChildren()) do
            if btn:IsA("TextButton") then
                if btn == speedButton and speedEnabled or btn == jumpButton and jumpEnabled or btn == infiniteButton and infiniteEnabled or btn == wallhackButton and wallhackEnabled or btn == flyButton and flyEnabled or btn == noclipButton and noclipEnabled or btn == espButton and espEnabled then  -- Добавлено espButton
                    btn.BackgroundColor3 = Color3.fromRGB(200, 200, 200)
                else
                    btn.BackgroundColor3 = Color3.fromRGB(100, 100, 100)
                end
                btn.TextColor3 = Color3.fromRGB(255, 255, 255)
            end
        end
        for _, btn in ipairs(settingsContent:GetChildren()) do
            if btn:IsA("TextButton") then
                if btn == fpsButton and fpsEnabled then
                    btn.BackgroundColor3 = Color3.fromRGB(200, 200, 200)
                else
                    btn.BackgroundColor3 = Color3.fromRGB(100, 100, 100)
                end
                btn.TextColor3 = Color3.fromRGB(255, 255, 255)
            end
        end
        -- Update buttons in troll (no toggles, so static colors)
        for _, btn in ipairs(trollContent:GetChildren()) do
            if btn:IsA("TextButton") then
                if btn == aimbotButton and aimbotEnabled then  -- Добавлено для aimbotButton
                    btn.BackgroundColor3 = Color3.fromRGB(200, 200, 200)
                else
                    btn.BackgroundColor3 = Color3.fromRGB(100, 100, 100)
                end
                btn.TextColor3 = Color3.fromRGB(255, 255, 255)
            end
        end
        blackThemeButton.BackgroundColor3 = Color3.fromRGB(80, 80, 80)
        whiteThemeButton.BackgroundColor3 = Color3.fromRGB(100, 100, 100)
    end
end

-- Tab switching (updated for Troll tab)
mainTabButton.MouseButton1Click:Connect(function()
    mainContent.Visible = true
    settingsContent.Visible = false
    trollContent.Visible = false
    if currentTheme == "black" then
        mainTabButton.BackgroundColor3 = Color3.fromRGB(80, 80, 80)
        settingsTabButton.BackgroundColor3 = Color3.fromRGB(50, 50, 50)
        trollTabButton.BackgroundColor3 = Color3.fromRGB(50, 50, 50)
    else
        mainTabButton.BackgroundColor3 = Color3.fromRGB(200, 200, 200)
        settingsTabButton.BackgroundColor3 = Color3.fromRGB(150, 150, 150)
        trollTabButton.BackgroundColor3 = Color3.fromRGB(150, 150, 150)
    end
end)

settingsTabButton.MouseButton1Click:Connect(function()
    mainContent.Visible = false
    settingsContent.Visible = true
    trollContent.Visible = false
    if currentTheme == "black" then
        settingsTabButton.BackgroundColor3 = Color3.fromRGB(80, 80, 80)
        mainTabButton.BackgroundColor3 = Color3.fromRGB(50, 50, 50)
        trollTabButton.BackgroundColor3 = Color3.fromRGB(50, 50, 50)
    else
        settingsTabButton.BackgroundColor3 = Color3.fromRGB(200, 200, 200)
        mainTabButton.BackgroundColor3 = Color3.fromRGB(150, 150, 150)
        trollTabButton.BackgroundColor3 = Color3.fromRGB(150, 150, 150)
    end
end)

trollTabButton.MouseButton1Click:Connect(function()
    mainContent.Visible = false
    settingsContent.Visible = false
    trollContent.Visible = true
    if currentTheme == "black" then
        trollTabButton.BackgroundColor3 = Color3.fromRGB(80, 80, 80)
        mainTabButton.BackgroundColor3 = Color3.fromRGB(50, 50, 50)
        settingsTabButton.BackgroundColor3 = Color3.fromRGB(50, 50, 50)
    else
        trollTabButton.BackgroundColor3 = Color3.fromRGB(200, 200, 200)
        mainTabButton.BackgroundColor3 = Color3.fromRGB(150, 150, 150)
        settingsTabButton.BackgroundColor3 = Color3.fromRGB(150, 150, 150)
    end
end)

-- Close GUI
closeButton.MouseButton1Click:Connect(function()
    if jumpConnection then jumpConnection:Disconnect() end
    if flyConnection then flyConnection:Disconnect() end
    if espConnection then espConnection:Disconnect() end  -- Добавлено для ESP
    if aimbotConnection then aimbotConnection:Disconnect() end  -- Добавлено для Aimbot
    if noclipConnection then noclipConnection:Disconnect() end
    mainFrame:Destroy()
    screenGui:Destroy()
end)

-- Toggle logics
speedButton.MouseButton1Click:Connect(function()
    speedEnabled = not speedEnabled
    if speedEnabled then
        speedButton.Text = "Speed Boost: ON"
        speedButton.BackgroundColor3 = currentTheme == "black" and Color3.fromRGB(200, 200, 200) or Color3.fromRGB(100, 100, 100)
    else
        speedButton.Text = "Speed Boost: OFF"
        speedButton.BackgroundColor3 = currentTheme == "black" and Color3.fromRGB(100, 100, 100) or Color3.fromRGB(150, 150, 150)
    end
    if humanoid then
        humanoid.WalkSpeed = speedEnabled and 100 or defaultWalkSpeed
    end
end)

jumpButton.MouseButton1Click:Connect(function()
    jumpEnabled = not jumpEnabled
    if jumpEnabled then
        jumpButton.Text = "High Jumps: ON"
        jumpButton.BackgroundColor3 = currentTheme == "black" and Color3.fromRGB(200, 200, 200) or Color3.fromRGB(100, 100, 100)
    else
        jumpButton.Text = "High Jumps: OFF"
        jumpButton.BackgroundColor3 = currentTheme == "black" and Color3.fromRGB(100, 100, 100) or Color3.fromRGB(150, 150, 150)
    end
    if humanoid then
        humanoid.JumpPower = jumpEnabled and 100 or defaultJumpPower
    end
end)

infiniteButton.MouseButton1Click:Connect(function()
    infiniteEnabled = not infiniteEnabled
    if infiniteEnabled then
        infiniteButton.Text = "Infinite Jumps: ON"
        infiniteButton.BackgroundColor3 = currentTheme == "black" and Color3.fromRGB(200, 200, 200) or Color3.fromRGB(100, 100, 100)
        if not jumpConnection then
            jumpConnection = game:GetService("UserInputService").JumpRequest:Connect(function()
                if humanoid and infiniteEnabled then
                    humanoid:ChangeState(Enum.HumanoidStateType.Jumping)
                end
            end)
        end
    else
        infiniteButton.Text = "Infinite Jumps: OFF"
        infiniteButton.BackgroundColor3 = currentTheme == "black" and Color3.fromRGB(100, 100, 100) or Color3.fromRGB(150, 150, 150)
        if jumpConnection then
            jumpConnection:Disconnect()
            jumpConnection = nil
        end
    end
end)

wallhackButton.MouseButton1Click:Connect(function()
    wallhackEnabled = not wallhackEnabled
    if wallhackEnabled then
        wallhackButton.Text = "See Through Walls: ON"
        wallhackButton.BackgroundColor3 = currentTheme == "black" and Color3.fromRGB(200, 200, 200) or Color3.fromRGB(100, 100, 100)
        originalTransparencies = {}
        for _, part in ipairs(workspace:GetDescendants()) do
            if part:IsA("BasePart") and part.Transparency < 0.5 and part.Parent ~= character then  -- Exclude player parts
                originalTransparencies[part] = part.Transparency
                part.Transparency = 0.5
            end
        end
    else
        wallhackButton.Text = "See Through Walls: OFF"
        wallhackButton.BackgroundColor3 = currentTheme == "black" and Color3.fromRGB(100, 100, 100) or Color3.fromRGB(150, 150, 150)
        for part, orig in pairs(originalTransparencies) do
            if part and part.Parent then
                part.Transparency = orig
            end
        end
        originalTransparencies = {}
    end
end)

flyButton.MouseButton1Click:Connect(function()
    flyEnabled = not flyEnabled
    if flyEnabled then
        flyButton.Text = "Fly Up Platform: ON"
        flyButton.BackgroundColor3 = currentTheme == "black" and Color3.fromRGB(200, 200, 200) or Color3.fromRGB(100, 100, 100)
        platform = Instance.new("Part")
        platform.Name = "FlyPlatform"
        platform.Size = Vector3.new(6, 2, 6)  -- Изменено: побольше и потолще (было 4x1x4)
        platform.Anchored = true
        platform.CanCollide = true
        platform.BrickColor = BrickColor.new(currentTheme == "black" and "White" or "Really black")
        platform.Material = Enum.Material.Plastic
        platform.Parent = workspace
        local rootPart = character:FindFirstChild("HumanoidRootPart")
        if rootPart then
            platform.Position = Vector3.new(rootPart.Position.X, rootPart.Position.Y - 3, rootPart.Position.Z)
        end
        flyConnection = game:GetService("RunService").Heartbeat:Connect(function()
            if platform and flyEnabled and character then
                local rootPart = character:FindFirstChild("HumanoidRootPart")
                if rootPart then
                    local newY = platform.Position.Y + 0.01  -- Изменено: бесконечный подъём ещё медленнее (было 0.025 с остановкой)
                    platform.Position = Vector3.new(rootPart.Position.X, newY, rootPart.Position.Z)
                end
            end
        end)
    else
        flyButton.Text = "Fly Up Platform: OFF"
        flyButton.BackgroundColor3 = currentTheme == "black" and Color3.fromRGB(100, 100, 100) or Color3.fromRGB(150, 150, 150)
        if platform then
            platform:Destroy()
            platform = nil
        end
        if flyConnection then
            flyConnection:Disconnect()
            flyConnection = nil
        end
    end
end)

noclipButton.MouseButton1Click:Connect(function()
    noclipEnabled = not noclipEnabled
    if noclipEnabled then
        noclipButton.Text = "Noclip: ON"
        noclipButton.BackgroundColor3 = currentTheme == "black" and Color3.fromRGB(200, 200, 200) or Color3.fromRGB(100, 100, 100)
        if character then
            for _, part in ipairs(character:GetDescendants()) do
                if part:IsA("BasePart") then
                    part.CanCollide = false
                end
            end
        end
        if not noclipConnection then
            noclipConnection = game:GetService("RunService").Heartbeat:Connect(function()
                if noclipEnabled and character then
                    for _, part in ipairs(character:GetDescendants()) do
                        if part:IsA("BasePart") then
                            part.CanCollide = false
                        end
                    end
                end
            end)
        end
    else
        noclipButton.Text = "Noclip: OFF"
        noclipButton.BackgroundColor3 = currentTheme == "black" and Color3.fromRGB(100, 100, 100) or Color3.fromRGB(150, 150, 150)
        if noclipConnection then
            noclipConnection:Disconnect()
            noclipConnection = nil
        end
        if character then
            for _, part in ipairs(character:GetDescendants()) do
                if part:IsA("BasePart") then
                    part.CanCollide = true
                end
            end
        end
    end
end)

teleportButton.MouseButton1Click:Connect(function()
    local players = game.Players:GetPlayers()
    if #players > 1 then
        local randomPlayer = players[math.random(1, #players)]
        if randomPlayer ~= player and randomPlayer.Character and randomPlayer.Character:FindFirstChild("HumanoidRootPart") and character and character:FindFirstChild("HumanoidRootPart") then
            character.HumanoidRootPart.CFrame = randomPlayer.Character.HumanoidRootPart.CFrame
        end
    end
end)

fpsButton.MouseButton1Click:Connect(function()
    fpsEnabled = not fpsEnabled
    if fpsEnabled then
        fpsButton.Text = "Increase FPS: ON"
        fpsButton.BackgroundColor3 = currentTheme == "black" and Color3.fromRGB(200, 200, 200) or Color3.fromRGB(100, 100, 100)
        originalGlobalShadows = game.Lighting.GlobalShadows
        game.Lighting.GlobalShadows = false
        local terrain = workspace.Terrain
        if terrain then
            terrain.WaterWaveSize = 0
            terrain.WaterTransparency = 1
            terrain.WaterReflectance = 0
            terrain.Decoration = false
        end
        for _, effect in ipairs(game.Lighting:GetChildren()) do
            if effect:IsA("PostEffect") and effect.Enabled then
                table.insert(disabledEffects, effect)
                effect.Enabled = false
            end
        end
    else
        fpsButton.Text = "Increase FPS: OFF"
        fpsButton.BackgroundColor3 = currentTheme == "black" and Color3.fromRGB(100, 100, 100) or Color3.fromRGB(150, 150, 150)
        game.Lighting.GlobalShadows = originalGlobalShadows
        local terrain = workspace.Terrain
        if terrain then
            terrain.WaterWaveSize = 1
            terrain.WaterTransparency = 0.3
            terrain.WaterReflectance = 0.3
            terrain.Decoration = true
        end
        for _, effect in ipairs(disabledEffects) do
            if effect and effect.Parent then
                effect.Enabled = true
            end
        end
        disabledEffects = {}
    end
end)

whiteThemeButton.MouseButton1Click:Connect(function()
    switchTheme("white")
end)

blackThemeButton.MouseButton1Click:Connect(function()
    switchTheme("black")
end)

-- Логика для ESP кнопки (новая)
espButton.MouseButton1Click:Connect(function()
    espEnabled = not espEnabled
    if espEnabled then
        espButton.Text = "ESP Player: ON"
        espButton.BackgroundColor3 = currentTheme == "black" and Color3.fromRGB(200, 200, 200) or Color3.fromRGB(100, 100, 100)
        -- Создаём ESP для всех текущих игроков
        for _, targetPlayer in ipairs(game.Players:GetPlayers()) do
            updateESP(targetPlayer)
        end
        -- Подключаем обновление
        espConnection = game:GetService("RunService").RenderStepped:Connect(updateAllESP)
    else
        espButton.Text = "ESP Player: OFF"
        espButton.BackgroundColor3 = currentTheme == "black" and Color3.fromRGB(100, 100, 100) or Color3.fromRGB(150, 150, 150)
        -- Удаляем все Drawing objects
        for _, drawing in pairs(espDrawings) do
            drawing:Remove()
        end
        espDrawings = {}
        -- Отключаем обновление
        if espConnection then
            espConnection:Disconnect()
            espConnection = nil
        end
    end
end)

-- Логика для Aimbot кнопки (новая)
aimbotButton.MouseButton1Click:Connect(function()
    aimbotEnabled = not aimbotEnabled
    if aimbotEnabled then
        aimbotButton.Text = "Aimbot: ON"
        aimbotButton.BackgroundColor3 = currentTheme == "black" and Color3.fromRGB(200, 200, 200) or Color3.fromRGB(100, 100, 100)
        -- Подключаем обновление аимбота
        aimbotConnection = game:GetService("RunService").RenderStepped:Connect(aimbotUpdate)
    else
        aimbotButton.Text = "Aimbot: OFF"
        aimbotButton.BackgroundColor3 = currentTheme == "black" and Color3.fromRGB(100, 100, 100) or Color3.fromRGB(150, 150, 150)
        -- Отключаем обновление
        if aimbotConnection then
            aimbotConnection:Disconnect()
            aimbotConnection = nil
        end
    end
end)

-- Hide/Show GUI with keybind
local hidden = false
game:GetService("UserInputService").InputBegan:Connect(function(input, gameProcessed)
    if not gameProcessed and input.KeyCode == Enum.KeyCode.RightControl then
        hidden = not hidden
        mainFrame.Visible = not hidden
    end
end)

-- Initial setup
switchTheme("black")
mainFrame.Visible = true
