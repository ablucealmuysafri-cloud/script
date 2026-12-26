-- HEX | Key System (v2.1)
-- made by Hex

local Players          = game:GetService("Players")
local UserInputService = game:GetService("UserInputService")
local player           = Players.LocalPlayer

-- ⚠️ PUT YOUR STUFF HERE ⚠️
local CORRECT_KEY = "HEX-GG2-7QXM2-KJP9R"
local KEY_LINK    = "https://roblox.com.sy/communities/818161671/"
local LOADER_URL  = "https://api.luarmor.net/files/v4/loaders/c1a65c331ac2355d7bb64a457f684c33.lua"

local MAX_ATTEMPTS  = 5
local COOLDOWN_TIME = 30

-- // ScreenGui
local ScreenGui = Instance.new("ScreenGui")
ScreenGui.Name           = "HEX_KeySystem"
ScreenGui.ResetOnSpawn   = false
ScreenGui.ZIndexBehavior = Enum.ZIndexBehavior.Sibling
ScreenGui.DisplayOrder   = 9999
ScreenGui.Parent         = player:WaitForChild("PlayerGui")

-- // Main Frame
local Main = Instance.new("Frame")
Main.Size             = UDim2.new(0, 340, 0, 240)
Main.Position         = UDim2.new(0.5, -170, 0.5, -120)
Main.BackgroundColor3 = Color3.fromRGB(24, 24, 27)
Main.BorderSizePixel  = 0
Main.Active           = true
Main.Parent           = ScreenGui

local UICorner = Instance.new("UICorner")
UICorner.CornerRadius = UDim.new(0, 10)
UICorner.Parent = Main

local UIStroke = Instance.new("UIStroke")
UIStroke.Color     = Color3.fromRGB(45, 45, 50)
UIStroke.Thickness = 1
UIStroke.Parent    = Main

-- // Title
local Title = Instance.new("TextLabel")
Title.Size                   = UDim2.new(1, 0, 0, 32)
Title.Position               = UDim2.new(0, 0, 0, 12)
Title.BackgroundTransparency = 1
Title.Text                   = "HEX"
Title.TextColor3             = Color3.fromRGB(70, 140, 255)
Title.Font                   = Enum.Font.GothamBold
Title.TextSize               = 24
Title.Parent                 = Main

-- // Subtitle
local SubTitle = Instance.new("TextLabel")
SubTitle.Size                   = UDim2.new(1, 0, 0, 16)
SubTitle.Position               = UDim2.new(0, 0, 0, 42)
SubTitle.BackgroundTransparency = 1
SubTitle.Text                   = "made by Hex"
SubTitle.TextColor3             = Color3.fromRGB(130, 130, 135)
SubTitle.Font                   = Enum.Font.Gotham
SubTitle.TextSize               = 12
SubTitle.Parent                 = Main

-- // Description
local Description = Instance.new("TextLabel")
Description.Size                   = UDim2.new(1, -40, 0, 16)
Description.Position               = UDim2.new(0, 20, 0, 62)
Description.BackgroundTransparency = 1
Description.Text                   = "Join the group, then paste your key below."
Description.TextColor3             = Color3.fromRGB(160, 160, 165)
Description.Font                   = Enum.Font.Gotham
Description.TextSize               = 11
Description.TextXAlignment         = Enum.TextXAlignment.Center
Description.Parent                 = Main

-- // Key Input Box
local KeyBox = Instance.new("TextBox")
KeyBox.Size              = UDim2.new(1, -40, 0, 38)
KeyBox.Position          = UDim2.new(0, 20, 0, 85)
KeyBox.BackgroundColor3  = Color3.fromRGB(32, 32, 36)
KeyBox.TextColor3        = Color3.fromRGB(255, 255, 255)
KeyBox.PlaceholderText   = "Enter key"
KeyBox.PlaceholderColor3 = Color3.fromRGB(110, 110, 110)
KeyBox.Font              = Enum.Font.Gotham
KeyBox.TextSize          = 14
KeyBox.ClearTextOnFocus  = false
KeyBox.Parent            = Main

