--// DRAGON
--// ระบบคีย์สไตล์ "Key Verification" (รูปอนิเมะด้านซ้าย) — ต้องใส่คีย์ทุกครั้ง ไม่บันทึกคีย์

local CORRECT_KEY = "DRAGON-HUB-8M3Z"

-- ลิงก์รูปอนิเมะ (ใส่ลิงก์ raw ของรูป เช่น GitHub raw / imgur .png)
-- หรือใส่เป็น "rbxassetid://ไอดีรูป" ก็ได้ ถ้าเว้นว่างจะเป็นพื้นดำเฉยๆ
local IMAGE_URL = "https://raw.githubusercontent.com/dragon2012y-create/effective-octo-eureka/refs/heads/main/file_0000000024948211ae4abd9ee23ce8ef.png"

-- รูปในปุ่มสี่เหลี่ยมเปิด/ปิดเมนู (อัปรูป DRAGON_button.png ขึ้น GitHub แล้วเอาลิงก์ raw มาใส่)
-- ถ้าเว้นว่าง จะใช้รูปเดียวกับหน้าคีย์
local BUTTON_IMAGE_URL = "https://raw.githubusercontent.com/dragon2012y-create/effective-octo-eureka/refs/heads/main/Messenger_creation_A877CE79-963A-42B0-A7AC-BFA4FB135FCC.png"

local Players = game:GetService("Players")
local TweenService = game:GetService("TweenService")
local Lighting = game:GetService("Lighting")
local UserInputService = game:GetService("UserInputService")
local camera = workspace.CurrentCamera

--------------------------------------------------
-- โหลดรูป
--------------------------------------------------
local function loadImage(url)
    if url == "" then return nil end
    if url:find("^rbxassetid://") then return url end
    local ok, asset = pcall(function()
        local data = game:HttpGet(url)
        local fileName = "DRAGON_" .. (url:match("([^/]+)$") or "keyart.png")
        writefile(fileName, data)
        return getcustomasset(fileName)
    end)
    return ok and asset or nil
end

--------------------------------------------------
-- เปิด/ปิดเมนูด้วยการใช้ 3 นิ้วแตะจอพร้อมกัน
--   หลังใส่คีย์ถูก เมนูจะถูกซ่อนไว้ก่อน
--   ใช้ 3 นิ้ว "แตะจอพร้อมกัน" ให้ครบ REQUIRED_TAPS ครั้ง เมนูถึงจะขึ้น
--   (ทำท่าเดิมอีกครั้งเพื่อซ่อนเมนู)
--------------------------------------------------
local REQUIRED_FINGERS = 3     -- จำนวนนิ้วที่ต้องแตะพร้อมกัน
local REQUIRED_TAPS    = 2     -- แตะครบกี่ครั้งถึงจะเปิด (ใส่ 1 = แตะ 3 นิ้วครั้งเดียวก็เปิด)
local TAP_GAP          = 1.5   -- เว้นช่วงระหว่างแตะแต่ละครั้งได้ไม่เกินกี่วินาที ไม่งั้นนับใหม่

local UIOpen = false
local SetUIOpen = function() end

local function SetupThreeFingerToggle(Window)
    local function setOpen(open)
        if open == UIOpen then return end
        UIOpen = open
        local ok = pcall(function()
            if open then Window:Open() else Window:Close() end
        end)
        if not ok then pcall(function() Window:Toggle() end) end
    end
    SetUIOpen = setOpen

    local activeTouches = {}
    local armed = true      -- true = พร้อมนับครั้งต่อไป (ต้องปล่อยนิ้วก่อนถึงนับใหม่)
    local tapCount = 0
    local lastTap = 0

    local function countTouches()
        local n = 0
        for input in pairs(activeTouches) do
            if input.UserInputState == Enum.UserInputState.End
                or input.UserInputState == Enum.UserInputState.Cancel then
                activeTouches[input] = nil
            else
                n += 1
            end
        end
        return n
    end

    UserInputService.InputBegan:Connect(function(input)
        if input.UserInputType ~= Enum.UserInputType.Touch then return end
        activeTouches[input] = true

        if armed and countTouches() >= REQUIRED_FINGERS then
            armed = false
            local now = os.clock()
            if now - lastTap > TAP_GAP then tapCount = 0 end
            lastTap = now
            tapCount += 1

            if tapCount >= REQUIRED_TAPS then
                tapCount = 0
                setOpen(not UIOpen)
            end
        end
    end)

    UserInputService.InputEnded:Connect(function(input)
        if input.UserInputType ~= Enum.UserInputType.Touch then return end
        activeTouches[input] = nil
        -- ปล่อยนิ้วจนเหลือน้อยกว่าที่กำหนดแล้ว ถึงนับครั้งต่อไปได้
        if countTouches() < REQUIRED_FINGERS then
            armed = true
        end
    end)

    -- ถ้าปิดหน้าต่างถาวร (กด X / จุดแดง) ให้หยุดทำงาน
    pcall(function() Window:OnDestroy(function() SetUIOpen = function() end end) end)

    -- ซ่อนเมนูตั้งแต่เริ่ม รอให้หน้าต่างสร้างเสร็จก่อน
    UIOpen = true
    task.delay(0.4, function() setOpen(false) end)
end

