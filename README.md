-- =========================================================
-- TR1CKSTERS HUB | NEON EDITION
-- THE CHOSEN ONE
-- SINGLE LOCAL SCRIPT | UPDATED
-- =========================================================

local Players = game:GetService("Players")
local UIS = game:GetService("UserInputService")
local RunService = game:GetService("RunService")

local Player = Players.LocalPlayer
local PlayerGui = Player:WaitForChild("PlayerGui")

local CONFIG = {
    FreezeDelay = 1.5,
    FlingLimit = 100,
    GlitchDistance = 50,
    FreezeCheckInterval = 0.1,
    FreezeResetCooldown = 3,
}

local AntiNames = {
    "Anti Freeze",
    "Anti Fling",
    "Anti Glitch",
    "Anti Jail",
}

local Enabled = {
    ["Anti Freeze"] = false,
    ["Anti Fling"] = false,
    ["Anti Glitch"] = false,
    ["Anti Jail"] = false,
}

local Character
local Humanoid
local RootPart

local PreviousFreezePosition
local PreviousGlitchPosition

local StuckTime = 0
local LastFreezeReset = 0

local BLACK = Color3.fromRGB(13,13,18)
local PANEL = Color3.fromRGB(23,23,32)
local WHITE = Color3.fromRGB(245,245,255)
local MUTED = Color3.fromRGB(160,160,175)
local PURPLE = Color3.fromRGB(130,65,255)
local ACTIVE = Color3.fromRGB(130,65,255)
local INACTIVE = Color3.fromRGB(35,35,45)

-- =========================================================
-- CHARACTER SETUP
-- =========================================================

local function SetupCharacter(char)
    Character = char
    Humanoid = char:WaitForChild("Humanoid")
    RootPart = char:WaitForChild("HumanoidRootPart")

    PreviousFreezePosition = RootPart.Position
    PreviousGlitchPosition = RootPart.Position
    StuckTime = 0
end

Player.CharacterAdded:Connect(SetupCharacter)

if Player.Character then
    task.spawn(SetupCharacter, Player.Character)
end

-- =========================================================
-- SHARED RESET FUNCTION
-- Used by Manual Reset and Anti Freeze.
-- =========================================================

local function ResetCharacter()
    if Humanoid and Humanoid.Health > 0 then
        Humanoid.Health = 0
        return true
    end

    return false
end

-- =========================================================
-- REMOVE OLD GUI
-- =========================================================

local old = PlayerGui:FindFirstChild("TR1CKSTERS_HUB")

if old then
    old:Destroy()
end

-- =========================================================
-- GUI ROOT
-- =========================================================

local Gui = Instance.new("ScreenGui")
Gui.Name = "TR1CKSTERS_HUB"
Gui.ResetOnSpawn = false
Gui.IgnoreGuiInset = true
Gui.Parent = PlayerGui

local Scale = Instance.new("UIScale")
Scale.Parent = Gui

local function UpdateScale()
    local camera = workspace.CurrentCamera
    if not camera then return end

    local size = camera.ViewportSize

    Scale.Scale = math.clamp(
        math.min(size.X / 850, size.Y / 620),
        0.5,
        1
    )
end

UpdateScale()

if workspace.CurrentCamera then
    workspace.CurrentCamera:GetPropertyChangedSignal(
        "ViewportSize"
    ):Connect(UpdateScale)
end

-- =========================================================
-- MAIN WINDOW
-- =========================================================

local Main = Instance.new("Frame")
Main.Name = "MainPanel"
Main.Size = UDim2.fromOffset(650,470)
Main.Position = UDim2.new(0.5,-325,0.5,-235)
Main.BackgroundColor3 = BLACK
Main.BorderSizePixel = 0
Main.Parent = Gui

local MainCorner = Instance.new("UICorner")
MainCorner.CornerRadius = UDim.new(0,13)
MainCorner.Parent = Main

local Outline = Instance.new("UIStroke")
Outline.Color = PURPLE
Outline.Thickness = 2
Outline.Parent = Main

-- =========================================================
-- SIDEBAR
-- =========================================================

local Sidebar = Instance.new("Frame")
Sidebar.Size = UDim2.new(0.2,0,1,0)
Sidebar.BackgroundColor3 = PANEL
Sidebar.BorderSizePixel = 0
Sidebar.Parent = Main

