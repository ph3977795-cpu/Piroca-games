--[[
    Neymar Hub | TPS Street Soccer
    FULL HUB + Controles Xbox + Reach 35
]]

local ok, result = pcall(function()
    return loadstring(game:HttpGet("https://sirius.menu/rayfield"))()
end)
if not ok or not result then return end

local Window = result:CreateWindow({
    Name = "Neymar Hub | Pro",
    KeySystem = false
})

local Players = game:GetService("Players")
local Workspace = game:GetService("Workspace")
local UserInputService = game:GetService("UserInputService")
local ContextActionService = game:GetService("ContextActionService")
local RunService = game:GetService("RunService")

local p = Players.LocalPlayer
local folder = Instance.new("Folder", Workspace)
folder.Name = "NeymarHubVisuals"

-- ================== VISUAL REACH ==================
local function mkBox(color)
    local pt = Instance.new("Part")
    pt.Shape = Enum.PartType.Ball
    pt.Color = color
    pt.Material = Enum.Material.ForceField
    pt.Transparency = 0.85
    pt.CanCollide = false
    pt.Anchored = true
    pt.CastShadow = false
    pt.Parent = folder
    return pt
end

local vLegL = mkBox(Color3.fromRGB(0, 255, 0))
local vLegR = mkBox(Color3.fromRGB(0, 150, 255))
local vHead = mkBox(Color3.fromRGB(255, 0, 255))
local vTorso = mkBox(Color3.fromRGB(255, 150, 0))

-- ================== CONFIGURAÇÕES ==================
local S = {
    FLeg = false, RLeg = false, FHead = false, FTorso = false,
    ReachSize = 3,
    OffsetX = 0, OffsetY = 0, OffsetZ = 0,
    Visual = false,
    
    AutoDisableReach = true,
    ReachSafe = true,
    ReachSafeDist = 70,
    Disfarce = false,
    
    AutoFollow = false, WalkSpeed = 23,
    FollowPercent = 100,
    FlyToBall = false, FlySpeed = 50,
    
    AutoGoal = false, AutoGoalRadius = 65,
    SilentAim = false,
    
    BallShape = "Ball",
    FieldTexture = false,
    AvatarTarget = "",
}

-- ================== BALL / GOAL HELPERS ==================
local function getBall()
    local vf = Workspace:FindFirstChild("ViewportFrame")
    if vf then
        local tps = vf:FindFirstChild("TPS")
        if tps and tps:IsA("BasePart") then return tps end
    end
    return Workspace.TPSSystem and Workspace.TPSSystem:FindFirstChild("TPS")
end

local cachedGoal = nil
local spawnPos = nil

local function getOpponentGoal()
    if cachedGoal and cachedGoal.Parent then return cachedGoal end
    
    local goals = {}
    for _, name in ipairs({"LGoals", "RGoals", "Goal", "GoalPart"}) do
        local c = Workspace:FindFirstChild(name)
        if c and c:IsA("BasePart") then table.insert(goals, c) end
    end
    if #goals == 0 then return nil end
    if #goals == 1 then cachedGoal = goals[1]; return cachedGoal end

    if not spawnPos then
        local hrp = p.Character and p.Character:FindFirstChild("HumanoidRootPart")
        if hrp then spawnPos = hrp.Position end
    end

    if spawnPos then
        table.sort(goals, function(a, b)
            return (a.Position - spawnPos).Magnitude > (b.Position - spawnPos).Magnitude
        end)
        cachedGoal = goals[1]
        return cachedGoal
    end
    return goals[1]
end

-- ================== HOOK (SILENT AIM) ==================
local oldNamecall
pcall(function()
    oldNamecall = hookmetamethod(game, "__namecall", newcclosure(function(self, ...)
        local method = getnamecallmethod()
        
        if S.Disfarce then return oldNamecall(self, ...) end

        if not checkcaller() and method == "FireServer" and self.Name == "Kick" then
            local args = {...}
            if S.SilentAim and #args >= 4 and typeof(args[4]) == "Vector3" then
                local goal = getOpponentGoal()
                if goal then
                    args[4] = goal.Position
                end
            end
            return oldNamecall(self, table.unpack(args))
        end
        return oldNamecall(self, ...)
    end))
end)