--------------------------------------------------
-- จุดเขียว / เหลือง / แดง มุมซ้ายล่างของหน้าต่างหลัก
--   เขียว = ตกแต่ง, เหลือง = ซ่อนเมนู (ใช้ 3 นิ้วแตะเพื่อเปิดใหม่), แดง = ปิดสคริปต์
--------------------------------------------------
local function findMainFrame(Window)
    -- วิธีที่ 1: ดึงกรอบหลักจาก WindUI โดยตรง
    local ok, main = pcall(function() return Window.UIElements.Main end)
    if ok and typeof(main) == "Instance" then return main end

    -- วิธีที่ 2: หาเฟรมที่ใหญ่ที่สุดใน ScreenGui ของ WindUI
    local root = (gethui and gethui()) or game:GetService("CoreGui")
    local best, bestArea = nil, 0
    for _, g in ipairs(root:GetChildren()) do
        if g:IsA("ScreenGui") and g.Name:lower():find("wind") then
            for _, d in ipairs(g:GetDescendants()) do
                if d:IsA("Frame") or d:IsA("CanvasGroup") or d:IsA("ImageLabel") then
                    local a = d.AbsoluteSize.X * d.AbsoluteSize.Y
                    if a > bestArea and d.AbsoluteSize.X < camera.ViewportSize.X * 0.95 then
                        best, bestArea = d, a
                    end
                end
            end
        end
    end
    return best
end

local function AddTrafficDots(Window)
    task.spawn(function()
        local main
        for _ = 1, 30 do              -- รอให้หน้าต่างสร้างเสร็จ (สูงสุด ~3 วินาที)
            main = findMainFrame(Window)
            if main then break end
            task.wait(0.1)
        end
        if not main then return end

        local DOT = 13
        local holder = Instance.new("Frame")
        holder.Name = "DRAGON_Dots"
        holder.BackgroundTransparency = 1
        holder.AnchorPoint = Vector2.new(0, 1)
        holder.Position = UDim2.new(0, 16, 1, -14)
        holder.Size = UDim2.fromOffset(DOT * 3 + 8 * 2, DOT)
        holder.ZIndex = 100
        holder.Parent = main

        local layout = Instance.new("UIListLayout", holder)
        layout.FillDirection = Enum.FillDirection.Horizontal
        layout.Padding = UDim.new(0, 8)
        layout.SortOrder = Enum.SortOrder.LayoutOrder

        local function dot(order, color, onClick)
            local b = Instance.new("TextButton")
            b.LayoutOrder = order
            b.Size = UDim2.fromOffset(DOT, DOT)
            b.BackgroundColor3 = color
            b.BorderSizePixel = 0
            b.Text = ""
            b.AutoButtonColor = false
            b.ZIndex = 101
            b.Parent = holder
            Instance.new("UICorner", b).CornerRadius = UDim.new(1, 0)
            b.MouseEnter:Connect(function()
                TweenService:Create(b, TweenInfo.new(0.12), { BackgroundColor3 = color:Lerp(Color3.new(1, 1, 1), 0.25) }):Play()
            end)
            b.MouseLeave:Connect(function()
                TweenService:Create(b, TweenInfo.new(0.12), { BackgroundColor3 = color }):Play()
            end)
            if onClick then b.MouseButton1Click:Connect(onClick) end
        end

        dot(1, Color3.fromRGB(46, 204, 64), nil)                                       -- เขียว
        dot(2, Color3.fromRGB(245, 190, 40), function() SetUIOpen(false) end)  -- เหลือง
        dot(3, Color3.fromRGB(240, 75, 70), function() pcall(function() Window:Destroy() end) end)  -- แดง
    end)
end