local SidebarCorner = Instance.new("UICorner")
SidebarCorner.CornerRadius = UDim.new(0,13)
SidebarCorner.Parent = Sidebar

local Title = Instance.new("TextLabel")
Title.Size = UDim2.new(1,0,0,45)
Title.Position = UDim2.new(0,0,0,8)
Title.BackgroundTransparency = 1
Title.Text = "TR1CKSTERS"
Title.TextColor3 = WHITE
Title.Font = Enum.Font.GothamBold
Title.TextSize = 21
Title.Parent = Sidebar

local Avatar = Instance.new("ImageLabel")
Avatar.Size = UDim2.fromOffset(65,65)
Avatar.Position = UDim2.new(0.5,-32,0,60)
Avatar.BackgroundColor3 = INACTIVE
Avatar.Image = ""
Avatar.Parent = Sidebar

local AvatarCorner = Instance.new("UICorner")
AvatarCorner.CornerRadius = UDim.new(1,0)
AvatarCorner.Parent = Avatar

task.spawn(function()
    local ok, image = pcall(function()
        return Players:GetUserThumbnailAsync(
            Player.UserId,
            Enum.ThumbnailType.HeadShot,
            Enum.ThumbnailSize.Size150x150
        )
    end)

    if ok then
        Avatar.Image = image
    end
end)

local Username = Instance.new("TextLabel")
Username.Size = UDim2.new(1,0,0,25)
Username.Position = UDim2.new(0,0,0,130)
Username.BackgroundTransparency = 1
Username.Text = Player.Name
Username.TextColor3 = WHITE
Username.Font = Enum.Font.GothamSemibold
Username.TextSize = 13
Username.Parent = Sidebar

-- =========================================================
-- ANTI BUTTON SCROLL
-- =========================================================

local ScrollFrame = Instance.new("ScrollingFrame")
ScrollFrame.Name = "Buttons"
ScrollFrame.Size = UDim2.new(1,-20,0,260)
ScrollFrame.Position = UDim2.new(0,10,0,165)
ScrollFrame.BackgroundTransparency = 1
ScrollFrame.BorderSizePixel = 0
ScrollFrame.ScrollBarThickness = 3
ScrollFrame.ScrollBarImageColor3 = PURPLE
ScrollFrame.AutomaticCanvasSize = Enum.AutomaticSize.Y
ScrollFrame.CanvasSize = UDim2.new(0,0,0,0)
ScrollFrame.Parent = Sidebar

local ListLayout = Instance.new("UIListLayout")
ListLayout.Padding = UDim.new(0,8)
ListLayout.SortOrder = Enum.SortOrder.LayoutOrder
ListLayout.Parent = ScrollFrame

-- =========================================================
-- CONTENT AREA
-- =========================================================

local Content = Instance.new("Frame")
Content.Size = UDim2.new(0.8,-20,1,-30)
Content.Position = UDim2.new(0.2,10,0,15)
Content.BackgroundTransparency = 1
Content.Parent = Main

local Tabs = Instance.new("Frame")
Tabs.Size = UDim2.new(1,0,0,42)
Tabs.BackgroundColor3 = PANEL
Tabs.BorderSizePixel = 0
Tabs.Parent = Content

local TabsCorner = Instance.new("UICorner")
TabsCorner.CornerRadius = UDim.new(0,8)
TabsCorner.Parent = Tabs

local TabLayout = Instance.new("UIListLayout")
TabLayout.FillDirection = Enum.FillDirection.Horizontal
TabLayout.HorizontalAlignment = Enum.HorizontalAlignment.Center
TabLayout.SortOrder = Enum.SortOrder.LayoutOrder
TabLayout.Parent = Tabs

local TabContent = Instance.new("Frame")
TabContent.Size = UDim2.new(1,0,1,-55)
TabContent.Position = UDim2.new(0,0,0,55)
TabContent.BackgroundTransparency = 1
TabContent.Parent = Content

local Panels = {}

local function MakePanel(name)
    local panel = Instance.new("Frame")
    panel.Name = name
    panel.Size = UDim2.new(1,0,1,0)
    panel.BackgroundTransparency = 1
    panel.Visible = false
    panel.Parent = TabContent

    Panels[name] = panel
    return panel
