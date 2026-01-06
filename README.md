-- LocalScript | Coloque em StarterPlayerScripts ou StarterGui/PlayerGui
-- Requisitos: Dear-ReGui carregado

--// Serviços
local Players = game:GetService("Players")
local RunService = game:GetService("RunService")
local UserInputService = game:GetService("UserInputService")
local TweenService = game:GetService("TweenService")
local HttpService = game:GetService("HttpService")
local SoundService = game:GetService("SoundService")

local LocalPlayer = Players.LocalPlayer
local PlayerGui = LocalPlayer:WaitForChild("PlayerGui")
local character, humanoid, rootPart

--// Carrega ReGui
local success, ReGui = pcall(function()
    return loadstring(game:HttpGet("https://raw.githubusercontent.com/depthso/Dear-ReGui/refs/heads/main/ReGui.lua"))()
end)
if not success or type(ReGui) ~= "table" then
    warn("ReGui não pôde ser carregado.")
    return
end

--// Estado
local state = {
    noclip = false,
    noclipLoopRunning = false,
    noclipMap = {},
    speed = 16,
    jump = 50,
    origSpeed = nil,
    origJump = nil,
    useJumpPower = true,
    smoothTransition = true,
    sprintMultiplier = 1.8,
    sprintActive = false,
    bunnyhop = false,
    doubleJump = false,
    doubleJumpCount = 0,
    doubleJumpMax = 1,
    glide = false,
    fly = false,
    flySpeed = 50,
    presetsFile = "jhonadev139_presets.json"
}

--// Utilitários
local function safeWriteFile(name, content)
    local ok, err = pcall(function() writefile(name, content) end)
    return ok, err
end

local function safeReadFile(name)
    if not isfile(name) then return nil end
    local ok, content = pcall(function() return readfile(name) end)
    if ok then return content else return nil end
end

local function ensureCharacterRefs()
    character = LocalPlayer.Character or LocalPlayer.CharacterAdded:Wait()
    humanoid = character:FindFirstChildOfClass("Humanoid")
    rootPart = character:FindFirstChild("HumanoidRootPart") or character:FindFirstChild("Torso") or character:FindFirstChild("UpperTorso")
    if humanoid then
        state.useJumpPower = humanoid.JumpPower ~= nil
    end
end

--// NOC L I P
local noclipConnections = {}
local function startNoclip()
    if state.noclipLoopRunning then return end
    state.noclipLoopRunning = true
    state.noclip = true
    state.noclipMap = {}

    local conn
    conn = RunService.Stepped:Connect(function()
        if not state.noclip then
            if conn then conn:Disconnect() end
            state.noclipLoopRunning = false
            return
        end
        if not character or not character.Parent then return end
        for _, part in ipairs(character:GetDescendants()) do
            if part:IsA("BasePart") then
                local ok, anchored = pcall(function() return part.Anchored end)
                if ok and not anchored then
                    local ok2, locked = pcall(function() return part.Locked end)
                    if ok2 and not locked then
                        if state.noclipMap[part] == nil then
                            local ok3, can = pcall(function() return part.CanCollide end)
                            state.noclipMap[part] = (ok3 and can) and true or false
                        end
                        local ok4, canNow = pcall(function() return part.CanCollide end)
                        if ok4 and canNow then
                            pcall(function() part.CanCollide = false end)
                        end
                    end
                end
            end
        end
    end)
    table.insert(noclipConnections, conn)
end

local function stopNoclip()
    state.noclip = false
    state.noclipLoopRunning = false
    for _, conn in ipairs(noclipConnections) do
        if conn and conn.Disconnect then
            conn:Disconnect()
        end
    end
    noclipConnections = {}
    for part, original in pairs(state.noclipMap) do
        if part and part.Parent and type(original) == "boolean" then
            pcall(function() part.CanCollide = original end)
        end
    end
    state.noclipMap = {}
end

--// WALK SPEED & JUMP
local function applyWalkSpeed(target)
    if humanoid then
        if not state.origSpeed then state.origSpeed = humanoid.WalkSpeed end
        if state.smoothTransition then
            local tween = TweenService:Create(humanoid, TweenInfo.new(0.2), {WalkSpeed = target})
            tween:Play()
        else
            humanoid.WalkSpeed = target
        end
    end
    state.speed = target
end

local function restoreWalkSpeed()
    if humanoid and state.origSpeed then
        humanoid.WalkSpeed = state.origSpeed
        state.origSpeed = nil
    end
end

local function applyJump(value)
    if humanoid then
        if state.useJumpPower then
            if not state.origJump then state.origJump = humanoid.JumpPower end
            humanoid.JumpPower = value
        else
            if not state.origJump then state.origJump = humanoid.JumpHeight end
            humanoid.JumpHeight = value
        end
        state.jump = value
    end
end

local function restoreJump()
    if humanoid and state.origJump then
        if state.useJumpPower then
            humanoid.JumpPower = state.origJump
        else
            humanoid.JumpHeight = state.origJump
        end
        state.origJump = nil
    end