--------------------------------------------------
-- UI หลัก (เปิดหลังใส่คีย์ถูกเท่านั้น)
--------------------------------------------------
local function LoadMainUI()
    local WindUI = loadstring(game:HttpGet("https://github.com/Footagesus/WindUI/releases/latest/download/main.lua"))()

    local Window = WindUI:CreateWindow({
        Title = "DRAGON HUB",                -- ชื่อค่าย (แก้ได้)
        Icon = loadImage(IMAGE_URL) or "",   -- รูปค่ายมุมซ้ายบน
        IconSize = 40,
        Folder = "MyTestHub",
        Size = UDim2.fromOffset(500, 400),
        Theme = "Dark",
    })

    -- ปิดปุ่มเปิดเมนูของ WindUI (ไม่มีปุ่มบนจอ ใช้ 3 นิ้วแตะแทน)
    pcall(function()
        Window:EditOpenButton({ Enabled = false })
    end)
    SetupThreeFingerToggle(Window)
    AddTrafficDots(Window)

    local FarmTab = Window:Tab({ Title = "ฟาร์ม", Icon = "user" })
    local SettingsTab = Window:Tab({ Title = "การตั้งค่า", Icon = "settings" })

    --------------------------------------------------
    -- โยนไข่อัตโนมัติ 100% (PERFECT ทุกครั้ง)
    --   ใช้โมดูล TossClient ของเกมเอง: เริ่มโยนเอง + หยุดมิเตอร์ตรงจุดสูงสุด
    --------------------------------------------------
    local AutoTossRun = 0
    local AutoTossOn = false
    local AutoLiftOn = false
    local FarmPhase = "toss"   -- "lift" = ช่วงยก, "toss" = ช่วงโยน (ใช้สลับเมื่อเปิดทั้งโยนและยก)

    local function getTossModules()
        local lp = Players.LocalPlayer
        local ps = lp:FindFirstChild("PlayerScripts") or lp:WaitForChild("PlayerScripts", 5)
        local tc = ps and (ps:FindFirstChild("TossClient") or ps:WaitForChild("TossClient", 5))
        if not tc then return nil end

        local okS, State = pcall(function() return require(tc:WaitForChild("State", 5)) end)
        local okT, Toss  = pcall(function() return require(tc:WaitForChild("Toss", 5)) end)
        if okS and okT and type(State) == "table" and type(Toss) == "table" then
            return State, Toss
        end
        return nil
    end

    FarmTab:Toggle({
        Title = "โยนไข่อัตโนมัติ 100%",
        Desc = "โยนไข่เอง และหยุดมิเตอร์ที่ PERFECT ทุกครั้ง",
        Default = false,
        Callback = function(on)
            AutoTossRun += 1
            local myRun = AutoTossRun
            AutoTossOn = on == true
            if not AutoTossOn then return end

            task.spawn(function()
                local State, Toss = getTossModules()
                if not State then
                    pcall(function()
                        WindUI:Notify({
                            Title = "DRAGON HUB",
                            Content = "หาโมดูลโยนไข่ของเกมไม่เจอ",
                            Duration = 4,
                        })
                    end)
                    return
                end

                while AutoTossRun == myRun do
                    -- ให้มิเตอร์หยุดเองตอนถึงจุดสูงสุด (PERFECT)
                    State.autoPerfect = true

                    local okCan, can = pcall(Toss.canStart)
                    if okCan and can and not (AutoLiftOn and FarmPhase == "lift") then
                        -- true = ข้ามหน้าต่างถามตอนกระเป๋าเต็ม
                        pcall(Toss.begin, true)
                    end
                    task.wait(0.25)
                end

                -- ปิดค่าเฉพาะตอนที่ผู้ใช้ปิดสวิตช์จริง (ไม่ใช่เปิดใหม่ซ้อน)
                if not AutoTossOn then
                    State.autoPerfect = false
                end
            end)
        end,
    })

    --------------------------------------------------
    -- ยกน้ำหนักอัตโนมัติ (เครื่องยก Curl ที่แปลงของตัวเอง)
    --   เดินไปที่เครื่องยก ให้เกมขึ้นเครื่องเอง แล้วยกต่อเรื่อย ๆ
    --   ถ้าเปิดโยนไข่ด้วย จะสลับ: ยก X วินาที -> ออกไปโยน 1 ครั้ง -> กลับมายก
    --------------------------------------------------
    local AutoLiftRun = 0
    local LiftSeconds = 20

    local function getNet()
        local ok, Net = pcall(function()
            local shared = game:GetService("ReplicatedStorage"):WaitForChild("Shared", 5)
            return require(shared:WaitForChild("Net", 5))
        end)
        if ok and type(Net) == "table" and Net.Act then
            return Net
        end
        return nil
    end

    local function isBenching()
        return Players.LocalPlayer:GetAttribute("Benching") == true
    end

    local function waitUntil(condition, timeout)
        local startedAt = os.clock()
        while os.clock() - startedAt < timeout do
            if condition() then return true end
            task.wait(0.1)
        end
        return condition()
    end

    local function getMyBenchModel()
        local map = workspace:FindFirstChild("Map")
        local plots = map and map:FindFirstChild("Plots")
        if not plots then return nil end
        for _, plot in ipairs(plots:GetChildren()) do
            if plot:GetAttribute("Owner") == Players.LocalPlayer.UserId then
                local curl = plot:FindFirstChild("Curl")
                if curl and curl:IsA("Model") then
                    return curl
                end
            end
        end
        return nil
    end

    local function enterBench()
        if isBenching() then return true end

        local char = Players.LocalPlayer.Character
        local root = char and char:FindFirstChild("HumanoidRootPart")
        local hum = char and char:FindFirstChildOfClass("Humanoid")
        local curl = getMyBenchModel()
        if not (root and hum and curl) or hum.Health <= 0 then return false end

        local base = curl:GetPivot().Position
        local function flatDistance()
            local d = root.Position - base
            return Vector3.new(d.X, 0, d.Z).Magnitude
        end

        -- เกมจะให้ขึ้นเครื่องยกก็ต่อเมื่อเดินเข้ามาจากข้างนอก (ห่างเกิน 7.5) จึงถอยออกก่อน
        if flatDistance() < 9 then
            local d = root.Position - base
            local flat = Vector3.new(d.X, 0, d.Z)
            local away = flat.Magnitude > 0.1 and flat.Unit or Vector3.new(1, 0, 0)
            hum:MoveTo(base + away * 12)
            if not waitUntil(function() return flatDistance() > 8.5 end, 3) then
                root.CFrame = CFrame.new(base + away * 12 + Vector3.new(0, 3, 0))
                task.wait(0.4)
            end
        end

        -- เดินเข้าหาเครื่องยก (เกมจะขึ้นเครื่องให้เองเมื่อเข้าใกล้พอ)
        hum:MoveTo(base)
        if waitUntil(isBenching, 5) then return true end

        -- เดินไม่ถึง ให้วาร์ปเข้าไปแทน
        root.CFrame = CFrame.new(base + Vector3.new(0, 3, 0))
        return waitUntil(isBenching, 2.5)
    end

    local function leaveBench(Net)
        if not isBenching() then return true end
        Net.Act:FireServer("bench", false)
        return waitUntil(function() return not isBenching() end, 2.5)
    end

    local function startAutoLift()
        AutoLiftRun += 1
        local myRun = AutoLiftRun
        AutoLiftOn = true

        task.spawn(function()
            local State = getTossModules()
            local Net = getNet()
            if not (State and Net) then
                AutoLiftOn = false
                pcall(function()
                    WindUI:Notify({
                        Title = "DRAGON HUB",
                        Content = "หาระบบยกน้ำหนักของเกมไม่เจอ",
                        Duration = 4,
                    })
                end)
                return
            end

            local function running()
                return AutoLiftOn and AutoLiftRun == myRun
            end

            -- รอให้เกมว่าง (ไม่ได้โยน / เปิดไข่ / เปิดเมนู) ก่อนขึ้นเครื่อง
            local function waitGameIdle()
                waitUntil(function()
                    return not running() or not (State.tossing() or State.hatching or State.menuOpen)
                end, 60)
            end

            while running() do
                FarmPhase = "lift"
                waitGameIdle()

                if running() and not isBenching() then
                    enterBench()
                end

                -- ขึ้นเครื่องไม่ได้ (เช่น ยังไม่มีเครื่องยก) ก็ปล่อยให้โยนไข่ทำงานต่อ
                if not isBenching() then
                    FarmPhase = "toss"
                end

                if AutoTossOn then
                    -- ยกครบเวลาแล้วค่อยออกไปโยน 1 ครั้ง
                    local liftStart = os.clock()
                    while running() and AutoTossOn and os.clock() - liftStart < LiftSeconds do
                        if not isBenching() then
                            break
                        end
                        task.wait(0.25)
                    end

                    if running() and AutoTossOn and isBenching() then
                        FarmPhase = "toss"
                        leaveBench(Net)

                        -- รอให้เริ่มโยน แล้วรอจนโยนเสร็จ
                        waitUntil(function() return not running() or State.tossing() end, 8)
                        waitUntil(function() return not running() or not State.tossing() end, 60)
                        FarmPhase = "lift"
                        task.wait(0.5)
                    end
                else
                    task.wait(1)
                end

                task.wait(0.3)
            end

            -- ปิดสวิตช์ -> ออกจากเครื่องยก (ถ้าไม่ได้มีลูปใหม่เริ่มซ้อน)
            if not AutoLiftOn then
                FarmPhase = "toss"
                leaveBench(Net)
            end
        end)
    end

    FarmTab:Toggle({
        Title = "ยกน้ำหนักอัตโนมัติ",
        Desc = "ขึ้นเครื่องยกเองและยกต่อเนื่อง (เปิดโยนไข่ด้วยจะสลับยก/โยนให้)",
        Default = false,
        Callback = function(on)
            if on then
                startAutoLift()
            else
                AutoLiftOn = false
                AutoLiftRun += 1
                FarmPhase = "toss"
                task.spawn(function()
                    local Net = getNet()
                    if Net then leaveBench(Net) end
                end)
            end
        end,
    })

    FarmTab:Slider({
        Title = "ยกกี่วินาทีก่อนสลับไปโยน",
        Desc = "ใช้ตอนเปิดทั้ง ยกน้ำหนัก + โยนไข่",
        Step = 1,
        Value = { Min = 5, Max = 120, Default = LiftSeconds },
        Callback = function(value)
            LiftSeconds = tonumber(value) or LiftSeconds
        end,
    })

    --------------------------------------------------
    -- กด ×2 ตอนยกอัตโนมัติ
    --   ตอนยกจะมีบับเบิล "×2" เด้งขึ้นมาให้กด (เกมเซ็ต attribute CurlBubble)
    --   ฟังก์ชันนี้กดให้ทันทีที่เด้งขึ้น
    --------------------------------------------------
    local x2BubbleConnection = nil
    local lastTappedBubbleId = nil

    local function tapX2BubbleIfShown(Net)
        local lp = Players.LocalPlayer
        local bubbleId = lp:GetAttribute("CurlBubble") or 0
        if bubbleId == 0 or bubbleId == lastTappedBubbleId then return end
        if not isBenching() then return end

        task.wait(0.15 + math.random() * 0.2)
        if lp:GetAttribute("CurlBubble") == bubbleId and isBenching() then
            lastTappedBubbleId = bubbleId
            Net.Act:FireServer("curlBoost", bubbleId)
        end
    end

    local function startAutoTapX2()
        if x2BubbleConnection then return end
        local Net = getNet()
        if not Net then
            pcall(function()
                WindUI:Notify({
                    Title = "DRAGON HUB",
                    Content = "หาปุ่ม ×2 ของเกมไม่เจอ",
                    Duration = 4,
                })
            end)
            return
        end
        x2BubbleConnection = Players.LocalPlayer:GetAttributeChangedSignal("CurlBubble"):Connect(function()
            if (Players.LocalPlayer:GetAttribute("CurlBubble") or 0) == 0 then
                lastTappedBubbleId = nil
                return
            end
            tapX2BubbleIfShown(Net)
        end)
        task.spawn(tapX2BubbleIfShown, Net)
    end

    local function stopAutoTapX2()
        if x2BubbleConnection then
            x2BubbleConnection:Disconnect()
            x2BubbleConnection = nil
        end
        lastTappedBubbleId = nil
    end

    FarmTab:Toggle({
        Title = "กด ×2 ตอนยกอัตโนมัติ",
        Desc = "กดบับเบิล ×2 ให้เองทุกครั้งที่เด้งขึ้นมาตอนยก",
        Default = false,
        Callback = function(on)
            if on then startAutoTapX2() else stopAutoTapX2() end
        end,
    })

    --------------------------------------------------
    -- หัวข้อ "การตั้งค่า"
    --------------------------------------------------
    local RunService = game:GetService("RunService")

    local function notify(text)
        pcall(function()
            WindUI:Notify({ Title = "DRAGON HUB", Content = text, Duration = 3 })
        end)
    end

    ------------------------------------------------
    -- ป้องกันการโดนดีดจากโปร
    --   1) ปิดการชนกับตัวผู้เล่นคนอื่น (ตัวที่ใช้เหวี่ยงจะชนเราไม่ได้)
    --   2) ถ้าความเร็วของเราพุ่งผิดปกติ (โดนเหวี่ยง) ให้หยุดทันทีและดึงกลับจุดปลอดภัยล่าสุด
    ------------------------------------------------
    local FLING_MAX_SPEED = 120   -- ความเร็วสูงสุดที่ถือว่าปกติ (studs/วินาที)
    local FLING_MAX_SPIN  = 60    -- ความเร็วหมุนสูงสุดที่ถือว่าปกติ
    local antiFlingConnections = {}
    local lastSafeCFrame = nil

    local function stopAntiFling()
        for _, connection in ipairs(antiFlingConnections) do
            pcall(function() connection:Disconnect() end)
        end
        table.clear(antiFlingConnections)
        lastSafeCFrame = nil
    end

    local function startAntiFling()
        stopAntiFling()
        local localPlayer = Players.LocalPlayer

        table.insert(antiFlingConnections, RunService.Stepped:Connect(function()
            for _, other in ipairs(Players:GetPlayers()) do
                local character = other ~= localPlayer and other.Character
                if character then
                    for _, part in ipairs(character:GetDescendants()) do
                        if part:IsA("BasePart") and part.CanCollide then
                            part.CanCollide = false
                        end
                    end
                end
            end
        end))

        table.insert(antiFlingConnections, RunService.Heartbeat:Connect(function()
            local character = localPlayer.Character
            local root = character and character:FindFirstChild("HumanoidRootPart")
            if not root then return end

            local velocity = root.AssemblyLinearVelocity
            local flatSpeed = Vector3.new(velocity.X, 0, velocity.Z).Magnitude
            local spinSpeed = root.AssemblyAngularVelocity.Magnitude

            if flatSpeed > FLING_MAX_SPEED or velocity.Y > FLING_MAX_SPEED or spinSpeed > FLING_MAX_SPIN then
                root.AssemblyLinearVelocity = Vector3.zero
                root.AssemblyAngularVelocity = Vector3.zero
                if lastSafeCFrame then
                    root.CFrame = lastSafeCFrame
                end
            else
                lastSafeCFrame = root.CFrame
            end
        end))

        table.insert(antiFlingConnections, localPlayer.CharacterAdded:Connect(function()
            lastSafeCFrame = nil
        end))
    end

    SettingsTab:Toggle({
        Title = "ป้องกันการโดนดีดจากโปร",
        Desc = "กันคนที่ใช้สคริปต์เหวี่ยง/ดีดเราออกจากแมพ",
        Default = false,
        Callback = function(on)
            if on then startAntiFling() else stopAntiFling() end
        end,
    })

    ------------------------------------------------
    -- ล็อค UI / ปิดล็อค UI (กันลากหน้าต่างเผลอ)
    ------------------------------------------------
    local uiLockConnection = nil

    local function lockUI()
        if uiLockConnection then
            notify("UI ถูกล็อคอยู่แล้ว")
            return
        end
        local main = findMainFrame(Window)
        if not main then
            notify("ล็อค UI ไม่สำเร็จ")
            return
        end
        local lockedPosition = main.Position
        uiLockConnection = main:GetPropertyChangedSignal("Position"):Connect(function()
            if main.Position ~= lockedPosition then
                main.Position = lockedPosition
            end
        end)
        notify("ล็อค UI แล้ว")
    end

    local function unlockUI()
        if not uiLockConnection then
            notify("UI ยังไม่ได้ล็อค")
            return
        end
        uiLockConnection:Disconnect()
        uiLockConnection = nil
        notify("ปิดล็อค UI แล้ว")
    end

    SettingsTab:Button({
        Title = "ล็อค UI",
        Desc = "ล็อคตำแหน่งหน้าต่าง ลากไม่ได้",
        Callback = lockUI,
    })

    SettingsTab:Button({
        Title = "ปิดล็อค UI",
        Desc = "ปลดล็อคให้ลากหน้าต่างได้เหมือนเดิม",
        Callback = unlockUI,
    })

    ------------------------------------------------
    -- ป้องกันการเด้งออกแมพ
    --   - Roblox เตะคนอยู่นิ่งเกิน 20 นาที  -> จำลองการขยับตอน Idled
    --   - ระบบ AFK ของเกมย้ายเซิร์ฟก่อนหน้านั้น (นิ่ง ~17 นาที) -> ส่งอินพุตเบา ๆ ทุก 30 วินาที
    --     ถ้า executor ส่งอินพุตไม่ได้ จะบล็อกคำสั่งย้ายเซิร์ฟของเกมแทน
    ------------------------------------------------
    local antiKickOn = false
    local antiKickRun = 0
    local antiKickConnection = nil
    local afkBlockHookInstalled = false

    local function installAfkBlockHook()
        if afkBlockHookInstalled then return true end
        if not (hookmetamethod and getnamecallmethod) then return false end
        local Net = getNet()
        if not Net then return false end
        local TeleportService = game:GetService("TeleportService")

        local ok = pcall(function()
            local originalNamecall
            local function blocker(self, ...)
                if antiKickOn then
                    local method = getnamecallmethod()
                    if method == "FireServer" and self == Net.Act then
                        local firstArg = ...
                        if firstArg == "afkHop" or firstArg == "afkSave" then
                            return nil
                        end
                    elseif method == "Teleport" and self == TeleportService then
                        local _, _, teleportData = ...
                        if type(teleportData) == "table" and teleportData.AfkRestore == true then
                            return nil
                        end
                    end
                end
                return originalNamecall(self, ...)
            end
            originalNamecall = hookmetamethod(game, "__namecall", newcclosure and newcclosure(blocker) or blocker)
        end)
        afkBlockHookInstalled = ok
        return ok
    end

    local function stopAntiKick()
        antiKickOn = false
        antiKickRun += 1
        if antiKickConnection then
            antiKickConnection:Disconnect()
            antiKickConnection = nil
        end
    end

    local function startAntiKick()
        if antiKickOn then return end
        antiKickOn = true
        antiKickRun += 1
        local myRun = antiKickRun

        local VirtualUser = game:GetService("VirtualUser")
        local okVim, VirtualInputManager = pcall(function()
            return game:GetService("VirtualInputManager")
        end)
        if not okVim then VirtualInputManager = nil end

        antiKickConnection = Players.LocalPlayer.Idled:Connect(function()
            pcall(function()
                VirtualUser:CaptureController()
                VirtualUser:ClickButton2(Vector2.new(0, 0))
            end)
        end)

        local canSendInput = false
        if VirtualInputManager then
            canSendInput = pcall(function()
                VirtualInputManager:SendKeyEvent(true, Enum.KeyCode.F15, false, game)
                VirtualInputManager:SendKeyEvent(false, Enum.KeyCode.F15, false, game)
            end)
        end
        if not canSendInput then
            installAfkBlockHook()
        end

        task.spawn(function()
            while antiKickOn and antiKickRun == myRun do
                if canSendInput then
                    pcall(function()
                        VirtualInputManager:SendKeyEvent(true, Enum.KeyCode.F15, false, game)
                        task.wait(0.05)
                        VirtualInputManager:SendKeyEvent(false, Enum.KeyCode.F15, false, game)
                    end)
                end
                task.wait(30)
            end
        end)
    end

    SettingsTab:Toggle({
        Title = "ป้องกันการเด้งออกแมพ",
        Desc = "อยู่นิ่ง/AFK นานก็ไม่โดนเตะหรือย้ายเซิร์ฟ",
        Default = false,
        Callback = function(on)
            if on then startAntiKick() else stopAntiKick() end
        end,
    })

    -- ปิดหน้าต่างถาวร -> หยุดทุกอย่างที่เปิดค้างไว้
    pcall(function()
        Window:OnDestroy(function()
            stopAntiFling()
            stopAntiKick()
            if uiLockConnection then uiLockConnection:Disconnect() end
        end)
    end)