end

local HomePanel = MakePanel("Home")
local SettingsPanel = MakePanel("Settings")
local AboutPanel = MakePanel("About")

local function MakeInfo(parent, title, description)
    local box = Instance.new("Frame")
    box.Size = UDim2.new(1,0,0,110)
    box.BackgroundColor3 = PANEL
    box.BorderSizePixel = 0
    box.Parent = parent

    local corner = Instance.new("UICorner")
    corner.CornerRadius = UDim.new(0,8)
    corner.Parent = box

    local heading = Instance.new("TextLabel")
    heading.Size = UDim2.new(1,-20,0,35)
    heading.Position = UDim2.new(0,10,0,5)
    heading.BackgroundTransparency = 1
    heading.Text = title
    heading.TextColor3 = WHITE
    heading.Font = Enum.Font.GothamBold
    heading.TextSize = 17
    heading.TextXAlignment = Enum.TextXAlignment.Left
    heading.Parent = box

    local desc = Instance.new("TextLabel")
    desc.Size = UDim2.new(1,-20,0,60)
    desc.Position = UDim2.new(0,10,0,42)
    desc.BackgroundTransparency = 1
    desc.Text = description
    desc.TextColor3 = MUTED
    desc.Font = Enum.Font.Gotham
    desc.TextSize = 13
    desc.TextWrapped = true
    desc.TextXAlignment = Enum.TextXAlignment.Left
    desc.TextYAlignment = Enum.TextYAlignment.Top
    desc.Parent = box
end

MakeInfo(
    HomePanel,
    "Welcome to TR1CKSTERS HUB",
    "The Chosen One edition. Select an Anti feature from the sidebar."
)

MakeInfo(
    SettingsPanel,
    "Settings",
    "Version 1.2.0 | Client-side diagnostics and recovery utilities."
)

MakeInfo(
    AboutPanel,
    "About TR1CKSTERS",
    "Created by TR1CKSTERS. Neon Edition."
)

local function SelectTab(name)
    for panelName,panel in pairs(Panels) do
        panel.Visible = panelName == name
    end

    for _,child in ipairs(Tabs:GetChildren()) do
        if child:IsA("TextButton") then
            child.BackgroundColor3 =
                child.Name == name and PURPLE or PANEL
        end
    end
end

local function CreateTab(name)
    local button = Instance.new("TextButton")
    button.Name = name
    button.Size = UDim2.new(0,90,1,0)
    button.BackgroundColor3 = PANEL
    button.BorderSizePixel = 0
    button.Text = name
    button.TextColor3 = WHITE
    button.Font = Enum.Font.GothamBold
    button.TextSize = 12
    button.Parent = Tabs

    button.MouseButton1Click:Connect(function()
        SelectTab(name)
    end)
end

CreateTab("Home")
CreateTab("Settings")
CreateTab("About")
SelectTab("Home")

-- =========================================================
-- ANTI BUTTONS
-- =========================================================

local ButtonObjects = {}

for index,AntiName in ipairs(AntiNames) do
    local btn = Instance.new("TextButton")
    btn.Name = AntiName
    btn.Size = UDim2.new(1,-5,0,38)
    btn.BackgroundColor3 = INACTIVE
    btn.BorderSizePixel = 0
    btn.Text = "  "..AntiName.."  [OFF]"
    btn.TextColor3 = WHITE
    btn.Font = Enum.Font.GothamBold
    btn.TextSize = 12
    btn.LayoutOrder = index
    btn.Parent = ScrollFrame

    local corner = Instance.new("UICorner")
    corner.CornerRadius = UDim.new(0,8)
    corner.Parent = btn

    local dot = Instance.new("Frame")
    dot.Size = UDim2.fromOffset(8,8)
    dot.Position = UDim2.new(0,7,0.5,-4)
    dot.BackgroundColor3 = Color3.fromRGB(100,100,100)
    dot.BorderSizePixel = 0
    dot.Parent = btn

    local dotCorner = Instance.new("UICorner")
    dotCorner.CornerRadius = UDim.new(1,0)
    dotCorner.Parent = dot

    ButtonObjects[AntiName] = {
        Button = btn,
        Dot = dot
    }

    local function UpdateButton()
        local enabled = Enabled[AntiName]

        btn.BackgroundColor3 = enabled and ACTIVE or INACTIVE

        dot.BackgroundColor3 = enabled
            and Color3.fromRGB(0,255,120)
            or Color3.fromRGB(100,100,100)

        btn.Text = "  "..AntiName.."  ["
            ..(enabled and "ON" or "OFF").."]"
    end

    btn.MouseButton1Click:Connect(function()
        Enabled[AntiName] = not Enabled[AntiName]
        UpdateButton()
    end)

    UpdateButton()
