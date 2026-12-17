
--[[
    ALICE WILSON - RED ESP
    Plataforma: Roblox Studio
    Compatibilidade: PC / Mobile / Console
]]

local Players = game:GetService("Players")
local UserInputService = game:GetService("UserInputService")

local LocalPlayer = Players.LocalPlayer
local PlayerGui = LocalPlayer:WaitForChild("PlayerGui")

-- CONFIGURATION
local CONFIG = {
    HighlightName = "AliceRedESP",
    FillColor = Color3.fromRGB(255, 0, 0),
    OutlineColor = Color3.fromRGB(255, 35, 35),
    FillTransparency = 0.65,
    OutlineTransparency = 0,
}

local ESPEnabled = false
local Highlights = {}

-- GUI
local ScreenGui = Instance.new("ScreenGui")
ScreenGui.Name = "AliceRedESP_GUI"
ScreenGui.ResetOnSpawn = false
ScreenGui.ZIndexBehavior = Enum.ZIndexBehavior.Sibling
ScreenGui.Parent = PlayerGui

local Main = Instance.new("Frame")
Main.Name = "Main"
Main.Size = UDim2.fromOffset(240, 145)
Main.Position = UDim2.new(0.5, -120, 0.5, -72)
Main.BackgroundColor3 = Color3.fromRGB(18, 18, 24)
Main.BorderSizePixel = 0
Main.Active = true
Main.Parent = ScreenGui

local Corner = Instance.new("UICorner")
Corner.CornerRadius = UDim.new(0, 12)
Corner.Parent = Main

local Stroke = Instance.new("UIStroke")
Stroke.Color = Color3.fromRGB(255, 35, 35)
Stroke.Thickness = 1.5
Stroke.Parent = Main

-- HEADER
local Header = Instance.new("TextLabel")
Header.Size = UDim2.new(1, 0, 0, 42)
Header.BackgroundColor3 = Color3.fromRGB(30, 20, 25)
Header.BorderSizePixel = 0
Header.Text = "  ALICE  |  RED ESP"
Header.TextColor3 = Color3.fromRGB(255, 65, 65)
Header.TextSize = 16
Header.Font = Enum.Font.GothamBold
Header.TextXAlignment = Enum.TextXAlignment.Left
Header.Active = true
Header.Parent = Main

local HeaderCorner = Instance.new("UICorner")
HeaderCorner.CornerRadius = UDim.new(0, 12)
HeaderCorner.Parent = Header

-- STATUS
local Status = Instance.new("TextLabel")
Status.Position = UDim2.fromOffset(10, 49)
Status.Size = UDim2.new(1, -20, 0, 25)
Status.BackgroundTransparency = 1
Status.Text = "ESP: DESATIVADO"
Status.TextColor3 = Color3.fromRGB(180, 180, 190)
Status.Font = Enum.Font.Gotham
Status.TextSize = 12
Status.Parent = Main

-- BUTTON
local ToggleButton = Instance.new("TextButton")
ToggleButton.Position = UDim2.fromOffset(15, 83)
ToggleButton.Size = UDim2.new(1, -30, 0, 43)
ToggleButton.BackgroundColor3 = Color3.fromRGB(150, 25, 25)
ToggleButton.Text = "ATIVAR ESP"
ToggleButton.TextColor3 = Color3.new(1, 1, 1)
ToggleButton.TextSize = 14
ToggleButton.Font = Enum.Font.GothamBold
ToggleButton.AutoButtonColor = true
ToggleButton.Parent = Main

local ButtonCorner = Instance.new("UICorner")
ButtonCorner.CornerRadius = UDim.new(0, 8)
ButtonCorner.Parent = ToggleButton

-- HIGHLIGHT SYSTEM
local function RemoveHighlight(player)
    local highlight = Highlights[player]

    if highlight then
        highlight:Destroy()
        Highlights[player] = nil
    end
end