end

--------------------------------------------------
-- ตัวช่วยสร้าง UI
--------------------------------------------------
local function new(class, props, parent)
    local o = Instance.new(class)
    for k, v in pairs(props) do o[k] = v end
    o.Parent = parent
    return o
end

local function corner(obj, r)
    new("UICorner", { CornerRadius = UDim.new(0, r) }, obj)
end

local function stroke(obj, color, thick, transp)
    return new("UIStroke", {
        Color = color, Thickness = thick, Transparency = transp or 0,
        ApplyStrokeMode = Enum.ApplyStrokeMode.Border,
    }, obj)
end

--------------------------------------------------
-- หน้าจอคีย์
--------------------------------------------------
local gui = new("ScreenGui", {
    Name = "DRAGON_KeySystem",
    ResetOnSpawn = false,
    IgnoreGuiInset = true,
    ZIndexBehavior = Enum.ZIndexBehavior.Sibling,
}, (gethui and gethui()) or game:GetService("CoreGui"))

-- เบลอฉากเกมด้านหลัง
local blur = new("BlurEffect", { Size = 0 }, Lighting)
TweenService:Create(blur, TweenInfo.new(0.4), { Size = 20 }):Play()

-- พื้นหลังมืด
local bg = new("Frame", {
    Size = UDim2.fromScale(1, 1),
    BackgroundColor3 = Color3.fromRGB(10, 10, 12),
    BackgroundTransparency = 0.25,
    BorderSizePixel = 0,
}, gui)