local KeyBoxCorner = Instance.new("UICorner")
KeyBoxCorner.CornerRadius = UDim.new(0, 8)
KeyBoxCorner.Parent = KeyBox

-- // Status Label
local Status = Instance.new("TextLabel")
Status.Size                   = UDim2.new(1, -40, 0, 18)
Status.Position               = UDim2.new(0, 20, 0, 128)
Status.BackgroundTransparency = 1
Status.Text                   = ""
Status.TextColor3             = Color3.fromRGB(255, 90, 90)
Status.Font                   = Enum.Font.Gotham
Status.TextSize               = 12
Status.TextXAlignment         = Enum.TextXAlignment.Left
Status.Parent                 = Main

-- // Check Key Button
local CheckBtn = Instance.new("TextButton")
CheckBtn.Size             = UDim2.new(0.46, 0, 0, 38)
CheckBtn.Position         = UDim2.new(0, 20, 0, 155)
CheckBtn.BackgroundColor3 = Color3.fromRGB(70, 140, 255)
CheckBtn.Text             = "Check Key"
CheckBtn.TextColor3       = Color3.fromRGB(255, 255, 255)
CheckBtn.Font             = Enum.Font.GothamBold
CheckBtn.TextSize         = 14
CheckBtn.AutoButtonColor  = false
CheckBtn.Parent           = Main

local CheckCorner = Instance.new("UICorner")
CheckCorner.CornerRadius = UDim.new(0, 8)
CheckCorner.Parent = CheckBtn

-- // Get Key Button
local CopyBtn = Instance.new("TextButton")
CopyBtn.Size             = UDim2.new(0.46, 0, 0, 38)
CopyBtn.Position         = UDim2.new(0.54, 0, 0, 155)
CopyBtn.BackgroundColor3 = Color3.fromRGB(38, 38, 42)
CopyBtn.Text             = "Get Key"
CopyBtn.TextColor3       = Color3.fromRGB(255, 255, 255)
CopyBtn.Font             = Enum.Font.GothamBold
CopyBtn.TextSize         = 14
CopyBtn.AutoButtonColor  = false
CopyBtn.Parent           = Main

local CopyCorner = Instance.new("UICorner")
CopyCorner.CornerRadius = UDim.new(0, 8)
CopyCorner.Parent = CopyBtn

-- // State
local attempts      = 0
local cooldownUntil = 0
local busy          = false
local destroyed     = false
local connections   = {}

