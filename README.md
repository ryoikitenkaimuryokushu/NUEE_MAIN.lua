
--==================================================
-- NUEE HUB | V-TEST 38
-- GUI SIMULATOR
-- LocalScript: StarterPlayer > StarterPlayerScripts
--==================================================

local Players = game:GetService("Players")
local UIS = game:GetService("UserInputService")
local RunService = game:GetService("RunService")
local player = Players.LocalPlayer

local old = player.PlayerGui:FindFirstChild("NUEE_HUB")
if old then old:Destroy() end

local gui = Instance.new("ScreenGui")
gui.Name = "NUEE_HUB"
gui.ResetOnSpawn = false
gui.Parent = player:WaitForChild("PlayerGui")

local function create(class, props, parent)
    local obj = Instance.new(class)
    for k,v in pairs(props or {}) do
        obj[k] = v
    end
    obj.Parent = parent
    return obj
end

local function corner(obj, radius)
    create("UICorner", {
        CornerRadius = UDim.new(0, radius or 6)
    }, obj)
end

local function stroke(obj, color, thickness)
    create("UIStroke", {
        Color = color or Color3.fromRGB(100,100,100),
        Thickness = thickness or 1
    }, obj)
end

local RED = Color3.fromRGB(190,35,45)
local DARK = Color3.fromRGB(17,17,20)
local PANEL = Color3.fromRGB(25,25,29)
local LIGHT = Color3.fromRGB(220,220,225)
local GREY = Color3.fromRGB(120,120,130)

--==================================================
-- MAIN WINDOW
--==================================================

local main = create("Frame", {
    Name = "Main",
    Size = UDim2.fromOffset(560,300),
    Position = UDim2.new(0.5,-280,0.5,-150),
    BackgroundColor3 = DARK,
    BackgroundTransparency = 0.08,
    BorderSizePixel = 0
}, gui)
corner(main,9)
stroke(main,RED,1.5)

-- Header
local header = create("Frame", {
    Size = UDim2.new(1,0,0,35),
    BackgroundColor3 = Color3.fromRGB(30,30,35),
    BorderSizePixel = 0
}, main)
corner(header,8)

create("TextLabel", {
    Size = UDim2.new(1,-100,1,0),
    Position = UDim2.fromOffset(12,0),
    BackgroundTransparency = 1,
    Text = "NUEE HUB  |  V-TEST 38",
    TextColor3 = LIGHT,
    Font = Enum.Font.GothamBold,
    TextSize = 14,
    TextXAlignment = Enum.TextXAlignment.Left
}, header)

local close = create("TextButton", {
    Size = UDim2.fromOffset(28,25),
    Position = UDim2.new(1,-34,0,5),
    BackgroundColor3 = RED,
    Text = "X",
    TextColor3 = Color3.new(1,1,1),
    Font = Enum.Font.GothamBold,
    TextSize = 12,
    BorderSizePixel = 0
}, header)
corner(close,5)
close.MouseButton1Click:Connect(function()
    gui:Destroy()
end)

-- Drag main window
local dragging = false
local dragStart, startPos

header.InputBegan:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.MouseButton1
    or input.UserInputType == Enum.UserInputType.Touch then
        dragging = true
        dragStart = input.Position
        startPos = main.Position
    end
end)

UIS.InputChanged:Connect(function(input)
    if dragging and (
        input.UserInputType == Enum.UserInputType.MouseMovement
        or input.UserInputType == Enum.UserInputType.Touch
    ) then
        local delta = input.Position - dragStart
        main.Position = UDim2.new(
            startPos.X.Scale,
            startPos.X.Offset + delta.X,
            startPos.Y.Scale,
            startPos.Y.Offset + delta.Y
        )
    end
end)

UIS.InputEnded:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.MouseButton1
    or input.UserInputType == Enum.UserInputType.Touch then
        dragging = false
    end
end)

--==================================================
-- SIDEBAR
--==================================================

local sidebar = create("ScrollingFrame", {
    Name = "TabPanel",
    Size = UDim2.fromOffset(125,255),
    Position = UDim2.fromOffset(5,40),
    BackgroundColor3 = PANEL,
    BorderSizePixel = 0,
    ScrollBarThickness = 3,
    ScrollBarImageColor3 = RED,
    CanvasSize = UDim2.new(0,0,0,0),
    AutomaticCanvasSize = Enum.AutomaticSize.Y
}, main)
corner(sidebar,6)

local tabLayout = create("UIListLayout", {
    Padding = UDim.new(0,5),
    SortOrder = Enum.SortOrder.LayoutOrder
}, sidebar)