-- ================== AUTO GOAL ==================
local lastAutoKick = 0
local isEquipping = false

RunService.Heartbeat:Connect(function()
    if not S.AutoGoal or isEquipping or S.Disfarce then return end
    local ball = getBall()
    local goal = getOpponentGoal()
    local char = p.Character
    local hum = char and char:FindFirstChildOfClass("Humanoid")
    local hrp = char and char:FindFirstChild("HumanoidRootPart")

    if ball and goal and hum and hrp then
        local distToPlayer = (hrp.Position - ball.Position).Magnitude
        local distToGoal = (ball.Position - goal.Position).Magnitude
        
        if distToPlayer <= 15 and distToGoal <= S.AutoGoalRadius then
            if tick() - lastAutoKick > 2 then
                lastAutoKick = tick()
                isEquipping = true
                
                task.spawn(function()
                    local tool = char:FindFirstChild("Kick") or p.Backpack:FindFirstChild("Kick")
                    if tool then
                        if tool.Parent ~= char then
                            pcall(function() hum:EquipTool(tool) end)
                            task.wait(0.1)
                        end
                        if tool.Parent == char then
                            pcall(function() tool:Activate() end)
                        end
                    end
                    task.wait(0.5)
                    isEquipping = false
                end)
            end
        end
    end
end)

-- ================== CONTROLE XBOX ==================
local function handleControllerInput(actionName, inputState, inputObject)
    if inputState == Enum.UserInputState.Begin then
        if actionName == "Neymar_Left" then
            local currentlyOn = S.FLeg or S.RLeg or S.FHead or S.FTorso
            local newState = not currentlyOn
            S.FLeg = newState; S.RLeg = newState; S.FHead = newState; S.FTorso = newState
            if result and result.Notify then
                result:Notify({Title = "Reach " .. (newState and "Ligado" or "Desligado"), Content = "Setinha Esquerda", Duration = 2})
            end
        end
        
        if actionName == "Neymar_Right" then
            S.AutoFollow = not S.AutoFollow
            if result and result.Notify then
                result:Notify({Title = "Auto Seguir " .. (S.AutoFollow and "Ligado" or "Desligado"), Content = "Setinha Direita", Duration = 2})
            end
        end

        if actionName == "Neymar_Up" then
            if S.ReachSize < 35 then
                S.ReachSize = S.ReachSize + 1
                if result and result.Notify then
                    result:Notify({Title = "Reach Aumentado", Content = "Tamanho atual: " .. S.ReachSize, Duration = 1.5})
                end
            end
        end

        if actionName == "Neymar_Down" then
            if S.ReachSize > 1 then
                S.ReachSize = S.ReachSize - 1
                if result and result.Notify then
                    result:Notify({Title = "Reach Diminuído", Content = "Tamanho atual: " .. S.ReachSize, Duration = 1.5})
                end
            end
        end
    end
    return Enum.ContextActionResult.Sink
end

ContextActionService:BindActionAtPriority("Neymar_Left", handleControllerInput, false, 3000, Enum.KeyCode.DPadLeft)
ContextActionService:BindActionAtPriority("Neymar_Right", handleControllerInput, false, 3000, Enum.KeyCode.DPadRight)
ContextActionService:BindActionAtPriority("Neymar_Up", handleControllerInput, false, 3000, Enum.KeyCode.DPadUp)
ContextActionService:BindActionAtPriority("Neymar_Down", handleControllerInput, false, 3000, Enum.KeyCode.DPadDown)

-- ================== REACH & VISUAL ==================
local isMoving = true
local stoppedTime = 0