local function CreateHighlight(player)
    if not ESPEnabled then
        return
    end

    if player == LocalPlayer then
        return
    end

    local character = player.Character

    if not character then
        return
    end

    local humanoid = character:FindFirstChildOfClass("Humanoid")

    if not humanoid or humanoid.Health <= 0 then
        RemoveHighlight(player)
        return
    end

    RemoveHighlight(player)

    local highlight = Instance.new("Highlight")
    highlight.Name = CONFIG.HighlightName
    highlight.Adornee = character
    highlight.FillColor = CONFIG.FillColor
    highlight.OutlineColor = CONFIG.OutlineColor
    highlight.FillTransparency = CONFIG.FillTransparency
    highlight.OutlineTransparency = CONFIG.OutlineTransparency
    highlight.DepthMode = Enum.HighlightDepthMode.AlwaysOnTop
    highlight.Parent = character

    Highlights[player] = highlight
end

-- UPDATE ALL PLAYERS
local function UpdateAllPlayers()
    for _, player in ipairs(Players:GetPlayers()) do
        if player ~= LocalPlayer then
            CreateHighlight(player)
        end
    end
end

-- ENABLE
local function EnableESP()
    ESPEnabled = true

    ToggleButton.Text = "DESATIVAR ESP"
    ToggleButton.BackgroundColor3 = Color3.fromRGB(65, 145, 65)

    Status.Text = "ESP: ATIVADO"
    Status.TextColor3 = Color3.fromRGB(100, 255, 120)

    UpdateAllPlayers()
end

-- DISABLE
local function DisableESP()
    ESPEnabled = false

    ToggleButton.Text = "ATIVAR ESP"
    ToggleButton.BackgroundColor3 = Color3.fromRGB(150, 25, 25)

    Status.Text = "ESP: DESATIVADO"
    Status.TextColor3 = Color3.fromRGB(180, 180, 190)

    for player, highlight in pairs(Highlights) do
        if highlight then
            highlight:Destroy()
        end

        Highlights[player] = nil
    end
end

-- BUTTON EVENT
ToggleButton.Activated:Connect(function()
    if ESPEnabled then
        DisableESP()
    else
        EnableESP()
    end
end)

-- PLAYER EVENTS
local function ConnectPlayer(player)
    if player == LocalPlayer then
        return
    end

    player.CharacterAdded:Connect(function()
        if ESPEnabled then
            task.wait(0.2)
            CreateHighlight(player)
        end
    end)

    player.CharacterRemoving:Connect(function()
        RemoveHighlight(player)
    end)

    if ESPEnabled and player.Character then
        CreateHighlight(player)
    end
end

for _, player in ipairs(Players:GetPlayers()) do
    ConnectPlayer(player)
end

Players.PlayerAdded:Connect(ConnectPlayer)

Players.PlayerRemoving:Connect(function(player)
    RemoveHighlight(player)
end)

-- DRAG SYSTEM (MOUSE + TOUCH)
local dragging = false
local dragStart = nil
local startPosition = nil
local dragInput = nil

Header.InputBegan:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.MouseButton1
        or input.UserInputType == Enum.UserInputType.Touch then

        dragging = true
        dragStart = input.Position
        startPosition = Main.Position
        dragInput = input

        input.Changed:Connect(function()
            if input.UserInputState == Enum.UserInputState.End then
                dragging = false
            end
        end)
    end
end)

UserInputService.InputChanged:Connect(function(input)
    if not dragging then
        return
    end

    if input.UserInputType == Enum.UserInputType.MouseMovement
        or input.UserInputType == Enum.UserInputType.Touch then

        local delta = input.Position - dragStart

        Main.Position = UDim2.new(
            startPosition.X.Scale,
            startPosition.X.Offset + delta.X,
            startPosition.Y.Scale,
            startPosition.Y.Offset + delta.Y
        )
    end
end)

-- CLEANUP
script.Destroying:Connect(function()
    DisableESP()
    ScreenGui:Destroy()
end)

print("[ALICE] RED ESP carregado.")