end

-- =========================================================
-- MANUAL RESET
-- =========================================================

local ResetBtn = Instance.new("TextButton")
ResetBtn.Size = UDim2.new(1,0,0,42)
ResetBtn.Position = UDim2.new(0,0,1,-45)
ResetBtn.BackgroundColor3 = Color3.fromRGB(255,55,90)
ResetBtn.BorderSizePixel = 0
ResetBtn.Text = "MANUAL RESET"
ResetBtn.TextColor3 = WHITE
ResetBtn.Font = Enum.Font.GothamBold
ResetBtn.TextSize = 14
ResetBtn.Parent = Content

local ResetCorner = Instance.new("UICorner")
ResetCorner.CornerRadius = UDim.new(0,8)
ResetCorner.Parent = ResetBtn

ResetBtn.MouseButton1Click:Connect(ResetCharacter)

-- =========================================================
-- ANTI FLING
-- =========================================================

task.spawn(function()
    while task.wait(0.1) do
        if Enabled["Anti Fling"] and Character and RootPart then
            if RootPart.AssemblyLinearVelocity.Magnitude
                > CONFIG.FlingLimit then

                RootPart.AssemblyLinearVelocity = Vector3.zero
                RootPart.AssemblyAngularVelocity = Vector3.zero
            end
        end
    end
end)

-- =========================================================
-- ANTI GLITCH
-- Detects large position jumps for diagnostics.
-- =========================================================

task.spawn(function()
    while task.wait(0.2) do
        if Character and RootPart then
            local current = RootPart.Position

            if Enabled["Anti Glitch"] and PreviousGlitchPosition then
                local distance =
                    (current - PreviousGlitchPosition).Magnitude

                if distance > CONFIG.GlitchDistance then
                    Gui:SetAttribute(
                        "AntiGlitchStatus",
                        "Large position change detected."
                    )
                end
            end

            PreviousGlitchPosition = current
        end
    end
end)

-- =========================================================
-- ANTI FREEZE
-- Attempts movement + no position progress for 1.5 seconds.
-- Uses the same reset function as Manual Reset.
-- =========================================================

task.spawn(function()
    while task.wait(CONFIG.FreezeCheckInterval) do
        if Enabled["Anti Freeze"]
            and Humanoid
            and RootPart
            and Humanoid.Health > 0 then

            local current = RootPart.Position
            local moving =
                Humanoid.MoveDirection.Magnitude > 0.1

            local distance = PreviousFreezePosition
                and (current - PreviousFreezePosition).Magnitude
                or 0

            if moving and distance < 0.05 then
                StuckTime += CONFIG.FreezeCheckInterval
            else
                StuckTime = 0
            end

            if StuckTime >= CONFIG.FreezeDelay
                and os.clock() - LastFreezeReset
                    >= CONFIG.FreezeResetCooldown then

                LastFreezeReset = os.clock()
                StuckTime = 0
                ResetCharacter()
            end

            PreviousFreezePosition = current
        else
            StuckTime = 0
            PreviousFreezePosition =
                RootPart and RootPart.Position or nil
        end
    end
end)

-- =========================================================
-- ANTI JAIL
-- Diagnostic only.
-- =========================================================

task.spawn(function()
    while task.wait(1) do
        if Enabled["Anti Jail"] then
            Gui:SetAttribute(
                "AntiJailStatus",
                "Jail status cannot be verified by this client."
            )
        end
    end
end)

print("TR1CKSTERS HUB loaded.")
print("Anti Mute and Anti Void removed.")
print("Anti Freeze uses the Manual Reset function.")