RunService.PreSimulation:Connect(function()
    local char = p.Character
    if not char then return end
    local b = getBall()
    if not b then return end
    local hrp = char:FindFirstChild("HumanoidRootPart")
    local hum = char and char:FindFirstChildOfClass("Humanoid")
    if not hrp or not hum then return end

    local speed = hum.MoveDirection.Magnitude
    if speed > 0.1 then
        isMoving = true
        stoppedTime = 0
    else
        isMoving = false
        stoppedTime = stoppedTime + 0.1
    end

    if S.Disfarce then
        vLegL.Transparency = 1; vLegR.Transparency = 1; vHead.Transparency = 1; vTorso.Transparency = 1
        return 
    end

    local baseSize = S.ReachSize
    local ll = char:FindFirstChild("Left Leg") or char:FindFirstChild("LeftLowerLeg")
    local rl = char:FindFirstChild("Right Leg") or char:FindFirstChild("RightLowerLeg")
    local hd = char:FindFirstChild("Head")
    local tor = char:FindFirstChild("UpperTorso") or char:FindFirstChild("Torso")

    local function applyOffset(cf)
        return cf * CFrame.new(S.OffsetX, S.OffsetY, S.OffsetZ)
    end

    if ll then vLegL.Size = Vector3.new(baseSize, baseSize, baseSize); vLegL.CFrame = applyOffset(ll.CFrame) end
    if rl then vLegR.Size = Vector3.new(baseSize, baseSize, baseSize); vLegR.CFrame = applyOffset(rl.CFrame) end
    if hd then vHead.Size = Vector3.new(baseSize, baseSize, baseSize); vHead.CFrame = applyOffset(hd.CFrame) end
    if tor then vTorso.Size = Vector3.new(baseSize, baseSize, baseSize); vTorso.CFrame = applyOffset(tor.CFrame) end

    local distToBall = (hrp.Position - b.Position).Magnitude
    local canReach = true

    if S.AutoDisableReach and not isMoving and stoppedTime > 1.5 then canReach = false end
    if S.ReachSafe and distToBall > S.ReachSafeDist then canReach = false end

    local function inBox(box, ball)
        local v = box.CFrame:PointToObjectSpace(ball.Position)
        local s = box.Size * 0.5
        return math.abs(v.X) <= s.X and math.abs(v.Y) <= s.Y and math.abs(v.Z) <= s.Z
    end

    if canReach then
        if S.FLeg and inBox(vLegL, b) and ll then
            pcall(firetouchinterest, ll, b, 0); pcall(firetouchinterest, ll, b, 1)
        end
        if S.RLeg and inBox(vLegR, b) and rl then
            pcall(firetouchinterest, rl, b, 0); pcall(firetouchinterest, rl, b, 1)
        end
        if S.FHead and inBox(vHead, b) and hd then
            pcall(firetouchinterest, hd, b, 0); pcall(firetouchinterest, hd, b, 1)
        end
        if S.FTorso and inBox(vTorso, b) and tor then
            pcall(firetouchinterest, tor, b, 0); pcall(firetouchinterest, tor, b, 1)
        end
    end
end)

-- ================== MOVEMENT & VISUAL LOOP ==================
RunService.Heartbeat:Connect(function()
    local char = p.Character
    local hum = char and char:FindFirstChildOfClass("Humanoid")
    if not hum then return end
    local b = getBall()
    local hrp = char:FindFirstChild("HumanoidRootPart")

    if S.Disfarce then
        hum.WalkSpeed = 16
        return
    end

    if b and b:IsA("Part") then
        if S.BallShape == "Ball" then b.Shape = Enum.PartType.Ball
        elseif S.BallShape == "Block" then b.Shape = Enum.PartType.Block
        elseif S.BallShape == "Cylinder" then b.Shape = Enum.PartType.Cylinder
        elseif S.BallShape == "Wedge" then b.Shape = Enum.PartType.Wedge end
    end

    if S.FlyToBall and b and hrp and b.Position.Y > hrp.Position.Y + 5 then
        local dir = (b.Position - hrp.Position).Unit
        hrp.Velocity = Vector3.new(dir.X * S.FlySpeed, (dir.Y * S.FlySpeed) + 10, dir.Z * S.FlySpeed)
        hum:ChangeState(Enum.HumanoidStateType.Physics)
    end

    if S.AutoFollow and b then
        hum:MoveTo(b.Position)
        hum.WalkSpeed = (23 * (S.FollowPercent / 100))
    elseif not S.AutoFollow and not S.Disfarce then
        hum.WalkSpeed = S.WalkSpeed
    end

    if S.Visual and not S.Disfarce then
        vLegL.Transparency = S.FLeg and 0.85 or 1
        vLegR.Transparency = S.RLeg and 0.85 or 1
        vHead.Transparency = S.FHead and 0.85 or 1
        vTorso.Transparency = S.FTorso and 0.85 or 1
    else
        vLegL.Transparency = 1
        vLegR.Transparency = 1
        vHead.Transparency = 1
        vTorso.Transparency = 1
    end
end)

