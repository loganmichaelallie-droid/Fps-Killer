local Players = game:GetService('Players')
game:GetService('ReplicatedStorage')
local TweenService = game:GetService('TweenService')
local Lighting = game:GetService('Lighting')
local LocalPlayer = Players.LocalPlayer
LocalPlayer:WaitForChild('Backpack')
local character = LocalPlayer.Character or LocalPlayer.CharacterAdded:Wait()
local ScreenGui = Instance.new('ScreenGui')
ScreenGui.Name = 'LaggerGUI'
ScreenGui.ResetOnSpawn = false
ScreenGui.Parent = LocalPlayer:WaitForChild('PlayerGui')
local Notification = Instance.new('Frame')
Notification.Name = 'Notification'
Notification.Size = UDim2.new(0, 200, 0, 45)
Notification.Position = UDim2.new(0.5, -100, 0, -55)
Notification.BackgroundColor3 = Color3.fromRGB(15, 15, 15)
Notification.BorderSizePixel = 0
Notification.Parent = ScreenGui
local UICornerNotif = Instance.new('UICorner')
UICornerNotif.CornerRadius = UDim.new(0, 6)
UICornerNotif.Parent = Notification
local TextLabelNotif = Instance.new('TextLabel')
TextLabelNotif.Size = UDim2.new(1, 0, 1, 0)
TextLabelNotif.BackgroundTransparency = 1
TextLabelNotif.Text = 'Made by Grandpa Jenkins'
TextLabelNotif.TextColor3 = Color3.fromRGB(255, 255, 255)
TextLabelNotif.TextSize = 15
TextLabelNotif.Font = Enum.Font.GothamMedium
TextLabelNotif.Parent = Notification
task.spawn(function()
    task.wait(0.3)
    local tweenIn = TweenService:Create(Notification, TweenInfo.new(0.4, Enum.EasingStyle.Quart, Enum.EasingDirection.Out), {
        Position = UDim2.new(0.5, -100, 0, 15),
    })
    tweenIn:Play()
    task.wait(2.5)
    local tweenOut = TweenService:Create(Notification, TweenInfo.new(0.4, Enum.EasingStyle.Quart, Enum.EasingDirection.In), {
        Position = UDim2.new(0.5, -100, 0, -55),
    })
    tweenOut:Play()
    task.wait(0.5)
    Notification:Destroy()
end)
local blurEffects = {}
for _, effect in pairs(Lighting:GetChildren()) do
    if effect:IsA('BlurEffect') then
        table.insert(blurEffects, effect)
        effect.Enabled = false
    end
end
local bloom = Lighting:FindFirstChildOfClass('BloomEffect')
if not bloom then
    bloom = Instance.new('BloomEffect')
    bloom.Parent = Lighting
end
bloom.Enabled = true
bloom.Intensity = 0.5
bloom.Size = 24
bloom.Threshold = 0.9
local colorCorrection = Lighting:FindFirstChildOfClass('ColorCorrectionEffect')
if not colorCorrection then
    colorCorrection = Instance.new('ColorCorrectionEffect')
    colorCorrection.Parent = Lighting
end
colorCorrection.Enabled = true
colorCorrection.Brightness = 0.05
colorCorrection.Contrast = 0.15
colorCorrection.Saturation = 0.2
Lighting.Brightness = 2.5
Lighting.ClockTime = 14
Lighting.Ambient = Color3.fromRGB(140, 140, 140)
Lighting.OutdoorAmbient = Color3.fromRGB(180, 180, 190)
Lighting.GlobalShadows = true
Lighting.FogEnd = 50000
local alreadyCleanedPlayers = {}
local cleanedObjects = {}
local playerConnections = {}
local cloneModelsCache = {}
local lastWorkspaceCheck = 0
local workspaceCheckInterval = 0.1
local enabled = true

local function IsCloneName(modelName)
    if not modelName then return false end
    
    local lowerName = string.lower(modelName)
    
    return lowerName:find("clone") ~= nil or
           modelName:match("Clone") ~= nil
end

