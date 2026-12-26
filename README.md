--!nonstrict
-- FLUXOS REMIX v32.19 — BLOCO 1/7 (Core / Helpers / API)
local F = getgenv().Fluxos or {}
getgenv().Fluxos = F

local Players          = game:GetService("Players")
local TweenService     = game:GetService("TweenService")
local UserInputService = game:GetService("UserInputService")
local TeleportService  = game:GetService("TeleportService")
local HttpService      = game:GetService("HttpService")
local StarterGui       = game:GetService("StarterGui")
local LP = Players.LocalPlayer
local PG = LP:WaitForChild("PlayerGui")

F.Services = {
    Players = Players, TweenService = TweenService, UserInputService = UserInputService,
    TeleportService = TeleportService, HttpService = HttpService, StarterGui = StarterGui,
    LP = LP, PG = PG,
    UI_PARENT = (gethui and gethui()) or PG,
    scheduleDelay = (task and task.delay) or delay,
}

for _, n in ipairs({"FluxosRemakeUI", "FluxosUI"}) do
    local old = F.Services.UI_PARENT:FindFirstChild(n) or PG:FindFirstChild(n)
    if old then old:Destroy() end
end

F.VERSION = "v32.19"
F.anim = true
F.opened = false
F.busyOpen = false
F.sel = 1
F.animGroups = {}

F.ICONS = {
    logo      = "rbxassetid://123281176505058",
    execute   = "rbxassetid://132909179789346",
    trash     = "rbxassetid://122810204993285",
    clipboard = "rbxassetid://138985326396953",
    execClip  = "rbxassetid://93764088361498",
    settings  = "rbxassetid://107559756275006",
    home      = "rbxassetid://72524908758961",
    sparkle   = "rbxassetid://87277188191973",
    discord   = "rbxassetid://101482137054200",
    music     = "rbxassetid://87797087312415",
    lightning = "rbxassetid://116849146801016",
    scripts   = "rbxassetid://132257459203586",
    cloud     = "rbxassetid://91972141069320",
    search    = "rbxassetid://131102639392363",
    plus      = "rbxassetid://112356675455482",
    close     = "rbxassetid://88882172850431",
    warn      = "rbxassetid://126359229947132",
    check     = "rbxassetid://73252364534945",
    star      = "rbxassetid://124056753402546",
    krll      = "rbxassetid://100362469073068",
    devr      = "rbxassetid://123397164736029",
    krhg      = "rbxassetid://127018111954255",
}

F.T = {
    bezel    = Color3.fromRGB(6, 7, 11),
    side     = Color3.fromRGB(12, 13, 20),
    content  = Color3.fromRGB(10, 11, 18),
    card     = Color3.fromRGB(16, 18, 28),
    inner    = Color3.fromRGB(21, 23, 36),
    hover    = Color3.fromRGB(27, 30, 46),
    input    = Color3.fromRGB(7, 8, 13),
    text     = Color3.fromRGB(242, 244, 252),
    sub      = Color3.fromRGB(138, 143, 170),
    dim      = Color3.fromRGB(80, 85, 110),
    accent   = Color3.fromRGB(142, 96, 255),
    accent2  = Color3.fromRGB(92, 165, 255),
    pink     = Color3.fromRGB(235, 85, 175),
    green    = Color3.fromRGB(82, 218, 148),
    off      = Color3.fromRGB(23, 25, 37),
    stroke   = Color3.fromRGB(27, 30, 47),
}
local T = F.T

function F.new(cls, props)
    local i = Instance.new(cls)
    for k, v in pairs(props or {}) do i[k] = v end
    return i
end
function F.cor(p, r) return F.new("UICorner", { CornerRadius = UDim.new(0, r or 10), Parent = p }) end
function F.str(p, c, th, tr)
    return F.new("UIStroke", {
        Color = c or T.stroke, Thickness = th or 1, Transparency = tr or 0.45,
        ApplyStrokeMode = Enum.ApplyStrokeMode.Border, Parent = p,
    })
end
function F.ensureScale(obj)
    local s = obj:FindFirstChildOfClass("UIScale")
    if not s then s = F.new("UIScale", { Scale = 1, Parent = obj }) end
    return s
end
function F.tw(o, t, goal, style, dir)
    if not F.anim then
        for k, v in pairs(goal) do o[k] = v end
        return
    end
    TweenService:Create(o, TweenInfo.new(t, style or Enum.EasingStyle.Quint, dir or Enum.EasingDirection.Out), goal):Play()
end
function F.pressAnim(btn, cb)
    local sc = F.ensureScale(btn)
    btn.MouseButton1Down:Connect(function() F.tw(sc, 0.07, { Scale = 0.92 }, Enum.EasingStyle.Quad) end)
    btn.MouseButton1Up:Connect(function() F.tw(sc, 0.16, { Scale = 1 }, Enum.EasingStyle.Back) end)
    btn.MouseLeave:Connect(function() if sc.Scale ~= 1 then F.tw(sc, 0.12, { Scale = 1 }) end end)
    if cb then btn.MouseButton1Click:Connect(cb) end
end
function F.ic(parent, id, sz, pos, col)
    return F.new("ImageLabel", {
        Size = sz or UDim2.fromOffset(16, 16), Position = pos or UDim2.fromOffset(0, 0),
        BackgroundTransparency = 1, BorderSizePixel = 0, Image = F.ICONS[id] or "",
        ImageColor3 = col or T.text, ScaleType = Enum.ScaleType.Fit, Active = false, Parent = parent,
    })
end
function F.lbl(parent, txt, sz, pos, col, fs, bold, align)
    return F.new("TextLabel", {
        Size = sz, Position = pos, BackgroundTransparency = 1, Text = txt,
        TextColor3 = col or T.text, Font = bold and Enum.Font.GothamBold or Enum.Font.Gotham,
        TextSize = fs or 9, TextXAlignment = align or Enum.TextXAlignment.Left,
        TextTruncate = Enum.TextTruncate.AtEnd, Active = false, Parent = parent,
    })
end
function F.makeNeon(parent, radius)
    local g = F.new("Frame", {
        Size = UDim2.fromScale(1, 1), BackgroundColor3 = Color3.new(1, 1, 1),
        BorderSizePixel = 0, ClipsDescendants = true, Active = false,
        ZIndex = (parent.ZIndex or 24) + 1, Parent = parent,
    })
    F.cor(g, radius or 11)
    F.new("UIGradient", {
        Color = ColorSequence.new({
            ColorSequenceKeypoint.new(0, Color3.fromRGB(242, 84, 192)),
            ColorSequenceKeypoint.new(0.34, Color3.fromRGB(148, 86, 255)),
            ColorSequenceKeypoint.new(0.68, Color3.fromRGB(54, 78, 185)),
            ColorSequenceKeypoint.new(1, Color3.fromRGB(16, 18, 28)),
        }),
        Transparency = NumberSequence.new({
            NumberSequenceKeypoint.new(0, 0.06),
            NumberSequenceKeypoint.new(0.42, 0.46),
            NumberSequenceKeypoint.new(0.76, 0.84),
            NumberSequenceKeypoint.new(1, 1),
        }),
        Rotation = -45, Parent = g,
    })
    return g
end
function F.makeSoftGlow(parent, radius, subtle)
    local g = F.new("Frame", {
        Size = UDim2.fromScale(1, 1), BackgroundColor3 = Color3.new(1, 1, 1),
        BorderSizePixel = 0, ClipsDescendants = true, Active = false,
        ZIndex = (parent.ZIndex or 24) + 1, Parent = parent,
    })
    F.cor(g, radius or 11)
    F.new("UIGradient", {
        Color = ColorSequence.new({
            ColorSequenceKeypoint.new(0, Color3.fromRGB(126, 72, 246)),
            ColorSequenceKeypoint.new(0.45, Color3.fromRGB(55, 40, 125)),
            ColorSequenceKeypoint.new(1, Color3.fromRGB(16, 18, 28)),
        }),
        Transparency = NumberSequence.new({
            NumberSequenceKeypoint.new(0, subtle and 0.55 or 0.24),
            NumberSequenceKeypoint.new(0.55, subtle and 0.88 or 0.72),
            NumberSequenceKeypoint.new(1, 1),
        }),
        Rotation = -45, Parent = g,
    })
    return g
end

local function loadJsonFile(name, fallback)
    local ok, data = pcall(function()
        if isfile and readfile and isfile(name) then
            return HttpService:JSONDecode(readfile(name))
        end
    end)
    if ok and type(data) == "table" then return data end
    return fallback
end
local function saveJsonFile(name, data)
    pcall(function()
        if writefile then writefile(name, HttpService:JSONEncode(data)) end
    end)
end

-- Código padrão no editor: print("holla word")
F.files = loadJsonFile("fluxos_files.json", nil)
if type(F.files) ~= "table" or #F.files == 0 then
    F.files = {
        { name = "NewScript.lua", code = 'print("holla word")', saved = true },
    }
elseif type(F.files[1]) == "table" and (F.files[1].code == nil or F.files[1].code == "") then
    F.files[1].name = F.files[1].name or "NewScript.lua"
    F.files[1].code = 'print("holla word")'
    F.files[1].saved = true
end

F.favorites = loadJsonFile("fluxos_favs.json", {})
if type(F.favorites) ~= "table" then F.favorites = {} end

function F.persistFiles() saveJsonFile("fluxos_files.json", F.files) end
function F.persistFavs() saveJsonFile("fluxos_favs.json", F.favorites) end