-- ลายพู่กันเฉียงตกแต่งพื้นหลัง
local strokes = {
    { 0.10, 0.20, 0.55, 0.06, -25, 0.88 },
    { 0.70, 0.15, 0.50, 0.05, -25, 0.90 },
    { 0.05, 0.80, 0.45, 0.05, -25, 0.90 },
    { 0.75, 0.85, 0.55, 0.06, -25, 0.88 },
}
for _, s in ipairs(strokes) do
    local f = new("Frame", {
        AnchorPoint = Vector2.new(0.5, 0.5),
        Position = UDim2.fromScale(s[1], s[2]),
        Size = UDim2.fromScale(s[3], s[4]),
        Rotation = s[5],
        BackgroundColor3 = Color3.fromRGB(200, 200, 200),
        BackgroundTransparency = s[6],
        BorderSizePixel = 0,
    }, bg)
    new("UIGradient", {
        Transparency = NumberSequence.new({
            NumberSequenceKeypoint.new(0, 1),
            NumberSequenceKeypoint.new(0.5, 0),
            NumberSequenceKeypoint.new(1, 1),
        }),
    }, f)
end

-- กล่องหลัก
local PANEL_W, PANEL_H = 620, 232
local panel = new("Frame", {
    AnchorPoint = Vector2.new(0.5, 0.5),
    Position = UDim2.fromScale(0.5, 0.5),
    Size = UDim2.fromOffset(PANEL_W, PANEL_H),
    BackgroundColor3 = Color3.fromRGB(6, 6, 8),
    BorderSizePixel = 0,
    ClipsDescendants = true,
}, bg)
corner(panel, 22)
local panelStroke = stroke(panel, Color3.fromRGB(220, 220, 220), 1.5, 0.35)