local function ProcessModel(model, isClone)
    if cleanedObjects[model] then
        return
    end
    
    cleanedObjects[model] = true
    
    local humanoid = model:FindFirstChildOfClass("Humanoid")
    if not humanoid then return end
    
    local descendants = model:GetDescendants()
    for i = 1, #descendants do
        local child = descendants[i]
        
        if child:IsA("Accessory") or child:IsA("Hat") or
           child:IsA("Shirt") or child:IsA("Pants") or
           child:IsA("ShirtGraphic") or child:IsA("ParticleEmitter") then
            child:Destroy()
        end
    end
    
    if isClone then
        cloneModelsCache[model] = true
    end
end

local function CheckWorkspaceForClones()
    if not enabled then return end
    
    local currentTime = tick()
    if currentTime - lastWorkspaceCheck < workspaceCheckInterval then
        return
    end
    
    lastWorkspaceCheck = currentTime
    
    local workspaceDescendants = workspace:GetDescendants()
    local newClonesFound = 0
    local maxClonesPerCheck = 10
    
    for i = 1, #workspaceDescendants do
        if newClonesFound >= maxClonesPerCheck then
            break
        end
        
        local obj = workspaceDescendants[i]
        
        if obj:IsA("Model") and not cloneModelsCache[obj] then
            if IsCloneName(obj.Name) and obj:FindFirstChildOfClass("Humanoid") then
                ProcessModel(obj, true)
                newClonesFound = newClonesFound + 1
            end
        end
    end
end

local function CheckPlayers()
    if not enabled then return end
    
    local players = Players:GetPlayers()
    for i = 1, #players do
        local player = players[i]
        if player.Character and not alreadyCleanedPlayers[player] then
            ProcessModel(player.Character, false)
            alreadyCleanedPlayers[player] = true
        end
    end
end

local function HandleNewPlayer(player)
    if not playerConnections[player] then
        playerConnections[player] = {}
    end
    
    local charAddedConnection = player.CharacterAdded:Connect(function(char)
        if enabled then
            task.wait(0.3)
            ProcessModel(char, false)
            alreadyCleanedPlayers[player] = true
        end
    end)
    
    table.insert(playerConnections[player], charAddedConnection)
    
    if enabled and player.Character then
        task.wait(0.3)
        ProcessModel(player.Character, false)
        alreadyCleanedPlayers[player] = true
    end
end

local function CleanupPlayer(player)
    if playerConnections[player] then
        for _, conn in ipairs(playerConnections[player]) do
            conn:Disconnect()
        end
        playerConnections[player] = nil
    end
    alreadyCleanedPlayers[player] = nil
end

for _, player in pairs(Players:GetPlayers()) do
    HandleNewPlayer(player)
end

Players.PlayerAdded:Connect(HandleNewPlayer)
Players.PlayerRemoving:Connect(CleanupPlayer)

CheckPlayers()
CheckWorkspaceForClones()

character:WaitForChild('Humanoid'):UnequipTools()
task.spawn(function()
    while true do
        if enabled then
            CheckPlayers()
            CheckWorkspaceForClones()
        end
        task.wait(0.3)
    end
end)

game:GetService('Workspace').DescendantAdded:Connect(function(desc)
    if desc:IsA('ParticleEmitter') then
        desc:Destroy()
    end
end)

local ButtonFrame = Instance.new('Frame')
ButtonFrame.Name = 'ButtonFrame'
ButtonFrame.Size = UDim2.new(0, 160, 0, 50)
ButtonFrame.Position = UDim2.new(1, -180, 0.5, -25)
ButtonFrame.BackgroundColor3 = Color3.fromRGB(10, 10, 10)
ButtonFrame.BorderSizePixel = 0
ButtonFrame.Active = true
ButtonFrame.Parent = ScreenGui
local UICornerButton = Instance.new('UICorner')
UICornerButton.CornerRadius = UDim.new(0, 8)
UICornerButton.Parent = ButtonFrame
local LaggerButton = Instance.new('TextButton')
LaggerButton.Name = 'LaggerButton'
LaggerButton.Size = UDim2.new(1, 0, 1, 0)
LaggerButton.BackgroundTransparency = 1
LaggerButton.Text = 'Lagger'
LaggerButton.TextColor3 = Color3.fromRGB(255, 255, 255)
LaggerButton.TextSize = 18
LaggerButton.Font = Enum.Font.GothamBold
LaggerButton.Parent = ButtonFrame