-- HTTP robusto
function F.httpGet(url)
    local ok, res = pcall(function()
        if request then
            local r = request({ Url = url, Method = "GET" })
            return r and r.Body
        elseif http_request then
            local r = http_request({ Url = url, Method = "GET" })
            return r and r.Body
        elseif syn and syn.request then
            local r = syn.request({ Url = url, Method = "GET" })
            return r and r.Body
        else
            return HttpService:GetAsync(url, true)
        end
    end)
    if ok and type(res) == "string" and #res > 0 then return res end
    local ok2, res2 = pcall(function() return HttpService:GetAsync(url) end)
    if ok2 and type(res2) == "string" and #res2 > 0 then return res2 end
    return nil
end

function F.exec(code, name)
    local fn = loadstring or load
    if not fn then
        if F.toast then F.toast("loadstring indisponível", "error") end
        return
    end
    local ok, compiled = pcall(fn, code)
    if not ok or not compiled then
        if F.toast then F.toast("Erro de sintaxe", "error") end
        return
    end
    local ok2 = pcall(compiled)
    if ok2 then
        if F.toast then F.toast("Executado: " .. tostring(name or "Script"), "success") end
    else
        if F.toast then F.toast("Erro ao executar", "error") end
    end
end

function F.fetchScriptBlox(q)
    local url
    if q and q ~= "" then
        url = "https://scriptblox.com/api/script/search?q=" .. HttpService:UrlEncode(q) .. "&page=1&max=12"
    else
        url = "https://scriptblox.com/api/script/fetch?page=1&max=12"
    end
    local raw = F.httpGet(url)
    if not raw then return {}, false end
    local ok, d = pcall(HttpService.JSONDecode, HttpService, raw)
    if not ok or type(d) ~= "table" then return {}, false end
    local list = (d.result and d.result.scripts) or (d.data and d.data.scripts) or d.scripts or {}
    if type(list) ~= "table" then return {}, false end
    return list, true
end

function F.fetchRaw(id)
    local raw = F.httpGet("https://scriptblox.com/api/script/raw/" .. tostring(id))
    return raw or ""
end
--!nonstrict
-- FLUXOS REMIX v32.19 — BLOCO 2/7 (UI Base / Botão F / Janela / Animações)
local F = getgenv().Fluxos
if not F then error("Carregue o Bloco 1 primeiro.") end

local T = F.T
local mk, cor, str, ensureScale, tw, pressAnim, ic, lbl = F.new, F.cor, F.str, F.ensureScale, F.tw, F.pressAnim, F.ic, F.lbl
local UIS = F.Services.UserInputService
local scheduleDelay = F.Services.scheduleDelay
local UI_PARENT = F.Services.UI_PARENT

local screen = mk("ScreenGui", {
    Name = "FluxosRemakeUI", ResetOnSpawn = false, IgnoreGuiInset = true,
    ZIndexBehavior = Enum.ZIndexBehavior.Sibling, DisplayOrder = 999, Parent = UI_PARENT,
})
F.screen = screen
lbl(screen, F.VERSION, UDim2.fromOffset(44, 11), UDim2.fromOffset(8, 5), Color3.fromRGB(185, 190, 210), 8).TextTransparency = 0.35

-- Toast
local toastHolder = mk("Frame", {
    Size = UDim2.fromOffset(200, 26), Position = UDim2.new(0.5, -100, 0, 8),
    BackgroundTransparency = 1, ZIndex = 90, Parent = screen,
})
function F.toast(text, kind)
    kind = kind or "success"
    local bgCol = kind == "error" and Color3.fromRGB(190, 50, 70)
        or (kind == "warn" and Color3.fromRGB(190, 130, 40) or Color3.fromRGB(110, 72, 220))
    local iconId = kind == "error" and "close" or (kind == "warn" and "warn" or "check")
    local t = mk("Frame", {
        Size = UDim2.fromOffset(190, 24), Position = UDim2.fromOffset(5, 0),
        BackgroundColor3 = bgCol, BorderSizePixel = 0, ZIndex = 91, Parent = toastHolder,
    })
    cor(t, 7)
    str(t, Color3.new(1, 1, 1), 1, 0.8)
    ic(t, iconId, UDim2.fromOffset(11, 11), UDim2.fromOffset(7, 6.5), T.text).ZIndex = 92
    lbl(t, tostring(text), UDim2.new(1, -24, 1, 0), UDim2.fromOffset(22, 0), T.text, 8).ZIndex = 92
    scheduleDelay(2.2, function() if t then t:Destroy() end end)
end

-- Botão F
local FB = 52
local floatBtn = mk("TextButton", {
    Name = "FloatingButton", Size = UDim2.fromOffset(FB, FB),
    AnchorPoint = Vector2.new(0.5, 0.5), Position = UDim2.new(1, -165, 0, 88),
    BackgroundColor3 = Color3.fromRGB(10, 11, 15), BackgroundTransparency = 0.14,
    Text = "", AutoButtonColor = false, BorderSizePixel = 0, ZIndex = 40, Parent = screen,
})
cor(floatBtn, 14)
local fLogo = ic(floatBtn, "logo", UDim2.fromOffset(24, 24), UDim2.new(0.5, -12, 0.5, -12), T.text)
fLogo.ZIndex = 41
local floatScale = ensureScale(floatBtn)
F.floatBtn, F.floatScale, F.fLogo = floatBtn, floatScale, fLogo

do
    local drag, moved, startP, startCenter = false, false, Vector2.new(0, 0), Vector2.new(0, 0)
    floatBtn.InputBegan:Connect(function(inp)
        if inp.UserInputType == Enum.UserInputType.MouseButton1 or inp.UserInputType == Enum.UserInputType.Touch then
            if F.busyOpen then return end
            drag, moved = true, false
            startP = Vector2.new(inp.Position.X, inp.Position.Y)
            local ap = floatBtn.AbsolutePosition
            local absSize = floatBtn.AbsoluteSize
            startCenter = Vector2.new(ap.X + absSize.X / 2, ap.Y + absSize.Y / 2)
            inp.Changed:Connect(function()
                if inp.UserInputState == Enum.UserInputState.End then
                    drag = false
                    if not moved and not F.busyOpen then F.setOpen(true) end
                end
            end)
        end
    end)
    UIS.InputChanged:Connect(function(inp)
        if not drag then return end
        if inp.UserInputType == Enum.UserInputType.MouseMovement or inp.UserInputType == Enum.UserInputType.Touch then
            local d = Vector2.new(inp.Position.X, inp.Position.Y) - startP
            if d.Magnitude > 5 then moved = true end
            if moved then
                local vp = workspace.CurrentCamera and workspace.CurrentCamera.ViewportSize or Vector2.new(800, 400)
                local nx = math.clamp(startCenter.X + d.X, FB / 2 + 6, vp.X - FB / 2 - 6)
                local ny = math.clamp(startCenter.Y + d.Y, FB / 2 + 6, vp.Y - FB / 2 - 6)
                floatBtn.Position = UDim2.fromOffset(nx, ny)
            end
        end
    end)
end

-- Janela Principal (sem borda externa)
local W, H = 564, 296
F.W, F.H = W, H
local main = mk("CanvasGroup", {
    Name = "MainWindow", Size = UDim2.fromOffset(W, H),
    Position = UDim2.new(0.5, -W / 2, 0.5, -H / 2),
    BackgroundColor3 = T.bezel, BorderSizePixel = 0, ClipsDescendants = true,
    Visible = false, GroupTransparency = 0, ZIndex = 20, Parent = screen,
})
cor(main, 20)
F.main = main

local mainScale = ensureScale(main)
F.updateScale = function()
    local cam = workspace.CurrentCamera
    if not cam then return end
    local vp = cam.ViewportSize
    mainScale.Scale = math.clamp(math.min((vp.X * 0.92) / W, (vp.Y * 0.86) / H), 0.5, 1.08)
end
F.updateScale()
if workspace.CurrentCamera then
    workspace.CurrentCamera:GetPropertyChangedSignal("ViewportSize"):Connect(F.updateScale)
end

-- Arrastar janela
local dragBar = mk("Frame", { Size = UDim2.new(1, 0, 0, 16), BackgroundTransparency = 1, ZIndex = 30, Parent = main })
do
    local drag, startP, startPos = false, Vector2.new(0, 0), nil
    dragBar.InputBegan:Connect(function(inp)
        if inp.UserInputType == Enum.UserInputType.MouseButton1 or inp.UserInputType == Enum.UserInputType.Touch then
            drag, startP, startPos = true, Vector2.new(inp.Position.X, inp.Position.Y), main.Position
            inp.Changed:Connect(function()
                if inp.UserInputState == Enum.UserInputState.End then drag = false end
            end)
        end
    end)
    UIS.InputChanged:Connect(function(inp)
        if drag and (inp.UserInputType == Enum.UserInputType.MouseMovement or inp.UserInputType == Enum.UserInputType.Touch) then
            local d = Vector2.new(inp.Position.X, inp.Position.Y) - startP
            main.Position = UDim2.new(startPos.X.Scale, startPos.X.Offset + d.X, startPos.Y.Scale, startPos.Y.Offset + d.Y)
        end
    end)
end

-- Sidebar minimalista (sem pill/caixa)
local SB = 42
F.SB = SB
local sidebar = mk("Frame", {
    Name = "Sidebar", Size = UDim2.new(0, SB, 1, -18), Position = UDim2.fromOffset(9, 9),
    BackgroundColor3 = T.side, BorderSizePixel = 0, ZIndex = 22, Parent = main,
})
cor(sidebar, 12)
str(sidebar, Color3.fromRGB(20, 22, 36), 1, 0.7)