-- ย่อขนาดอัตโนมัติบนจอเล็ก (มือถือ)
local scale = new("UIScale", {}, panel)
local function updateScale()
    local vp = camera.ViewportSize
    scale.Scale = math.min(1, (vp.X - 30) / PANEL_W, (vp.Y - 30) / PANEL_H)
end
updateScale()
camera:GetPropertyChangedSignal("ViewportSize"):Connect(updateScale)

-- รูปอนิเมะด้านซ้าย (จางหายไปทางขวา)
local art = new("ImageLabel", {
    Size = UDim2.new(0, 330, 1, 0),
    BackgroundTransparency = 1,
    ScaleType = Enum.ScaleType.Crop,
    Image = loadImage(IMAGE_URL) or "",
    ImageColor3 = Color3.fromRGB(235, 235, 235),
}, panel)
new("UIGradient", {
    Transparency = NumberSequence.new({
        NumberSequenceKeypoint.new(0, 0),
        NumberSequenceKeypoint.new(0.7, 0),
        NumberSequenceKeypoint.new(1, 1),
    }),
}, art)

-- เส้นเฉียงตกแต่งมุมขวาบนในกล่อง
for i, y in ipairs({ -10, 30 }) do
    local line = new("Frame", {
        AnchorPoint = Vector2.new(0.5, 0.5),
        Position = UDim2.new(1, -60 - i * 20, 0, y),
        Size = UDim2.fromOffset(220, 2),
        Rotation = -30,
        BackgroundColor3 = Color3.fromRGB(255, 255, 255),
        BackgroundTransparency = 0.75,
        BorderSizePixel = 0,
    }, panel)
    new("UIGradient", {
        Transparency = NumberSequence.new({
            NumberSequenceKeypoint.new(0, 1),
            NumberSequenceKeypoint.new(0.5, 0.2),
            NumberSequenceKeypoint.new(1, 1),
        }),
    }, line)