create("UIPadding", {
    PaddingTop = UDim.new(0,7),
    PaddingLeft = UDim.new(0,6),
    PaddingRight = UDim.new(0,6),
    PaddingBottom = UDim.new(0,7)
}, sidebar)

-- Drag sidebar vertically
local sideDrag = false
local sideStart
local sidePosition

sidebar.InputBegan:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.MouseButton2 then
        sideDrag = true
        sideStart = input.Position
        sidePosition = sidebar.Position
    end
end)

UIS.InputChanged:Connect(function(input)
    if sideDrag and input.UserInputType == Enum.UserInputType.MouseMovement then
        local delta = input.Position - sideStart
        sidebar.Position = UDim2.new(
            sidePosition.X.Scale,
            sidePosition.X.Offset,
            sidePosition.Y.Scale,
            math.clamp(sidePosition.Y.Offset + delta.Y, 38, 295)
        )
    end
end)

UIS.InputEnded:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.MouseButton2 then
        sideDrag = false
    end
end)

--==================================================
-- CONTENT AREA
--==================================================

local content = create("Frame", {
    Size = UDim2.new(1,-140,1,-45),
    Position = UDim2.fromOffset(135,40),
    BackgroundColor3 = PANEL,
    BorderSizePixel = 0
}, main)
corner(content,6)

local pages = {}
local activeTab

local function makePage(name)
    local page = create("ScrollingFrame", {
        Name = name,
        Size = UDim2.new(1,-12,1,-12),
        Position = UDim2.fromOffset(6,6),
        BackgroundTransparency = 1,
        BorderSizePixel = 0,
        ScrollBarThickness = 3,
        ScrollBarImageColor3 = RED,
        CanvasSize = UDim2.new(0,0,0,0),
        AutomaticCanvasSize = Enum.AutomaticSize.Y,
        Visible = false
    }, content)

    create("UIListLayout", {
        Padding = UDim.new(0,7),
        SortOrder = Enum.SortOrder.LayoutOrder
    }, page)

    pages[name] = page
    return page
end

local function showPage(name)
    for pageName,page in pairs(pages) do
        page.Visible = pageName == name
    end
    activeTab = name
end

local function label(parent, text, height)
    return create("TextLabel", {
        Size = UDim2.new(1,-8,0,height or 27),
        BackgroundColor3 = Color3.fromRGB(34,34,39),
        BorderSizePixel = 0,
        Text = text,
        TextColor3 = LIGHT,
        Font = Enum.Font.Gotham,
        TextSize = 12,
        TextXAlignment = Enum.TextXAlignment.Left
    }, parent)
end

local function button(parent, text, callback)
    local b = create("TextButton", {
        Size = UDim2.new(1,-8,0,30),
        BackgroundColor3 = Color3.fromRGB(43,43,49),
        BorderSizePixel = 0,
        Text = text,
        TextColor3 = LIGHT,
        Font = Enum.Font.GothamBold,
        TextSize = 11
    }, parent)
    corner(b,5)
    b.MouseButton1Click:Connect(callback or function() end)
    return b
end

local function input(parent, placeholder, default)
    local box = create("TextBox", {
        Size = UDim2.new(1,-8,0,30),
        BackgroundColor3 = Color3.fromRGB(35,35,40),
        BorderSizePixel = 0,
        PlaceholderText = placeholder,
        Text = default or "",
        TextColor3 = LIGHT,
        PlaceholderColor3 = GREY,
        Font = Enum.Font.Gotham,
        TextSize = 11,
        ClearTextOnFocus = false
    }, parent)
    corner(box,5)
    return box
end

--==================================================
-- DASHBOARD
--==================================================

local dashboard = makePage("DASHBOARD")

label(dashboard,"  DASHBOARD",30)
label(dashboard,"  Welcome to NUEE HUB",35)
label(dashboard,"  User: "..player.Name,28)
label(dashboard,"  Display: "..player.DisplayName,28)

local sizeX = input(dashboard,"GUI Width","560")
local sizeY = input(dashboard,"GUI Height","300")

button(dashboard,"APPLY GUI SIZE",function()
    local x = tonumber(sizeX.Text)
    local y = tonumber(sizeY.Text)
    if x and y then
        main.Size = UDim2.fromOffset(
            math.clamp(x,400,900),
            math.clamp(y,250,700)
        )
    end
end)

--==================================================
-- PLAYER PAGE
--==================================================

local playerPage = makePage("PLAYER")

label(playerPage,"  PLAYER SETTINGS",30)

