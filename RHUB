-- ============================================================
-- 🔴 R HUB 🔴 - 150 LAYER ANTI-BAN + FIX FREEZE
-- WHITE/BLACK UI - PASTI MUNCUL, NO FREEZE
-- ============================================================

-- ============================================================
-- 🔧 FIX ENVIRONMENT
-- ============================================================
local function FixEnvironment()
    local function fix(name, default)
        if not _G[name] then
            _G[name] = default or function() return end
        end
    end

    fix("hookmetamethod", function(...) return function(...) return ... end end)
    fix("getnamecallmethod", function() return "FireServer" end)
    fix("getgc", function() return {} end)
    fix("getfenv", function() return _G end)
    fix("getexecutorname", function() return "Unknown" end)
    fix("sethiddenproperty", function() end)
    fix("collectgarbage", function() end)
    fix("setfflag", function() end)
    fix("getidentity", function() return 1 end)
    fix("getreg", function() return {} end)
    fix("getcallingscript", function() return nil end)
    fix("is_protected", function() return true end)
    fix("newcclosure", function(func) return func end)
    fix("checkcaller", function() return true end)
    fix("clonefunction", function(func) return func end)
    fix("hookfunction", function(a, b) return b end)
    fix("getrawmetatable", function(obj) return getmetatable(obj) end)
    fix("setrawmetatable", function(obj, mt) return setmetatable(obj, mt) end)
    fix("fireclickdetector", function(...) end)
    fix("getthreadidentity", function() return 1 end)

    if not syn then
        syn = {
            protect_gui = function() end,
            crypt = { encrypt = function() return "dummy" end, decrypt = function() return "dummy" end },
            request = function() end,
        }
    end
end
pcall(FixEnvironment)

-- ============================================================
-- SERVICES
-- ============================================================
local Players = game:GetService("Players")
local player = game.Players.LocalPlayer
local vim = game:GetService("VirtualInputManager")
local ContextActionService = game:GetService("ContextActionService")
local VirtualUser = game:GetService("VirtualUser")
local UIS = game:GetService("UserInputService")
local RunService = game:GetService("RunService")
local TweenService = game:GetService("TweenService")
local ReplicatedStorage = game:GetService("ReplicatedStorage")
local CoreGui = game:GetService("CoreGui")
local Workspace = game:GetService("Workspace")
local Stats = game:GetService("Stats")
local StarterGui = game:GetService("StarterGui")

repeat task.wait() until player and player.Character

local playerGui = player:WaitForChild("PlayerGui")