local logoBtn = mk("TextButton", {
    Size = UDim2.fromOffset(28, 28), Position = UDim2.new(0.5, -14, 0, 10),
    BackgroundTransparency = 1, Text = "", ZIndex = 24, Parent = sidebar,
})
ic(logoBtn, "logo", UDim2.fromOffset(19, 19), UDim2.new(0.5, -9.5, 0.5, -9.5), T.text).ZIndex = 25
pressAnim(logoBtn, function() F.setOpen(false) end)

F.sideBtns = {}
local sideDefs = {
    { id = "home",      ic = "home",      y = 58,  nav = "home",     isz = 17 },
    { id = "scripts",   ic = "scripts",   y = 102, nav = "hub",      isz = 20 },
    { id = "lightning", ic = "lightning", y = 146, nav = "hot",      isz = 23 },
    { id = "settings",  ic = "settings",  y = 190, nav = "settings", isz = 17 },
}
for _, d in ipairs(sideDefs) do
    local b = mk("TextButton", {
        Size = UDim2.fromOffset(32, 32), Position = UDim2.new(0.5, -16, 0, d.y),
        BackgroundTransparency = 1, Text = "", ZIndex = 24, Parent = sidebar,
    })
    local sz = d.isz or 17
    local img = ic(b, d.ic, UDim2.fromOffset(sz, sz), UDim2.new(0.5, -sz / 2, 0.5, -sz / 2), T.dim)
    img.ZIndex = 25
    F.sideBtns[d.id] = { img = img, active = false }
    b.MouseEnter:Connect(function()
        if not F.sideBtns[d.id].active then tw(img, 0.12, { ImageColor3 = T.sub }) end
    end)
    b.MouseLeave:Connect(function()
        if not F.sideBtns[d.id].active then tw(img, 0.12, { ImageColor3 = T.dim }) end
    end)
    pressAnim(b, function() if F.show then F.show(d.nav) end end)
end

-- Content
local content = mk("Frame", {
    Name = "Content", Size = UDim2.new(1, -(SB + 18), 1, -18), Position = UDim2.fromOffset(SB + 13, 9),
    BackgroundColor3 = T.content, BorderSizePixel = 0, ClipsDescendants = true, ZIndex = 21, Parent = main,
})
cor(content, 13)
str(content, Color3.fromRGB(20, 22, 36), 1, 0.7)
F.content = content

F.pages = {}
F.page = function(name)
    local p = mk("Frame", {
        Name = name, Size = UDim2.fromScale(1, 1), BackgroundTransparency = 1,
        Visible = false, ZIndex = 23, Parent = content,
    })
    F.pages[name] = p
    return p
end

-- Engine de animação cascata
function F.regAnim(pageName, obj, order, offsetY, offsetX, targetScale)
    F.animGroups[pageName] = F.animGroups[pageName] or {}
    table.insert(F.animGroups[pageName], {
        obj = obj, origPos = obj.Position, order = order or 0,
        offsetY = offsetY or 22, offsetX = offsetX or 0, targetScale = targetScale or 0.90,
    })
end

function F.playCascadeList(list, baseDelay)
    if not list or #list == 0 then return end
    baseDelay = baseDelay or 0
    for i, item in ipairs(list) do
        local obj = item.obj
        if obj and obj.Parent then
            local sc = ensureScale(obj)
            local op = item.origPos
            local oy = item.offsetY or 22
            local ox = item.offsetX or 0
            local ts = item.targetScale or 0.90
            local delayTime = baseDelay + (i - 1) * 0.028
            if F.anim then
                sc.Scale = ts
                obj.Position = UDim2.new(op.X.Scale, op.X.Offset + ox, op.Y.Scale, op.Y.Offset + oy)
                scheduleDelay(delayTime, function()
                    if not obj or not obj.Parent then return end
                    TweenService:Create(obj, TweenInfo.new(0.30, Enum.EasingStyle.Back, Enum.EasingDirection.Out), { Position = op }):Play()
                    TweenService:Create(sc, TweenInfo.new(0.26, Enum.EasingStyle.Back, Enum.EasingDirection.Out), { Scale = 1 }):Play()
                end)
            else
                sc.Scale = 1
                obj.Position = op
            end
        end
    end
end

function F.playPageAnim(pageName)
    local list = F.animGroups[pageName]
    if list and #list > 0 then F.playCascadeList(list, 0.015) end
end
--!nonstrict
-- FLUXOS REMIX v32.19 — BLOCO 3/7 (Home)
local F = getgenv().Fluxos
if not F or not F.page then error("Carregue os Blocos 1 e 2 primeiro.") end

local T = F.T
local mk, cor, str, tw, pressAnim, ic, lbl = F.new, F.cor, F.str, F.tw, F.pressAnim, F.ic, F.lbl
local LP = F.Services.LP

local pHome = F.page("home")
F.homePage = pHome

local hLeft = mk("Frame", {
    Size = UDim2.new(0, 230, 1, -16), Position = UDim2.fromOffset(10, 8),
    BackgroundTransparency = 1, ZIndex = 24, Parent = pHome,
})

local joinCard = mk("Frame", {
    Size = UDim2.new(1, 0, 0, 46), BackgroundColor3 = T.card,
    BorderSizePixel = 0, ClipsDescendants = true, ZIndex = 24, Parent = hLeft,
})
cor(joinCard, 11)
F.makeNeon(joinCard, 11)
lbl(joinCard, "Join us!", UDim2.new(1, -46, 0, 11), UDim2.fromOffset(12, 7), Color3.fromRGB(200, 195, 230), 8).ZIndex = 27
lbl(joinCard, ".gg/fluxus", UDim2.new(1, -46, 0, 16), UDim2.fromOffset(12, 20), T.text, 11, true).ZIndex = 27

local disc = mk("Frame", {
    Size = UDim2.fromOffset(26, 26), Position = UDim2.new(1, -36, 0.5, -13),
    BackgroundColor3 = Color3.fromRGB(34, 38, 80), ZIndex = 27, Parent = joinCard,
})
cor(disc, 8)
ic(disc, "discord", UDim2.fromOffset(14, 14), UDim2.new(0.5, -7, 0.5, -7), Color3.fromRGB(130, 142, 255)).ZIndex = 28

local teamCard = mk("Frame", {
    Size = UDim2.new(1, 0, 1, -52), Position = UDim2.fromOffset(0, 52),
    BackgroundColor3 = T.card, ClipsDescendants = true, ZIndex = 24, Parent = hLeft,
})
cor(teamCard, 11)
lbl(teamCard, "Fluxus team", UDim2.new(1, -20, 0, 13), UDim2.fromOffset(11, 8), T.sub, 8).ZIndex = 25

local members = {
    { role = "Founded by", name = "KRLL X", iconId = "krll", c1 = Color3.fromRGB(42, 22, 88), c2 = Color3.fromRGB(26, 32, 92) },
    { role = "UI Designed & Built by", name = "DEVR 777", iconId = "devr", c1 = Color3.fromRGB(88, 20, 36), c2 = Color3.fromRGB(48, 14, 24) },
    { role = "Android API Developed By", name = "KRHG X", iconId = "krhg", c1 = Color3.fromRGB(32, 36, 90), c2 = Color3.fromRGB(24, 50, 96) },
}
for i, m in ipairs(members) do
    local r = mk("Frame", {
        Size = UDim2.new(1, -18, 0, 38), Position = UDim2.fromOffset(9, 23 + (i - 1) * 43),
        BackgroundColor3 = Color3.new(1, 1, 1), BorderSizePixel = 0, ZIndex = 25, Parent = teamCard,
    })
    cor(r, 8)
    mk("UIGradient", { Color = ColorSequence.new(m.c1, m.c2), Rotation = 10, Parent = r })
    local av = mk("Frame", {
        Size = UDim2.fromOffset(26, 26), Position = UDim2.fromOffset(6, 6),
        BackgroundColor3 = Color3.fromRGB(25, 28, 42), ZIndex = 26, Parent = r,
    })
    cor(av, 7)
    local avImg = mk("ImageLabel", {
        Size = UDim2.fromScale(1, 1), BackgroundTransparency = 1,
        Image = F.ICONS[m.iconId] or "", ScaleType = Enum.ScaleType.Crop, ZIndex = 27, Parent = av,
    })
    cor(avImg, 7)
    lbl(r, m.role, UDim2.new(1, -42, 0, 10), UDim2.fromOffset(38, 5), Color3.fromRGB(195, 192, 224), 7).ZIndex = 26
    lbl(r, m.name, UDim2.new(1, -42, 0, 13), UDim2.fromOffset(38, 17), T.text, 9, true).ZIndex = 26
    F.regAnim("home", r, i, 16, 8, 0.92)
end