-- ================== AVATAR STEALER ==================
local function stealAvatar(username)
    task.spawn(function()
        local char = p.Character or p.CharacterAdded:Wait()
        local success, userId = pcall(function() return Players:GetUserIdFromNameAsync(username) end)
        if not success or not userId then return end

        for _, child in ipairs(char:GetChildren()) do
            if child:IsA("Accessory") or child:IsA("Shirt") or child:IsA("Pants") or child:IsA("BodyColors") or child:IsA("CharacterMesh") then
                child:Destroy()
            end
        end

        local success2, appearance = pcall(function()
            return Players:GetCharacterAppearanceAsync(userId)
        end)

        if success2 and appearance then
            for _, child in ipairs(appearance:GetChildren()) do
                if child:IsA("Accessory") or child:IsA("Shirt") or child:IsA("Pants") or child:IsA("BodyColors") then
                    child:Clone().Parent = char
                end
            end
            appearance:Destroy()
            result:Notify({Title = "Avatar", Content = "Avatar de " .. username .. " aplicado!", Duration = 4})
        end
    end)
end

-- ================== TEXTURAS ==================
local grassTex = "rbxassetid://9120386436"
local function toggleFieldTexture(enable)
    if enable then
        for _, v in ipairs(Workspace:GetDescendants()) do
            if v:IsA("BasePart") and (v.Name:lower():find("baseplate") or v.Name:lower():find("ground") or v.Name:lower():find("field") or v.Name:lower():find("pitch")) then
                if not v:FindFirstChild("NeymarFieldTex") then
                    local tex = Instance.new("Texture")
                    tex.Name = "NeymarFieldTex"
                    tex.Texture = grassTex
                    tex.Face = Enum.NormalId.Top
                    tex.StudsPerTileU = 20
                    tex.StudsPerTileV = 20
                    tex.Parent = v
                end
            end
        end
    else
        for _, v in ipairs(Workspace:GetDescendants()) do
            local tex = v:FindFirstChild("NeymarFieldTex")
            if tex then tex:Destroy() end
        end
    end
end

-- ================== UI MENU ==================
local homeTab = Window:CreateTab("Home", nil)
homeTab:CreateParagraph({Title = "Info", Content = "Neymar Hub (PRO)\nSetinha Esq = Reach ON/OFF\nSetinha Dir = Follow ON/OFF\nSetinha Cima/Baixo = Tamanho do Reach (1-35)"})

local chuteTab = Window:CreateTab("Chute", nil)
chuteTab:CreateSection("Teleguiado (Desativado)")
chuteTab:CreateToggle({
    Name = "⚽ Hook de Chute (LB/RT)",
    CurrentValue = false,
    Callback = function(v) S.SilentAim = v end
})
chuteTab:CreateToggle({
    Name = "Auto Gol (Na Área)",
    CurrentValue = false,
    Callback = function(v) S.AutoGoal = v end
})
chuteTab:CreateSlider({
    Name = "Raio da Área",
    Range = {20, 200}, Increment = 5, CurrentValue = 65,
    Callback = function(v) S.AutoGoalRadius = v end
})

local reachTab = Window:CreateTab("Reach", nil)
reachTab:CreateToggle({Name = "Mostrar Visual (Transparente)", CurrentValue = false, Callback = function(v) S.Visual = v end})
reachTab:CreateSlider({Name = "Tamanho do Reach", Range = {1, 35}, Increment = 1, CurrentValue = 3, Callback = function(v) S.ReachSize = v end})
reachTab:CreateSection("Ajuste de Posição (Offset)")
reachTab:CreateSlider({Name = "Frente / Trás (Z)", Range = {-35, 35}, Increment = 1, CurrentValue = 0, Callback = function(v) S.OffsetZ = v end})
reachTab:CreateSlider({Name = "Cima / Baixo (Y)", Range = {-35, 35}, Increment = 1, CurrentValue = 0, Callback = function(v) S.OffsetY = v end})
reachTab:CreateSlider({Name = "Lados (X)", Range = {-35, 35}, Increment = 1, CurrentValue = 0, Callback = function(v) S.OffsetX = v end})

