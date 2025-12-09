-- 🩸 BROOKHAVEN SPAM V11 - MOVÍVEL + CHAT FIX 100%
local Players = game:GetService("Players")
local ReplicatedStorage = game:GetService("ReplicatedStorage")
local UserInputService = game:GetService("UserInputService")
local player = Players.LocalPlayer
local playerGui = player:WaitForChild("PlayerGui")

local comandos = {
    "/Mat sem erro eqp neblina",
    "/render",
    "/amarra",
    "/pegar",
    "/kit"
}

local screenGui = Instance.new("ScreenGui")
screenGui.Name = "SpamV11"
screenGui.ResetOnSpawn = false
screenGui.Parent = playerGui

-- BOTÃO MINI VERMELHO (SEMPRE VISÍVEL)
local btnToggle = Instance.new("TextButton")
btnToggle.Size = UDim2.new(0, 55, 0, 55)
btnToggle.Position = UDim2.new(0, 15, 0, 15)
btnToggle.BackgroundColor3 = Color3.new(1, 0, 0)
btnToggle.Text = "🩸"
btnToggle.TextScaled = true
btnToggle.Font = Enum.Font.SourceSansBold
btnToggle.Parent = screenGui

-- FRAME PRINCIPAL (FECHADO + MOVÍVEL)
local frame = Instance.new("Frame")
frame.Size = UDim2.new(0, 290, 0, 360)
frame.Position = UDim2.new(0.5, -145, 0.5, -180)
frame.BackgroundColor3 = Color3.new(0.08, 0.08, 0.12)
frame.Active = true
frame.Draggable = true
frame.Visible = false
frame.Parent = screenGui

-- TÍTULO
local title = Instance.new("TextLabel")
title.Size = UDim2.new(1, -40, 0, 35)
title.Position = UDim2.new(0, 10, 0, 5)
title.BackgroundTransparency = 1
title.Text = "🩸 BROOKHAVEN SPAM V11"
title.TextColor3 = Color3.new(1,1,1)
title.TextScaled = true
title.Font = Enum.Font.SourceSansBold
title.Parent = frame

-- BOTÃO FECHAR
local btnClose = Instance.new("TextButton")
btnClose.Size = UDim2.new(0, 30, 0, 30)
btnClose.Position = UDim2.new(1, -35, 0, 5)
btnClose.BackgroundColor3 = Color3.new(1, 0.2, 0.2)
btnClose.Text = "X"
btnClose.TextScaled = true
btnClose.Font = Enum.Font.SourceSansBold
btnClose.Parent = frame

-- BOTÕES COMANDOS (1x cada - MÉTODO FIXADO)
local y = 50
for i, cmd in pairs(comandos) do
    local btn = Instance.new("TextButton")
    btn.Size = UDim2.new(1, -20, 0, 45)
    btn.Position = UDim2.new(0, 10, 0, y)
    btn.BackgroundColor3 = Color3.fromRGB(45, 45, 140)
    btn.Text = cmd
    btn.TextScaled = true
    btn.Font = Enum.Font.SourceSansBold
    btn.TextColor3 = Color3.new(1,1,1)
    btn.Parent = frame
    
    -- FIX CHAT - MÚLTIPLOS MÉTODOS
    btn.MouseButton1Click:Connect(function()
        spawn(function()
            -- Método 1: Chat padrão
            pcall(function()
                ReplicatedStorage:FindFirstChild("DefaultChatSystemChatEvents", true)
                    :FindFirstChild("SayMessageRequest", true):FireServer(cmd, "All")
            end)
            
            -- Método 2: Chat direto
            pcall(function()
                game:GetService("Chat"):Chat(player.Character.Head, cmd)
            end)
            
            -- Método 3: TextChatService
            pcall(function()
                game:GetService("TextChatService").TextChannels.RBXGeneral:SendAsync(cmd)
            end)
            
            print("✅ ENVIADO: " .. cmd)
        end)
    end)
    
    y = y + 52
end

-- TOGGLE GUI
btnToggle.MouseButton1Click:Connect(function()
    frame.Visible = not frame.Visible
end)

btnClose.MouseButton1Click:Connect(function()
    frame.Visible = false
end)

-- INSERT TOGGLE
UserInputService.InputBegan:Connect(function(input)
    if input.KeyCode == Enum.KeyCode.Insert then
        frame.Visible = not frame.Visible
    end
end)

print("🩸 V11 CARREGADO - MOVÍVEL + CHAT FIX!")
print("🔴 VERMELHO = ABRE | ARRASTE GUI | X = FECHA")