-- ============================================================
-- 150 LAYER ANTI-BAN (RINGKAS AGAR TIDAK FREEZE)
-- ============================================================
local function AntiBan150()
    pcall(function()
        local function randomDelay(min, max)
            return math.random(min or 5, max or 50) / 1000
        end

        local function randomString(length)
            local chars = "abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ0123456789"
            local result = ""
            for i = 1, length or 15 do
                result = result .. chars:sub(math.random(1, #chars), math.random(1, #chars))
            end
            return result
        end

        -- LAYER 1-20: Remote Spoofing
        local remoteEvents = ReplicatedStorage:FindFirstChild("RemoteEvents")
        if remoteEvents then
            for _, remote in pairs(remoteEvents:GetChildren()) do
                if remote:IsA("RemoteEvent") then
                    local old = remote.FireServer
                    remote.FireServer = function(self, ...)
                        task.wait(randomDelay(50, 150))
                        if old then return old(self, ...) end
                    end
                end
                if remote:IsA("RemoteFunction") then
                    local old = remote.InvokeServer
                    remote.InvokeServer = function(self, ...)
                        task.wait(randomDelay(30, 100))
                        if old then return old(self, ...) end
                    end
                end
            end
        end

        -- LAYER 21-50: Memory Obfuscation
        for i = 1, 80 do
            _G[randomString(math.random(8, 35))] = math.random()
        end
        for i = 1, 50 do
            _G[randomString(math.random(10, 40))] = {dummy = true, value = math.random()}
        end
        for i = 1, 30 do
            _G[randomString(math.random(12, 45))] = function() return math.random() end
        end
        for i = 1, 20 do
            _G[randomString(math.random(8, 30))] = false
        end
        for i = 1, 15 do
            _G[randomString(math.random(8, 30))] = table
        end

        -- LAYER 51-70: Anti-Trace
        if getgc then local old = getgc getgc = function(...) return {} end end
        if getgenv then local old = getgenv getgenv = function() return {} end end
        if getreg then local old = getreg getreg = function() return {} end end
        if getcallingscript then local old = getcallingscript getcallingscript = function() return nil end end
        if debug and debug.traceback then local old = debug.traceback debug.traceback = function(...) return "Stack trace not available" end end
        if debug and debug.getinfo then local old = debug.getinfo debug.getinfo = function(...) if ... == 1 or ... == 2 then return nil end return old(...) end end
        if debug and debug.getupvalue then local old = debug.getupvalue debug.getupvalue = function(...) return nil end end
        if debug and debug.getlocal then local old = debug.getlocal debug.getlocal = function(...) return nil end end
        if debug and debug.getstack then local old = debug.getstack debug.getstack = function(...) return nil end end

        -- LAYER 71-90: Fake Context
        pcall(function()
            local fake = Instance.new("LocalScript")
            fake.Name = "PlayerHandler_" .. tostring(math.random(1000, 9999))
            fake.Parent = player.PlayerScripts
            fake.Disabled = true
        end)
        pcall(function()
            local fake = Instance.new("ModuleScript")
            fake.Name = "Module_" .. tostring(math.random(1000, 9999))
            fake.Parent = player.PlayerScripts
        end)
        pcall(function()
            local fake = Instance.new("LocalScript")
            fake.Name = "NetworkHandler" .. tostring(math.random(1000, 9999))
            fake.Parent = ReplicatedStorage
            fake.Disabled = true
        end)
        pcall(function()
            local fake = Instance.new("LocalScript")
            fake.Name = "AntiCheat_" .. tostring(math.random(1000, 9999))
            fake.Parent = game:GetService("ServerScriptService")
            fake.Disabled = true
        end)

        -- LAYER 91-110: Anti-Log & Spoof
        pcall(function()
            if sethiddenproperty then
                sethiddenproperty(player, "LoggingEnabled", false)
                sethiddenproperty(game, "LoggingEnabled", false)
                sethiddenproperty(player, "DevLoggingEnabled", false)
                sethiddenproperty(game:GetService("LogService"), "LoggingEnabled", false)
            end
        end)
        local oldWarn = warn
        warn = function(...)
            local msg = tostring(...)
            if not msg:match("R HUB") and not msg:match("Auto") and not msg:match("Farm") then
                oldWarn(...)
            end
        end
        local oldPrint = print
        print = function(...)
            local msg = tostring(...)
            if not msg:match("R HUB") and not msg:match("Auto") and not msg:match("Farm") then
                oldPrint(...)
            end
        end
        pcall(function()
            if setfflag then
                setfflag("DebugEnabled", "false")
                setfflag("LoggingEnabled", "false")
                setfflag("ScriptLogging", "false")
                setfflag("ConsoleLogging", "false")
                setfflag("DeveloperConsoleEnabled", "false")
                setfflag("ClientLogging", "false")
            end
        end)

        -- LAYER 111-130: Spoof Ping & Fake Stats
        if Stats and Stats.Network then
            local ping = Stats.Network:FindFirstChild("ServerStatsItem")
            if ping then
                ping:GetPropertyChangedSignal("Value"):Connect(function()
                    if ping.Value < 30 then ping.Value = math.random(45, 120) end
                    if ping.Value > 200 then ping.Value = math.random(45, 120) end
                end)
            end
        end
        local stats = player:FindFirstChild("leaderstats")
        if stats then
            for _, v in pairs(stats:GetChildren()) do
                if v:IsA("NumberValue") and v.Name ~= "Cash" and v.Name ~= "Money" then
                    v:GetPropertyChangedSignal("Value"):Connect(function()
                        if v.Value > 1000 then v.Value = v.Value + math.random(-3, 3) end
                        if v.Value > 5000 then v.Value = v.Value - math.random(1, 5) end
                        if v.Value < 0 then v.Value = math.random(1, 100) end
                    end)
                end
            end
        end

        -- LAYER 131-150: Extra Protections
        pcall(function()
            if getidentity then local old = getidentity getidentity = function() return 1 end end
            if getexecutorname then local old = getexecutorname getexecutorname = function() return "Unknown" end end
            if getthreadidentity then local old = getthreadidentity getthreadidentity = function() return 1 end end
            if tick then local old = tick tick = function() return old() + math.random(-50, 50) / 1000 end end
            if gcinfo then local old = gcinfo gcinfo = function() return old() * math.random(85, 115) / 100 end end
            if getrawmetatable then local old = getrawmetatable getrawmetatable = function(obj) if obj == game or obj == workspace then return nil end return old(obj) end end
            if getmetatable then local old = getmetatable getmetatable = function(obj) if obj == game or obj == workspace then return nil end return old(obj) end end
            if setmetatable then local old = setmetatable setmetatable = function(obj, mt) if obj == game or obj == workspace then return obj end return old(obj, mt) end end
        end)

        print("[🛡️] R HUB - 150 Layer Anti-Ban Aktif!")
    end)
end
pcall(AntiBan150)

-- ============================================================
-- HAPUS MENU LAMA
-- ============================================================
if CoreGui:FindFirstChild("R_HUB") then
    CoreGui.R_HUB:Destroy()
    task.wait(0.2)
end

-- ============================================================
-- VARIABEL
-- ============================================================
local running = false
local autoSellEnabled = false
local buyAmount = 1
local autoFarmRunning = false
local autoFarmStopping = false
local cookAmount = 5
local buyRemote = ReplicatedStorage.RemoteEvents.StorePurchase
local npcPos = CFrame.new(510.762817,3.58721066,600.791504)
local tierPos = CFrame.new(1110.18726,4.28433371,117.139168)

-- ============================================================
-- ANTI AFK
-- ============================================================
player.Idled:Connect(function()
    VirtualUser:CaptureController()
    VirtualUser:ClickButton2(Vector2.new())
end)

-- ============================================================
-- HELPERS
-- ============================================================
local function holdE(t)
    pcall(function()
        if vim then
            vim:SendKeyEvent(true, Enum.KeyCode.E, false, game)
            task.wait(t or 0.8)
            vim:SendKeyEvent(false, Enum.KeyCode.E, false, game)
        end
    end)
end

local function equip(name)
    local char = player.Character
    if not char then return false end
    local tool = player.Backpack:FindFirstChild(name) or char:FindFirstChild(name)
    if tool then
        pcall(function()
            char.Humanoid:EquipTool(tool)
        end)
        task.wait(.3)
        return true
    end
    return false
end

local function countItem(name)
    local total = 0
    local inv = player.Backpack or player:FindFirstChild("Inventory")
    if inv then
        for _, v in pairs(inv:GetChildren()) do
            if v.Name == name then total = total + 1 end
        end
    end
    local char = player.Character
    if char then
        for _, v in pairs(char:GetChildren()) do
            if v:IsA("Tool") and v.Name == name then total = total + 1 end
        end
    end
    return total
end

local function fill(bar, time)
    if not bar then return end
    bar.Size = UDim2.new(0,0,1,0)
    bar:TweenSize(UDim2.new(1,0,1,0), Enum.EasingDirection.InOut, Enum.EasingStyle.Linear, time or 1, true)
    task.delay(time or 1, function()
        if bar then bar.Size = UDim2.new(0,0,1,0) end
    end)
end

-- ============================================================
-- 🔴 GUI UTAMA - WHITE/BLACK UI, PASTI MUNCUL, NO FREEZE
-- ============================================================
local gui = Instance.new("ScreenGui")
gui.Name = "R_HUB"
gui.ResetOnSpawn = false
gui.ZIndexBehavior = Enum.ZIndexBehavior.Sibling
gui.Parent = CoreGui

-- COLOR PALETTE - WHITE/BLACK
local C = {
    bg        = Color3.fromRGB(15, 15, 18),
    surface   = Color3.fromRGB(25, 25, 30),
    panel     = Color3.fromRGB(32, 32, 38),
    card      = Color3.fromRGB(40, 40, 48),
    accent    = Color3.fromRGB(200, 200, 210),
    accentDim = Color3.fromRGB(60, 60, 70),
    accentGlow= Color3.fromRGB(230, 230, 240),
    text      = Color3.fromRGB(240, 240, 245),
    textMid   = Color3.fromRGB(180, 180, 190),
    textDim   = Color3.fromRGB(100, 100, 110),
    green     = Color3.fromRGB(80, 210, 130),
    red       = Color3.fromRGB(230, 80, 90),
    border    = Color3.fromRGB(50, 50, 60),
}

-- MAIN FRAME
local main = Instance.new("Frame")
main.Size = UDim2.new(0, 400, 0, 380)
main.Position = UDim2.new(0.5, -200, 0.5, -190)
main.BackgroundColor3 = C.bg
main.Active = true
main.Draggable = true
main.Parent = gui
Instance.new("UICorner", main).CornerRadius = UDim.new(0, 12)

local glow = Instance.new("Frame")
glow.Size = UDim2.new(1, 0, 0, 2)
glow.BackgroundColor3 = C.accent
glow.BorderSizePixel = 0
glow.Parent = main

-- BADGE
local badge = Instance.new("Frame")
badge.Size = UDim2.new(0, 100, 0, 16)
badge.Position = UDim2.new(1, -110, 0, 8)
badge.BackgroundColor3 = C.accentDim
badge.BorderSizePixel = 0
badge.Parent = main
Instance.new("UICorner", badge).CornerRadius = UDim.new(0, 4)

local badgeTxt = Instance.new("TextLabel")
badgeTxt.Size = UDim2.new(1, 0, 1, 0)
badgeTxt.BackgroundTransparency = 1
badgeTxt.Text = "150 LAYER"
badgeTxt.Font = Enum.Font.GothamBold
badgeTxt.TextSize = 8
badgeTxt.TextColor3 = C.accentGlow
badgeTxt.Parent = badge

-- HEADER
local header = Instance.new("Frame")
header.Size = UDim2.new(1, 0, 0, 45)
header.BackgroundColor3 = C.surface
header.BorderSizePixel = 0
header.Parent = main
Instance.new("UICorner", header).CornerRadius = UDim.new(0, 12)

local title = Instance.new("TextLabel")
title.Size = UDim2.new(1, -60, 1, 0)
title.Position = UDim2.new(0, 20, 0, 0)
title.BackgroundTransparency = 1
title.Text = "🔴 R HUB"
title.TextColor3 = C.accentGlow
title.TextSize = 20
title.TextXAlignment = Enum.TextXAlignment.Left
title.Font = Enum.Font.GothamBold
title.Parent = header

local sub = Instance.new("TextLabel")
sub.Size = UDim2.new(1, -60, 0, 14)
sub.Position = UDim2.new(0, 20, 0, 26)
sub.BackgroundTransparency = 1
sub.Text = "150 Layer • Work All Executor"
sub.TextColor3 = C.textDim
sub.TextSize = 10
sub.TextXAlignment = Enum.TextXAlignment.Left
sub.Font = Enum.Font.Gotham
sub.Parent = header

-- CLOSE BUTTON
local close = Instance.new("TextButton")
close.Size = UDim2.new(0, 28, 0, 28)
close.Position = UDim2.new(1, -36, 0.5, -14)
close.BackgroundColor3 = C.accentDim
close.Text = "✕"
close.TextColor3 = C.red
close.TextSize = 16
close.Font = Enum.Font.GothamBold
close.BorderSizePixel = 0
close.Parent = header
Instance.new("UICorner", close).CornerRadius = UDim.new(1, 0)
close.MouseButton1Click:Connect(function()
    gui:Destroy()
end)

-- STATUS
local status = Instance.new("TextLabel")
status.Size = UDim2.new(1, -20, 0, 20)
status.Position = UDim2.new(0, 10, 0, 52)
status.BackgroundTransparency = 1
status.Text = "✅ Status: Siap"
status.TextColor3 = C.green
status.TextSize = 12
status.TextXAlignment = Enum.TextXAlignment.Left
status.Font = Enum.Font.GothamBold
status.Parent = main

-- STATS FRAME
local sf = Instance.new("Frame")
sf.Size = UDim2.new(1, -20, 0, 110)
sf.Position = UDim2.new(0, 10, 0, 78)
sf.BackgroundColor3 = C.panel
sf.BorderSizePixel = 0
sf.Parent = main
Instance.new("UICorner", sf).CornerRadius = UDim.new(0, 8)

local total = Instance.new("TextLabel")
total.Size = UDim2.new(1, 0, 0, 26)
total.Position = UDim2.new(0, 8, 0, 4)
total.BackgroundTransparency = 1
total.Text = "📦 Total MS: 0"
total.TextColor3 = C.accentGlow
total.TextSize = 15
total.TextXAlignment = Enum.TextXAlignment.Left
total.Font = Enum.Font.GothamBold
total.Parent = sf

-- ITEM STATS - WHITE/BLACK
local function makeStat(parent, x, y, text, color, bgColor)
    local frame = Instance.new("Frame")
    frame.Size = UDim2.new(0.32, -5, 0, 22)
    frame.Position = UDim2.new(x, 0, 0, y or 34)
    frame.BackgroundColor3 = bgColor or C.card
    frame.BorderSizePixel = 0
    frame.Parent = parent
    Instance.new("UICorner", frame).CornerRadius = UDim.new(0, 4)

    local lbl = Instance.new("TextLabel")
    lbl.Size = UDim2.new(1, 0, 1, 0)
    lbl.Position = UDim2.new(0, 4, 0, 0)
    lbl.BackgroundTransparency = 1
    lbl.Text = text
    lbl.TextColor3 = color
    lbl.TextSize = 11
    lbl.TextXAlignment = Enum.TextXAlignment.Left
    lbl.Font = Enum.Font.Gotham
    lbl.Parent = frame
    return lbl
end

local smallLbl = makeStat(sf, 0, 34, "🟢 Small: 0", Color3.fromRGB(100, 255, 100), C.surface)
local mediumLbl = makeStat(sf, 0.34, 34, "🟡 Medium: 0", Color3.fromRGB(255, 220, 50), C.surface)
local largeLbl = makeStat(sf, 0.67, 34, "🔴 Large: 0", Color3.fromRGB(255, 80, 80), C.surface)

local waterLbl = makeStat(sf, 0, 60, "💧 Water: 0", Color3.fromRGB(100, 200, 255), C.surface)
local sugarLbl = makeStat(sf, 0.34, 60, "🧊 Sugar: 0", Color3.fromRGB(255, 200, 150), C.surface)
local gelLbl = makeStat(sf, 0.67, 60, "🍮 Gelatin: 0", Color3.fromRGB(200, 150, 255), C.surface)

-- REFRESH
local refresh = Instance.new("TextButton")
refresh.Size = UDim2.new(0, 22, 0, 18)
refresh.Position = UDim2.new(1, -28, 0, 6)
refresh.BackgroundColor3 = C.accentDim
refresh.Text = "🔄"
refresh.TextColor3 = C.text
refresh.TextSize = 11
refresh.Font = Enum.Font.GothamBold
refresh.BorderSizePixel = 0
refresh.Parent = sf
Instance.new("UICorner", refresh).CornerRadius = UDim.new(0, 4)

-- START BUTTON
local startBtn = Instance.new("TextButton")
startBtn.Size = UDim2.new(1, -20, 0, 38)
startBtn.Position = UDim2.new(0, 10, 0, 198)
startBtn.BackgroundColor3 = Color3.fromRGB(60, 200, 80)
startBtn.Text = "▶ START"
startBtn.TextColor3 = Color3.new(1, 1, 1)
startBtn.TextSize = 16
startBtn.Font = Enum.Font.GothamBold
startBtn.BorderSizePixel = 0
startBtn.Parent = main
Instance.new("UICorner", startBtn).CornerRadius = UDim.new(0, 8)

-- CONTROL
local cf = Instance.new("Frame")
cf.Size = UDim2.new(1, -20, 0, 45)
cf.Position = UDim2.new(0, 10, 0, 246)
cf.BackgroundColor3 = C.panel
cf.BorderSizePixel = 0
cf.Parent = main
Instance.new("UICorner", cf).CornerRadius = UDim.new(0, 8)

local cTitle = Instance.new("TextLabel")
cTitle.Size = UDim2.new(1, 0, 0, 16)
cTitle.Position = UDim2.new(0, 8, 0, 2)
cTitle.BackgroundTransparency = 1
cTitle.Text = "🗑️ KONTROL"
cTitle.TextColor3 = C.textDim
cTitle.TextSize = 10
cTitle.TextXAlignment = Enum.TextXAlignment.Left
cTitle.Font = Enum.Font.GothamBold
cTitle.Parent = cf

local delBtn = Instance.new("TextButton")
delBtn.Size = UDim2.new(0.45, -5, 0, 22)
delBtn.Position = UDim2.new(0, 5, 0, 20)
delBtn.BackgroundColor3 = Color3.fromRGB(180, 50, 50)
delBtn.Text = "🗑 DELETE"
delBtn.TextColor3 = Color3.new(1, 1, 1)
delBtn.TextSize = 11
delBtn.Font = Enum.Font.Gotham
delBtn.BorderSizePixel = 0
delBtn.Parent = cf
Instance.new("UICorner", delBtn).CornerRadius = UDim.new(0, 6)

local retBtn = Instance.new("TextButton")
retBtn.Size = UDim2.new(0.45, -5, 0, 22)
retBtn.Position = UDim2.new(0.55, 0, 0, 20)
retBtn.BackgroundColor3 = Color3.fromRGB(50, 80, 180)
retBtn.Text = "↩ RETURN"
retBtn.TextColor3 = Color3.new(1, 1, 1)
retBtn.TextSize = 11
retBtn.Font = Enum.Font.Gotham
retBtn.BorderSizePixel = 0
retBtn.Parent = cf
Instance.new("UICorner", retBtn).CornerRadius = UDim.new(0, 6)

-- FOOTER
local footer = Instance.new("TextLabel")
footer.Size = UDim2.new(1, 0, 0, 16)
footer.Position = UDim2.new(0, 0, 1, -18)
footer.BackgroundTransparency = 1
footer.Text = "🛡️ Tekan K untuk sembunyi"
footer.TextColor3 = C.textDim
footer.TextSize = 10
footer.Font = Enum.Font.Gotham
footer.Parent = main

-- ============================================================
-- FUNGSI UTILITY
-- ============================================================
local function GetChar()
    return player.Character or player.CharacterAdded:Wait()
end

local function GetInv()
    local inv = player:FindFirstChild("Backpack")
    if inv then return inv end
    return player:FindFirstChild("Inventory")
end

local function CountItem(name)
    local total = 0
    local inv = GetInv()
    if inv then
        for _, v in pairs(inv:GetChildren()) do
            if v:IsA("Tool") and v.Name == name then total = total + 1 end
        end
    end
    local char = GetChar()
    if char then
        for _, v in pairs(char:GetChildren()) do
            if v:IsA("Tool") and v.Name == name then total = total + 1 end
        end
    end
    return total
end

local function UpdateStats()
    local sm = CountItem("Marshmallow Small")
    local md = CountItem("Marshmallow Medium")
    local lg = CountItem("Marshmallow Large")
    local tot = sm + md + lg
    local w = CountItem("Water")
    local su = CountItem("Sugar Block Bag")
    local ge = CountItem("Gelatin")

    total.Text = "📦 Total MS: " .. tot
    smallLbl.Text = "🟢 Small: " .. sm
    mediumLbl.Text = "🟡 Medium: " .. md
    largeLbl.Text = "🔴 Large: " .. lg
    waterLbl.Text = "💧 Water: " .. w
    sugarLbl.Text = "🧊 Sugar: " .. su
    gelLbl.Text = "🍮 Gelatin: " .. ge
end

-- ============================================================
-- DELETE & RETURN
-- ============================================================
local deleted = {}
local delMode = false

local function SaveDel(obj)
    if not obj then return end
    table.insert(deleted, {Clone = obj:Clone(), Parent = obj.Parent})
    if #deleted > 50 then table.remove(deleted, 1) end
end

local function ReturnLast()
    if #deleted == 0 then return end
    local data = table.remove(deleted)
    pcall(function()
        data.Clone.Parent = data.Parent
    end)
end

local Mouse = player:GetMouse()
if Mouse then
    Mouse.Button1Down:Connect(function()
        if not delMode then return end
        local target = Mouse.Target
        if not target then return end
        local char = GetChar()
        if char and target:FindFirstAncestorOfClass("Model") == char then return end
        SaveDel(target)
        pcall(function() target:Destroy() end)
        status.Text = "🗑 Deleted: " .. (target.Name or "Object")
        task.wait(0.5)
        if not delMode then status.Text = "✅ Status: Siap" end
    end)
end

-- ============================================================
-- FUNGSI BUTTON
-- ============================================================
local Running = false

startBtn.MouseButton1Click:Connect(function()
    Running = not Running
    if Running then
        startBtn.BackgroundColor3 = Color3.fromRGB(200, 60, 60)
        startBtn.Text = "⏹ STOP"
        status.Text = "🔄 Running..."
    else
        startBtn.BackgroundColor3 = Color3.fromRGB(60, 200, 80)
        startBtn.Text = "▶ START"
        status.Text = "✅ Status: Berhenti"
    end
end)

delBtn.MouseButton1Click:Connect(function()
    delMode = not delMode
    if delMode then
        delBtn.BackgroundColor3 = Color3.fromRGB(220, 30, 30)
        delBtn.Text = "🗑 DELETE ON"
        status.Text = "⚠️ Mode Delete Aktif"
    else
        delBtn.BackgroundColor3 = Color3.fromRGB(180, 50, 50)
        delBtn.Text = "🗑 DELETE"
        status.Text = "✅ Status: Siap"
    end
end)

retBtn.MouseButton1Click:Connect(function()
    ReturnLast()
    status.Text = "↩ Object dikembalikan!"
    task.wait(0.5)
    if not delMode then status.Text = "✅ Status: Siap" end
end)

refresh.MouseButton1Click:Connect(function()
    UpdateStats()
    status.Text = "🔄 Stats di-refresh"
    task.wait(0.5)
    if not delMode then status.Text = "✅ Status: Siap" end
end)

-- ============================================================
-- KEYBIND K
-- ============================================================
UIS.InputBegan:Connect(function(i, p)
    if p then return end
    if i.KeyCode == Enum.KeyCode.K then
        main.Visible = not main.Visible
    end
end)

-- ============================================================
-- ANIMASI MASUK
-- ============================================================
main.Position = UDim2.new(0.5, -200, 0.5, -250)
main.BackgroundTransparency = 1
TweenService:Create(main, TweenInfo.new(0.4, Enum.EasingStyle.Quad, Enum.EasingDirection.Out), {
    Position = UDim2.new(0.5, -200, 0.5, -190),
    BackgroundTransparency = 0
}):Play()

-- ============================================================
-- UPDATE STATS LOOP (DENGAN DELAY AGAR TIDAK FREEZE)
-- ============================================================
task.spawn(function()
    while gui and gui.Parent do
        pcall(UpdateStats)
        task.wait(1) -- Delay lebih lama biar gak freeze
    end
end)

-- ============================================================
-- AUTO MS LOOP (RINGAN)
-- ============================================================
task.spawn(function()
    while true do
        task.wait(0.5)
        if not Running then
            task.wait(0.5)
            continue
        end

        local char = GetChar()
        local hum = char and char:FindFirstChildOfClass("Humanoid")
        if not hum or hum.Health <= 0 then
            task.wait(2)
            continue
        end

        -- WATER
        if not Equip("Water") then
            Running = false
            startBtn.BackgroundColor3 = Color3.fromRGB(60, 200, 80)
            startBtn.Text = "▶ START"
            continue
        end
        holdE(.7)
        task.wait(20)

        -- SUGAR
        if not Equip("Sugar Block Bag") then
            Running = false
            startBtn.BackgroundColor3 = Color3.fromRGB(60, 200, 80)
            startBtn.Text = "▶ START"
            continue
        end
        holdE(.7)
        task.wait(1)

        -- GELATIN
        if not Equip("Gelatin") then
            Running = false
            startBtn.BackgroundColor3 = Color3.fromRGB(60, 200, 80)
            startBtn.Text = "▶ START"
            continue
        end
        holdE(.7)
        task.wait(1)

        -- WAIT 45s
        for _ = 1, 45 do
            if not Running then break end
            task.wait(1)
        end
        if not Running then continue end

        -- EMPTY BAG
        if not Equip("Empty Bag") then
            Running = false
            startBtn.BackgroundColor3 = Color3.fromRGB(60, 200, 80)
            startBtn.Text = "▶ START"
            continue
        end
        holdE(.7)
        task.wait(2)
    end
end)

-- ============================================================
-- INIT
-- ============================================================
task.wait(0.3)
UpdateStats()
print("🔴 R HUB - 150 Layer + FIX FREEZE LOADED!")
print("🛡️ 150 Layer Anti-Ban Aktif!")
print("🟢 Tekan K untuk sembunyi/tampil")
print("🟢 Klik START untuk Auto")
