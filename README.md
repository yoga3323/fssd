--[[Painel ESP/Aimbot móvel, ESP: Highlight vermelho, nome/vida; Aimbot: mira gruda na cabeça se parte do corpo entrar no círculo central]]--

local Pl=game:GetService("Players")local Us=game:GetService("UserInputService")local Rs=game:GetService("RunService")local lp=Pl.LocalPlayer
local cam=workspace.CurrentCamera
local crad,cth=70,3
local sg=Instance.new("ScreenGui")sg.Name="P"sg.ResetOnSpawn=false;sg.Parent=lp:WaitForChild("PlayerGui")
local p=Instance.new("Frame")p.Size=UDim2.new(0,220,0,110)p.Position=UDim2.new(0,20,0,20)p.BackgroundColor3=Color3.fromRGB(35,35,35)p.BorderSizePixel=0;p.Active=true;p.Parent=sg
local t=Instance.new("TextLabel")t.Size=UDim2.new(1,0,0,30)t.Text="Painel"t.Font=Enum.Font.SourceSansBold;t.TextSize=22;t.TextColor3=Color3.new(1,1,1)t.BackgroundTransparency=1;t.Parent=p
local b1=Instance.new("TextButton")b1.Size=UDim2.new(0.86,0,0.28,0)b1.Position=UDim2.new(0.07,0,0.38,0)b1.Text="ESP"b1.Font=Enum.Font.SourceSansBold;b1.TextSize=18;b1.TextColor3=Color3.new(1,1,1)b1.BackgroundColor3=Color3.fromRGB(0,170,0)b1.Parent=p
local b2=Instance.new("TextButton")b2.Size=UDim2.new(0.86,0,0.28,0)b2.Position=UDim2.new(0.07,0,0.70,0)b2.Text="Aimbot"b2.Font=Enum.Font.SourceSansBold;b2.TextSize=18;b2.TextColor3=Color3.new(1,1,1)b2.BackgroundColor3=Color3.fromRGB(0,170,0)b2.Parent=p
local circ=Drawing.new("Circle")circ.Position=Vector2.new(cam.ViewportSize.X/2,cam.ViewportSize.Y/2)circ.Radius=crad;circ.Thickness=cth;circ.Color=Color3.fromRGB(0,255,0)circ.Transparency=0.6;circ.Filled=false;circ.Visible=false
local ab,aim,esp=false,false,false

b2.MouseButton1Click:Connect(function()ab=not ab
    if ab then b2.Text="Aimbot:ON"b2.BackgroundColor3=Color3.fromRGB(170,0,0)circ.Visible=true
    else b2.Text="Aimbot"b2.BackgroundColor3=Color3.fromRGB(0,170,0)circ.Visible=false;aim=false end
end)
b1.MouseButton1Click:Connect(function()esp=not esp
    if esp then b1.Text="ESP:ON"b1.BackgroundColor3=Color3.fromRGB(170,0,0)
    else b1.Text="ESP"b1.BackgroundColor3=Color3.fromRGB(0,170,0)
        for _,pl in ipairs(Pl:GetPlayers())do if pl~=lp and pl.Character then
            if pl.Character:FindFirstChild("Highlight")then pl.Character.Highlight:Destroy()end
            if pl.Character:FindFirstChild("ESP_Billboard")then pl.Character.ESP_Billboard:Destroy()end
        end end
    end
end)
local function cESP(pl)
    if pl==lp or not esp or not pl.Character or not pl.Character:FindFirstChild("HumanoidRootPart")then return end
    if not pl.Character:FindFirstChild("Highlight")then local h=Instance.new("Highlight")h.Adornee=pl.Character;h.FillColor=Color3.fromRGB(255,0,0)h.OutlineColor=h.FillColor;h.DepthMode=Enum.HighlightDepthMode.AlwaysOnTop;h.Parent=pl.Character end
    if not pl.Character:FindFirstChild("ESP_Billboard")then
        local bb=Instance.new("BillboardGui")bb.Name="ESP_Billboard"bb.Adornee=pl.Character.HumanoidRootPart;bb.Size=UDim2.new(0,200,0,60)bb.StudsOffset=Vector3.new(0,3,0)bb.AlwaysOnTop=true;bb.Parent=pl.Character
        local n=Instance.new("TextLabel")n.Size=UDim2.new(1,0,0.5,0)n.BackgroundTransparency=1;n.Text=pl.Name;n.TextColor3=Color3.new(1,0,0)n.TextStrokeTransparency=0.5;n.Font=Enum.Font.SourceSansBold;n.TextScaled=true;n.Parent=bb
        local h=Instance.new("TextLabel")h.Size=UDim2.new(1,0,0.5,0)h.Position=UDim2.new(0,0,0.5,0)h.BackgroundTransparency=1;h.Text=""h.TextColor3=Color3.new(1,0.2,0.2)h.TextStrokeTransparency=0.5;h.Font=Enum.Font.SourceSansBold;h.TextScaled=true;h.Parent=bb
        local function uh()if pl.Character and pl.Character:FindFirstChild("Humanoid")then local hu=pl.Character.Humanoid;h.Text=string.format("Vida:%d/%d",math.floor(hu.Health),math.floor(hu.MaxHealth))end end
        uh()if pl.Character:FindFirstChild("Humanoid")then pl.Character.Humanoid.HealthChanged:Connect(uh)end
    end
