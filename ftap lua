
-- FTAP Graphics + FOV
-- Client-side visual settings

local Players = game:GetService("Players")
local Lighting = game:GetService("Lighting")
local player = Players.LocalPlayer

local camera = workspace.CurrentCamera

-- GUI
local gui = Instance.new("ScreenGui")
gui.Name = "FTAPGraphics"
gui.ResetOnSpawn = false
gui.Parent = game:GetService("CoreGui")

local frame = Instance.new("Frame")
frame.Size = UDim2.new(0, 250, 0, 230)
frame.Position = UDim2.new(0.5, -125, 0.5, -115)
frame.BackgroundColor3 = Color3.fromRGB(25, 25, 30)
frame.Parent = gui

local corner = Instance.new("UICorner")
corner.CornerRadius = UDim.new(0, 10)
corner.Parent = frame

local function button(name, y, callback)
    local b = Instance.new("TextButton")
    b.Size = UDim2.new(0, 220, 0, 32)
    b.Position = UDim2.new(0, 15, 0, y)
    b.Text = name
    b.TextColor3 = Color3.new(1, 1, 1)
    b.BackgroundColor3 = Color3.fromRGB(50, 50, 60)
    b.Parent = frame
    b.MouseButton1Click:Connect(callback)
    return b
end

local fov = 120

button("FOV: 120", 15, function()
    fov = fov == 120 and 90 or 120
    workspace.CurrentCamera.FieldOfView = fov
end)

button("Fullbright: ON/OFF", 55, function()
    Lighting.Brightness = 3
    Lighting.ClockTime = 14
    Lighting.GlobalShadows = false
end)

button("Remove Fog", 95, function()
    Lighting.FogEnd = 100000
    Lighting.FogStart = 0
end)

button("Reset Graphics", 135, function()
    Lighting.Brightness = 1
    Lighting.GlobalShadows = true
    Lighting.FogEnd = 100000
    Lighting.FogStart = 0
    workspace.CurrentCamera.FieldOfView = 70
end)

button("Close", 175, function()
    gui:Destroy()
end)

workspace.CurrentCamera.FieldOfView = 120
