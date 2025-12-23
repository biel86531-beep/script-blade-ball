-- Xeno Hub - Blade Ball
-- Local Script

local Players = game:GetService("Players")
local UIS = game:GetService("UserInputService")
local RunService = game:GetService("RunService")
local LocalPlayer = Players.LocalPlayer
local Character = LocalPlayer.Character or LocalPlayer.CharacterAdded:Wait()
local HumanoidRootPart = Character:WaitForChild("HumanoidRootPart")

-- ================= GUI =================
local ScreenGui = Instance.new("ScreenGui", game.CoreGui)
ScreenGui.Name = "XenoHub"

local MainFrame = Instance.new("Frame", ScreenGui)
MainFrame.Size = UDim2.new(0, 250, 0, 220)
MainFrame.Position = UDim2.new(0.4, 0, 0.3, 0)
MainFrame.BackgroundColor3 = Color3.fromRGB(30, 30, 30)
MainFrame.Active = true
MainFrame.Draggable = true

local Title = Instance.new("TextLabel", MainFrame)
Title.Size = UDim2.new(1, 0, 0, 30)
Title.Text = "Xeno Hub - Blade Ball"
Title.BackgroundColor3 = Color3.fromRGB(20, 20, 20)
Title.TextColor3 = Color3.new(1,1,1)
Title.Font = Enum.Font.SourceSansBold
Title.TextSize = 18

local Close = Instance.new("TextButton", MainFrame)
Close.Size = UDim2.new(0, 30, 0, 30)
Close.Position = UDim2.new(1, -30, 0, 0)
Close.Text = "X"
Close.BackgroundColor3 = Color3.fromRGB(170, 0, 0)
Close.TextColor3 = Color3.new(1,1,1)

local OpenButton = Instance.new("TextButton", ScreenGui)
OpenButton.Size = UDim2.new(0, 80, 0, 30)
OpenButton.Position = UDim2.new(0, 10, 0.5, 0)
OpenButton.Text = "OPEN"
OpenButton.Visible = false

Close.MouseButton1Click:Connect(function()
    MainFrame.Visible = false
    OpenButton.Visible = true
end)

OpenButton.MouseButton1Click:Connect(function()
    MainFrame.Visible = true
    OpenButton.Visible = false
end)

-- ================= TOGGLES =================
local function CreateButton(text, y)
    local btn = Instance.new("TextButton", MainFrame)
    btn.Size = UDim2.new(1, -20, 0, 30)
    btn.Position = UDim2.new(0, 10, 0, y)
    btn.Text = text .. ": OFF"
    btn.BackgroundColor3 = Color3.fromRGB(50, 50, 50)
    btn.TextColor3 = Color3.new(1,1,1)
    btn.Font = Enum.Font.SourceSans
    btn.TextSize = 16
    return btn
end

local AutoParryBtn = CreateButton("Auto Parry", 40)
local AutoSpamBtn = CreateButton("Auto Spam", 75)
local InfJumpBtn = CreateButton("Infinity Jump", 110)
local FlingBtn = CreateButton("Fling Aura", 145)

local AutoParry, AutoSpam, InfJump, FlingAura = false, false, false, false

-- ================= AUTO PARRY =================
task.spawn(function()
    while task.wait(0.05) do
        if AutoParry then
            for _, v in pairs(workspace:GetDescendants()) do
                if v.Name == "Ball" and v:IsA("BasePart") then
                    if (v.Position - HumanoidRootPart.Position).Magnitude < 25 then
                        -- Simula clique / parry
                        mouse1click()
                    end
                end
            end
        end
    end
end)

AutoParryBtn.MouseButton1Click:Connect(function()
    AutoParry = not AutoParry
    AutoParryBtn.Text = "Auto Parry: " .. (AutoParry and "ON" or "OFF")
end)

-- ================= AUTO SPAM =================
task.spawn(function()
    while task.wait(0.1) do
        if AutoSpam then
            mouse1click()
        end
    end
end)

AutoSpamBtn.MouseButton1Click:Connect(function()
    AutoSpam = not AutoSpam
    AutoSpamBtn.Text = "Auto Spam: " .. (AutoSpam and "ON" or "OFF")
end)

-- ================= INFINITY JUMP =================
UIS.JumpRequest:Connect(function()
    if InfJump then
        LocalPlayer.Character:FindFirstChildOfClass("Humanoid"):ChangeState(Enum.HumanoidStateType.Jumping)
    end
end)

InfJumpBtn.MouseButton1Click:Connect(function()
    InfJump = not InfJump
    InfJumpBtn.Text = "Infinity Jump: " .. (InfJump and "ON" or "OFF")
end)

-- ================= FLING AURA =================
RunService.Heartbeat:Connect(function()
    if FlingAura then
        for _, plr in pairs(Players:GetPlayers()) do
            if plr ~= LocalPlayer and plr.Character and plr.Character:FindFirstChild("HumanoidRootPart") then
                local hrp = plr.Character.HumanoidRootPart
                if (hrp.Position - HumanoidRootPart.Position).Magnitude < 15 then
                    hrp.Velocity = Vector3.new(9999,9999,9999)
                end
            end
        end
    end
end)

FlingBtn.MouseButton1Click:Connect(function()
    FlingAura = not FlingAura
    FlingBtn.Text = "Fling Aura: " .. (FlingAura and "ON" or "OFF")
end)
