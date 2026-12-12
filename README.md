-- Meng Hub — Premium Key System UI (Layered Button Fix)
local Players    = game:GetService("Players")
local TweenService = game:GetService("TweenService")

local LP = Players.LocalPlayer
local PlayerGui = LP:WaitForChild("PlayerGui")
local KEY_URL = "https://work.ink/3exA/meng-hub-keysystem-no-xeno"

local gui = Instance.new("ScreenGui")
gui.Name = "MengPremiumUI"
gui.ResetOnSpawn = false
gui.IgnoreGuiInset = true
gui.ZIndexBehavior = Enum.ZIndexBehavior.Sibling
gui.Parent = PlayerGui

local overlay = Instance.new("Frame")
overlay.Size = UDim2.new(1, 0, 1, 0)
overlay.BackgroundColor3 = Color3.fromRGB(0, 0, 0)
overlay.BackgroundTransparency = 1
overlay.BorderSizePixel = 0
overlay.ZIndex = 1
overlay.Parent = gui

local main = Instance.new("Frame")
main.Size = UDim2.fromOffset(380, 240)
main.Position = UDim2.new(0.5, 0, 0.5, 40)
main.AnchorPoint = Vector2.new(0.5, 0.5)
main.BackgroundColor3 = Color3.fromRGB(15, 15, 20)
main.BorderSizePixel = 0
main.ClipsDescendants = true
main.Active = true
main.Draggable = true
main.ZIndex = 2
main.Parent = gui

local mainCorner = Instance.new("UICorner")
mainCorner.CornerRadius = UDim.new(0, 12)
mainCorner.Parent = main

local mainStroke = Instance.new("UIStroke")
mainStroke.Color = Color3.fromRGB(90, 100, 255)
mainStroke.Thickness = 1.5
mainStroke.Transparency = 0.5
mainStroke.Parent = main

local gradientBar = Instance.new("Frame")
gradientBar.Size = UDim2.new(1, 0, 0, 4)
gradientBar.BackgroundColor3 = Color3.fromRGB(255, 255, 255)
gradientBar.BorderSizePixel = 0
gradientBar.ZIndex = 3
gradientBar.Parent = main

local gradient = Instance.new("UIGradient")
gradient.Color = ColorSequence.new({
    ColorSequenceKeypoint.new(0.0, Color3.fromRGB(138, 43, 226)),
    ColorSequenceKeypoint.new(0.5, Color3.fromRGB(30, 144, 255)),
    ColorSequenceKeypoint.new(1.0, Color3.fromRGB(0, 255, 255))
})
gradient.Parent = gradientBar

local title = Instance.new("TextLabel")
title.Size = UDim2.new(1, 0, 0, 60)
title.Position = UDim2.new(0, 0, 0, 10)
title.BackgroundTransparency = 1
title.Text = "MENG HUB"
title.TextColor3 = Color3.fromRGB(255, 255, 255)
title.Font = Enum.Font.GothamBlack
title.TextSize = 26
title.TextTransparency = 1
title.ZIndex = 3
title.Parent = main

local subtitle = Instance.new("TextLabel")
subtitle.Size = UDim2.new(1, 0, 0, 20)
subtitle.Position = UDim2.new(0, 0, 0, 55)
subtitle.BackgroundTransparency = 1
subtitle.Text = "Premium Key System"
subtitle.TextColor3 = Color3.fromRGB(150, 150, 170)
subtitle.Font = Enum.Font.GothamMedium
subtitle.TextSize = 13
subtitle.TextTransparency = 1
subtitle.ZIndex = 3
subtitle.Parent = main

-- ============================================================
-- BUTTON (Layered)
-- ============================================================
-- 1. Background frame that holds the gradient
local btnBg = Instance.new("Frame")
btnBg.Size = UDim2.new(0, 280, 0, 45)
btnBg.Position = UDim2.new(0.5, -140, 0, 100)
btnBg.BackgroundColor3 = Color3.fromRGB(255, 255, 255)
btnBg.BorderSizePixel = 0
btnBg.ZIndex = 3
btnBg.Parent = main

local btnCorner = Instance.new("UICorner")
btnCorner.CornerRadius = UDim.new(0, 8)
btnCorner.Parent = btnBg

local btnGradient = Instance.new("UIGradient")
btnGradient.Color = ColorSequence.new({
    ColorSequenceKeypoint.new(0.0, Color3.fromRGB(80, 60, 220)),
    ColorSequenceKeypoint.new(1.0, Color3.fromRGB(180, 40, 220))
})
btnGradient.Parent = btnBg

local btnStroke = Instance.new("UIStroke")
btnStroke.Color = Color3.fromRGB(200, 200, 255)
btnStroke.Thickness = 1
btnStroke.Transparency = 0.5
btnStroke.Parent = btnBg

-- 2. Invisible button on top that holds the text
local getKeyBtn = Instance.new("TextButton")
getKeyBtn.Size = UDim2.new(1, 0, 1, 0) -- Fills the bg exactly
getKeyBtn.BackgroundTransparency = 1
getKeyBtn.BorderSizePixel = 0
getKeyBtn.Text = "GET KEY"
getKeyBtn.TextColor3 = Color3.fromRGB(255, 255, 255) -- PURE WHITE, NO GRADIENT
getKeyBtn.Font = Enum.Font.GothamBlack
getKeyBtn.TextSize = 16
getKeyBtn.AutoButtonColor = false
getKeyBtn.TextTransparency = 0
getKeyBtn.ZIndex = 4 -- Renders above the gradient bg
getKeyBtn.Parent = btnBg
-- ============================================================