reachTab:CreateSection("Proteções (Anti-Ban)")
reachTab:CreateToggle({Name = "Auto Desligar Reach (Parado)", CurrentValue = true, Callback = function(v) S.AutoDisableReach = v end})
reachTab:CreateToggle({Name = "Reach Safe (Distância)", CurrentValue = true, Callback = function(v) S.ReachSafe = v end})
reachTab:CreateSlider({Name = "Reach Safe Distância", Range = {10, 70}, Increment = 5, CurrentValue = 70, Callback = function(v) S.ReachSafeDist = v end})

reachTab:CreateSection("Partes do Corpo")
reachTab:CreateToggle({Name = "Pé Esquerdo", Callback = function(v) S.FLeg = v end})
reachTab:CreateToggle({Name = "Pé Direito", Callback = function(v) S.RLeg = v end})
reachTab:CreateToggle({Name = "Cabeça", Callback = function(v) S.FHead = v end})
reachTab:CreateToggle({Name = "Peito", Callback = function(v) S.FTorso = v end})

local helpersTab = Window:CreateTab("Helpers", nil)
helpersTab:CreateSection("Seguir Bola")
helpersTab:CreateToggle({Name = "Auto Andar atrás da bola", CurrentValue = false, Callback = function(v) S.AutoFollow = v end})
helpersTab:CreateDropdown({
    Name = "Porcentagem de Seguimento",
    Options = {"15%", "25%", "35%", "45%", "55%", "65%", "75%", "85%", "95%", "100%"},
    CurrentOption = {"100%"},
    MultipleOptions = false,
    Callback = function(opt)
        local val = tonumber(opt[1]:gsub("%%", ""))
        if val then S.FollowPercent = val end
    end
})
helpersTab:CreateSlider({Name = "WalkSpeed (Manual)", Range = {16, 60}, Increment = 1, CurrentValue = 23, Callback = function(v) S.WalkSpeed = v end})

helpersTab:CreateSection("Voo Suave")
helpersTab:CreateToggle({Name = "Personagem Voa pra Bola", CurrentValue = false, Callback = function(v) S.FlyToBall = v end})
helpersTab:CreateSlider({Name = "FlySpeed", Range = {10, 200}, Increment = 5, CurrentValue = 50, Callback = function(v) S.FlySpeed = v end})

helpersTab:CreateSection("Disfarce / Panic")
helpersTab:CreateToggle({
    Name = "🕵️ Modo Disfarce (Desliga Tudo)",
    CurrentValue = false,
    Callback = function(v) 
        S.Disfarce = v
        if v then
            vLegL.Transparency = 1; vLegR.Transparency = 1; vHead.Transparency = 1; vTorso.Transparency = 1
        end
    end
})

local visualTab = Window:CreateTab("Visual", nil)
visualTab:CreateSection("Campo")
visualTab:CreateToggle({Name = "Textura no Chão (Grama)", CurrentValue = false, Callback = function(v) toggleFieldTexture(v) end})
visualTab:CreateSection("Bola")
visualTab:CreateDropdown({
    Name = "Mudar Forma da Bola",
    Options = {"Ball", "Block", "Cylinder", "Wedge"},
    CurrentOption = {"Ball"},
    MultipleOptions = false,
    Callback = function(opt) S.BallShape = opt[1] end
})

local avatarTab = Window:CreateTab("Avatar", nil)
avatarTab:CreateInput({
    Name = "Username",
    PlaceholderText = "Digite o username",
    RemoveTextAfterFocusLost = false,
    Callback = function(txt) S.AvatarTarget = txt end
})
avatarTab:CreateButton({
    Name = "Steal Avatar",
    Callback = function()
        if S.AvatarTarget ~= "" then stealAvatar(S.AvatarTarget) end
    end
})
