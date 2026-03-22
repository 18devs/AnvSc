-- ANV HUB ULTRA

local player = game.Players.LocalPlayer
local UIS = game:GetService("UserInputService")
local TweenService = game:GetService("TweenService")
local players = game:GetService("Players")

-- 🔊 SONIDO
local clickSound = Instance.new("Sound")
clickSound.SoundId = "rbxassetid://12221967"
clickSound.Volume = 1
clickSound.Parent = game.SoundService

-- 🧩 HELPER
local function new(c,p)
    local o = Instance.new(c)
    for i,v in pairs(p) do o[i]=v end
    return o
end

-- GUI
local gui = new("ScreenGui",{Parent=player.PlayerGui,ResetOnSpawn=false})

local main = new("Frame",{
    Parent=gui,
    Size=UDim2.new(0,420,0,260),
    Position=UDim2.new(0.5,-210,0.5,-130),
    BackgroundColor3=Color3.fromRGB(20,20,20)
})
new("UICorner",{Parent=main})

-- ANIMACIÓN ENTRADA
main.Size = UDim2.new(0,0,0,0)
TweenService:Create(main,TweenInfo.new(0.4),{
    Size=UDim2.new(0,420,0,260)
}):Play()

-- TOP
local top = new("Frame",{Parent=main,Size=UDim2.new(1,0,0,30),BackgroundColor3=Color3.fromRGB(30,30,30)})
new("UICorner",{Parent=top})

new("TextLabel",{
    Parent=top,Size=UDim2.new(1,-30,1,0),
    BackgroundTransparency=1,Text="Anv Hub",
    TextColor3=Color3.new(1,1,1),Font=Enum.Font.GothamBold
})

new("TextButton",{
    Parent=top,Size=UDim2.new(0,30,1,0),
    Position=UDim2.new(1,-30,0,0),
    Text="X",BackgroundColor3=Color3.fromRGB(200,50,50)
}).MouseButton1Click:Connect(function()
    clickSound:Play()
    gui:Destroy()
end)

-- SIDEBAR
local sidebar = new("Frame",{Parent=main,Size=UDim2.new(0,110,1,-30),Position=UDim2.new(0,0,0,30),BackgroundColor3=Color3.fromRGB(25,25,25)})
local content = new("Frame",{Parent=main,Size=UDim2.new(1,-110,1,-30),Position=UDim2.new(0,110,0,30)})

local tabs = {}

local function createTab(name)
    local btn = new("TextButton",{Parent=sidebar,Size=UDim2.new(1,0,0,40),Text=name,BackgroundColor3=Color3.fromRGB(35,35,35)})
    new("UICorner",{Parent=btn})

    local frame = new("Frame",{Parent=content,Size=UDim2.new(1,0,1,0),Visible=false})
    tabs[name]=frame

    btn.MouseButton1Click:Connect(function()
        clickSound:Play()
        for _,v in pairs(tabs) do v.Visible=false end
        frame.Visible=true
    end)

    return frame
end

local aimbotTab = createTab("Aimbot")
local visualTab = createTab("Visuals")
tabs["Aimbot"].Visible=true

-- 🔘 TOGGLE
local function createToggle(parent,text,callback,y)
    local btn = new("TextButton",{
        Parent=parent,
        Size=UDim2.new(0,180,0,40),
        Position=UDim2.new(0,10,0,y),
        Text=text..": OFF",
        BackgroundColor3=Color3.fromRGB(40,40,40)
    })
    new("UICorner",{Parent=btn})

    local state=false
    btn.MouseButton1Click:Connect(function()
        clickSound:Play()

        state=not state
        btn.Text=text..": "..(state and "ON" or "OFF")

        -- animación
        TweenService:Create(btn,TweenInfo.new(0.2),{
            BackgroundColor3 = state and Color3.fromRGB(0,170,255) or Color3.fromRGB(40,40,40)
        }):Play()

        callback(state)
    end)
end

-- 🎯 AIMBOT (link externo)
local loaded=false
createToggle(aimbotTab,"Load Aimbot",function(v)
    if v and not loaded then
        loaded=true
        loadstring(game:HttpGet("https://raw.githubusercontent.com/nexuscripts/DUELS-Murders-vs-Sheriffs/refs/heads/main/Aimbot.lua"))()
    end
end,10)

-- 👁️ ESP CON CAJAS
local esp = false
local boxes = {}

local function createBox(plr)
    if plr==player then return end

    plr.CharacterAdded:Connect(function(char)
        repeat task.wait() until char:FindFirstChild("HumanoidRootPart")

        local box = Drawing.new("Square")
        box.Color = Color3.fromRGB(255,0,0)
        box.Thickness = 2
        box.Filled = false

        boxes[plr] = box
    end)
end

for _,p in pairs(players:GetPlayers()) do createBox(p) end
players.PlayerAdded:Connect(createBox)

game:GetService("RunService").RenderStepped:Connect(function()
    for plr,box in pairs(boxes) do
        if plr.Character and plr.Character:FindFirstChild("HumanoidRootPart") and esp then
            local hrp = plr.Character.HumanoidRootPart
            local pos,onscreen = workspace.CurrentCamera:WorldToViewportPoint(hrp.Position)

            if onscreen then
                box.Visible = true
                box.Size = Vector2.new(50,70)
                box.Position = Vector2.new(pos.X-25,pos.Y-35)
            else
                box.Visible = false
            end
        else
            box.Visible = false
        end
    end
end)

createToggle(visualTab,"ESP Box",function(v)
    esp=v
end,10)

-- 📱 DRAG
local dragging=false
local dragStart,startPos

top.InputBegan:Connect(function(input)
    if input.UserInputType==Enum.UserInputType.Touch or input.UserInputType==Enum.UserInputType.MouseButton1 then
        dragging=true
        dragStart=input.Position
        startPos=main.Position
    end
end)

UIS.InputEnded:Connect(function() dragging=false end)

UIS.InputChanged:Connect(function(input)
    if dragging then
        local delta=input.Position-dragStart
        main.Position=UDim2.new(startPos.X.Scale,startPos.X.Offset+delta.X,startPos.Y.Scale,startPos.Y.Offset+delta.Y)
    end
end)