local hRight = mk("Frame", {
    Size = UDim2.new(0, 232, 1, -16), Position = UDim2.new(1, -242, 0, 8),
    BackgroundTransparency = 1, ZIndex = 24, Parent = pHome,
})
local uCard = mk("Frame", { Size = UDim2.new(1, 0, 0, 46), BackgroundColor3 = T.card, ZIndex = 24, Parent = hRight })
cor(uCard, 11)
local uAv = mk("ImageLabel", {
    Size = UDim2.fromOffset(26, 26), Position = UDim2.fromOffset(10, 10),
    BackgroundColor3 = Color3.fromRGB(35, 38, 55),
    Image = "rbxthumb://type=AvatarHeadShot&id=" .. LP.UserId .. "&w=150&h=150",
    ScaleType = Enum.ScaleType.Crop, ZIndex = 25, Parent = uCard,
})
cor(uAv, 7)
lbl(uCard, "Its you!", UDim2.new(1, -46, 0, 10), UDim2.fromOffset(44, 9), T.sub, 8).ZIndex = 25
lbl(uCard, string.upper(LP.Name), UDim2.new(1, -46, 0, 14), UDim2.fromOffset(44, 21), T.text, 10, true).ZIndex = 25

local rCard = mk("Frame", {
    Size = UDim2.new(1, 0, 0, 102), Position = UDim2.fromOffset(0, 52),
    BackgroundColor3 = T.card, ClipsDescendants = true, ZIndex = 24, Parent = hRight,
})
cor(rCard, 11)
lbl(rCard, "Recommended Scripts", UDim2.new(1, -20, 0, 13), UDim2.fromOffset(11, 8), T.sub, 8).ZIndex = 25

F.recs = {
    { name = "Infinite Yield", ic = "scripts", url = "https://raw.githubusercontent.com/EdgeIY/infiniteyield/master/source" },
    { name = "Rochips Admin", ic = "clipboard", url = "https://raw.githubusercontent.com/randomstring0/load/refs/heads/main/rcloader" },
}
for i, s in ipairs(F.recs) do
    local b = mk("TextButton", {
        Size = UDim2.new(1, -18, 0, 24), Position = UDim2.fromOffset(9, 23 + (i - 1) * 28),
        BackgroundColor3 = Color3.fromRGB(12, 14, 22), Text = "", ZIndex = 25, Parent = rCard,
    })
    cor(b, 6)
    ic(b, s.ic, UDim2.fromOffset(12, 12), UDim2.fromOffset(7, 6), T.sub).ZIndex = 26
    lbl(b, s.name, UDim2.new(1, -26, 1, 0), UDim2.fromOffset(22, 0), T.text, 8).ZIndex = 26
    pressAnim(b, function() F.exec('loadstring(game:HttpGet("' .. s.url .. '"))()', s.name) end)
    F.regAnim("home", b, 10 + i, 14, 6, 0.94)
end

local soon = mk("Frame", {
    Size = UDim2.new(1, 0, 1, -160), Position = UDim2.fromOffset(0, 160),
    BackgroundColor3 = T.card, ZIndex = 24, Parent = hRight,
})
cor(soon, 11)
ic(soon, "music", UDim2.fromOffset(16, 16), UDim2.fromOffset(12, 12), T.pink).ZIndex = 25
lbl(soon, "Playing", UDim2.fromOffset(70, 10), UDim2.fromOffset(34, 11), T.pink, 8).ZIndex = 25
lbl(soon, "SOON", UDim2.fromOffset(90, 15), UDim2.fromOffset(34, 21), T.pink, 11, true).ZIndex = 25

F.regAnim("home", soon, 4, 18, 10, 0.90)
F.regAnim("home", rCard, 3, 18, 10, 0.90)
F.regAnim("home", uCard, 2, 18, 10, 0.90)
F.regAnim("home", teamCard, 1, 18, 10, 0.90)
F.regAnim("home", joinCard, 5, 18, 10, 0.90)
--!nonstrict
-- FLUXOS REMIX v32.19 — BLOCO 4/7 (Scripts Hub / Hot Scripts / Favoritos)
local F = getgenv().Fluxos
if not F or not F.page then error("Carregue os Blocos 1 e 2 primeiro.") end

local T = F.T
local mk, cor, str, tw, pressAnim, ic, lbl = F.new, F.cor, F.str, F.tw, F.pressAnim, F.ic, F.lbl
local UIS = F.Services.UserInputService

-- SCRIPTS HUB
local pHub = F.page("hub")
F.scriptsHubPage = pHub

local favCard = mk("Frame", {
    Size = UDim2.new(0, 284, 1, -16), Position = UDim2.fromOffset(10, 8),
    BackgroundColor3 = T.card, ClipsDescendants = true, ZIndex = 24, Parent = pHub,
})
cor(favCard, 11)
F.makeNeon(favCard, 11)
lbl(favCard, "Favourite Scripts", UDim2.new(1, -20, 0, 13), UDim2.fromOffset(12, 10), T.sub, 8).ZIndex = 27

F.favDynamicHolder = mk("ScrollingFrame", {
    Size = UDim2.new(1, -18, 1, -32), Position = UDim2.fromOffset(9, 28),
    BackgroundTransparency = 1, BorderSizePixel = 0, ScrollBarThickness = 2,
    ScrollBarImageColor3 = T.accent, CanvasSize = UDim2.new(),
    ScrollingDirection = Enum.ScrollingDirection.Y, ZIndex = 27, Parent = favCard,
})

F.defaultFavs = {
    { key = "rec_iy", name = "Infinite Yield", url = F.recs[1].url },
    { key = "rec_rc", name = "Rochips Admin", url = F.recs[2].url },
    { key = "rec_morf", name = "MorfOS Universal", url = "https://raw.githubusercontent.com/MorfOS/Universal/main/source.lua" },
}

