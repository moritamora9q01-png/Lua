-- ============================================
-- 🔥 RICK HUB | HUB ULTIMATE + ESP Z8KM + SKELETON
-- ============================================
-- Presiona G para abrir/cerrar.

do
    local player = game.Players.LocalPlayer
    if not player then
        game.Players:GetPropertyChangedSignal("LocalPlayer"):Wait()
        player = game.Players.LocalPlayer
    end
    player:WaitForChild("PlayerGui")

    local a = game:GetService("Players")
    local b = game:GetService("RunService")
    local c = game:GetService("ReplicatedStorage")
    local d = game:GetService("UserInputService")
    local e = game:GetService("TweenService")
    local f = game:GetService("Debris")
    local g = game:GetService("Workspace")
    local i = c:WaitForChild("Remotes")
    local r = player
    local s = r.Character or r.CharacterAdded:Wait()
    local t = s:WaitForChild("Humanoid")
    local u = s:WaitForChild("HumanoidRootPart")
    local y = g.CurrentCamera
    r:GetMouse()
    local z = d.TouchEnabled and not d.KeyboardEnabled

    local bgImage = "https://cdn.discordapp.com/attachments/1556410637523886082/1570272193827307621/IMG_2995.png?ex=6af67d71&is=6af52bf1&hm=21fd0fa7d3fb2726d318a0871406ca7f5928db721a75b2dc533ddb6c853da0f5&"

    -- ============================================
    -- 🔌 CARGA DE WINDUI
    -- ============================================
    local A
    local function loadWindUI()
        local success, result = pcall(function()
            return loadstring(game:HttpGet("https://github.com/Footagesus/WindUI/releases/latest/download/main.lua"))()
        end)
        if success and result then return result end
        local success2, result2 = pcall(function()
            return loadstring(game:HttpGet("https://raw.githubusercontent.com/Footagesus/WindUI/main/source.lua"))()
        end)
        if success2 and result2 then return result2 end
        return nil
    end

    A = loadWindUI()

    if not A then
        A = {
            CreateWindow = function()
                local frame = Instance.new("ScreenGui")
                frame.Name = "RICKHUB_UI"
                frame.Parent = player:WaitForChild("PlayerGui")
                local main = Instance.new("Frame", frame)
                main.Size = UDim2.new(0, 400, 0, 300)
                main.Position = UDim2.new(0.5, -200, 0.5, -150)
                main.BackgroundColor3 = Color3.fromRGB(15, 15, 15)
                main.BackgroundTransparency = 0.2
                Instance.new("UICorner", main).CornerRadius = UDim.new(0, 10)
                local stroke = Instance.new("UIStroke", main)
                stroke.Color = Color3.fromRGB(255, 0, 0)
                stroke.Thickness = 2
                local title = Instance.new("TextLabel", main)
                title.Size = UDim2.new(1, 0, 0, 40)
                title.Text = "RICK HUB"
                title.TextColor3 = Color3.fromRGB(255, 50, 50)
                title.BackgroundTransparency = 1
                title.Font = Enum.Font.GothamBold
                title.TextSize = 24
                local close = Instance.new("TextButton", main)
                close.Size = UDim2.new(0, 30, 0, 30)
                close.Position = UDim2.new(1, -35, 0, 5)
                close.Text = "X"
                close.TextColor3 = Color3.fromRGB(255, 0, 0)
                close.BackgroundTransparency = 1
                close.MouseButton1Click:Connect(function() frame:Destroy() end)
                local label = Instance.new("TextLabel", main)
                label.Size = UDim2.new(1, 0, 1, -40)
                label.Position = UDim2.new(0, 0, 0, 40)
                label.Text = "Menú RICK HUB\nPresiona G para abrir/cerrar."
                label.TextColor3 = Color3.fromRGB(200, 200, 200)
                label.BackgroundTransparency = 1
                label.TextWrapped = true
                label.Font = Enum.Font.Gotham
                label.TextSize = 16
                return {
                    frame = frame,
                    Tab = function() return {
                        Section = function() end,
                        Toggle = function() end,
                        Slider = function() end,
                        Button = function() end,
                        Input = function() return {} end,
                        Divider = function() end
                    } end,
                    ConfigManager = { CreateConfig = function() return { Register = function() end, Load = function() end, Save = function() end, Delete = function() end } end },
                    Notify = function() end,
                    Toggle = function() end,
                    SetVisible = function(v) main.Visible = v end,
                    Visible = true
                }
            end,
            Notify = function() end
        }
    end

    local B
    if A and A.CreateWindow then
        B = A:CreateWindow({
            Title = "RICK HUB | Hub",
            Icon = bgImage,
            Author = "RICK HUB",
            Folder = "RICKHUBConfig",
            Size = UDim2.fromOffset(650, 400),
            Theme = "Dark",
            BackgroundImage = bgImage,
            BackgroundTransparency = 0.35,
            Transparent = false,
            Resizable = true,
            KeyCode = Enum.KeyCode.G
        })
        if B then
            pcall(function()
                B:EditOpenButton({
                    Title = "RICK HUB | Hub",
                    Icon = bgImage,
                    CornerRadius = UDim.new(0, 16),
                    StrokeThickness = 2.5,
                    Color = ColorSequence.new(Color3.fromRGB(255, 0, 0), Color3.fromRGB(150, 0, 0)),
                    OnlyMobile = false,
                    Enabled = true,
                    Draggable = true
                })
                B:Tag({ Title = "RICK HUB", Icon = bgImage, Color = Color3.fromRGB(255, 0, 0), Radius = 13 })
            end)
        else
            B = { Tab = function() return { Section = function() end, Toggle = function() end, Slider = function() end, Button = function() end, Input = function() return {} end, Divider = function() end } end }
        end
    else
        B = { Tab = function() return { Section = function() end, Toggle = function() end, Slider = function() end, Button = function() end, Input = function() return {} end, Divider = function() end } end }
    end

    local C = B.ConfigManager
    local D = C:CreateConfig("RICKHUBConfig")
    local E
    pcall(function() E = c:WaitForChild("Remotes", 5):WaitForChild("Send", 5) end)

    local PingHistory = {}
    local MaxHistory = 10
    local G = false
    local H = 120
    I = nil

    local J
    local K
    if not z then
        J = Drawing.new("Circle")
        J.Color = Color3.fromRGB(255, 0, 0)
        J.Thickness = 1.6
        J.NumSides = 64
        J.Filled = false
        J.Transparency = 3
        J.Radius = H
        J.Visible = false
    else
        local aG = Instance.new("ScreenGui")
        aG.Name = "MobileFOV"
        aG.Parent = r:WaitForChild("PlayerGui")
        J = Instance.new("Frame")
        J.Size = UDim2.fromOffset(H * 2, H * 2)
        J.AnchorPoint = Vector2.new(0.5, 0.5)
        J.Position = UDim2.fromScale(0.5, 0.5)
        J.BackgroundTransparency = 1
        local aH = Instance.new("UICorner")
        aH.CornerRadius = UDim.new(1, 0)
        aH.Parent = J
        local aI = Instance.new("UIStroke")
        aI.Color = Color3.fromRGB(255, 0, 0)
        aI.Thickness = 2.2
        aI.Transparency = 0.1
        aI.Parent = J
        J.Parent = aG
    end

    K = Drawing.new("Line")
    K.Thickness = 1.2
    K.Color = Color3.fromRGB(255, 0, 0)
    K.Transparency = 1
    K.Visible = false

    local P = {}
    local TracerESP = {}
    local SelectedAimPart = "Head"
    local F = false

    -- ============================================
    -- 🧠 FUNCIONES AUX
    -- ============================================
    local function isCharacterReady(char)
        if not char then return false end
        local hum = char:FindFirstChildOfClass("Humanoid")
        return hum and hum.Health > 0
    end

    local function getPing()
        local aD = r:FindFirstChild("PlayerGui")
        if not aD then return 0.2 end
        local aE = aD:FindFirstChild("NetworkStats")
        if not aE then return 0.2 end
        local aF = aE:FindFirstChild("PingLabel")
        if not aF then return 0.2 end
        local aG = aF.Text
        if typeof(aG) ~= "string" then return 0.2 end
        local aH = tonumber(aG:match("%d+"))
        if not aH then return 0.2 end
        local aI = aH / 1000
        if aI < 0 or aI > 2 then aI = 0.2 end
        return aI
    end

    local function isPlayerExcluded(aD)
        for aE, aF in ipairs(P) do
            if aF ~= "" and string.find(string.lower(aD), string.lower(aF)) then return true end
        end
        return false
    end

    local function getClosestTarget()
        local aD
        local aE = H
        local aF = Vector2.new(y.ViewportSize.X / 2, y.ViewportSize.Y / 2)
        for aG, aH in ipairs(a:GetPlayers()) do
            if aH ~= r and aH.Character and isCharacterReady(aH.Character) then
                local head = aH.Character:FindFirstChild("Head")
                local aJ = aH.Character:FindFirstChild("Humanoid")
                local aK = aH.Character:FindFirstChild("HumanoidRootPart")
                if head and aJ and aJ.Health > 0 and aK then
                    local aL, aM = y:WorldToViewportPoint(head.Position)
                    if aM then
                        local aN = Vector2.new(aL.X, aL.Y)
                        local aO = (aN - aF).Magnitude
                        if aO <= H and not isPlayerExcluded(aH.Name) then
                            if aO < aE then
                                aE = aO
                                aD = aH
                            end
                        end
                    end
                end
            end
        end
        return aD
    end

    local function GetSmoothedPing()
        local Stats = game:GetService("Stats")
        local PingStats = Stats.Network.ServerStatsItem["Data Ping"]
        local pingValue = PingStats:GetValue()
        table.insert(PingHistory, pingValue)
        if #PingHistory > MaxHistory then table.remove(PingHistory, 1) end
        local sum = 0
        for _, val in ipairs(PingHistory) do sum = sum + val end
        return (sum / #PingHistory) / 1000
    end

    local aG_val = 6
    local aH_val = 0.8
    local aI_val = 150
    local aJ_val = 1
    local aK_tbl = {}
    local aL_vec = Vector3.new()

    b.Heartbeat:Connect(function()
        for aM, aN in ipairs(a:GetPlayers()) do
            if aN ~= r and aN.Character then
                local aO = aN.Character
                local aP = aO:FindFirstChild("HumanoidRootPart")
                local aQ = aO:FindFirstChild("Humanoid")
                if aP and aQ and aQ.Health > 0 then
                    aK_tbl[aN] = aK_tbl[aN] or {}
                    table.insert(aK_tbl[aN], { time = os.clock(), pos = aP.Position })
                    if #aK_tbl[aN] > aG_val then table.remove(aK_tbl[aN], 1) end
                else
                    aK_tbl[aN] = nil
                end
            end
        end
    end)
    a.PlayerRemoving:Connect(function(aM) aK_tbl[aM] = nil end)

    local function calculateVelocity(aM)
        local aN = aK_tbl[aM]
        if not aN or #aN < 2 then return Vector3.new() end
        local aO = Vector3.new()
        local aP = 0
        for aQ = 2, #aN do
            local aR = aN[aQ].time - aN[aQ - 1].time
            if aR > 0 then
                aO = aO + ((aN[aQ].pos - aN[aQ - 1].pos) / aR)
                aP = aP + 1
            end
        end
        if aP == 0 then return Vector3.new() end
        local aQ = aO / aP
        if aO.Magnitude < 10 then return aO end
        if aQ.Y > aI_val then return Vector3.new(aQ.X * 1.11, math.clamp(aQ.Y * 0.97, 0, 360), aQ.Z * 1.11) end
        return aQ
    end

    local function predictPositionAdv(aM, aN)
        if not aM then return Vector3.zero end
        local aO = aM.Parent
        local aP = aO and a:GetPlayerFromCharacter(aO)
        if not aP then return aM.Position end
        local aQ = calculateVelocity(aP) or Vector3.new()
        local aR = (getPing and getPing()) or 0.1
        if aR < 0 then aR = 0.1 end
        return aM.Position + (aQ * aR * aH_val)
    end

    -- ============================================
    -- 🔫 HOOK SILENT AIM (SIEMPRE CABEZA)
    -- ============================================
    local aM_hook
    if E and E.FireServer then
        pcall(function()
            aM_hook = hookfunction(E.FireServer, function(aN, ...)
                if aN ~= E then return aM_hook(aN, ...) end
                local aO = { ... }
                if F and aO[2] == "shoot_gun" and I then
                    local targetChar = I.Character
                    if targetChar and isCharacterReady(targetChar) then
                        local head = targetChar:FindFirstChild("Head")
                        if head and head:IsA("BasePart") then
                            local rootPart = targetChar:FindFirstChild("HumanoidRootPart")
                            local predictedPos = predictPositionAdv(head, rootPart)
                            local originPos = r.Character and r.Character:FindFirstChild("Head")
                            local origin = originPos and originPos.Position or Vector3.zero
                            aO[4] = CFrame.new(origin, predictedPos)
                            aO[5] = { [1] = { [1] = { Instance = head, Normal = Vector3.new(0, 1, 0), Position = predictedPos } } }
                            task.spawn(function()
                                local effect = Instance.new("Part")
                                effect.Size = Vector3.new(0.1, 0.1, 0.1)
                                effect.Shape = Enum.PartType.Ball
                                effect.Material = Enum.Material.Neon
                                effect.Color = Color3.fromRGB(170, 0, 255)
                                effect.CFrame = CFrame.new(predictedPos)
                                effect.Anchored = true
                                effect.CanCollide = false
                                effect.Parent = workspace
                                e:Create(effect, TweenInfo.new(0.3, Enum.EasingStyle.Back), { Size = Vector3.new(0.5, 0.5, 0.5), Transparency = 1 }):Play()
                                f:AddItem(effect, 0.4)
                            end)
                        end
                    end
                end
                return aM_hook(aN, table.unpack(aO))
            end)
        end)
    end

    -- ============================================
    -- 🖥️ RENDER LOOP SILENT AIM
    -- ============================================
    b.RenderStepped:Connect(function()
        pcall(function()
            if G then I = getClosestTarget() end
            I = ((F or G) and getClosestTarget()) or nil
            local aN = getClosestTarget()

            if J then
                if F then
                    J.Visible = true
                    if z then
                        J.Position = UDim2.fromScale(0.5, 0.5)
                        J.Size = UDim2.fromOffset(H * 2, H * 2)
                    else
                        J.Position = Vector2.new(y.ViewportSize.X / 2, y.ViewportSize.Y / 2)
                        J.Radius = H
                    end
                else
                    J.Visible = false
                end
            end

            if aN and aN.Character then
                local aO = aN.Character
                local aP = aO:FindFirstChild("Humanoid")
                local aQ = aO:FindFirstChild("Head")
                if aP and aP.Health > 0 and aQ then
                    local aR = Vector2.new(y.ViewportSize.X / 2, y.ViewportSize.Y / 2)
                    local aS = aQ.Position
                    aL_vec = aL_vec:Lerp(aS, aJ_val)
                    local aU, aV = y:WorldToViewportPoint(aL_vec)
                    if aV then
                        K.Visible = true
                        K.From = aR
                        K.To = Vector2.new(aU.X, aU.Y)
                        K.Color = Color3.fromRGB(170, 0, 255)
                        K.Thickness = 1.4
                        if not TracerESP then
                            TracerESP = {}
                            for aW = 1, 4 do
                                TracerESP[aW] = Drawing.new("Line")
                                TracerESP[aW].Color = Color3.fromRGB(170, 0, 255)
                                TracerESP[aW].Thickness = 1.3
                                TracerESP[aW].Visible = true
                            end
                        end
                        local aW = y:WorldToViewportPoint(aQ.Position + Vector3.new(0, 0.5, 0))
                        local aX = y:WorldToViewportPoint(aQ.Position - Vector3.new(0, 0.5, 0))
                        local aY = Vector2.new(aU.X, aU.Y)
                        local aZ = (aW - aX).Magnitude / 2
                        local a_ = aZ
                        local a0 = 8
                        local a1 = 25
                        a_ = math.clamp(a_, a0, a1)
                        aZ = math.clamp(aZ, a0, a1)
                        local a2 = Vector2.new(aY.X, aY.Y - aZ)
                        local a3 = Vector2.new(aY.X, aY.Y + aZ)
                        local a4 = Vector2.new(aY.X - a_, aY.Y)
                        local a5 = Vector2.new(aY.X + a_, aY.Y)
                        TracerESP[1].From, TracerESP[1].To = a2, a5
                        TracerESP[2].From, TracerESP[2].To = a5, a3
                        TracerESP[3].From, TracerESP[3].To = a3, a4
                        TracerESP[4].From, TracerESP[4].To = a4, a2
                        for a6 = 1, 4 do TracerESP[a6].Visible = true end
                    else
                        K.Visible = false
                        if TracerESP then for aW = 1, 4 do TracerESP[aW].Visible = false end end
                    end
                else
                    K.Visible = false
                    if TracerESP then for aR = 1, 4 do TracerESP[aR].Visible = false end end
                end
            else
                K.Visible = false
                if TracerESP then for aO = 1, 4 do TracerESP[aO].Visible = false end end
                aL_vec = Vector3.new()
            end
        end)
    end)

    -- ============================================
    -- 🟣 ESP Z8KM
    -- ============================================
    local ZPlayers = game:GetService("Players")
    local ZRunService = game:GetService("RunService")
    local ZCamera = workspace.CurrentCamera
    local ZLocalPlayer = ZPlayers.LocalPlayer
    local ZBackpack = ZLocalPlayer:WaitForChild("Backpack")

    local HighlightEnabled = false
    local NameESPEnabled = false
    local HideNameEnabled = false
    local EnabledSkip = false
    local NoRecoilEnabled = false
    local ItemAuraEnabled = false
    local inventoryESPEnabled = false
    local AimEnabled = false
    local LookHeadEnabled = false
    local ZFOV = 150

    local ItemAuraConnections = {}
    local WeaponRegistry = {}
    local PlayerBillboards = {}
    local PlayerConnections = {}

    local Items = game:GetService("ReplicatedStorage"):FindFirstChild("Items")
        or game:GetService("ReplicatedStorage"):FindFirstChild("Tools")
        or game:GetService("ServerStorage"):FindFirstChild("Items")

    local Counter
    pcall(function()
        for _, v in ipairs(getgc(true)) do
            if typeof(v) == "table" and rawget(v, "event") and rawget(v, "func") then
                Counter = v
                break
            end
        end
    end)

    local function netGet(...)
        if not Counter then return end
        Counter.func = (Counter.func or 0) + 1
        local getRemote = c:WaitForChild("Remotes"):WaitForChild("Get")
        return getRemote:InvokeServer(Counter.func, ...)
    end

    task.spawn(function()
        while true do
            task.wait(0.1)
            if not ItemAuraEnabled then continue end
            local Character = ZLocalPlayer.Character
            if not Character then continue end
            local DroppedItems = workspace:FindFirstChild("DroppedItems")
            if not DroppedItems then continue end
            for _, Item in next, DroppedItems:GetChildren() do
                if Item:IsA("Model") then
                    local ItemPosition = Item:GetPivot().Position
                    local CharacterPosition = Character:GetPivot().Position
                    if (ItemPosition - CharacterPosition).Magnitude < 30 then
                        if Item.Name == "Money" then
                            task.spawn(function() pcall(netGet, "pickup_dropped_item", Item) end)
                            continue
                        end
                        task.spawn(function() pcall(netGet, "pickup_dropped_item", Item) end)
                        if not ItemAuraConnections[Item] then
                            local Connection
                            Connection = ZRunService.Heartbeat:Connect(function()
                                if not Item or not Item.Parent or not Item:FindFirstChild("PickUpZone") then
                                    if Connection then Connection:Disconnect() Connection = nil end
                                    ItemAuraConnections[Item] = nil
                                    return
                                end
                                firetouchinterest(Item.PickUpZone, Character:FindFirstChild("HumanoidRootPart"), 1)
                                firetouchinterest(Item.PickUpZone, Character:FindFirstChild("HumanoidRootPart"), 0)
                            end)
                            ItemAuraConnections[Item] = Connection
                        end
                    end
                end
            end
        end
    end)

    -- ============================================
    -- 🧬 ESP BASE (Highlight + Name + Info)
    -- ============================================
    local ZESP = {}
    local function CreateESP(plr)
        if plr == ZLocalPlayer then return end
        local highlight = Instance.new("Highlight")
        highlight.FillTransparency = 0.5
        highlight.OutlineTransparency = 0
        highlight.Enabled = false
        highlight.Parent = game.CoreGui

        local name = Drawing.new("Text")
        name.Size = 10
        name.Center = true
        name.Outline = true
        name.Color = Color3.new(1, 1, 1)
        name.Visible = false
        name.Font = 3

        local info = Drawing.new("Text")
        info.Size = 9
        info.Center = true
        info.Outline = true
        info.Color = Color3.new(1, 1, 1)
        info.Visible = false
        info.Font = 3

        ZESP[plr] = { Highlight = highlight, Name = name, Info = info }
    end

    for _, p in pairs(ZPlayers:GetPlayers()) do CreateESP(p) end
    ZPlayers.PlayerAdded:Connect(CreateESP)
    ZPlayers.PlayerRemoving:Connect(function(plr)
        local data = ZESP[plr]
        if data then
            if data.Highlight then data.Highlight:Destroy() end
            if data.Name then data.Name:Remove() end
            if data.Info then data.Info:Remove() end
            ZESP[plr] = nil
        end
    end)

    ZRunService.RenderStepped:Connect(function()
        for plr, data in pairs(ZESP) do
            if plr.Character then
                local hum = plr.Character:FindFirstChildOfClass("Humanoid")
                local head = plr.Character:FindFirstChild("Head")
                local root = plr.Character:FindFirstChild("HumanoidRootPart")
                if hum and head and root and hum.Health > 0 then
                    if HighlightEnabled then
                        data.Highlight.Enabled = true
                        data.Highlight.Adornee = plr.Character
                    else
                        data.Highlight.Enabled = false
                    end
                    local hpPercent = hum.Health / hum.MaxHealth
                    data.Highlight.FillColor = Color3.fromRGB(255 * (1 - hpPercent), 255 * hpPercent, 0)
                    local posHead, visHead = ZCamera:WorldToViewportPoint(head.Position)
                    local posFoot, visFoot = ZCamera:WorldToViewportPoint(root.Position - Vector3.new(0, 3, 0))
                    if NameESPEnabled then
                        if visHead then
                            data.Name.Visible = true
                            data.Name.Text = plr.Name
                            data.Name.Position = Vector2.new(posHead.X, posHead.Y - 15)
                        else
                            data.Name.Visible = false
                        end
                        if visFoot and ZLocalPlayer.Character and ZLocalPlayer.Character:FindFirstChild("HumanoidRootPart") then
                            local dist = math.floor((ZLocalPlayer.Character.HumanoidRootPart.Position - root.Position).Magnitude)
                            data.Info.Visible = true
                            data.Info.Text = string.format("HP: %d | %dM", math.floor(hum.Health), dist)
                            data.Info.Position = Vector2.new(posFoot.X, posFoot.Y)
                        else
                            data.Info.Visible = false
                        end
                    else
                        data.Name.Visible = false
                        data.Info.Visible = false
                    end
                else
                    data.Highlight.Enabled = false
                    data.Name.Visible = false
                    data.Info.Visible = false
                end
            end
        end
    end)

    -- ============================================
    -- 🔫 NO RECOIL
    -- ============================================
    local function IsGun(tool)
        if not tool or not tool:IsA("Tool") then return false end
        return tool:GetAttribute("reload_time") or tool:GetAttribute("AmmoType")
    end

    local function ApplyNoRecoil(gun)
        pcall(function() gun:SetAttribute("Recoil", 0.0) end)
    end

    ZRunService.Heartbeat:Connect(function()
        if not NoRecoilEnabled then return end
        local char = ZLocalPlayer.Character
        if char then
            local tool = char:FindFirstChildOfClass("Tool")
            if tool and IsGun(tool) then ApplyNoRecoil(tool) end
        end
        local bag = ZLocalPlayer:FindFirstChild("Backpack")
        if bag then
            for _, tool in pairs(bag:GetChildren()) do
                if IsGun(tool) then ApplyNoRecoil(tool) end
            end
        end
    end)

    -- ============================================
    -- 🎨 RAREZAS + REGISTRO DE ARMAS
    -- ============================================
    local RarityColors = {
        Common = Color3.fromRGB(255, 255, 255),
        Uncommon = Color3.fromRGB(99, 255, 52),
        Rare = Color3.fromRGB(51, 170, 255),
        Epic = Color3.fromRGB(237, 44, 255),
        Legendary = Color3.fromRGB(255, 150, 0),
        Omega = Color3.fromRGB(255, 20, 51),
    }

    local function registerItems(folder)
        for _, tool in ipairs(folder:GetChildren()) do
            if tool:IsA("Tool") then
                local handle = tool:FindFirstChild("Handle")
                local displayName = tool:GetAttribute("DisplayName") or tool.Name
                local itemId = tool:GetAttribute("ItemId") or tool:GetAttribute("Id") or tool.Name
                local rarity = tool:GetAttribute("RarityName") or "Common"
                local imageId = tool:GetAttribute("ImageId") or "rbxassetid://7072725737"
                local key
                if handle then
                    local mesh = handle:FindFirstChildOfClass("SpecialMesh")
                    if mesh and mesh.MeshId ~= "" then
                        key = mesh.MeshId .. (mesh.TextureId or "") .. "_RARITY_" .. rarity
                    elseif handle:IsA("MeshPart") and handle.MeshId ~= "" then
                        key = handle.MeshId .. (handle.TextureID or "") .. "_RARITY_" .. rarity
                    end
                end
                if not key and itemId and itemId ~= "" and itemId ~= tool.Name then
                    key = "ITEMID_" .. itemId .. "_RARITY_" .. rarity
                end
                if not key then key = "NAME_" .. displayName .. "_" .. tool.Name .. "_RARITY_" .. rarity end
                WeaponRegistry[key] = { Name = displayName, Rarity = rarity, ImageId = imageId, ToolName = tool.Name }
            end
        end
    end

    local function getItemKey(tool)
        local handle = tool:FindFirstChild("Handle")
        local displayName = tool:GetAttribute("DisplayName") or tool.Name
        local itemId = tool:GetAttribute("ItemId") or tool:GetAttribute("Id") or tool.Name
        local rarity = tool:GetAttribute("RarityName") or "Common"
        if handle then
            local mesh = handle:FindFirstChildOfClass("SpecialMesh")
            if mesh and mesh.MeshId ~= "" then return mesh.MeshId .. (mesh.TextureId or "") .. "_RARITY_" .. rarity end
            if handle:IsA("MeshPart") and handle.MeshId ~= "" then return handle.MeshId .. (handle.TextureID or "") .. "_RARITY_" .. rarity end
        end
        if itemId and itemId ~= "" and itemId ~= tool.Name then return "ITEMID_" .. itemId .. "_RARITY_" .. rarity end
        return "NAME_" .. displayName .. "_" .. tool.Name .. "_RARITY_" .. rarity
    end

    local function getWeaponInfo(tool)
        if not tool or not tool:IsA("Tool") then return nil end
        return WeaponRegistry[getItemKey(tool)]
    end

    if Items then
        for _, folderName in ipairs({ "gun", "melee", "throwable", "consumable", "farming", "misc", "rod", "fish" }) do
            local folder = Items:FindFirstChild(folderName)
            if folder then registerItems(folder) end
        end
    end

    -- ============================================
    -- 🖼️ INVENTORY ESP CON FOTO JUNTO AL NOMBRE (AGRANDADO)
    -- ============================================
    local InventoryDrawings = {}

    local function getEquippedTool(plr)
        local char = plr.Character
        if not char then return nil end
        for _, t in ipairs(char:GetChildren()) do
            if t:IsA("Tool") and t.Name ~= "Fists" then
                return t
            end
        end
        return nil
    end

    local function clearInventoryDrawings(plr)
        local data = InventoryDrawings[plr]
        if data then
            for _, dd in ipairs(data.drawings) do
                pcall(function() dd.img:Remove() end)
                pcall(function() dd.txt:Remove() end)
            end
            InventoryDrawings[plr] = nil
        end
    end

    ZRunService.RenderStepped:Connect(function()
        if not inventoryESPEnabled then
            for plr in pairs(InventoryDrawings) do clearInventoryDrawings(plr) end
            return
        end

        for _, plr in ipairs(ZPlayers:GetPlayers()) do
            if plr == ZLocalPlayer then continue end
            local char = plr.Character
            if not char then clearInventoryDrawings(plr) continue end
            local head = char:FindFirstChild("Head")
            if not head then clearInventoryDrawings(plr) continue end

            local equipped = getEquippedTool(plr)
            local info = equipped and getWeaponInfo(equipped) or nil

            if not InventoryDrawings[plr] then
                InventoryDrawings[plr] = { drawings = {} }
            end
            local data = InventoryDrawings[plr]

            while #data.drawings < 1 do
                local img = Drawing.new("Image")
                img.Size = Vector2.new(38, 38)   -- 🔥 MÁS GRANDE
                img.Center = false
                img.Outline = true
                img.Color = Color3.new(1, 1, 1)
                img.Visible = false

                local txt = Drawing.new("Text")
                txt.Size = 15                    -- 🔥 MÁS GRANDE
                txt.Center = false
                txt.Outline = true
                txt.Font = 4
                txt.Visible = false

                table.insert(data.drawings, { img = img, txt = txt })
            end

            local dd = data.drawings[1]
            local posHead, visHead = ZCamera:WorldToViewportPoint(head.Position)

            if visHead and info then
                local nameWidth = #plr.Name * 6.5

                pcall(function() dd.img.Image = info.ImageId end)
                dd.img.Size = Vector2.new(38, 38)
                dd.img.Position = Vector2.new(posHead.X - (nameWidth / 2) - 42, posHead.Y - 40)
                dd.img.Visible = true

                dd.txt.Text = info.Name
                dd.txt.Size = 15
                dd.txt.Color = RarityColors[info.Rarity] or Color3.new(1, 1, 1)
                dd.txt.Position = Vector2.new(posHead.X + (nameWidth / 2) + 6, posHead.Y - 32)
                dd.txt.Visible = true
            else
                dd.img.Visible = false
                dd.txt.Visible = false
            end
        end
    end)

    ZPlayers.PlayerAdded:Connect(function(plr)
        plr.CharacterAdded:Connect(function() clearInventoryDrawings(plr) end)
    end)
    ZPlayers.PlayerRemoving:Connect(function(plr)
        clearInventoryDrawings(plr)
        if PlayerBillboards[plr] then PlayerBillboards[plr]:Destroy() PlayerBillboards[plr] = nil end
    end)

    -- ============================================
    -- 🦴 SKELETON ESP Z8KM
    -- ============================================
    local SkeletonESPEnabled = false
    local SkeletonSettings = {
        Color        = Color3.fromRGB(0, 255, 140),
        Thickness    = 2,
        Transparency = 1,
    }

    local SkeletonDrawings = {}

    local R15_BONES = {
        {"Head", "UpperTorso"},
        {"UpperTorso", "LowerTorso"},
        {"UpperTorso", "LeftUpperArm"},
        {"LeftUpperArm", "LeftLowerArm"},
        {"LeftLowerArm", "LeftHand"},
        {"UpperTorso", "RightUpperArm"},
        {"RightUpperArm", "RightLowerArm"},
        {"RightLowerArm", "RightHand"},
        {"LowerTorso", "LeftUpperLeg"},
        {"LeftUpperLeg", "LeftLowerLeg"},
        {"LeftLowerLeg", "LeftFoot"},
        {"LowerTorso", "RightUpperLeg"},
        {"RightUpperLeg", "RightLowerLeg"},
        {"RightLowerLeg", "RightFoot"},
    }

    local R6_BONES = {
        {"Head", "Torso"},
        {"Torso", "Left Arm"},
        {"Torso", "Right Arm"},
        {"Torso", "Left Leg"},
        {"Torso", "Right Leg"},
    }

    local function clearSkeleton(plr)
        local data = SkeletonDrawings[plr]
        if data then
            for _, line in ipairs(data.lines) do
                pcall(function() line:Remove() end)
            end
            SkeletonDrawings[plr] = nil
        end
    end

    ZRunService.RenderStepped:Connect(function()
        if not SkeletonESPEnabled then
            for plr in pairs(SkeletonDrawings) do clearSkeleton(plr) end
            return
        end

        for _, plr in ipairs(ZPlayers:GetPlayers()) do
            if plr == ZLocalPlayer then continue end
            local char = plr.Character
            if not char then clearSkeleton(plr) continue end
            local hum = char:FindFirstChildOfClass("Humanoid")
            if not hum or hum.Health <= 0 then clearSkeleton(plr) continue end

            local bones = char:FindFirstChild("UpperTorso") and R15_BONES or R6_BONES

            if not SkeletonDrawings[plr] then
                SkeletonDrawings[plr] = { lines = {} }
                for i = 1, #bones do
                    local l = Drawing.new("Line")
                    l.Thickness    = SkeletonSettings.Thickness
                    l.Color        = SkeletonSettings.Color
                    l.Transparency = SkeletonSettings.Transparency
                    l.Visible      = false
                    table.insert(SkeletonDrawings[plr].lines, l)
                end
            end

            local data = SkeletonDrawings[plr]

            for i, bone in ipairs(bones) do
                local part1 = char:FindFirstChild(bone[1])
                local part2 = char:FindFirstChild(bone[2])
                local line   = data.lines[i]
                if part1 and part2 and line then
                    local p1, v1 = ZCamera:WorldToViewportPoint(part1.Position)
                    local p2, v2 = ZCamera:WorldToViewportPoint(part2.Position)
                    if v1 and v2 then
                        line.From      = Vector2.new(p1.X, p1.Y)
                        line.To        = Vector2.new(p2.X, p2.Y)
                        line.Color     = SkeletonSettings.Color
                        line.Thickness = SkeletonSettings.Thickness
                        line.Visible   = true
                    else
                        line.Visible = false
                    end
                elseif line then
                    line.Visible = false
                end
            end
        end
    end)

    ZPlayers.PlayerRemoving:Connect(function(plr) clearSkeleton(plr) end)
    ZPlayers.PlayerAdded:Connect(function(plr)
        plr.CharacterAdded:Connect(function() clearSkeleton(plr) end)
    end)

    -- ============================================
    -- 🎯 AIM LOCK FOV
    -- ============================================
    local ZFOVCircle = Drawing.new("Circle")
    ZFOVCircle.Color = Color3.new(1, 1, 1)
    ZFOVCircle.Thickness = 1
    ZFOVCircle.Radius = ZFOV
    ZFOVCircle.NumSides = 100
    ZFOVCircle.Filled = false
    ZFOVCircle.Visible = false

    ZRunService.RenderStepped:Connect(function()
        ZFOVCircle.Visible = AimEnabled or LookHeadEnabled
        ZFOVCircle.Radius = ZFOV
        local size = ZCamera.ViewportSize
        ZFOVCircle.Position = Vector2.new(size.X / 2, size.Y / 2)
    end)

    local function ZGetTarget()
        local center = Vector2.new(ZCamera.ViewportSize.X / 2, ZCamera.ViewportSize.Y / 2)
        local closest = nil
        local closestDist = ZFOV
        if not ZLocalPlayer.Character or not ZLocalPlayer.Character:FindFirstChild("HumanoidRootPart") then return nil end
        for _, plr in pairs(ZPlayers:GetPlayers()) do
            if plr ~= ZLocalPlayer and plr.Character then
                local hum = plr.Character:FindFirstChildOfClass("Humanoid")
                local root = plr.Character:FindFirstChildOfClass("HumanoidRootPart")
                if hum and root and hum.Health > 0 then
                    local pos, visible = ZCamera:WorldToViewportPoint(root.Position)
                    if visible then
                        local screenPos = Vector2.new(pos.X, pos.Y)
                        local dist = (screenPos - center).Magnitude
                        if dist <= ZFOV then
                            local distFromRoot = (root.Position - ZLocalPlayer.Character.HumanoidRootPart.Position).Magnitude
                            if distFromRoot <= 350 and dist < closestDist then
                                closestDist = dist
                                closest = root
                            end
                        end
                    end
                end
            end
        end
        return closest
    end

    local ZAimTarget = nil
    ZCamera.CameraType = Enum.CameraType.Custom

    ZRunService.RenderStepped:Connect(function()
        if not (AimEnabled or LookHeadEnabled) then ZAimTarget = nil return end
        ZAimTarget = ZGetTarget()
        if ZAimTarget then
            local head = ZAimTarget.Parent:FindFirstChild("Head")
            local myHum = ZLocalPlayer.Character and ZLocalPlayer.Character:FindFirstChildOfClass("Humanoid")
            local targetHum = ZAimTarget.Parent:FindFirstChildOfClass("Humanoid")
            local mySitting = myHum and myHum.SeatPart ~= nil
            local targetSitting = targetHum and targetHum.SeatPart ~= nil
            if head then
                local aimPos
                if mySitting or targetSitting then
                    local camRight = ZCamera.CFrame.RightVector
                    aimPos = head.Position + Vector3.new(0, -2.5, 0) + (camRight * -2)
                else
                    aimPos = head.Position + Vector3.new(0, -0.6, 0)
                end
                ZCamera.CFrame = CFrame.new(ZCamera.CFrame.Position, aimPos)
            end
        end
    end)

    -- ============================================
    -- 🕵️ HIDE MY NAME
    -- ============================================
    local function hideMyName()
        if not HideNameEnabled then return end
        local character = ZLocalPlayer.Character
        if not character then return end
        local humanoid = character:FindFirstChildOfClass("Humanoid")
        if humanoid then humanoid.DisplayDistanceType = Enum.HumanoidDisplayDistanceType.None end
        for _, v in pairs(character:GetDescendants()) do
            if v:IsA("BillboardGui") then v.Enabled = false end
        end
    end
    ZRunService.Heartbeat:Connect(hideMyName)

    -- ============================================
    -- 📦 CRATE SKIP
    -- ============================================
    local CrateController
    pcall(function()
        CrateController = require(c.Modules.Game.CrateSystem.Crate)
    end)
    task.spawn(function()
        while true do
            if EnabledSkip and CrateController then
                for _, crate in pairs(CrateController.class.objects) do
                    crate.states.open.set(true)
                    CrateController.skipping.set(true)
                end
            end
            task.wait(0.05)
        end
    end)

    -- ============================================
    -- 🎯 TAB SILEN PRO (Aimbot)
    -- ============================================
    local TabAimbot = B:Tab({ Title = "SILEN PRO", Icon = "crosshair" })
    TabAimbot:Section({ Title = "Gun" })

    local ToggleSilentAim = TabAimbot:Toggle({
        Title = "Silent Aim",
        Default = false,
        Callback = function(v) F = v I = nil end
    })
    D:Register("SilentAim", ToggleSilentAim)

    local ToggleLineLock = TabAimbot:Toggle({
        Title = "Line Lock",
        Default = false,
        Callback = function(v) G = v I = nil end
    })
    D:Register("SilentAimAttach", ToggleLineLock)

    local SliderFOV = TabAimbot:Slider({
        Title = "FOV Radius",
        Step = 1,
        Value = { Min = 20, Max = 800, Default = H },
        Callback = function(v)
            H = tonumber(v) or 120
            if J then
                if z then J.Size = UDim2.fromOffset(H * 2, H * 2) else J.Radius = H end
            end
        end
    })
    D:Register("FOVRadius", SliderFOV)

    local InputSafeFriends = TabAimbot:Input({
        Title = "Safe Friends",
        Desc = "Separate names with spaces",
        Value = "",
        InputIcon = "shield-check",
        Type = "Input",
        Placeholder = "Player1 Player2",
        Callback = function(v)
            P = {}
            for name in string.gmatch(v, "%S+") do table.insert(P, name) end
        end
    })
    D:Register("FriendsList", InputSafeFriends)

    -- ============================================
    -- 👁️ TAB ESP Z8KM
    -- ============================================
    local TabESP = B:Tab({ Title = "ESP Z8KM", Icon = "eye" })

    TabESP:Section({ Title = "Personajes" })
    TabESP:Toggle({ Title = "Highlight ESP", Default = false, Callback = function(v) HighlightEnabled = v end })
    TabESP:Toggle({ Title = "Name ESP", Default = false, Callback = function(v) NameESPEnabled = v end })
    TabESP:Toggle({ Title = "Hide My Name", Default = false, Callback = function(v) HideNameEnabled = v end })
    TabESP:Toggle({ Title = "Skeleton ESP", Default = false, Callback = function(v)
        SkeletonESPEnabled = v
        if not v then
            for plr in pairs(SkeletonDrawings) do clearSkeleton(plr) end
        end
    end })

    TabESP:Section({ Title = "Utilidades" })
    TabESP:Toggle({ Title = "No Recoil", Default = false, Callback = function(v) NoRecoilEnabled = v end })
    TabESP:Toggle({ Title = "Item Aura", Default = false, Callback = function(v)
        ItemAuraEnabled = v
        if not v then
            for _, conn in pairs(ItemAuraConnections) do conn:Disconnect() end
            ItemAuraConnections = {}
        end
    end })
    TabESP:Toggle({ Title = "Weapon Photo ESP", Default = false, Callback = function(v)
        inventoryESPEnabled = v
        if not v then
            for plr in pairs(InventoryDrawings) do clearInventoryDrawings(plr) end
        end
    end })
    TabESP:Toggle({ Title = "Crate Skip", Default = false, Callback = function(v) EnabledSkip = v end })

    TabESP:Section({ Title = "Aim" })
    TabESP:Toggle({ Title = "AimLock", Default = false, Callback = function(v) AimEnabled = v end })
    TabESP:Toggle({ Title = "Look Head", Default = false, Callback = function(v) LookHeadEnabled = v end })
    TabESP:Slider({
        Title = "Aim FOV",
        Step = 1,
        Value = { Min = 20, Max = 800, Default = ZFOV },
        Callback = function(v) ZFOV = tonumber(v) or 150 end
    })

    task.spawn(function()
        task.wait(1)
        if B and B.SetVisible then B:SetVisible(true)
        elseif B and B.Toggle then B:Toggle() end
    end)

    print("RICK HUB Loaded + ESP Z8KM + Skeleton [100% HEADSHOT]")
    print("Presiona G para abrir/cerrar la interfaz.")
end