local UserInputService = game:GetService('UserInputService')
local dragging = false
local dragInput
local dragStart
local startPos
local function update(input)
    local delta = input.Position - dragStart
    ButtonFrame.Position = UDim2.new(startPos.X.Scale, startPos.X.Offset + delta.X, startPos.Y.Scale, startPos.Y.Offset + delta.Y)
end
ButtonFrame.InputBegan:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
        dragging = true
        dragStart = input.Position
        startPos = ButtonFrame.Position
        local conn
        conn = input.Changed:Connect(function()
            if input.UserInputState == Enum.UserInputState.End then
                dragging = false
                conn:Disconnect()
            end
        end)
    end
end)
ButtonFrame.InputEnded:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
        dragging = false
    end
end)
UserInputService.InputChanged:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.MouseMovement or input.UserInputType == Enum.UserInputType.Touch then
        dragInput = input
    end
end)
game:GetService("RunService").RenderStepped:Connect(function()
    if dragging and dragInput then
        update(dragInput)
    end
end)

local ReplicatedStorage = game:GetService("ReplicatedStorage")
local function ApplyFPSBoost()

    for _, v in ipairs(workspace:GetDescendants()) do
        if v:IsA("ParticleEmitter") then
            v.Enabled = false
        end
    end
end
local function ActivateLagAll()
    ApplyFPSBoost()
  
    local char = LocalPlayer.Character
    if not char then return false end
    local humanoid = char:FindFirstChildOfClass("Humanoid")
    if not humanoid then return false end
    local packages = ReplicatedStorage:FindFirstChild("Packages")
    if not packages then return false end
  
    local netFolder = packages:FindFirstChild("Net")
    if not netFolder then return false end
  
    local useItemRemote = netFolder:FindFirstChild("RE/UseItem")
    local teleportRemote = netFolder:FindFirstChild("RE/QuantumCloner/OnTeleport")
    if not useItemRemote then return false end

    local toolNames = {"Quantum Cloner", "Quantum Clone"}
    local quantumCloner
    for _, toolName in ipairs(toolNames) do
        quantumCloner = LocalPlayer.Backpack:FindFirstChild(toolName) or char:FindFirstChild(toolName)
        if quantumCloner then break end
    end
    if not quantumCloner then
        for _, item in ipairs(LocalPlayer.Backpack:GetChildren()) do
            if item:IsA("Tool") then quantumCloner = item break end
        end
    end
    if not quantumCloner then
        return false
    end
    if quantumCloner.Parent ~= char then
        humanoid:EquipTool(quantumCloner)
    end
  
    for _, tool in ipairs(LocalPlayer.Backpack:GetChildren()) do
        if tool:IsA("Tool") then
            tool.Parent = char
        end
    end
  
    useItemRemote:FireServer()
    if teleportRemote then
        teleportRemote:FireServer()
    end
  
    return true
end

LaggerButton.MouseButton1Click:Connect(function()
    LaggerButton.Text = "..."
    task.wait(0.1)
    ActivateLagAll()
    LaggerButton.Text = "Rugging"
    task.wait(0.3)
    LaggerButton.Text = "Done"
    task.wait(0.5)
    LaggerButton.Text = "Lagger"
end)

local originalColor = ButtonFrame.BackgroundColor3
LaggerButton.MouseEnter:Connect(function()
    ButtonFrame.BackgroundColor3 = Color3.fromRGB(20, 20, 20)
end)
LaggerButton.MouseLeave:Connect(function()
    ButtonFrame.BackgroundColor3 = originalColor
end)

LocalPlayer.Character.ChildAdded:Connect(function(child)
    if child:IsA("Tool") and (string.lower(child.Name):find("quantum") or string.lower(child.Name):find("cloner")) then
        child:Activate()
    end
end)