function F.refreshFavList()
    for _, c in ipairs(F.favDynamicHolder:GetChildren()) do c:Destroy() end
    local list = {}
    for _, df in ipairs(F.defaultFavs) do table.insert(list, { key = df.key, name = df.name, url = df.url }) end
    for k, fav in pairs(F.favorites) do
        if type(fav) == "table" and fav.fav then
            table.insert(list, { key = k, name = fav.title or k, url = fav.script or "", id = fav.id })
        end
    end
    F.favDynamicHolder.CanvasSize = UDim2.new(0, 0, 0, math.max(1, #list * 36), 0)
    local anims = {}
    for i, item in ipairs(list) do
        local yPos = (i - 1) * 36
        local r = mk("TextButton", {
            Size = UDim2.new(1, -4, 0, 32), Position = UDim2.fromOffset(2, yPos),
            BackgroundColor3 = T.inner, Text = "", ZIndex = 27, Parent = F.favDynamicHolder,
        })
        cor(r, 8)
        ic(r, "sparkle", UDim2.fromOffset(17, 17), UDim2.fromOffset(8, 7.5), T.accent).ZIndex = 28
        lbl(r, item.name, UDim2.new(1, -68, 1, 0), UDim2.fromOffset(29, 0), T.text, 9).ZIndex = 28
        local run = mk("TextButton", {
            Size = UDim2.fromOffset(46, 21), Position = UDim2.new(1, -52, 0.5, -10.5),
            BackgroundColor3 = T.accent, Text = "Run", TextColor3 = T.text,
            Font = Enum.Font.GothamMedium, TextSize = 8, ZIndex = 28, Parent = r,
        })
        cor(run, 6)
        run.MouseEnter:Connect(function() tw(run, 0.1, { BackgroundColor3 = T.accent2 }) end)
        run.MouseLeave:Connect(function() tw(run, 0.1, { BackgroundColor3 = T.accent }) end)
        pressAnim(run, function()
            local code = item.url
            if (not code or code == "") and item.id then code = F.fetchRaw(item.id) end
            if code and code ~= "" then
                if code:match("^https?://") then
                    F.exec('loadstring(game:HttpGet("' .. code .. '"))()', item.name)
                else
                    F.exec(code, item.name)
                end
            else
                F.toast("Script sem URL/código", "warn")
            end
        end)
        r.MouseEnter:Connect(function() tw(r, 0.1, { BackgroundColor3 = T.hover }) end)
        r.MouseLeave:Connect(function() tw(r, 0.1, { BackgroundColor3 = T.inner }) end)
        table.insert(anims, { obj = r, origPos = r.Position, offsetY = 16, offsetX = 8, targetScale = 0.92 })
    end
    F.favAnimList = anims
end
F.refreshFavList()

local hubRight = mk("Frame", {
    Size = UDim2.new(1, -306, 1, -16), Position = UDim2.fromOffset(298, 8),
    BackgroundTransparency = 1, ZIndex = 24, Parent = pHub,
})
local hubCardsList = {
    { t = "Cloud Scripts", ic = "cloud", nav = "hot", c1 = Color3.fromRGB(20, 22, 46), c2 = Color3.fromRGB(40, 44, 88) },
    { t = "Script Editor", ic = "scripts", nav = "files", c1 = Color3.fromRGB(14, 17, 30), c2 = Color3.fromRGB(20, 58, 46) },
    { t = "Saved Scripts", ic = "clipboard", nav = "saved", c1 = Color3.fromRGB(14, 16, 28), c2 = Color3.fromRGB(42, 36, 68) },
}
for i, d in ipairs(hubCardsList) do
    local c = mk("TextButton", {
        Size = UDim2.new(1, 0, 1 / 3, -4), Position = UDim2.new(0, 0, (i - 1) / 3, (i - 1) * 4),
        BackgroundColor3 = Color3.new(1, 1, 1), Text = "", ZIndex = 25, Parent = hubRight,
    })
    cor(c, 10)
    mk("UIGradient", { Color = ColorSequence.new(d.c1, d.c2), Rotation = 120, Parent = c })
    str(c, Color3.fromRGB(50, 52, 90), 1, 0.55)
    lbl(c, d.t, UDim2.new(1, -60, 0, 14), UDim2.fromOffset(12, 9), T.text, 9).ZIndex = 26
    local wm = ic(c, d.ic, UDim2.fromOffset(48, 48), UDim2.new(1, -56, 1, -54), Color3.fromRGB(112, 116, 158))
    wm.ZIndex = 26
    wm.ImageTransparency = 0.74
    pressAnim(c, function() if F.show then F.show(d.nav) end end)
    F.regAnim("hub", c, 3 - i, 16, 8, 0.92)
end
F.regAnim("hub", favCard, 6, 18, 8, 0.92)

-- HOT SCRIPTS
local pHot = F.page("hot")
F.hotPage = pHot

local topHot = mk("Frame", {
    Size = UDim2.new(1, -20, 0, 22), Position = UDim2.fromOffset(11, 7),
    BackgroundTransparency = 1, ZIndex = 24, Parent = pHot,
})
ic(topHot, "cloud", UDim2.fromOffset(13, 13), UDim2.fromOffset(2, 4), T.sub).ZIndex = 25
local searchBtn = mk("TextButton", {
    Size = UDim2.fromOffset(20, 20), Position = UDim2.fromOffset(22, 1),
    BackgroundTransparency = 1, Text = "", ZIndex = 26, Parent = topHot,
})
ic(searchBtn, "search", UDim2.fromOffset(14, 14), UDim2.fromOffset(3, 3), T.sub).ZIndex = 27

local searchBox = mk("TextBox", {
    Size = UDim2.fromOffset(136, 18), Position = UDim2.fromOffset(44, 2),
    BackgroundColor3 = T.input, BorderSizePixel = 0, Text = "",
    PlaceholderText = "Buscar...", PlaceholderColor3 = T.dim,
    TextColor3 = T.text, Font = Enum.Font.Gotham, TextSize = 8,
    ClearTextOnFocus = false, ZIndex = 25, Parent = topHot,
})
cor(searchBox, 6)
str(searchBox, T.stroke, 1, 0.5)
F.searchBox = searchBox

lbl(pHot, "Hot Scripts", UDim2.new(1, 0, 0, 13), UDim2.fromOffset(12, 31), T.text, 9).ZIndex = 25

local hotScroll = mk("ScrollingFrame", {
    Size = UDim2.new(1, -20, 1, -66), Position = UDim2.fromOffset(10, 50),
    BackgroundTransparency = 1, BorderSizePixel = 0, ScrollBarThickness = 2,
    CanvasSize = UDim2.new(), AutomaticCanvasSize = Enum.AutomaticSize.X,
    ScrollingDirection = Enum.ScrollingDirection.X, ZIndex = 25, Parent = pHot,
})
F.hotScroll = hotScroll

local hotFallback = {
    { _id = "morfos", title = "MorfOS Universal", game = { name = "Universal" }, pt = "morfos", script = 'loadstring(game:HttpGet("https://raw.githubusercontent.com/MorfOS/Universal/main/source.lua"))()' },
    { _id = "nameless", title = "Nameless Admin", game = { name = "Universal" }, pt = "nameless", script = 'loadstring(game:HttpGet("https://raw.githubusercontent.com/FilteringEnabled/NamelessAdmin/master/NamelessAdminSource.lua"))()' },
    { _id = "rochips", title = "Rochips Panel", game = { name = "Universal" }, pt = "rochips", script = 'loadstring(game:HttpGet("https://raw.githubusercontent.com/randomstring0/load/refs/heads/main/rcloader"))()' },
}

function F.refreshHot(q)
    for _, c in ipairs(hotScroll:GetChildren()) do c:Destroy() end
    local isSearch = (q and q ~= "")
    local list, ok
    if isSearch then
        list, ok = F.fetchScriptBlox(q)
        if #list == 0 then
            lbl(hotScroll, ok and "Nenhum script encontrado." or "Falha ao buscar na API.", UDim2.fromOffset(220, 30), UDim2.fromOffset(4, 4), T.sub, 9).ZIndex = 26
            return
        end
    else
        list = hotFallback
    end

    hotScroll.CanvasSize = UDim2.new(0, math.max(1, #list * 160), 0, 0)
    local anims = {}

    for i, s in ipairs(list) do
        local title = s.title or "Script"
        local code = s.script or ""
        local id = s._id or s.id
        local mapName = (s.game and s.game.name) or s.gameName or "Universal"
        local key = tostring(id or title)
        local favEntry = F.favorites[key]
        local isFav = (type(favEntry) == "table" and favEntry.fav == true) or favEntry == true

        local card = mk("TextButton", {
            Size = UDim2.fromOffset(152, 94), Position = UDim2.fromOffset((i - 1) * 160, 0),
            BackgroundColor3 = T.inner, Text = "", ClipsDescendants = true, ZIndex = 25, Parent = hotScroll,
        })
        cor(card, 9)
        str(card, Color3.fromRGB(46, 48, 78), 1, 0.55)

        local bg = mk("Frame", {
            Size = UDim2.fromScale(1, 1), BackgroundColor3 = Color3.fromRGB(205, 206, 214),
            ZIndex = 24, Parent = card,
        })
        cor(bg, 9)
        local lower = string.lower(title)

        if not isSearch and (s.pt == "morfos" or lower:find("morf")) then
            lbl(bg, "mOS", UDim2.fromScale(1, 1), UDim2.fromOffset(0, 0), Color3.fromRGB(22, 22, 28), 22, true, Enum.TextXAlignment.Center).ZIndex = 25
        elseif not isSearch and (s.pt == "nameless" or lower:find("nameless")) then
            bg.BackgroundColor3 = Color3.fromRGB(8, 8, 12)
            lbl(bg, "nameless: command(1)", UDim2.new(1, -10, 0, 9), UDim2.fromOffset(8, 16), Color3.fromRGB(190, 195, 215), 7).ZIndex = 25
            lbl(bg, "nameless: toggle(true)", UDim2.new(1, -10, 0, 9), UDim2.fromOffset(8, 26), Color3.fromRGB(110, 115, 140), 7).ZIndex = 25
        elseif not isSearch and (s.pt == "rochips" or lower:find("rochips")) then
            bg.BackgroundColor3 = Color3.fromRGB(14, 13, 26)
            local mini = mk("Frame", {
                Size = UDim2.fromOffset(42, 24), Position = UDim2.new(0.5, -21, 0.5, -6),
                BackgroundColor3 = Color3.fromRGB(12, 12, 22), ZIndex = 25, Parent = bg,
            })
            cor(mini, 4)
            str(mini, Color3.fromRGB(80, 70, 140), 1, 0.45)
        else
            bg.BackgroundColor3 = Color3.fromRGB(13, 15, 25)
            lbl(bg, "Nome: " .. title, UDim2.new(1, -14, 0, 13), UDim2.fromOffset(7, 14), Color3.fromRGB(230, 233, 250), 8, true).ZIndex = 25
            lbl(bg, "Mapa: " .. mapName, UDim2.new(1, -14, 0, 12), UDim2.fromOffset(7, 30), Color3.fromRGB(150, 155, 185), 7).ZIndex = 25
        end

        local cp = mk("TextButton", {
            Size = UDim2.fromOffset(18, 18), Position = UDim2.fromOffset(5, 5),
            BackgroundTransparency = 1, Text = "", ZIndex = 27, Parent = card,
        })
        ic(cp, "execClip", UDim2.fromOffset(12, 12), UDim2.fromOffset(3, 3), Color3.fromRGB(200, 200, 225)).ZIndex = 28
        cp.MouseButton1Click:Connect(function()
            local toCopy = code ~= "" and code or (id and ("loadstring(game:HttpGet('https://scriptblox.com/api/script/raw/" .. tostring(id) .. "'))()") or "")
            if setclipboard then pcall(setclipboard, toCopy) end
            F.toast("Copiado!", "success")
        end)

        local heartBtn = mk("TextButton", {
            Size = UDim2.fromOffset(18, 18), Position = UDim2.new(1, -23, 0, 5),
            BackgroundTransparency = 1, Text = isFav and "♥" or "♡",
            TextColor3 = isFav and T.pink or Color3.fromRGB(200, 200, 225),
            Font = Enum.Font.GothamBold, TextSize = 12, ZIndex = 27, Parent = card,
        })
        heartBtn.MouseButton1Click:Connect(function()
            local curFav = F.favorites[key]
            local currentlyFav = (type(curFav) == "table" and curFav.fav == true) or curFav == true
            local newState = not currentlyFav
            if newState then
                F.favorites[key] = {
                    fav = true, title = title, map = mapName, id = id,
                    script = code ~= "" and code or ("https://scriptblox.com/api/script/raw/" .. tostring(id)),
                }
            else
                F.favorites[key] = nil
            end
            F.persistFavs()
            heartBtn.Text = newState and "♥" or "♡"
            heartBtn.TextColor3 = newState and T.pink or Color3.fromRGB(200, 200, 225)
            F.refreshFavList()
            F.toast(newState and "Salvo nos favoritos" or "Removido dos favoritos", "success")
        end)

        if not isSearch then
            lbl(card, "Nome: " .. title, UDim2.new(1, -12, 0, 11), UDim2.new(0, 6, 1, -24), T.text, 7, true).ZIndex = 27
            lbl(card, "Mapa: " .. mapName, UDim2.new(1, -12, 0, 11), UDim2.new(0, 6, 1, -13), T.sub, 7).ZIndex = 27
        end

        card.MouseButton1Click:Connect(function()
            if code == "" and id then code = F.fetchRaw(id) end
            if code ~= "" then F.exec(code, title) else F.toast("Script sem código", "warn") end
        end)

        table.insert(anims, { obj = card, origPos = card.Position, offsetY = 18, offsetX = 0, targetScale = 0.88 })
    end
    F.playCascadeList(anims, 0.02)
end

searchBtn.MouseButton1Click:Connect(function() searchBox:CaptureFocus() end)
searchBox.FocusLost:Connect(function(enter) if enter then F.refreshHot(searchBox.Text) end end)

F.regAnim("hot", topHot, 1, 14, 6, 0.94)
--!nonstrict
-- FLUXOS REMIX v32.19 — BLOCO 5/7 (Your Files / Script Editor / Saved Scripts)
local F = getgenv().Fluxos
if not F or not F.page then error("Carregue os Blocos 1 e 2 primeiro.") end

local T = F.T
local mk, cor, str, tw, pressAnim, ic, lbl = F.new, F.cor, F.str, F.tw, F.pressAnim, F.ic, F.lbl

-- YOUR FILES / EDITOR
local pFiles = F.page("files")
F.filesPage = pFiles

local fLeft = mk("Frame", {
    Size = UDim2.new(0, 198, 1, -16), Position = UDim2.fromOffset(10, 8),
    BackgroundColor3 = T.card, ClipsDescendants = true, ZIndex = 24, Parent = pFiles,
})
cor(fLeft, 11)
F.makeSoftGlow(fLeft, 11, false)
lbl(fLeft, "Your Files", UDim2.new(0, 90, 0, 15), UDim2.fromOffset(12, 11), T.text, 9).ZIndex = 27

local plusBtn = mk("TextButton", {
    Size = UDim2.new(0, 24, 0, 24), Position = UDim2.new(1, -30, 0, 7),
    BackgroundTransparency = 1, Text = "", ZIndex = 28, Parent = fLeft,
})
cor(plusBtn, 6)
ic(plusBtn, "plus", UDim2.fromOffset(15, 15), UDim2.fromOffset(4.5, 4.5), T.sub).ZIndex = 29
plusBtn.MouseEnter:Connect(function() tw(plusBtn, 0.1, { BackgroundTransparency = 0.88, BackgroundColor3 = T.hover }) end)
plusBtn.MouseLeave:Connect(function() tw(plusBtn, 0.1, { BackgroundTransparency = 1 }) end)

F.fileListHolder = mk("ScrollingFrame", {
    Size = UDim2.new(1, -16, 1, -36), Position = UDim2.fromOffset(8, 32),
    BackgroundTransparency = 1, BorderSizePixel = 0, ScrollBarThickness = 2,
    ScrollBarImageColor3 = T.accent, CanvasSize = UDim2.new(),
    ScrollingDirection = Enum.ScrollingDirection.Y, ZIndex = 27, Parent = fLeft,
})

function F.refreshFiles()
    for _, c in ipairs(F.fileListHolder:GetChildren()) do c:Destroy() end
    F.fileListHolder.CanvasSize = UDim2.new(0, 0, 0, math.max(1, #F.files * 33), 0)
    local anims = {}
    for i, f in ipairs(F.files) do
        local sel = (i == F.sel)
        local yPos = (i - 1) * 33
        local b = mk("TextButton", {
            Size = UDim2.new(1, -4, 0, 30), Position = UDim2.fromOffset(2, yPos),
            BackgroundColor3 = sel and T.hover or T.inner, Text = "", ZIndex = 27, Parent = F.fileListHolder,
        })
        cor(b, 7)
        if sel then str(b, Color3.fromRGB(70, 65, 130), 1, 0.55) end
        ic(b, "scripts", UDim2.fromOffset(15, 15), UDim2.fromOffset(8, 7.5), sel and T.accent or T.dim).ZIndex = 28
        lbl(b, f.name, UDim2.new(1, -50, 1, 0), UDim2.fromOffset(29, 0), sel and T.text or T.sub, 8).ZIndex = 28
        if f.saved then
            ic(b, "star", UDim2.fromOffset(14, 14), UDim2.new(1, -20, 0.5, -7), T.pink).ZIndex = 28
        end
        b.MouseButton1Click:Connect(function()
            if F.editor and F.files[F.sel] then F.files[F.sel].code = F.editor.Text end
            F.sel = i
            F.persistFiles()
            F.refreshFiles()
            if F.editor then
                F.editor.Text = F.files[i].code or 'print("holla word")'
            end
        end)
        table.insert(anims, { obj = b, origPos = b.Position, offsetY = 12, offsetX = 6, targetScale = 0.94 })
    end
    if F.filesPage and F.filesPage.Visible then
        F.playCascadeList(anims, 0.015)
    end
end

plusBtn.MouseButton1Click:Connect(function()
    if F.editor and F.files[F.sel] then F.files[F.sel].code = F.editor.Text end
    table.insert(F.files, { name = "Script_" .. (#F.files + 1) .. ".lua", code = 'print("holla word")', saved = false })
    F.sel = #F.files
    F.persistFiles()
    F.refreshFiles()
    if F.editor then F.editor.Text = F.files[F.sel].code end
    F.toast("Novo arquivo criado", "success")
end)

local fRight = mk("Frame", {
    Size = UDim2.new(1, -218, 1, -16), Position = UDim2.fromOffset(212, 8),
    BackgroundColor3 = T.card, ClipsDescendants = true, ZIndex = 24, Parent = pFiles,
})
cor(fRight, 11)
str(fRight, Color3.fromRGB(20, 22, 36), 1, 0.7)
F.makeSoftGlow(fRight, 11, true)
lbl(fRight, "Did you know? Shahsy is truly amazing!", UDim2.new(1, -24, 0, 12), UDim2.fromOffset(12, 7), T.pink, 8).ZIndex = 27

local defaultCode = (F.files[F.sel] and F.files[F.sel].code) or 'print("holla word")'
if defaultCode == "" then defaultCode = 'print("holla word")' end

local editor = mk("TextBox", {
    Size = UDim2.new(1, -18, 1, -58), Position = UDim2.fromOffset(9, 22),
    BackgroundColor3 = Color3.fromRGB(7, 8, 13), BackgroundTransparency = 0,
    BorderSizePixel = 0, Text = defaultCode,
    PlaceholderText = '-- Digite seu script Luau aqui...',
    PlaceholderColor3 = T.dim, TextColor3 = T.text,
    Font = Enum.Font.Code, TextSize = 10, MultiLine = true, ClearTextOnFocus = false,
    TextEditable = true, TextXAlignment = Enum.TextXAlignment.Left,
    TextYAlignment = Enum.TextYAlignment.Top, ZIndex = 26, Parent = fRight,
})
cor(editor, 8)
local editorStroke = str(editor, Color3.fromRGB(24, 27, 44), 1, 0.55)
mk("UIPadding", {
    PaddingLeft = UDim.new(0, 10), PaddingRight = UDim.new(0, 10),
    PaddingTop = UDim.new(0, 8), PaddingBottom = UDim.new(0, 8), Parent = editor,
})
F.editor = editor

editor.Focused:Connect(function() tw(editorStroke, 0.15, { Color = T.accent, Transparency = 0.15 }) end)
editor.FocusLost:Connect(function() tw(editorStroke, 0.15, { Color = Color3.fromRGB(24, 27, 44), Transparency = 0.55 }) end)

local tBar = mk("Frame", {
    Size = UDim2.fromOffset(164, 30), Position = UDim2.new(1, -172, 1, -36),
    BackgroundColor3 = Color3.fromRGB(13, 15, 24), ZIndex = 35, Parent = fRight,
})
cor(tBar, 8)
str(tBar, Color3.fromRGB(28, 31, 50), 1, 0.6)

local toolDefs = {
    { ic = "execute", cb = function()
        if not F.files[F.sel] then
            F.files[1] = { name = "NewScript.lua", code = editor.Text, saved = false }
            F.sel = 1
        end
        F.files[F.sel].code = editor.Text
        F.persistFiles()
        F.exec(editor.Text, F.files[F.sel].name)
    end },
    { ic = "execClip", cb = function()
        if setclipboard then
            pcall(setclipboard, editor.Text)
            F.toast("Código copiado!", "success")
        else
            F.toast("Clipboard indisponível", "warn")
        end
    end },
    { ic = "clipboard", cb = function()
        if not F.files[F.sel] then
            F.files[1] = { name = "NewScript.lua", code = editor.Text, saved = true }
            F.sel = 1
        else
            F.files[F.sel].code = editor.Text
            F.files[F.sel].saved = true
        end
        F.persistFiles()
        F.refreshFiles()
        if F.refreshSaved then F.refreshSaved() end
        F.toast("Salvo com sucesso!", "success")
    end },
    { ic = "trash", cb = function()
        if #F.files > 1 then
            table.remove(F.files, F.sel)
            F.sel = math.clamp(F.sel, 1, #F.files)
        else
            F.files[1].code = 'print("holla word")'
            F.files[1].saved = false
        end
        F.persistFiles()
        F.refreshFiles()
        if F.refreshSaved then F.refreshSaved() end
        editor.Text = F.files[F.sel] and F.files[F.sel].code or ""
        F.toast("Arquivo excluído", "warn")
    end },
}
for i, d in ipairs(toolDefs) do
    local b = mk("TextButton", {
        Size = UDim2.fromOffset(34, 22), Position = UDim2.fromOffset(8 + (i - 1) * 38, 4),
        BackgroundTransparency = 1, Text = "", Active = true, ZIndex = 36, Parent = tBar,
    })
    ic(b, d.ic, UDim2.fromOffset(15, 15), UDim2.new(0.5, -7.5, 0.5, -7.5), i == 1 and T.text or T.sub).ZIndex = 37
    pressAnim(b, d.cb)
end

F.regAnim("files", fLeft, 3, 16, 8, 0.92)
F.regAnim("files", fRight, 2, 16, 8, 0.92)
F.regAnim("files", tBar, 1, 12, 0, 0.94)

-- SAVED SCRIPTS
local pSaved = F.page("saved")
F.savedPage = pSaved
lbl(pSaved, "Saved scripts", UDim2.new(1, -20, 0, 15), UDim2.fromOffset(12, 10), T.text, 9).ZIndex = 25

local savedHolder = mk("ScrollingFrame", {
    Size = UDim2.new(1, -20, 1, -36), Position = UDim2.fromOffset(10, 28),
    BackgroundTransparency = 1, BorderSizePixel = 0, ScrollBarThickness = 2,
    ScrollBarImageColor3 = T.accent, CanvasSize = UDim2.new(),
    ScrollingDirection = Enum.ScrollingDirection.Y, ZIndex = 25, Parent = pSaved,
})
F.savedHolder = savedHolder

function F.refreshSaved()
    for _, c in ipairs(savedHolder:GetChildren()) do c:Destroy() end
    local anims = {}
    local idx = 0
    for i, f in ipairs(F.files) do
        if f.saved then
            idx = idx + 1
            local yPos = (idx - 1) * 36
            local r = mk("TextButton", {
                Size = UDim2.new(1, -4, 0, 32), Position = UDim2.fromOffset(2, yPos),
                BackgroundColor3 = T.inner, Text = "", ZIndex = 25, Parent = savedHolder,
            })
            cor(r, 7)
            ic(r, "star", UDim2.fromOffset(15, 15), UDim2.fromOffset(8, 8.5), T.pink).ZIndex = 26
            lbl(r, f.name, UDim2.new(1, -102, 1, 0), UDim2.fromOffset(27, 0), T.text, 8).ZIndex = 26
            local eb = mk("TextButton", {
                Size = UDim2.fromOffset(42, 21), Position = UDim2.new(1, -88, 0.5, -10.5),
                BackgroundColor3 = T.accent, Text = "Edit", TextColor3 = T.text,
                Font = Enum.Font.GothamMedium, TextSize = 8, ZIndex = 26, Parent = r,
            })
            cor(eb, 5)
            local rb = mk("TextButton", {
                Size = UDim2.fromOffset(42, 21), Position = UDim2.new(1, -42, 0.5, -10.5),
                BackgroundColor3 = Color3.fromRGB(48, 160, 100), Text = "Run", TextColor3 = T.text,
                Font = Enum.Font.GothamMedium, TextSize = 8, ZIndex = 26, Parent = r,
            })
            cor(rb, 5)
            pressAnim(eb, function()
                F.sel = i
                if F.editor then F.editor.Text = f.code end
                F.refreshFiles()
                if F.show then F.show("files") end
            end)
            pressAnim(rb, function() F.exec(f.code, f.name) end)
            table.insert(anims, { obj = r, origPos = r.Position, offsetY = 14, offsetX = 8, targetScale = 0.92 })
        end
    end
    savedHolder.CanvasSize = UDim2.new(0, 0, 0, math.max(1, idx * 36), 0)
    if F.savedPage and F.savedPage.Visible then
        F.playCascadeList(anims, 0.015)
    end
end

function F.openRobloxConsole()
    local ok = pcall(function()
        F.Services.StarterGui:SetCore("DevConsoleVisible", true)
    end)
    if F.toast then
        F.toast(ok and "Console aberto" or "Console indisponível", ok and "success" or "warn")
    end
end
--!nonstrict
-- FLUXOS REMIX v32.19 — BLOCO 6/7 (Settings) - CORRIGIDO
local F = getgenv().Fluxos
if not F or not F.page then error("Carregue os Blocos 1 e 2 primeiro.") end

local T = F.T
local mk, cor, str, tw, pressAnim, ic, lbl = F.new, F.cor, F.str, F.tw, F.pressAnim, F.ic, F.lbl
local HS = F.Services.HttpService
local TS = F.Services.TeleportService
local LP = F.Services.LP
local W, H = F.W, F.H

local pSet = F.page("settings")
F.settingsPage = pSet

local setTitle = lbl(pSet, "Fluxus settings", UDim2.new(1, -24, 0, 16), UDim2.fromOffset(12, 8), T.text, 9)
setTitle.ZIndex = 25

local setBody = mk("Frame", {
    Size = UDim2.new(1, -20, 1, -60), Position = UDim2.fromOffset(10, 26),
    BackgroundColor3 = T.card, ClipsDescendants = true, ZIndex = 24, Parent = pSet,
})
cor(setBody, 11)

F.subPages = {}
local function sub(name)
    if not F.subPages[name] then
        local s = mk("ScrollingFrame", {
            Size = UDim2.new(1, -20, 1, -14), Position = UDim2.fromOffset(10, 7),
            BackgroundTransparency = 1, BorderSizePixel = 0, ScrollBarThickness = 2,
            ScrollBarImageColor3 = T.accent,
            CanvasSize = UDim2.new(0, 0, 0, 400, 0), -- Será atualizado dinamicamente
            ScrollingDirection = Enum.ScrollingDirection.Y, Visible = false,
            ZIndex = 25, Parent = setBody,
        })
        F.subPages[name] = s
    end
    return F.subPages[name]
end

-- Contador de ordem por aba para posicionamento correto
local rowOrder = {}
local function getYPos(pageName)
    rowOrder[pageName] = (rowOrder[pageName] or 0) + 1
    return (rowOrder[pageName] - 1) * 42
end

local function sRow(parent, pageName, title, desc, kind, cb)
    local yPos = getYPos(pageName)
    local r = mk("Frame", {
        Size = UDim2.new(1, -4, 0, 38), Position = UDim2.fromOffset(2, yPos),
        BackgroundTransparency = 1, ZIndex = 25, Parent = parent,
    })

    lbl(r, title, UDim2.new(1, -115, 0, 13), UDim2.fromOffset(2, 5), T.text, 9).ZIndex = 26
    lbl(r, desc, UDim2.new(1, -115, 0, 11), UDim2.fromOffset(2, 19), T.sub, 8).ZIndex = 26

    if kind == "toggle" then
        local sw = mk("TextButton", {
            Size = UDim2.fromOffset(34, 17), Position = UDim2.new(1, -40, 0.5, -8.5),
            BackgroundColor3 = T.off, Text = "", ZIndex = 26, Parent = r,
        })
        cor(sw, 9)
        local kn = mk("Frame", {
            Size = UDim2.fromOffset(13, 13), Position = UDim2.fromOffset(2, 2),
            BackgroundColor3 = T.text, ZIndex = 27, Parent = sw,
        })
        cor(kn, 7)
        local on = false
        sw.MouseButton1Click:Connect(function()
            on = not on
            tw(sw, 0.14, { BackgroundColor3 = on and T.accent or T.off }, Enum.EasingStyle.Back)
            tw(kn, 0.16, { Position = on and UDim2.fromOffset(19, 2) or UDim2.fromOffset(2, 2) }, Enum.EasingStyle.Back)
            if cb then cb(on) end
        end)
    elseif kind == "tap" then
        local b = mk("TextButton", {
            Size = UDim2.fromOffset(58, 19), Position = UDim2.new(1, -64, 0.5, -9.5),
            BackgroundColor3 = T.inner, Text = "› Tap!", TextColor3 = T.sub,
            Font = Enum.Font.Gotham, TextSize = 8, ZIndex = 26, Parent = r,
        })
        cor(b, 5)
        pressAnim(b, function() if cb then cb() end end)
    elseif kind == "mode" then
        local b = mk("TextButton", {
            Size = UDim2.fromOffset(98, 19), Position = UDim2.new(1, -104, 0.5, -9.5),
            BackgroundColor3 = T.inner, Text = "≡ Floating Button", TextColor3 = T.sub,
            Font = Enum.Font.Gotham, TextSize = 8, ZIndex = 26, Parent = r,
        })
        cor(b, 5)
    elseif kind == "fps" then
        local b = mk("TextButton", {
            Size = UDim2.fromOffset(40, 19), Position = UDim2.new(1, -46, 0.5, -9.5),
            BackgroundColor3 = T.inner, Text = "...", TextColor3 = T.sub,
            Font = Enum.Font.GothamBold, TextSize = 8, ZIndex = 26, Parent = r,
        })
        cor(b, 5)
        local caps, idx = {60, 120, 144, 240, 0}, 1
        b.MouseButton1Click:Connect(function()
            idx = (idx % #caps) + 1
            local v = caps[idx]
            b.Text = v == 0 and "Max" or tostring(v)
            if setfpscap then pcall(setfpscap, v) end
        end)
    end
    return r
end

-- ══════════════ ABA GENERAL ══════════════
local gP = sub("General")
rowOrder["General"] = 0
sRow(gP, "General", "Opening mode", "Choose how to open menu", "mode")
sRow(gP, "General", "FPS", "Set FPS cap", "fps")
sRow(gP, "General", "Fullscreen", "Expand interface", "toggle", function(on)
    local w, h = on and 760 or W, on and 380 or H
    tw(F.main, 0.18, { Size = UDim2.fromOffset(w, h), Position = UDim2.new(0.5, -w / 2, 0.5, -h / 2) }, Enum.EasingStyle.Back)
end)
sRow(gP, "General", "Console", "Open developer console", "tap", function()
    pcall(F.Services.StarterGui.SetCore, F.Services.StarterGui, "DevConsoleVisible", true)
end)
gP.CanvasSize = UDim2.new(0, 0, 0, 200, 0)

-- ══════════════ ABA APPEARANCE ══════════════
local aP = sub("Appearance")
rowOrder["Appearance"] = 0
sRow(aP, "Appearance", "Theme", "Change interface color scheme", "mode")
sRow(aP, "Appearance", "Animations", "Enable smooth transitions", "toggle", function(on) F.anim = on end)
aP.CanvasSize = UDim2.new(0, 0, 0, 110, 0)

-- ══════════════ ABA SCRIPTING ══════════════
local scP = sub("Scripting")
rowOrder["Scripting"] = 0
sRow(scP, "Scripting", "Syntax highlight", "Highlight code syntax for readability", "toggle", function(on)
    if F.editor then F.editor.TextColor3 = on and T.text or T.sub end
end)
scP.CanvasSize = UDim2.new(0, 0, 0, 70, 0)

-- ══════════════ ABA OTHER ══════════════
local oP = sub("Other")
rowOrder["Other"] = 0
sRow(oP, "Other", "Console", "Open developer console", "tap", function()
    pcall(F.Services.StarterGui.SetCore, F.Services.StarterGui, "DevConsoleVisible", true)
end)
sRow(oP, "Other", "Server Hop", "Reconnect to other server", "tap", function()
    F.toast("Tentando Server Hop...", "warn")
    pcall(function()
        local d = HS:JSONDecode(HS:GetAsync("https://games.roblox.com/v1/games/" .. game.PlaceId .. "/servers/Public?limit=10"))
        for _, s in ipairs((d and d.data) or {}) do
            if s.id ~= game.JobId then
                TS:TeleportToPlaceInstance(game.PlaceId, s.id, LP)
                break
            end
        end
    end)
end)
sRow(oP, "Other", "Rejoin", "Quickly reconnect to current server", "tap", function()
    TS:Teleport(game.PlaceId, LP)
end)
sRow(oP, "Other", "Exit", "Leave the server", "tap", function() F.setOpen(false) end)
oP.CanvasSize = UDim2.new(0, 0, 0, 200, 0)

-- ══════════════ BARRA INFERIOR DE ABAS ══════════════
local botBar = mk("Frame", {
    Size = UDim2.new(1, -20, 0, 28), Position = UDim2.new(0, 10, 1, -34),
    BackgroundColor3 = T.card, ZIndex = 24, Parent = pSet,
})
cor(botBar, 8)

local bBtns = {}
function F.setTab(id)
    for k, sp in pairs(F.subPages) do sp.Visible = (k == id) end
    for k, b in pairs(bBtns) do
        tw(b.b, 0.12, { BackgroundColor3 = k == id and T.hover or Color3.fromRGB(15, 17, 27) })
        tw(b.l, 0.12, { TextColor3 = k == id and T.text or T.sub })
    end
    setTitle.Text = id == "General" and "Fluxus settings" or id

    -- Animação em cascata para a aba selecionada
    local sp = F.subPages[id]
    if sp and sp.Visible then
        local anims = {}
        local idx = 0
        for _, child in ipairs(sp:GetChildren()) do
            if child:IsA("Frame") then
                idx = idx + 1
                table.insert(anims, { obj = child, origPos = child.Position, offsetY = 16, offsetX = 0, targetScale = 0.92 })
            end
        end
        F.playCascadeList(anims, 0.015)
    end
end

local bottomDefs = {
    { id = "General", l = "General", ic = "home" },
    { id = "Appearance", l = "Appearance", ic = "sparkle" },
    { id = "Scripting", l = "Scripting", ic = "cloud" },
    { id = "Other", l = "Other", ic = "settings" },
}
for i, d in ipairs(bottomDefs) do
    local b = mk("TextButton", {
        Size = UDim2.new(0.25, -4, 1, -6), Position = UDim2.new((i - 1) * 0.25, (i - 1) * 4 + 2, 0, 3),
        BackgroundColor3 = Color3.fromRGB(15, 17, 27), Text = "", ZIndex = 25, Parent = botBar,
    })
    cor(b, 6)
    ic(b, d.ic, UDim2.fromOffset(11, 11), UDim2.fromOffset(8, 5), T.sub).ZIndex = 26
    local l = lbl(b, d.l, UDim2.new(1, -24, 1, 0), UDim2.fromOffset(22, 0), T.sub, 8)
    l.ZIndex = 26
    bBtns[d.id] = { b = b, l = l }
    b.MouseButton1Click:Connect(function() F.setTab(d.id) end)
end

F.regAnim("settings", setBody, 3, 16, 6, 0.92)
F.regAnim("settings", botBar, 1, 12, 0, 0.94)
--!nonstrict
-- FLUXOS REMIX v32.19 — BLOCO 7/7 (Navegação / Abrir-Fechar / Init)
local F = getgenv().Fluxos
if not F or not F.main then error("Carregue os Blocos 1 a 6 primeiro.") end

local T = F.T
local tw = F.tw
local UIS = F.Services.UserInputService
local scheduleDelay = F.Services.scheduleDelay
local TweenService = F.Services.TweenService

function F.show(name)
    for k, p in pairs(F.pages) do
        p.Visible = (k == name)
    end
    local map = { home = "home", hub = "scripts", hot = "lightning", files = "scripts", saved = "scripts", settings = "settings" }
    local active = map[name]
    for sid, s in pairs(F.sideBtns) do
        local on = (sid == active)
        s.active = on
        tw(s.img, 0.14, { ImageColor3 = on and T.text or T.dim })
    end
    if name == "hot" and F.refreshHot then F.refreshHot(F.searchBox and F.searchBox.Text or "") end
    if name == "files" and F.refreshFiles then F.refreshFiles() end
    if name == "saved" and F.refreshSaved then F.refreshSaved() end
    if name == "hub" and F.refreshFavList then
        F.refreshFavList()
        if F.favAnimList then F.playCascadeList(F.favAnimList, 0.02) end
    end
    if name == "settings" and F.setTab then F.setTab("General") end
    F.playPageAnim(name)
end

function F.setOpen(state)
    if F.opened == state or F.busyOpen then return end
    F.busyOpen = true

    if state then
        F.opened = true
        if F.anim then
            tw(F.floatScale, 0.08, { Scale = 0.65 }, Enum.EasingStyle.Quad, Enum.EasingDirection.In)
            tw(F.floatBtn, 0.08, { BackgroundTransparency = 1 })
            tw(F.fLogo, 0.08, { ImageTransparency = 1 })
        else
            F.floatScale.Scale = 0.65
            F.floatBtn.BackgroundTransparency = 1
            F.fLogo.ImageTransparency = 1
        end
        scheduleDelay(0.085, function()
            F.floatBtn.Visible = false
            F.floatScale.Scale = 1
            F.floatBtn.BackgroundTransparency = 0.14
            F.fLogo.ImageTransparency = 0

            if F.updateScale then F.updateScale() end
            F.main.Size = UDim2.fromOffset(F.W, F.H)
            F.main.Position = UDim2.new(0.5, -F.W / 2, 0.5, -F.H / 2)
            F.main.GroupTransparency = 0
            F.main.Visible = true

            F.show("home")
            F.busyOpen = false
        end)
    else
        F.opened = false
        local t = F.anim and 0.12 or 0.01
        tw(F.main, t, { GroupTransparency = 1 }, Enum.EasingStyle.Quad, Enum.EasingDirection.Out)
        scheduleDelay(t + 0.015, function()
            F.main.Visible = false
            F.main.GroupTransparency = 0

            F.floatBtn.Visible = true
            if F.anim then
                F.floatScale.Scale = 0.05
                F.floatBtn.BackgroundTransparency = 1
                F.fLogo.ImageTransparency = 1
                TweenService:Create(F.floatScale, TweenInfo.new(0.28, Enum.EasingStyle.Back, Enum.EasingDirection.Out), { Scale = 1 }):Play()
                TweenService:Create(F.floatBtn, TweenInfo.new(0.14, Enum.EasingStyle.Quad, Enum.EasingDirection.Out), { BackgroundTransparency = 0.14 }):Play()
                TweenService:Create(F.fLogo, TweenInfo.new(0.14, Enum.EasingStyle.Quad, Enum.EasingDirection.Out), { ImageTransparency = 0 }):Play()
            else
                F.floatScale.Scale = 1
                F.floatBtn.BackgroundTransparency = 0.14
                F.fLogo.ImageTransparency = 0
            end
            F.busyOpen = false
        end)
    end
end

UIS.InputBegan:Connect(function(inp, gp)
    if gp then return end
    if inp.KeyCode == Enum.KeyCode.RightShift then
        F.setOpen(not F.opened)
    elseif F.opened and (inp.KeyCode == Enum.KeyCode.Escape or inp.KeyCode == Enum.KeyCode.Backspace) then
        F.setOpen(false)
    end
end)

if F.refreshFiles then F.refreshFiles() end
if F.refreshSaved then F.refreshSaved() end
print("[Fluxus v32.19] 7 blocos carregados com sucesso. Editor padrão: print(\"holla word\")")