end

--// FLY
local flyConnection
local function toggleFly(active)
    state.fly = active
    if flyConnection and flyConnection.Disconnect then flyConnection:Disconnect() end
    if active and rootPart then
        flyConnection = RunService.Heartbeat:Connect(function()
            if not rootPart then return end
            local moveVector = Vector3.new()
            if UserInputService:IsKeyDown(Enum.KeyCode.W) then moveVector = moveVector + workspace.CurrentCamera.CFrame.LookVector end
            if UserInputService:IsKeyDown(Enum.KeyCode.S) then moveVector = moveVector - workspace.CurrentCamera.CFrame.LookVector end
            if UserInputService:IsKeyDown(Enum.KeyCode.A) then moveVector = moveVector - workspace.CurrentCamera.CFrame.RightVector end
            if UserInputService:IsKeyDown(Enum.KeyCode.D) then moveVector = moveVector + workspace.CurrentCamera.CFrame.RightVector end
            if UserInputService:IsKeyDown(Enum.KeyCode.Space) then moveVector = moveVector + Vector3.new(0,1,0) end
            if UserInputService:IsKeyDown(Enum.KeyCode.LeftShift) then moveVector = moveVector - Vector3.new(0,1,0) end
            rootPart.CFrame = rootPart.CFrame + moveVector.Unit * state.flySpeed * RunService.Heartbeat:Wait()
        end)
    end
end

--// FUN/ TROLL
local function flingPlayer(targetPlayer)
    if not targetPlayer.Character or not targetPlayer.Character:FindFirstChild("HumanoidRootPart") then return end
    local root = targetPlayer.Character.HumanoidRootPart
    root.Velocity = Vector3.new(math.random(-100,100), 200, math.random(-100,100))
end

local function killAll()
    for _, p in ipairs(Players:GetPlayers()) do
        if p ~= LocalPlayer and p.Character and p.Character:FindFirstChild("Humanoid") then
            p.Character.Humanoid.Health = 0
        end
    end
end

local function playRandomSound()
    local sound = Instance.new("Sound", workspace)
    sound.SoundId = "rbxassetid://12222225" -- substitua por ID de áudio divertido
    sound.Volume = 5
    sound:Play()
    game.Debris:AddItem(sound, 5)
end

--// UI (Dear-ReGui)
local Window = ReGui:TabsWindow({Title = "JhonaDev139 | Troll Controls", Size = UDim2.fromOffset(500,450)})
local TabsList = {"Player","Movement","Extras","Troll","Presets"}

for _, Name in ipairs(TabsList) do
    local Tab = Window:CreateTab({Name = Name})
    if Name == "Player" then
        Tab:Checkbox({Label="Noclip (K)",Value=false,Callback=function(_,v) if v then startNoclip() else stopNoclip() end end})
        Tab:Checkbox({Label="Fly",Value=false,Callback=function(_,v) toggleFly(v) end})
    elseif Name == "Movement" then
        Tab:SliderInt({Label="Speed",Value=16,Minimum=8,Maximum=200,Callback=function(_,v) applyWalkSpeed(v) end})
        Tab:SliderInt({Label="Jump",Value=50,Minimum=20,Maximum=300,Callback=function(_,v) applyJump(v) end})
    elseif Name == "Extras" then
        Tab:Checkbox({Label="BunnyHop",Value=false,Callback=function(_,v) state.bunnyhop=v end})
        Tab:Checkbox({Label="DoubleJump",Value=false,Callback=function(_,v) state.doubleJump=v end})
        Tab:SliderInt({Label="DoubleJump Max",Value=1,Minimum=1,Maximum=3,Callback=function(_,v) state.doubleJumpMax=v end})
        Tab:Checkbox({Label="Glide",Value=false,Callback=function(_,v) state.glide=v end})
    elseif Name == "Troll" then
        Tab:Button({Text="Fling Random Player",Callback=function()
            local pl = Players:GetPlayers()
            if #pl>1 then flingPlayer(pl[math.random(1,#pl)]) end
        end})
        Tab:Button({Text="Kill All",Callback=killAll})
        Tab:Button({Text="Play Fun Sound",Callback=playRandomSound})
    elseif Name == "Presets" then
        Tab:Label({Text="Gerenciar Presets"})
        -- Presets podem ser adicionados como no seu script original
    end
end

--// Eventos
local function onCharacterAdded(char)
    character = char
    humanoid = character:WaitForChild("Humanoid",5)
    rootPart = character:WaitForChild("HumanoidRootPart",5)
end

if LocalPlayer.Character then onCharacterAdded(LocalPlayer.Character)
else LocalPlayer.CharacterAdded:Connect(onCharacterAdded) end

--// Input
UserInputService.InputBegan:Connect(function(input, processed)
    if processed then return end
    if input.KeyCode==Enum.KeyCode.K then
        if state.noclip then stopNoclip() else startNoclip() end
    end
end)

print("[JhonaDev139] Troll Script carregado. Divirta-se! 🚀")