local status = Instance.new("TextLabel")
status.Size = UDim2.new(1, 0, 0, 20)
status.Position = UDim2.new(0, 0, 0, 160)
status.BackgroundTransparency = 1
status.Text = ""
status.TextColor3 = Color3.fromRGB(100, 255, 150)
status.Font = Enum.Font.GothamMedium
status.TextSize = 13
status.TextTransparency = 1
status.ZIndex = 3
status.Parent = main

local closeBtn = Instance.new("TextButton")
closeBtn.Size = UDim2.fromOffset(30, 30)
closeBtn.Position = UDim2.new(1, -40, 0, 10)
closeBtn.BackgroundColor3 = Color3.fromRGB(30, 30, 40)
closeBtn.BackgroundTransparency = 1
closeBtn.BorderSizePixel = 0
closeBtn.Text = "×"
closeBtn.TextColor3 = Color3.fromRGB(150, 150, 170)
closeBtn.Font = Enum.Font.GothamBold
closeBtn.TextSize = 20
closeBtn.AutoButtonColor = false
closeBtn.TextTransparency = 1
closeBtn.ZIndex = 3
closeBtn.Parent = main

local closeCorner = Instance.new("UICorner")
closeCorner.CornerRadius = UDim.new(1, 0)
closeCorner.Parent = closeBtn

-- ============================================================
-- Animations & Interactions
-- ============================================================
local function copyToClipboard(text)
    if setclipboard then setclipboard(text)
    elseif syn and syn.set_clipboard then syn.set_clipboard(text)
    elseif toclipboard then toclipboard(text)
    end
end

-- Intro Sequence
task.spawn(function()
    TweenService:Create(overlay, TweenInfo.new(0.5, Enum.EasingStyle.Sine, Enum.EasingDirection.Out), {
        BackgroundTransparency = 0.4
    }):Play()

    TweenService:Create(main, TweenInfo.new(0.8, Enum.EasingStyle.Quint, Enum.EasingDirection.Out), {
        Position = UDim2.new(0.5, 0, 0.5, 0)
    }):Play()
    
    task.wait(0.2)

    TweenService:Create(title, TweenInfo.new(0.5, Enum.EasingStyle.Quad, Enum.EasingDirection.Out), {
        TextTransparency = 0
    }):Play()
    TweenService:Create(subtitle, TweenInfo.new(0.5, Enum.EasingStyle.Quad, Enum.EasingDirection.Out), {
        TextTransparency = 0
    }):Play()
    TweenService:Create(closeBtn, TweenInfo.new(0.5, Enum.EasingStyle.Quad, Enum.EasingDirection.Out), {
        TextTransparency = 0,
        BackgroundTransparency = 0
    }):Play()
end)

-- Hover Animations (Button) - Now animating the Background Frame
getKeyBtn.MouseEnter:Connect(function()
    TweenService:Create(btnBg, TweenInfo.new(0.2), {
        Size = UDim2.new(0, 285, 0, 47),
        Position = UDim2.new(0.5, -142.5, 0, 99)
    }):Play()
    TweenService:Create(btnStroke, TweenInfo.new(0.2), {
        Transparency = 0.1
    }):Play()
end)

getKeyBtn.MouseLeave:Connect(function()
    TweenService:Create(btnBg, TweenInfo.new(0.2), {
        Size = UDim2.new(0, 280, 0, 45),
        Position = UDim2.new(0.5, -140, 0, 100)
    }):Play()
    TweenService:Create(btnStroke, TweenInfo.new(0.2), {
        Transparency = 0.5
    }):Play()
end)

-- Hover Animations (Close)
closeBtn.MouseEnter:Connect(function()
    TweenService:Create(closeBtn, TweenInfo.new(0.2), {
        BackgroundColor3 = Color3.fromRGB(200, 50, 50),
        TextColor3 = Color3.fromRGB(255, 255, 255)
    }):Play()
end)

closeBtn.MouseLeave:Connect(function()
    TweenService:Create(closeBtn, TweenInfo.new(0.2), {
        BackgroundColor3 = Color3.fromRGB(30, 30, 40),
        TextColor3 = Color3.fromRGB(150, 150, 170)
    }):Play()
end)

-- Click Logic (Get Key)
getKeyBtn.MouseButton1Click:Connect(function()
    -- Click Tween
    TweenService:Create(btnBg, TweenInfo.new(0.1), {
        Size = UDim2.new(0, 270, 0, 40),
        Position = UDim2.new(0.5, -135, 0, 102.5)
    }):Play()
    task.wait(0.1)
    TweenService:Create(btnBg, TweenInfo.new(0.1), {
        Size = UDim2.new(0, 285, 0, 47),
        Position = UDim2.new(0.5, -142.5, 0, 99)
    }):Play()

    copyToClipboard(KEY_URL)
    status.Text = "Link copied to clipboard!"
    
    TweenService:Create(status, TweenInfo.new(0.2), { TextTransparency = 0 }):Play()
    task.delay(2, function()
        TweenService:Create(status, TweenInfo.new(0.4), { TextTransparency = 1 }):Play()
    end)
end)

-- Click Logic (Close)
closeBtn.MouseButton1Click:Connect(function()
    TweenService:Create(overlay, TweenInfo.new(0.3, Enum.EasingStyle.Quad, Enum.EasingDirection.In), {
        BackgroundTransparency = 1
    }):Play()
    
    local outTween = TweenService:Create(main, TweenInfo.new(0.4, Enum.EasingStyle.Quint, Enum.EasingDirection.In), {
        Position = UDim2.new(0.5, 0, 0.5, 30),
        Size = UDim2.fromOffset(300, 200)
    })
    outTween:Play()
    
    outTween.Completed:Connect(function()
        gui:Destroy()
    end)
end)