end

-- โซนด้านขวา
local right = new("Frame", {
    Position = UDim2.fromOffset(330, 0),
    Size = UDim2.new(1, -330 - 26, 1, 0),
    BackgroundTransparency = 1,
}, panel)

-- ไอคอนโล่ + หัวข้อ
new("TextLabel", {
    Position = UDim2.fromOffset(0, 28),
    Size = UDim2.fromOffset(40, 40),
    BackgroundTransparency = 1,
    Text = "🛡",
    TextSize = 30,
    TextColor3 = Color3.fromRGB(255, 255, 255),
    Font = Enum.Font.GothamBold,
}, right)

new("TextLabel", {
    Position = UDim2.fromOffset(48, 26),
    Size = UDim2.new(1, -48, 0, 28),
    BackgroundTransparency = 1,
    Text = "Key Verification",
    TextXAlignment = Enum.TextXAlignment.Left,
    TextSize = 24,
    TextColor3 = Color3.fromRGB(255, 255, 255),
    Font = Enum.Font.GothamMedium,
}, right)

new("TextLabel", {
    Position = UDim2.fromOffset(48, 54),
    Size = UDim2.new(1, -48, 0, 18),
    BackgroundTransparency = 1,
    Text = "กรุณากรอกคีย์เพื่อเข้าใช้งาน",
    TextXAlignment = Enum.TextXAlignment.Left,
    TextSize = 14,
    TextColor3 = Color3.fromRGB(190, 190, 190),
    Font = Enum.Font.Gotham,
}, right)

-- ช่องใส่คีย์
local keyFrame = new("Frame", {
    Position = UDim2.fromOffset(0, 88),
    Size = UDim2.new(1, 0, 0, 50),
    BackgroundColor3 = Color3.fromRGB(14, 14, 16),
    BorderSizePixel = 0,
}, right)
corner(keyFrame, 14)
local keyStroke = stroke(keyFrame, Color3.fromRGB(255, 255, 255), 1, 0.85)