local settingsPanel = create("Frame", {
    Size = UDim2.new(1,-8,0,34),
    BackgroundColor3 = Color3.fromRGB(38,38,44),
    BorderSizePixel = 0
}, playerPage)
corner(settingsPanel,5)

local settingsTitle = create("TextButton", {
    Size = UDim2.new(1,0,1,0),
    BackgroundTransparency = 1,
    Text = "  PLAYER  ▼",
    TextColor3 = LIGHT,
    Font = Enum.Font.GothamBold,
    TextSize = 12,
    TextXAlignment = Enum.TextXAlignment.Left
}, settingsPanel)

local settingsBody = create("Frame", {
    Size = UDim2.new(1,0,0,0),
    Position = UDim2.fromOffset(0,35),
    BackgroundTransparency = 1,
    Visible = false
}, settingsPanel)

local bodyLayout = create("UIListLayout", {
    Padding = UDim.new(0,6)
}, settingsBody)

local speedInput = input(settingsBody,"Speed Boost value","16")
local jumpInput = input(settingsBody,"Jump Boost value","50")

local infinite = false
local infButton = button(settingsBody,"INFINITE JUMP: OFF",function()
    infinite = not infinite
    infButton.Text = "INFINITE JUMP: "..(infinite and "ON" or "OFF")
    infButton.BackgroundColor3 = infinite and RED or Color3.fromRGB(43,43,49)
end)

local studsInput = input(settingsBody,"STUDS XYZ","0, 0, 0")

button(settingsBody,"RESET ALL SETTINGS",function()
    speedInput.Text = "16"
    jumpInput.Text = "50"
    studsInput.Text = "0, 0, 0"
    infinite = false
    infButton.Text = "INFINITE JUMP: OFF"
    infButton.BackgroundColor3 = Color3.fromRGB(43,43,49)
end)

settingsTitle.MouseButton1Click:Connect(function()
    settingsBody.Visible = not settingsBody.Visible
    settingsPanel.Size = settingsBody.Visible
        and UDim2.new(1,-8,0,210)
        or UDim2.new(1,-8,0,34)
    settingsTitle.Text = settingsBody.Visible
        and "  PLAYER  ▲"
        or "  PLAYER  ▼"
end)

--==================================================
-- TREADMILL PAGE
--==================================================

local treadmillPage = makePage("TREADMILL")

label(treadmillPage,"  TREADMILL",30)
label(treadmillPage,"  AUTO PROGRESSION",28)

local autoEnabled = false
local autoButton = button(treadmillPage,"AUTO TREADMILL: OFF",function()
    autoEnabled = not autoEnabled
    autoButton.Text = "AUTO TREADMILL: "..(autoEnabled and "ON" or "OFF")
    autoButton.BackgroundColor3 = autoEnabled and RED
        or Color3.fromRGB(43,43,49)
end)

label(treadmillPage,
    "  Simulator mode: movement automation disabled.",38)

label(treadmillPage,
    "  Status: ".."WAITING",28)

--==================================================
-- INFO PLAYER PAGE
--==================================================

local infoPage = makePage("INFO PLAYER")

label(infoPage,"  INFO PLAYER  |  MAX 7",30)

local playerList = create("Frame", {
    Size = UDim2.new(1,-8,0,0),
    BackgroundTransparency = 1,
    AutomaticSize = Enum.AutomaticSize.Y
}, infoPage)

create("UIListLayout", {
    Padding = UDim.new(0,6)
}, playerList)

local function refreshPlayers()
    for _,child in ipairs(playerList:GetChildren()) do
        if child:IsA("Frame") then
            child:Destroy()
        end
    end

    local count = 0
    for _,plr in ipairs(Players:GetPlayers()) do
        if count >= 7 then break end
        count += 1

        local card = create("Frame", {
            Size = UDim2.new(1,0,0,65),
            BackgroundColor3 = Color3.fromRGB(35,35,41),
            BorderSizePixel = 0
        }, playerList)
        corner(card,5)

        local image = create("ImageLabel", {
            Size = UDim2.fromOffset(48,48),
            Position = UDim2.fromOffset(7,8),
            BackgroundColor3 = DARK,
            BorderSizePixel = 0,
            Image = ""
        }, card)
        corner(image,5)

        task.spawn(function()
            local ok, thumbnail = pcall(function()
                return Players:GetUserThumbnailAsync(
                    plr.UserId,
                    Enum.ThumbnailType.HeadShot,
                    Enum.ThumbnailSize.Size100x100
                )
            end)
            if ok and image.Parent then
                image.Image = thumbnail
            end
        end)

        create("TextLabel", {
            Size = UDim2.new(1,-65,0,25),
            Position = UDim2.fromOffset(62,5),
            BackgroundTransparency = 1,
            Text = plr.Name,
            TextColor3 = LIGHT,
            Font = Enum.Font.GothamBold,
            TextSize = 11,
            TextXAlignment = Enum.TextXAlignment.Left
        }, card)

        create("TextLabel", {
            Size = UDim2.new(1,-65,0,22),
            Position = UDim2.fromOffset(62,30),
            BackgroundTransparency = 1,
            Text = plr.DisplayName,
            TextColor3 = GREY,
            Font = Enum.Font.Gotham,
            TextSize = 10,
            TextXAlignment = Enum.TextXAlignment.Left
        }, card)
    end
