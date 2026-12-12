
-- FTAP GRAPHICS
-- FOV + VISUALS + BOARD COLOR
-- RightShift = Toggle Menu

local Players = game:GetService("Players")
local Lighting = game:GetService("Lighting")
local UIS = game:GetService("UserInputService")

local player = Players.LocalPlayer
local camera = workspace.CurrentCamera
local mouse = player:GetMouse()

-- GUI
local gui = Instance.new("ScreenGui")
gui.Name = "FTAPGraphics"
gui.ResetOnSpawn = false
gui.Parent = game:GetService("CoreGui")

local frame = Instance.new("Frame")
frame.Size = UDim2.new(0, 280, 0, 480)
frame.Position = UDim2.new(0.5, -140, 0.5, -240)
frame.BackgroundColor3 = Color3.fromRGB(25, 25, 32)
frame.Parent = gui

local corner = Instance.new("UICorner")
corner.CornerRadius = UDim.new(0, 10)
corner.Parent = frame

local title = Instance.new("TextLabel")
title.Size = UDim2.new(1, 0, 0, 35)
title.BackgroundTransparency = 1
title.Text = "FTAP GRAPHICS"
title.TextColor3 = Color3.new(1, 1, 1)
title.TextSize = 18
title.Parent = frame

-- Button creator
local function makeButton(name, y, callback)
    local b = Instance.new("TextButton")
    b.Size = UDim2.new(0, 250, 0, 30)
    b.Position = UDim2.new(0, 15, 0, y)
    b.BackgroundColor3 = Color3.fromRGB(48, 48, 60)
    b.TextColor3 = Color3.new(1, 1, 1)
    b.TextSize = 14
    b.Text = name
    b.Parent = frame

    local c = Instance.new("UICorner")
    c.CornerRadius = UDim.new(0, 6)
    c.Parent = b

    b.MouseButton1Click:Connect(callback)
    return b
end

-- FOV
local fovInput = Instance.new("TextBox")
fovInput.Size = UDim2.new(0, 250, 0, 32)
fovInput.Position = UDim2.new(0, 15, 0, 42)
fovInput.BackgroundColor3 = Color3.fromRGB(45, 45, 55)
fovInput.TextColor3 = Color3.new(1, 1, 1)
fovInput.PlaceholderText = "Enter FOV (1-120)"
fovInput.Text = "120"
fovInput.ClearTextOnFocus = false
fovInput.Parent = frame

makeButton("Apply FOV", 80, function()
    local value = tonumber(fovInput.Text)

    if value and value >= 1 and value <= 120 then
        camera.FieldOfView = value
    else
        fovInput.Text = "Enter 1-120"
    end
end)

-- Fullbright
local fullbright = false
local oldBrightness = Lighting.Brightness
local oldClock = Lighting.ClockTime
local oldShadows = Lighting.GlobalShadows

makeButton("Fullbright ON / OFF", 118, function()
    fullbright = not fullbright

    if fullbright then
        Lighting.Brightness = 3
        Lighting.ClockTime = 14
        Lighting.GlobalShadows = false
    else
        Lighting.Brightness = oldBrightness
        Lighting.ClockTime = oldClock
        Lighting.GlobalShadows = oldShadows
    end
end)

-- Gray Sky
local graySky = false
local atmosphere = Lighting:FindFirstChildOfClass("Atmosphere")

local oldAtmosphereColor
local oldAtmosphereDecay

if atmosphere then
    oldAtmosphereColor = atmosphere.Color
    oldAtmosphereDecay = atmosphere.Decay
end

makeButton("Gray Sky ON / OFF", 156, function()
    graySky = not graySky

    if atmosphere then
        if graySky then
            atmosphere.Color = Color3.fromRGB(125, 125, 125)
            atmosphere.Decay = Color3.fromRGB(90, 90, 90)
        else
            atmosphere.Color = oldAtmosphereColor
            atmosphere.Decay = oldAtmosphereDecay
        end
    end
end)

-- Fog
local fogEnabled = false
local oldFogStart = Lighting.FogStart
local oldFogEnd = Lighting.FogEnd

makeButton("Remove Fog ON / OFF", 194, function()
    fogEnabled = not fogEnabled

    if fogEnabled then
        Lighting.FogStart = 0
        Lighting.FogEnd = 100000
    else
        Lighting.FogStart = oldFogStart
        Lighting.FogEnd = oldFogEnd
    end
end)

-- Board selection
local selectedModel = nil
local originalColors = {}
local selecting = false

makeButton("SELECT BOARD", 232, function()
    selecting = true
end)

mouse.Button1Down:Connect(function()
    if selecting then
        local target = mouse.Target

        if target then
            selectedModel =
                target:FindFirstAncestorOfClass("Model") or target

            originalColors = {}

            local parts = {}

            if selectedModel:IsA("BasePart") then
                table.insert(parts, selectedModel)
            else
                for _, obj in ipairs(selectedModel:GetDescendants()) do
                    if obj:IsA("BasePart") then
                        table.insert(parts, obj)
                    end
                end
            end

            for _, part in ipairs(parts) do
                originalColors[part] = part.Color
            end
        end

        selecting = false
    end
end)

-- Board coloring
local function paintBoard(color)
    if not selectedModel then return end

    if selectedModel:IsA("BasePart") then
        selectedModel.Color = color
    else
        for _, part in ipairs(selectedModel:GetDescendants()) do
            if part:IsA("BasePart") then
                part.Color = color
            end
        end
    end
end

makeButton("BOARD RED", 270, function()
    paintBoard(Color3.fromRGB(255, 0, 0))
end)

makeButton("BOARD BLUE", 306, function()
    paintBoard(Color3.fromRGB(0, 100, 255))
end)

makeButton("BOARD GREEN", 342, function()
    paintBoard(Color3.fromRGB(0, 200, 80))
end)

makeButton("BOARD WHITE", 378, function()
    paintBoard(Color3.fromRGB(255, 255, 255))
end)

makeButton("BOARD BLACK", 414, function()
    paintBoard(Color3.fromRGB(20, 20, 20))
end)

makeButton("RESET BOARD", 450, function()
    for part, color in pairs(originalColors) do
        if part and part.Parent then
            part.Color = color
        end
    end
end)

-- Right Shift GUI toggle
local visible = true

UIS.InputBegan:Connect(function(input, processed)
    if processed then return end

    if input.KeyCode == Enum.KeyCode.RightShift then
        visible = not visible
        gui.Enabled = visible
    end
end)

camera.FieldOfView = 120