end
local function uAll()
    if esp then for _,pl in ipairs(Pl:GetPlayers())do if pl~=lp then cESP(pl)end end end
end
Pl.PlayerAdded:Connect(function(pl)pl.CharacterAdded:Connect(function()wait(1)uAll()end)end)
Pl.PlayerRemoving:Connect(function(pl)
    if pl.Character then
        if pl.Character:FindFirstChild("Highlight")then pl.Character.Highlight:Destroy()end
        if pl.Character:FindFirstChild("ESP_Billboard")then pl.Character.ESP_Billboard:Destroy()end
    end
end)
for _,pl in ipairs(Pl:GetPlayers())do if pl~=lp then pl.CharacterAdded:Connect(function()wait(1)uAll()end)end end
Rs.RenderStepped:Connect(function()if esp then uAll()end end)

local function w2s(pos)local sp,on=cam:WorldToViewportPoint(pos)return Vector2.new(sp.X,sp.Y),on end
local function closest()
    local ch,md=nil,crad
    for _,pl in ipairs(Pl:GetPlayers())do if pl~=lp and pl.Character and pl.Character:FindFirstChild("Head")then
        for _,pt in ipairs(pl.Character:GetChildren())do
            if pt:IsA("BasePart")then local sp,on=w2s(pt.Position)
                if on then local d=(sp-circ.Position).Magnitude
                    if d<=crad and d<md then md=d;ch=pl.Character.Head end
                end
            end
        end
    end end
    return ch
end
Us.InputBegan:Connect(function(i)if ab and i.UserInputType==Enum.UserInputType.MouseButton2 then aim=true end end)
Us.InputEnded:Connect(function(i)if i.UserInputType==Enum.UserInputType.MouseButton2 then aim=false end end)
Rs.RenderStepped:Connect(function()
    if ab then circ.Position=Vector2.new(cam.ViewportSize.X/2,cam.ViewportSize.Y/2)
        if aim then local h=closest()if h then cam.CFrame=CFrame.new(cam.CFrame.Position,h.Position)end end
    end
end)
local drg,drgI,ds,sp=false
p.InputBegan:Connect(function(i)
    if i.UserInputType==Enum.UserInputType.MouseButton1 then drg=true;ds=i.Position;sp=p.Position
        i.Changed:Connect(function()if i.UserInputState==Enum.UserInputState.End then drg=false end end)
    end
end)
p.InputChanged:Connect(function(i)if i.UserInputType==Enum.UserInputType.MouseMovement then drgI=i end end)
Us.InputChanged:Connect(function(i)if drg and i==drgI then local d=i.Position-ds;p.Position=UDim2.new(sp.X.Scale,sp.X.Offset+d.X,sp.Y.Scale,sp.Y.Offset+d.Y)end end)