end

button(infoPage,"REFRESH PLAYER LIST",refreshPlayers)
refreshPlayers()

Players.PlayerAdded:Connect(refreshPlayers)
Players.PlayerRemoving:Connect(refreshPlayers)

--==================================================
-- TEST PAGES
--==================================================

for i = 1,10 do
    local name = "TEST "..i
    local page = makePage(name)
    label(page,"  "..name,30)
    label(page,"  NUEE HUB TEST PANEL",30)
    label(page,"  Ready.",28)
end

--==================================================
-- TAB BUTTONS
--==================================================

local tabNames = {
    "DASHBOARD",
    "PLAYER",
    "INFO PLAYER",
    "TREADMILL",
    "TEST 1",
    "TEST 2",
    "TEST 3",
    "TEST 4",
    "TEST 5",
    "TEST 6",
    "TEST 7",
    "TEST 8",
    "TEST 9",
    "TEST 10"
}

for _,name in ipairs(tabNames) do
    local b = create("TextButton", {
        Size = UDim2.new(1,0,0,30),
        BackgroundColor3 = Color3.fromRGB(38,38,44),
        BorderSizePixel = 0,
        Text = name,
        TextColor3 = LIGHT,
        Font = Enum.Font.GothamBold,
        TextSize = 10
    }, sidebar)
    corner(b,5)

    b.MouseButton1Click:Connect(function()
        showPage(name)
        for _,tab in ipairs(sidebar:GetChildren()) do
            if tab:IsA("TextButton") then
                tab.BackgroundColor3 =
                    tab == b and RED
                    or Color3.fromRGB(38,38,44)
            end
        end
    end)
end

showPage("DASHBOARD")

--==================================================
-- PING / MS / FPS DISPLAY
--==================================================

local stats = create("Frame", {
    Size = UDim2.fromOffset(125,27),
    Position = UDim2.new(1,-135,0,8),
    BackgroundColor3 = Color3.fromRGB(10,10,12),
    BackgroundTransparency = 0.12,
    BorderSizePixel = 0
}, gui)
corner(stats,5)
stroke(stats,RED,1)

local statsText = create("TextLabel", {
    Size = UDim2.new(1,0,1,0),
    BackgroundTransparency = 1,
    Text = "PING: -- | FPS: --",
    TextColor3 = LIGHT,
    Font = Enum.Font.GothamBold,
    TextSize = 9
}, stats)

local frames = 0
local lastTime = os.clock()
local fps = 0

RunService.RenderStepped:Connect(function()
    frames += 1
    if os.clock() - lastTime >= 1 then
        fps = frames
        frames = 0
        lastTime = os.clock()
        statsText.Text = "FPS: "..fps.." | MS: --"
    end
end)

-- Drag stats panel
local statsDrag = false
local statsStart
local statsPos

stats.InputBegan:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.MouseButton1
    or input.UserInputType == Enum.UserInputType.Touch then
        statsDrag = true
        statsStart = input.Position
        statsPos = stats.Position
    end
end)

UIS.InputChanged:Connect(function(input)
    if statsDrag and (
        input.UserInputType == Enum.UserInputType.MouseMovement
        or input.UserInputType == Enum.UserInputType.Touch
    ) then
        local delta = input.Position - statsStart
        stats.Position = UDim2.new(
            statsPos.X.Scale,
            statsPos.X.Offset + delta.X,
            statsPos.Y.Scale,
            statsPos.Y.Offset + delta.Y
        )
    end
end)

UIS.InputEnded:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.MouseButton1
    or input.UserInputType == Enum.UserInputType.Touch then
        statsDrag = false
    end
end)

--==================================================
-- END
--==================================================

print("NUEE HUB V-TEST 38 LOADED")