new("TextLabel", {
    Position = UDim2.fromOffset(14, 0),
    Size = UDim2.new(0, 28, 1, 0),
    BackgroundTransparency = 1,
    Text = "🔑",
    TextSize = 18,
    TextColor3 = Color3.fromRGB(200, 200, 200),
    Font = Enum.Font.Gotham,
}, keyFrame)

local box = new("TextBox", {
    Position = UDim2.fromOffset(52, 0),
    Size = UDim2.new(1, -64, 1, 0),
    BackgroundTransparency = 1,
    Text = "",
    PlaceholderText = "Enter Key",
    PlaceholderColor3 = Color3.fromRGB(130, 130, 130),
    TextColor3 = Color3.fromRGB(255, 255, 255),
    TextXAlignment = Enum.TextXAlignment.Left,
    TextSize = 17,
    Font = Enum.Font.Gotham,
    ClearTextOnFocus = false,
}, keyFrame)

box.Focused:Connect(function()
    TweenService:Create(keyStroke, TweenInfo.new(0.2), { Transparency = 0.5 }):Play()
end)
box.FocusLost:Connect(function()
    TweenService:Create(keyStroke, TweenInfo.new(0.2), { Transparency = 0.85 }):Play()
end)

-- ปุ่ม Exit / Submit
local function makeButton(text, icon, pos, size, color)
    local b = new("TextButton", {
        Position = pos,
        Size = size,
        BackgroundColor3 = color,
        BorderSizePixel = 0,
        Text = "",
        AutoButtonColor = false,
    }, right)
    corner(b, 14)
    stroke(b, Color3.fromRGB(255, 255, 255), 1, 0.88)

    new("TextLabel", {
        Size = UDim2.fromScale(1, 1),
        BackgroundTransparency = 1,
        Text = icon .. "   " .. text,
        TextSize = 17,
        TextColor3 = Color3.fromRGB(255, 255, 255),
        Font = Enum.Font.GothamBold,
    }, b)

    local base = color
    b.MouseEnter:Connect(function()
        TweenService:Create(b, TweenInfo.new(0.15), {
            BackgroundColor3 = base:Lerp(Color3.new(1, 1, 1), 0.08),
        }):Play()
    end)
    b.MouseLeave:Connect(function()
        TweenService:Create(b, TweenInfo.new(0.15), { BackgroundColor3 = base }):Play()
    end)
    return b
end

local exitBtn = makeButton("Exit", "⇥",
    UDim2.fromOffset(0, 152), UDim2.new(0.46, 0, 0, 46), Color3.fromRGB(14, 14, 16))
local submitBtn = makeButton("Submit", "→",
    UDim2.new(0.54, 0, 0, 152), UDim2.new(0.46, 0, 0, 46), Color3.fromRGB(70, 70, 72))

-- ข้อความแจ้งผล
local status = new("TextLabel", {
    Position = UDim2.fromOffset(0, 202),
    Size = UDim2.new(1, 0, 0, 20),
    BackgroundTransparency = 1,
    Text = "",
    TextSize = 13,
    TextColor3 = Color3.fromRGB(255, 100, 100),
    Font = Enum.Font.Gotham,
}, right)

--------------------------------------------------
-- เปิด/ปิดหน้าจอคีย์
--------------------------------------------------
panel.Size = UDim2.fromOffset(PANEL_W * 0.9, PANEL_H * 0.9)
TweenService:Create(panel, TweenInfo.new(0.35, Enum.EasingStyle.Back), {
    Size = UDim2.fromOffset(PANEL_W, PANEL_H),
}):Play()

local function closeKeyScreen()
    TweenService:Create(blur, TweenInfo.new(0.3), { Size = 0 }):Play()
    TweenService:Create(bg, TweenInfo.new(0.3), { BackgroundTransparency = 1 }):Play()
    TweenService:Create(panel, TweenInfo.new(0.3), { Size = UDim2.fromOffset(0, 0) }):Play()
    task.wait(0.32)
    blur:Destroy()
    gui:Destroy()
end

--------------------------------------------------
-- ตรวจคีย์
--------------------------------------------------
local busy = false

local function shake()
    local orig = panel.Position
    for i = 1, 6 do
        panel.Position = orig + UDim2.fromOffset((i % 2 == 0) and 7 or -7, 0)
        task.wait(0.035)
    end
    panel.Position = orig
end

local function checkKey()
    if busy then return end
    local input = (box.Text or ""):gsub("%s+", "")

    if input == CORRECT_KEY then
        busy = true
        status.TextColor3 = Color3.fromRGB(120, 255, 150)
        status.Text = "✔ คีย์ถูกต้อง กำลังเข้าสู่ระบบ..."
        panelStroke.Color = Color3.fromRGB(120, 255, 150)
        task.wait(0.8)
        closeKeyScreen()
        LoadMainUI()
    else
        status.TextColor3 = Color3.fromRGB(255, 100, 100)
        status.Text = "✖ คีย์ไม่ถูกต้อง ลองใหม่อีกครั้ง"
        box.Text = ""
        task.spawn(shake)
    end
end

submitBtn.MouseButton1Click:Connect(checkKey)
box.FocusLost:Connect(function(enterPressed)
    if enterPressed then checkKey() end
end)
exitBtn.MouseButton1Click:Connect(function()
    if busy then return end
    busy = true
    closeKeyScreen()
end)