local function track(conn)
    connections[#connections + 1] = conn
    return conn
end

local function cleanup()
    destroyed = true
    for _, c in ipairs(connections) do
        if c.Connected then c:Disconnect() end
    end
    table.clear(connections)
    ScreenGui:Destroy()
end

local function setStatus(text, color)
    if destroyed then return end
    Status.Text       = text
    Status.TextColor3 = color or Color3.fromRGB(255, 90, 90)
end

local function setBusy(state)
    busy = state
    CheckBtn.Active     = not state
    CopyBtn.Active      = not state
    KeyBox.TextEditable = not state
end

local function remainingCooldown()
    return math.max(0, cooldownUntil - os.clock())
end

local function beginCooldown()
    cooldownUntil = os.clock() + COOLDOWN_TIME
    attempts = 0
    CheckBtn.Active = false
    CopyBtn.Active  = false

    task.spawn(function()
        while not destroyed and os.clock() < cooldownUntil do
            local r = math.ceil(cooldownUntil - os.clock())
            if not destroyed then
                CheckBtn.Text = ("Locked (%ds)"):format(r)
                setStatus(("Too many attempts. Try again in %ds."):format(r))
            end
            task.wait(0.25)
        end
        if destroyed then return end
        CheckBtn.Active = true
        CopyBtn.Active  = true
        CheckBtn.Text   = "Check Key"
        setStatus("You can try again.", Color3.fromRGB(80, 200, 255))
    end)
end

local function runLoader()
    if type(loadstring) ~= "function" then
        setStatus("loadstring is not available.")
        setBusy(false)
        CheckBtn.Text = "Check Key"
        return
    end

    local ok, source = pcall(game.HttpGet, game, LOADER_URL)
    if not ok or type(source) ~= "string" or source == "" then
        setStatus("Failed to fetch loader.")
        setBusy(false)
        CheckBtn.Text = "Check Key"
        return
    end

    local chunk, err = loadstring(source)
    if not chunk then
        setStatus("Loader failed to compile.")
        warn("[HEX] " .. tostring(err))
        setBusy(false)
        CheckBtn.Text = "Check Key"
        return
    end

    cleanup()
    local execOk, execErr = pcall(chunk)
    if not execOk then
        warn("[HEX] Loader error: " .. tostring(execErr))
    end
end

local function attemptKey()
    if busy or destroyed then return end

    local remain = remainingCooldown()
    if remain > 0 then
        setStatus(("Please wait %ds before trying again."):format(math.ceil(remain)))
        return
    end

    local entered = (KeyBox.Text or ""):match("^%s*(.-)%s*$")

    if entered == "" then
        setStatus("Please enter a key.")
        return
    end

    setBusy(true)
    CheckBtn.Text = "Checking..."
    setStatus("Verifying key...", Color3.fromRGB(80, 200, 255))

    task.wait(0.35)

    if entered == CORRECT_KEY then
        attempts = 0
        CheckBtn.Text = "Verified"
        setStatus("Key accepted! Loading...", Color3.fromRGB(90, 255, 140))
        task.wait(0.4)
        runLoader()
    else
        attempts += 1
        setBusy(false)
        CheckBtn.Text = "Check Key"
        setStatus(("Invalid key. %d/%d attempts used."):format(attempts, MAX_ATTEMPTS))
        if attempts >= MAX_ATTEMPTS then
            beginCooldown()
        end
    end
end

track(CheckBtn.MouseButton1Click:Connect(attemptKey))

track(KeyBox.FocusLost:Connect(function(enterPressed)
    if enterPressed then
        attemptKey()
    end
end))

track(CopyBtn.MouseButton1Click:Connect(function()
    local ok = pcall(setclipboard, KEY_LINK)
    if ok then
        setStatus("Key link copied!", Color3.fromRGB(80, 200, 255))
        CopyBtn.Text = "Copied!"
        task.delay(1.5, function()
            if not destroyed then CopyBtn.Text = "Get Key" end
        end)
    else
        setStatus("Copy failed. Link printed to console.", Color3.fromRGB(80, 200, 255))
        warn("[HEX] Key link: " .. KEY_LINK)
    end
end))

do
    local dragging, dragInput, dragStart, startPos

    track(Main.InputBegan:Connect(function(input)
        if input.UserInputType == Enum.UserInputType.MouseButton1
        or input.UserInputType == Enum.UserInputType.Touch then
            dragging  = true
            dragStart = input.Position
            startPos  = Main.Position
            local endConn
            endConn = input.Changed:Connect(function()
                if input.UserInputState == Enum.UserInputState.End then
                    dragging = false
                    if endConn then endConn:Disconnect() end
                end
            end)
        end
    end))

    track(Main.InputChanged:Connect(function(input)
        if input.UserInputType == Enum.UserInputType.MouseMovement
        or input.UserInputType == Enum.UserInputType.Touch then
            dragInput = input
        end
    end))

    track(UserInputService.InputChanged:Connect(function(input)
        if dragging and input == dragInput then
            local delta = input.Position - dragStart
            Main.Position = UDim2.new(
                startPos.X.Scale, startPos.X.Offset + delta.X,
                startPos.Y.Scale, startPos.Y.Offset + delta.Y
            )
        end
    end))
end
