--!nonstrict
-- ═══════════════════════════════════════════════════════════════════════════
--  FLUXUS EXECUTOR REMIX v32.27 — VERIFICADO + DIVIDIDO EM BLOCOS SEGUROS
-- ═══════════════════════════════════════════════════════════════════════════

local F = getgenv().Fluxos or {}
getgenv().Fluxos = F

local Players      = game:GetService("Players")
local TweenService = game:GetService("TweenService")
local UIS          = game:GetService("UserInputService")
local TS           = game:GetService("TeleportService")
local HS           = game:GetService("HttpService")
local SG           = game:GetService("StarterGui")
local GuiService   = game:GetService("GuiService")
local RunService   = game:GetService("RunService")
local LP = Players.LocalPlayer
local PG = LP:WaitForChild("PlayerGui")

local scheduleDelay = (task and task.delay) or delay
local UI_PARENT = (gethui and gethui()) or PG
local SB = 44
local BASE_W, BASE_H = 640, 300

for _, n in ipairs({"FluxosRemakeUI", "FluxosUI"}) do
    local o = UI_PARENT:FindFirstChild(n) or PG:FindFirstChild(n)
    if o then o:Destroy() end
end

local ICONS = {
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
    globe     = "rbxassetid://6023426926",
    plus      = "rbxassetid://112356675455482",
    close     = "rbxassetid://88882172850431",
    warn      = "rbxassetid://126359229947132",
    check     = "rbxassetid://73252364534945",
    star      = "rbxassetid://124056753402546",
    heart     = "rbxassetid://134456704920958",
    krll      = "rbxassetid://100362469073068",
    devr      = "rbxassetid://123397164736029",
    krhg      = "rbxassetid://127018111954255",
}

local T = {
    bezel    = Color3.fromRGB(7, 8, 12),
    matte    = Color3.fromRGB(9, 10, 15),
    side     = Color3.fromRGB(11, 13, 20),
    content  = Color3.fromRGB(10, 11, 18),
    card     = Color3.fromRGB(15, 17, 27),
    inner    = Color3.fromRGB(20, 22, 35),
    hover    = Color3.fromRGB(27, 30, 46),
    input    = Color3.fromRGB(7, 8, 13),
    text     = Color3.fromRGB(242, 244, 252),
    sub      = Color3.fromRGB(138, 143, 170),
    dim      = Color3.fromRGB(80, 85, 110),
    accent   = Color3.fromRGB(142, 96, 255),
    pink     = Color3.fromRGB(235, 85, 175),
    redFav   = Color3.fromRGB(255, 55, 75),
    green    = Color3.fromRGB(82, 218, 148),
    off      = Color3.fromRGB(20, 22, 34),
    stroke   = Color3.fromRGB(27, 30, 47),
}

local function mk(cls, props)
    local i = Instance.new(cls)
    for k, v in pairs(props or {}) do i[k] = v end
    return i
end
local function cor(p, r)
    return mk("UICorner", { CornerRadius = UDim.new(0, r or 10), Parent = p })
end
local function str(p, c, th, tr)
    return mk("UIStroke", {
        Color = c or T.stroke, Thickness = th or 1, Transparency = tr or 0.45,
        ApplyStrokeMode = Enum.ApplyStrokeMode.Border, Parent = p,
    })
end
local function ensureScale(obj)
    local s = obj:FindFirstChildOfClass("UIScale")
    if not s then s = mk("UIScale", { Scale = 1, Parent = obj }) end
    return s
end
local function tw(o, t, goal, style, dir)
    if not F.anim then
        for k, v in pairs(goal) do o[k] = v end
        return nil
    end
    return TweenService:Create(o, TweenInfo.new(t, style or Enum.EasingStyle.Quint, dir or Enum.EasingDirection.Out), goal)
end
local function twPlay(o, t, goal, style, dir)
    local tr = tw(o, t, goal, style, dir)
    if tr then tr:Play() end
end
local function pressAnim(btn, cb)
    local sc = ensureScale(btn)
    btn.MouseButton1Down:Connect(function() twPlay(sc, 0.08, { Scale = 0.94 }, Enum.EasingStyle.Quad) end)
    btn.MouseButton1Up:Connect(function() twPlay(sc, 0.20, { Scale = 1 }, Enum.EasingStyle.Quint) end)
    btn.MouseLeave:Connect(function() if sc.Scale ~= 1 then twPlay(sc, 0.15, { Scale = 1 }) end end)
    if cb then btn.MouseButton1Click:Connect(cb) end
end
local function ic(parent, id, sz, pos, col)
    return mk("ImageLabel", {
        Size = sz or UDim2.fromOffset(16, 16), Position = pos or UDim2.fromOffset(0, 0),
        BackgroundTransparency = 1, BorderSizePixel = 0, Image = ICONS[id] or "",
        ImageColor3 = col or T.text, ScaleType = Enum.ScaleType.Fit, Active = false, Parent = parent,
    })
end
local function lbl(parent, txt, sz, pos, col, fs, bold, align)
    return mk("TextLabel", {
        Size = sz, Position = pos, BackgroundTransparency = 1, Text = txt,
        TextColor3 = col or T.text, Font = bold and Enum.Font.GothamBold or Enum.Font.Gotham,
        TextSize = fs or 9, TextXAlignment = align or Enum.TextXAlignment.Left,
        TextTruncate = Enum.TextTruncate.AtEnd, Active = false, Parent = parent,
    })
end
F.animGradients = {}
local function addAnimGrad(grad, speed, phase)
    if grad then
        table.insert(F.animGradients, {
            grad = grad, baseRot = grad.Rotation,
            speed = speed or 0.6,
            phase = phase or (math.random() * math.pi * 2),
        })
    end
end

local function makeNeon(parent, radius, mode)
    local g = mk("Frame", {
        Size = UDim2.fromScale(1, 1), Position = UDim2.fromOffset(0, 0),
        BackgroundColor3 = Color3.new(1, 1, 1), BorderSizePixel = 0,
        ClipsDescendants = true, Active = false,
        ZIndex = (parent.ZIndex or 24) + 1, Parent = parent,
    })
    cor(g, radius or 10)
    local grad
    if mode == "topLeft" then
        grad = mk("UIGradient", {
            Color = ColorSequence.new({
                ColorSequenceKeypoint.new(0, Color3.fromRGB(96, 55, 235)),
                ColorSequenceKeypoint.new(0.30, Color3.fromRGB(72, 44, 175)),
                ColorSequenceKeypoint.new(0.65, Color3.fromRGB(22, 24, 42)),
                ColorSequenceKeypoint.new(1, Color3.fromRGB(15, 17, 27)),
            }),
            Transparency = NumberSequence.new({
                NumberSequenceKeypoint.new(0, 0.25), NumberSequenceKeypoint.new(0.35, 0.72),
                NumberSequenceKeypoint.new(0.75, 0.95), NumberSequenceKeypoint.new(1, 1),
            }),
            Rotation = 45, Parent = g,
        })
    elseif mode == "cardBottom" then
        grad = mk("UIGradient", {
            Color = ColorSequence.new({
                ColorSequenceKeypoint.new(0, Color3.fromRGB(235, 85, 190)),
                ColorSequenceKeypoint.new(0.45, Color3.fromRGB(135, 85, 245)),
                ColorSequenceKeypoint.new(1, Color3.fromRGB(15, 17, 27)),
            }),
            Transparency = NumberSequence.new({
                NumberSequenceKeypoint.new(0, 0.42), NumberSequenceKeypoint.new(0.32, 0.80),
                NumberSequenceKeypoint.new(0.65, 0.96), NumberSequenceKeypoint.new(1, 1),
            }),
            Rotation = -90, Parent = g,
        })
    elseif mode == "softCorner" then
        grad = mk("UIGradient", {
            Color = ColorSequence.new({
                ColorSequenceKeypoint.new(0, Color3.fromRGB(235, 82, 190)),
                ColorSequenceKeypoint.new(0.30, Color3.fromRGB(145, 86, 255)),
                ColorSequenceKeypoint.new(0.62, Color3.fromRGB(54, 78, 185)),
                ColorSequenceKeypoint.new(1, Color3.fromRGB(15, 17, 27)),
            }),
            Transparency = NumberSequence.new({
                NumberSequenceKeypoint.new(0, 0.38), NumberSequenceKeypoint.new(0.38, 0.78),
                NumberSequenceKeypoint.new(0.75, 0.96), NumberSequenceKeypoint.new(1, 1),
            }),
            Rotation = -45, Parent = g,
        })
    elseif mode == "bottomLeft" then
        grad = mk("UIGradient", {
            Color = ColorSequence.new({
                ColorSequenceKeypoint.new(0, Color3.fromRGB(215, 65, 180)),
                ColorSequenceKeypoint.new(0.35, Color3.fromRGB(115, 65, 225)),
                ColorSequenceKeypoint.new(0.70, Color3.fromRGB(25, 22, 50)),
                ColorSequenceKeypoint.new(1, Color3.fromRGB(15, 17, 27)),
            }),
            Transparency = NumberSequence.new({
                NumberSequenceKeypoint.new(0, 0.38), NumberSequenceKeypoint.new(0.38, 0.76),
                NumberSequenceKeypoint.new(0.72, 0.94), NumberSequenceKeypoint.new(1, 1),
            }),
            Rotation = -135, Parent = g,
        })
    else
        grad = mk("UIGradient", {
            Color = ColorSequence.new({
                ColorSequenceKeypoint.new(0, Color3.fromRGB(240, 82, 190)),
                ColorSequenceKeypoint.new(0.35, Color3.fromRGB(145, 86, 255)),
                ColorSequenceKeypoint.new(0.70, Color3.fromRGB(54, 78, 185)),
                ColorSequenceKeypoint.new(1, Color3.fromRGB(15, 17, 27)),
            }),
            Transparency = NumberSequence.new({
                NumberSequenceKeypoint.new(0, 0.32), NumberSequenceKeypoint.new(0.38, 0.74),
                NumberSequenceKeypoint.new(0.75, 0.95), NumberSequenceKeypoint.new(1, 1),
            }),
            Rotation = -45, Parent = g,
        })
    end
    addAnimGrad(grad, 0.6)
    return g
end

local function loadJsonFile(name, fallback)
    local ok, data = pcall(function()
        if isfile and readfile and isfile(name) then return HS:JSONDecode(readfile(name)) end
    end)
    if ok and type(data) == "table" then return data end
    return fallback
end
local function saveJsonFile(name, data)
    pcall(function() if writefile then writefile(name, HS:JSONEncode(data)) end end)
end

F.anim = true
F.opened = false
F.busyOpen = false
F.sel = 1
F.animGroups = {}
F.pageTokens = {}
F._suppressEditor = false
F._skipScrollSync = false
F.scrollMemory = {}
F.visitedPages = {}
F.currentSettingsTab = nil

local savedData = getgenv().FluxosSavedData
if type(savedData) ~= "table" then savedData = loadJsonFile("fluxos_data.json", nil) end
if type(savedData) ~= "table" then savedData = {} end

F.settings = savedData.settings or {
    fullscreen = false, animations = true, syntaxHighlight = true,
    fpsCap = 120, openMode = "Floating Button", theme = "Dark Matte",
    lastSettingsTab = "General",
}
F.settings.lastSettingsTab = F.settings.lastSettingsTab or "General"
F.anim = F.settings.animations ~= false
F.lastSettingsTab = F.settings.lastSettingsTab

F.files = savedData.files or loadJsonFile("fluxos_files.json", nil)
if type(F.files) ~= "table" then F.files = {} end
for i = #F.files, 1, -1 do
    local f = F.files[i]
    if type(f) ~= "table" or type(f.name) ~= "string" then
        table.remove(F.files, i)
    else
        f.code = type(f.code) == "string" and f.code or ""
        f.saved = f.saved and true or false
    end
end
F.sel = math.clamp(tonumber(savedData.selected) or 1, 1, math.max(1, #F.files))

local function uniqueFileName()
    local used = {}
    for _, f in ipairs(F.files) do used[f.name] = true end
    local n = 1
    while used["Script_" .. n .. ".lua"] do n = n + 1 end
    return "Script_" .. n .. ".lua"
end

F.favorites = savedData.favorites or loadJsonFile("fluxos_favs.json", {})
if type(F.favorites) ~= "table" then F.favorites = {} end
F.lastPage = savedData.lastPage or "home"

local function persistAll()
    savedData = {
        files = F.files, selected = F.sel, favorites = F.favorites,
        settings = F.settings, lastPage = F.lastPage,
    }
    getgenv().FluxosSavedData = savedData
    saveJsonFile("fluxos_data.json", savedData)
    saveJsonFile("fluxos_files.json", F.files)
    saveJsonFile("fluxos_favs.json", F.favorites)
end
persistAll()
local screen = mk("ScreenGui", {
    Name = "FluxosRemakeUI",
    ResetOnSpawn = false,
    IgnoreGuiInset = true,
    ZIndexBehavior = Enum.ZIndexBehavior.Sibling,
    DisplayOrder = 999,
    Parent = UI_PARENT,
})
lbl(screen, "v32.27", UDim2.fromOffset(44, 11), UDim2.fromOffset(8, 4), Color3.fromRGB(185, 190, 210), 8).TextTransparency = 0.35

local function getViewportAndInset()
    local cam = workspace.CurrentCamera
    local vp = cam and cam.ViewportSize or Vector2.new(800, 400)
    local topInset = 0
    local ok, a = pcall(function() return GuiService:GetGuiInset() end)
    if ok and typeof(a) == "Vector2" then topInset = a.Y end
    local ok2, rect = pcall(function() return GuiService.TopbarInset end)
    if ok2 and typeof(rect) == "Rect" and rect.Max.Y > 0 then topInset = rect.Max.Y end
    if topInset <= 0 then topInset = 36 end
    return vp, topInset
end

function F.toast(text, kind)
    print("[Fluxos " .. tostring(kind or "info") .. "] " .. tostring(text))
end

local function copyClipboard(txt)
    txt = tostring(txt or "")
    local candidates = {
        setclipboard, toclipboard, writeclipboard,
        syn and syn.setclipboard, syn and syn.writeclipboard,
        fluxus and fluxus.setclipboard, fluxus and fluxus.writeclipboard,
        set_clipboard, setrbxclipboard,
    }
    for _, fn in ipairs(candidates) do
        if type(fn) == "function" then
            local ok = pcall(fn, txt)
            if ok then return true end
        end
    end
    if Clipboard and Clipboard.set then
        return pcall(function() Clipboard.set(txt) end)
    end
    return false
end

local function rawHttpGet(url)
    local ok, res = pcall(function()
        if type(request) == "function" then
            local r = request({ Url = url, Method = "GET" }); return r and r.Body
        elseif type(http_request) == "function" then
            local r = http_request({ Url = url, Method = "GET" }); return r and r.Body
        elseif syn and type(syn.request) == "function" then
            local r = syn.request({ Url = url, Method = "GET" }); return r and r.Body
        elseif fluxus and type(fluxus.request) == "function" then
            local r = fluxus.request({ Url = url, Method = "GET" }); return r and r.Body
        else
            return HS:GetAsync(url, true)
        end
    end)
    if ok and type(res) == "string" and #res > 0 then return res end
    local ok2, res2 = pcall(function() return HS:GetAsync(url) end)
    if ok2 and type(res2) == "string" and #res2 > 0 then return res2 end
    return nil
end
F.httpGet = rawHttpGet

F.exec = function(code, name)
    if not code or code == "" then F.toast("Código vazio", "warn") return end
    local fn = loadstring or load
    if not fn then F.toast("loadstring indisponível", "error") return end
    local ok, compiled = pcall(fn, code)
    if not ok or not compiled then F.toast("Erro de sintaxe: " .. tostring(compiled), "error") return end
    local ok2, err = pcall(compiled)
    if ok2 then F.toast("Executado: " .. tostring(name or "Script"), "success")
    else F.toast("Erro ao executar: " .. tostring(err), "error") end
end

F.fetchScriptBlox = function(q)
    local url = (q and q ~= "")
        and ("https://scriptblox.com/api/script/search?q=" .. HS:UrlEncode(q) .. "&page=1&max=12")
        or "https://scriptblox.com/api/script/fetch?page=1&max=12"
    local raw = rawHttpGet(url)
    if not raw then return {}, false end
    local ok, d = pcall(HS.JSONDecode, HS, raw)
    if not ok or type(d) ~= "table" then return {}, false end
    local list = (d.result and d.result.scripts) or (d.data and d.data.scripts) or d.scripts or {}
    if type(list) ~= "table" then return {}, false end
    return list, true
end

F.fetchRaw = function(id)
    return rawHttpGet("https://scriptblox.com/api/script/raw/" .. tostring(id)) or ""
end

local function getScriptBanner(s)
    if not s then return nil end
    local url = s.directimage or s.imageUrl or s.image or s.banner or s.thumbnail
    if (not url or url == "") and s.game then
        url = s.game.image or s.game.imageUrl or s.game.icon or s.game.thumbnail
    end
    if not url or url == "" then return nil end
    url = tostring(url)
    if url:match("^%d+$") then return "rbxassetid://" .. url end
    return url
end

local function getScriptPlaceId(s)
    if not s then return nil end
    local g = s.game
    if type(g) == "table" then return g.placeId or g.gameId or g.id or g.universeId end
    return s.placeId or s.place_id or s.gameId or s.game_id
end

local imageCache, imageFailed = {}, {}
local function loadImageAsset(url)
    if not url or url == "" then return nil end
    url = tostring(url)
    if imageCache[url] then return imageCache[url] end
    if imageFailed[url] then return nil end
    local asset = nil
    if url:match("^rbxassetid://") then asset = url
    elseif url:match("^rbxthumb://") then asset = url
    elseif url:match("^%d+$") then asset = "rbxassetid://" .. url
    elseif url:match("^https?://") then
        local body = rawHttpGet(url)
        if body and #body > 0 then
            local fname = "fx_img_" .. tostring(os.time()) .. "_" .. tostring(math.random(10000, 99999)) .. ".png"
            local okw = pcall(writefile, fname, body)
            if okw then
                if getcustomasset then
                    local ok, res = pcall(getcustomasset, fname)
                    if ok and res then asset = res end
                elseif getsynasset then
                    local ok, res = pcall(getsynasset, fname)
                    if ok and res then asset = res end
                end
            end
        end
    end
    if asset then imageCache[url] = asset else imageFailed[url] = true end
    return asset
end

local placeIconCache = {}
local function fetchGameIconAsset(placeId)
    if not placeId then return nil end
    if placeIconCache[placeId] then return placeIconCache[placeId] end
    local direct = "rbxthumb://type=GameIcon&id=" .. tostring(placeId) .. "&w=256&h=144"
    local apiUrl = "https://thumbnails.roblox.com/v1/places/gameicons?placeIds=" .. tostring(placeId) .. "&returnPolicy=PlaceHolder&size=256x256&format=Png&isCircular=false"
    local result = direct
    local raw = rawHttpGet(apiUrl)
    if raw then
        local ok, d = pcall(HS.JSONDecode, HS, raw)
        if ok and type(d) == "table" and d.data and d.data[1] and d.data[1].imageUrl then
            local asset = loadImageAsset(d.data[1].imageUrl)
            if asset then result = asset end
        end
    end
    placeIconCache[placeId] = result
    return result
end
function F.regAnim(pageName, obj, order, offsetY, offsetX, targetScale)
    F.animGroups[pageName] = F.animGroups[pageName] or {}
    table.insert(F.animGroups[pageName], {
        obj = obj, origPos = obj.Position, order = order or 0,
        offsetY = offsetY or 18, offsetX = offsetX or 0, targetScale = targetScale or 0.94,
    })
end

function F.snapList(list)
    if not list then return end
    for _, item in ipairs(list) do
        local obj = item.obj
        if obj and obj.Parent then
            local sc = ensureScale(obj); sc.Scale = 1; obj.Position = item.origPos
        end
    end
end

function F.snapPage(pageName)
    F.snapList(F.animGroups[pageName])
end

function F.playCascadeList(list, baseDelay, fullscreenDir, token, pageName)
    if not list or #list == 0 then return end
    baseDelay = baseDelay or 0
    if pageName and F.animGroups[pageName] then F.snapList(F.animGroups[pageName]) end
    for i, item in ipairs(list) do
        local obj = item.obj
        if obj and obj.Parent then
            local sc = ensureScale(obj)
            local op = item.origPos
            local oy = math.abs(item.offsetY or 18)
            local ox = item.offsetX or 0
            if fullscreenDir then oy = -oy end
            local ts = item.targetScale or 0.94
            local delayTime = baseDelay + (i - 1) * 0.035
            if F.anim then
                sc.Scale = ts
                obj.Position = UDim2.new(op.X.Scale, op.X.Offset + ox, op.Y.Scale, op.Y.Offset + oy)
                scheduleDelay(delayTime, function()
                    if not obj or not obj.Parent then return end
                    if token and pageName and token ~= (F.pageTokens[pageName] or 0) then return end
                    twPlay(obj, 0.38, { Position = op }, Enum.EasingStyle.Quint, Enum.EasingDirection.Out)
                    twPlay(sc, 0.34, { Scale = 1 }, Enum.EasingStyle.Quint, Enum.EasingDirection.Out)
                end)
            else
                sc.Scale = 1; obj.Position = op
            end
        end
    end
end

function F.resetSidebarPos()
    if not F.sidebar then return end
    if F.sidebarTween then pcall(function() F.sidebarTween:Cancel() end) F.sidebarTween = nil end
    if F.sidebarScaleTween then pcall(function() F.sidebarScaleTween:Cancel() end) F.sidebarScaleTween = nil end
    ensureScale(F.sidebar).Scale = 1
    F.sidebar.Position = F.sidebarOrigPos
end

function F.prepareSidebarOpen()
    if not F.sidebar then return end
    F.resetSidebarPos()
    if not F.anim then return end
    local sc = ensureScale(F.sidebar)
    local orig = F.sidebarOrigPos
    F.sidebar.Position = UDim2.new(orig.X.Scale, -(SB + 14), orig.Y.Scale, orig.Y.Offset)
    sc.Scale = 0.95
end

function F.playSidebarOpen()
    if not F.sidebar or not F.anim then return end
    local sc = ensureScale(F.sidebar)
    local orig = F.sidebarOrigPos
    F.sidebarTween = TweenService:Create(F.sidebar, TweenInfo.new(0.40, Enum.EasingStyle.Quint, Enum.EasingDirection.Out), { Position = orig })
    F.sidebarScaleTween = TweenService:Create(sc, TweenInfo.new(0.36, Enum.EasingStyle.Quint, Enum.EasingDirection.Out), { Scale = 1 })
    F.sidebarTween:Play(); F.sidebarScaleTween:Play()
end

function F.playSidebarClose()
    if not F.sidebar or not F.anim then return end
    if F.sidebarTween then pcall(function() F.sidebarTween:Cancel() end) end
    if F.sidebarScaleTween then pcall(function() F.sidebarScaleTween:Cancel() end) end
    local sc = ensureScale(F.sidebar)
    local orig = F.sidebarOrigPos
    F.sidebarTween = TweenService:Create(F.sidebar, TweenInfo.new(0.15, Enum.EasingStyle.Quint, Enum.EasingDirection.In), {
        Position = UDim2.new(orig.X.Scale, -(SB + 16), orig.Y.Scale, orig.Y.Offset)
    })
    F.sidebarScaleTween = TweenService:Create(sc, TweenInfo.new(0.15, Enum.EasingStyle.Quint, Enum.EasingDirection.In), { Scale = 0.95 })
    F.sidebarTween:Play(); F.sidebarScaleTween:Play()
end

function F.nextToken(pageName)
    F.pageTokens[pageName] = (F.pageTokens[pageName] or 0) + 1
    return F.pageTokens[pageName]
end

-- BOTÃO FLUTUANTE
local FB = 54
local floatBtn = mk("TextButton", {
    Name = "FloatingButton",
    Size = UDim2.fromOffset(FB, FB),
    AnchorPoint = Vector2.new(0.5, 0.5),
    Position = UDim2.fromOffset(100, 100),
    BackgroundColor3 = Color3.fromRGB(22, 24, 44),
    BackgroundTransparency = 0.22,
    Text = "", AutoButtonColor = false, BorderSizePixel = 0, Active = true,
    ClipsDescendants = false, ZIndex = 40, Parent = screen,
})
cor(floatBtn, 14)
local fLogo = ic(floatBtn, "logo", UDim2.fromOffset(28, 28), UDim2.new(0.5, -14, 0.5, -14), T.text)
fLogo.ZIndex = 41
local floatScale = ensureScale(floatBtn)

do
    local vp0, inset0 = getViewportAndInset()
    local availW0 = vp0.X
    local availH0 = math.max(180, vp0.Y - inset0)
    floatBtn.Position = UDim2.fromOffset(
        math.clamp(availW0 - 110, FB / 2 + 8, availW0 - FB / 2 - 8),
        math.clamp(inset0 + 70, FB / 2 + 8, availH0 - FB / 2 - 8)
    )
end

do
    local drag, moved = false, false
    local startP = Vector2.new(0, 0)
    local startPos = UDim2.new()
    floatBtn.InputBegan:Connect(function(inp)
        if inp.UserInputType == Enum.UserInputType.MouseButton1 or inp.UserInputType == Enum.UserInputType.Touch then
            if F.busyOpen then return end
            drag, moved = true, false
            startP = Vector2.new(inp.Position.X, inp.Position.Y)
            startPos = floatBtn.Position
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
            if d.Magnitude > 4 then moved = true end
            if moved then
                local vp, insetY = getViewportAndInset()
                local availW = vp.X
                local availH = math.max(180, vp.Y - insetY)
                floatBtn.Position = UDim2.fromOffset(
                    math.clamp(startPos.X.Offset + d.X, FB / 2 + 6, availW - FB / 2 - 6),
                    math.clamp(startPos.Y.Offset + d.Y, insetY + FB / 2 + 6, vp.Y - FB / 2 - 6)
                )
            end
        end
    end)
end
-- JANELA PRINCIPAL
F.W, F.H = BASE_W, BASE_H
local main = mk("Frame", {
    Name = "MainWindow",
    Size = UDim2.fromOffset(BASE_W, BASE_H),
    AnchorPoint = Vector2.new(0.5, 0.5),
    Position = UDim2.new(0.5, 0, 0.5, 0),
    BackgroundColor3 = T.bezel,
    BackgroundTransparency = 0.03,
    BorderSizePixel = 0, ClipsDescendants = true,
    Visible = false, ZIndex = 20, Parent = screen,
})
cor(main, 24)
str(main, Color3.fromRGB(26, 29, 46), 1, 0.55)
local mainScale = ensureScale(main)

local dragBar = mk("Frame", {
    Size = UDim2.new(1, 0, 0, 16), BackgroundTransparency = 1,
    Active = true, ZIndex = 30, Parent = main,
})
do
    local drag, startP, startPos = false, Vector2.new(0, 0), nil
    dragBar.InputBegan:Connect(function(inp)
        if F.settings.fullscreen then return end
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

local bgMatte = mk("Frame", {
    Name = "BgMatte",
    Size = UDim2.new(1, -12, 1, -12),
    Position = UDim2.fromOffset(6, 6),
    BackgroundColor3 = T.matte, BackgroundTransparency = 0.04,
    BorderSizePixel = 0, ZIndex = 21, Parent = main,
})
cor(bgMatte, 19)

F.updateScale = function()
    local vp, topInset = getViewportAndInset()
    local availW = math.max(320, vp.X)
    local availH = math.max(180, vp.Y - topInset)
    local centerX = availW * 0.5
    local centerY = topInset + availH * 0.5

    main.Size = UDim2.fromOffset(BASE_W, BASE_H)
    main.AnchorPoint = Vector2.new(0.5, 0.5)
    main.Position = UDim2.fromOffset(centerX, centerY)

    if F.settings.fullscreen then
        local sx = (availW * 0.985) / BASE_W
        local sy = (availH * 0.985) / BASE_H
        mainScale.Scale = math.clamp(math.min(sx, sy), 0.70, 4.2)
    else
        local sx = (availW * 0.92) / BASE_W
        local sy = (availH * 0.86) / BASE_H
        mainScale.Scale = math.clamp(math.min(sx, sy), 0.55, 1.08)
    end
end
F.updateScale()

if workspace.CurrentCamera then
    workspace.CurrentCamera:GetPropertyChangedSignal("ViewportSize"):Connect(function()
        F.updateScale()
        if F.opened then
            local cur = F.currentPage or "home"
            F.snapPage(cur)
            local tok = F.nextToken(cur)
            if cur == "hot" then F.refreshHot(searchBox.Text, tok) end
            if cur == "files" then F.refreshFiles(tok) end
            if cur == "saved" then F.refreshSaved(tok) end
        end
    end)
end

-- Sidebar
local sidebar = mk("Frame", {
    Size = UDim2.new(0, SB, 1, -18), Position = UDim2.fromOffset(11, 9),
    BackgroundColor3 = T.side, BackgroundTransparency = 0.05,
    BorderSizePixel = 0, ZIndex = 23, Parent = main,
})
cor(sidebar, 14)
str(sidebar, Color3.fromRGB(22, 25, 40), 1, 0.65)
F.sidebar = sidebar
F.sidebarOrigPos = UDim2.fromOffset(11, 9)

local logoBtn = mk("TextButton", {
    Size = UDim2.fromOffset(28, 28), Position = UDim2.new(0.5, -14, 0, 11),
    BackgroundTransparency = 1, Text = "", ZIndex = 25, Parent = sidebar,
})
ic(logoBtn, "logo", UDim2.fromOffset(18, 18), UDim2.new(0.5, -9, 0.5, -9), T.text).ZIndex = 26
pressAnim(logoBtn, function() F.setOpen(false) end)

F.sideBtns = {}
local sideDefs = {
    { id = "home", ic = "home", y = 60, nav = "home", isz = 18 },
    { id = "scripts", ic = "scripts", y = 102, nav = "hub", isz = 20 },
    { id = "lightning", ic = "lightning", y = 144, nav = "hot", isz = 22 },
    { id = "settings", ic = "settings", y = 186, nav = "settings", isz = 18 },
}
for _, d in ipairs(sideDefs) do
    local b = mk("TextButton", {
        Size = UDim2.fromOffset(32, 32), Position = UDim2.new(0.5, -16, 0, d.y),
        BackgroundTransparency = 1, Text = "", ZIndex = 25, Parent = sidebar,
    })
    local sz = d.isz or 16
    local img = ic(b, d.ic, UDim2.fromOffset(sz, sz), UDim2.new(0.5, -sz / 2, 0.5, -sz / 2), T.dim)
    img.ZIndex = 26
    F.sideBtns[d.id] = { img = img, active = false }
    b.MouseEnter:Connect(function()
        if not F.sideBtns[d.id].active then twPlay(img, 0.14, { ImageColor3 = T.sub }) end
    end)
    b.MouseLeave:Connect(function()
        if not F.sideBtns[d.id].active then twPlay(img, 0.14, { ImageColor3 = T.dim }) end
    end)
    pressAnim(b, function() if F.show then F.show(d.nav) end end)
end

-- Content
local content = mk("Frame", {
    Size = UDim2.new(1, -(SB + 22), 1, -18), Position = UDim2.fromOffset(SB + 17, 9),
    BackgroundColor3 = T.content, BackgroundTransparency = 0.04,
    BorderSizePixel = 0, ClipsDescendants = true, ZIndex = 22, Parent = main,
})
cor(content, 14)
str(content, Color3.fromRGB(22, 25, 42), 1, 0.65)

F.pages = {}
local function page(name)
    local p = mk("Frame", {
        Size = UDim2.fromScale(1, 1), BackgroundTransparency = 1,
        Visible = false, ZIndex = 24, Parent = content,
    })
    F.pages[name] = p
    return p
end
-- 1. HOME
local pHome = page("home")
local hLeft = mk("Frame", {
    Size = UDim2.new(0.5, -8, 1, -16), Position = UDim2.fromOffset(9, 8),
    BackgroundTransparency = 1, ZIndex = 25, Parent = pHome,
})

local joinCard = mk("Frame", {
    Size = UDim2.new(1, 0, 0, 48), BackgroundColor3 = T.card, BackgroundTransparency = 0.05,
    BorderSizePixel = 0, ClipsDescendants = true, ZIndex = 25, Parent = hLeft,
})
cor(joinCard, 11)
makeNeon(joinCard, 11, "softCorner")
lbl(joinCard, "Join us!", UDim2.new(1, -52, 0, 12), UDim2.fromOffset(13, 7), Color3.fromRGB(205, 200, 235), 8).ZIndex = 28

local discordTxt = mk("TextButton", {
    Size = UDim2.new(1, -52, 0, 17), Position = UDim2.fromOffset(13, 22),
    BackgroundTransparency = 1, Text = ".gg/fluxus", TextColor3 = T.text,
    Font = Enum.Font.GothamBold, TextSize = 12,
    TextXAlignment = Enum.TextXAlignment.Left, ZIndex = 28, Active = true, Parent = joinCard,
})
pressAnim(discordTxt, function()
    local ok = copyClipboard(".gg/fluxus")
    print("[Fluxus] Discord " .. (ok and "copiado" or "não copiado") .. ": .gg/fluxus")
    if ok then
        discordTxt.TextColor3 = Color3.fromRGB(82, 218, 148)
        scheduleDelay(0.6, function()
            if discordTxt and discordTxt.Parent then discordTxt.TextColor3 = T.text end
        end)
    end
end)

local disc = mk("TextButton", {
    Size = UDim2.fromOffset(30, 30), Position = UDim2.new(1, -42, 0.5, -15),
    BackgroundTransparency = 1, Text = "", ZIndex = 28, Active = true, Parent = joinCard,
})
ic(disc, "discord", UDim2.fromOffset(28, 28), UDim2.new(0.5, -14, 0.5, -14), Color3.fromRGB(118, 132, 255)).ZIndex = 29
pressAnim(disc, function()
    local ok = copyClipboard(".gg/fluxus")
    print("[Fluxus] Discord " .. (ok and "copiado" or "não copiado") .. ": .gg/fluxus")
end)

local teamCard = mk("Frame", {
    Size = UDim2.new(1, 0, 1, -54), Position = UDim2.fromOffset(0, 54),
    BackgroundColor3 = T.card, BackgroundTransparency = 0.05, ClipsDescendants = true, ZIndex = 25, Parent = hLeft,
})
cor(teamCard, 11)
lbl(teamCard, "Fluxus team", UDim2.new(1, -20, 0, 14), UDim2.fromOffset(12, 8), T.sub, 8).ZIndex = 26

local members = {
    { role = "Founded by", name = "KRLL X", iconId = "krll", c1 = Color3.fromRGB(62, 32, 120), c2 = Color3.fromRGB(38, 45, 135) },
    { role = "UI Designed & Built by", name = "DEVR 777", iconId = "devr", c1 = Color3.fromRGB(115, 25, 45), c2 = Color3.fromRGB(70, 20, 30) },
    { role = "Android API Developed By", name = "KRHG X", iconId = "krhg", c1 = Color3.fromRGB(45, 48, 118), c2 = Color3.fromRGB(35, 65, 125) },
}
for i, m in ipairs(members) do
    local r = mk("Frame", {
        Size = UDim2.new(1, -18, 0, 40), Position = UDim2.fromOffset(9, 26 + (i - 1) * 46),
        BackgroundColor3 = Color3.new(1, 1, 1), BorderSizePixel = 0, ZIndex = 26, Parent = teamCard,
    })
    cor(r, 8)
    local rg = mk("UIGradient", { Color = ColorSequence.new(m.c1, m.c2), Rotation = 15, Parent = r })
    addAnimGrad(rg, 0.45)
    local av = mk("Frame", {
        Size = UDim2.fromOffset(28, 28), Position = UDim2.fromOffset(6, 6),
        BackgroundColor3 = Color3.fromRGB(25, 28, 42), ZIndex = 27, Parent = r,
    })
    cor(av, 7)
    local avImg = mk("ImageLabel", {
        Size = UDim2.fromScale(1, 1), BackgroundTransparency = 1,
        Image = ICONS[m.iconId] or "", ScaleType = Enum.ScaleType.Crop, ZIndex = 28, Parent = av,
    })
    cor(avImg, 7)
    lbl(r, m.role, UDim2.new(1, -44, 0, 11), UDim2.fromOffset(40, 6), Color3.fromRGB(205, 200, 232), 7).ZIndex = 27
    lbl(r, m.name, UDim2.new(1, -44, 0, 14), UDim2.fromOffset(40, 19), T.text, 10, true).ZIndex = 27
    F.regAnim("home", r, i, 16, 6, 0.95)
end

local hRight = mk("Frame", {
    Size = UDim2.new(0.5, -8, 1, -16), Position = UDim2.new(0.5, 3, 0, 8),
    BackgroundTransparency = 1, ZIndex = 25, Parent = pHome,
})
local uCard = mk("Frame", { Size = UDim2.new(1, 0, 0, 48), BackgroundColor3 = T.card, BackgroundTransparency = 0.05, ZIndex = 25, Parent = hRight })
cor(uCard, 11)
local uAv = mk("ImageLabel", {
    Size = UDim2.fromOffset(30, 30), Position = UDim2.fromOffset(10, 9),
    BackgroundColor3 = Color3.fromRGB(35, 38, 55),
    Image = "rbxthumb://type=AvatarHeadShot&id=" .. LP.UserId .. "&w=150&h=150",
    ScaleType = Enum.ScaleType.Crop, ZIndex = 26, Parent = uCard,
})
cor(uAv, 7)
lbl(uCard, "Its you!", UDim2.new(1, -50, 0, 11), UDim2.fromOffset(48, 8), T.sub, 8).ZIndex = 26
lbl(uCard, string.upper(LP.Name), UDim2.new(1, -50, 0, 15), UDim2.fromOffset(48, 20), T.text, 10, true).ZIndex = 26

local rCard = mk("Frame", {
    Size = UDim2.new(1, 0, 0, 112), Position = UDim2.fromOffset(0, 54),
    BackgroundColor3 = T.card, BackgroundTransparency = 0.05, ClipsDescendants = true, ZIndex = 25, Parent = hRight,
})
cor(rCard, 11)
lbl(rCard, "Recommended Scripts", UDim2.new(1, -20, 0, 14), UDim2.fromOffset(12, 8), T.sub, 8).ZIndex = 26

F.recs = {
    { name = "Infinite Yield", ic = "scripts", url = "https://raw.githubusercontent.com/EdgeIY/infiniteyield/master/source" },
    { name = "Rochips Admin", ic = "clipboard", url = "https://raw.githubusercontent.com/randomstring0/load/refs/heads/main/rcloader" },
}
for i, s in ipairs(F.recs) do
    local b = mk("TextButton", {
        Size = UDim2.new(1, -20, 0, 28), Position = UDim2.fromOffset(10, 27 + (i - 1) * 34),
        BackgroundColor3 = Color3.fromRGB(11, 13, 21), BackgroundTransparency = 0.04,
        Text = "", ZIndex = 26, Parent = rCard,
    })
    cor(b, 6)
    ic(b, s.ic, UDim2.fromOffset(13, 13), UDim2.fromOffset(8, 7.5), T.sub).ZIndex = 27
    lbl(b, s.name, UDim2.new(1, -30, 1, 0), UDim2.fromOffset(26, 0), T.text, 8).ZIndex = 27
    pressAnim(b, function() F.exec('loadstring(game:HttpGet("' .. s.url .. '"))()', s.name) end)
    F.regAnim("home", b, 10 + i, 12, 6, 0.96)
end

local soon = mk("Frame", {
    Size = UDim2.new(1, 0, 1, -174), Position = UDim2.fromOffset(0, 174),
    BackgroundColor3 = T.card, BackgroundTransparency = 0.05, ZIndex = 25, Parent = hRight,
})
cor(soon, 11)
ic(soon, "music", UDim2.fromOffset(24, 24), UDim2.new(0, 13, 0.5, -12), T.pink).ZIndex = 26
lbl(soon, "Playing", UDim2.fromOffset(90, 12), UDim2.new(0, 44, 0.5, -16), T.pink, 9).ZIndex = 26
lbl(soon, "SOON", UDim2.fromOffset(110, 18), UDim2.new(0, 44, 0.5, -3), T.pink, 15, true).ZIndex = 26

F.regAnim("home", soon, 4, 16, 8, 0.94)
F.regAnim("home", rCard, 3, 16, 8, 0.94)
F.regAnim("home", uCard, 2, 16, 8, 0.94)
F.regAnim("home", teamCard, 1, 16, 8, 0.94)
F.regAnim("home", joinCard, 5, 16, 8, 0.94)
-- 2. HUB + FAVORITOS
local pHub = page("hub")
local favCard = mk("Frame", {
    Size = UDim2.new(0.5, -8, 1, -16), Position = UDim2.fromOffset(9, 8),
    BackgroundColor3 = T.card, BackgroundTransparency = 0.05, ClipsDescendants = true, ZIndex = 25, Parent = pHub,
})
cor(favCard, 11)
makeNeon(favCard, 11, "bottomLeft")
lbl(favCard, "Favourite Scripts", UDim2.new(1, -20, 0, 14), UDim2.fromOffset(12, 9), T.sub, 8).ZIndex = 28

F.favDynamicHolder = mk("ScrollingFrame", {
    Size = UDim2.new(1, -18, 1, -30), Position = UDim2.fromOffset(9, 26),
    BackgroundTransparency = 1, BorderSizePixel = 0, ScrollBarThickness = 1,
    ScrollBarImageColor3 = T.accent, ScrollBarImageTransparency = 0.4,
    CanvasSize = UDim2.new(), ScrollingDirection = Enum.ScrollingDirection.Y,
    ZIndex = 28, Parent = favCard,
})
F.defaultFavs = {}

function F.refreshFavList()
    F._skipScrollSync = true
    local savedPos = F.scrollMemory.hub
    for _, c in ipairs(F.favDynamicHolder:GetChildren()) do c:Destroy() end
    local list = {}
    for _, df in ipairs(F.defaultFavs) do table.insert(list, { key = df.key, name = df.name, url = df.url }) end
    for k, fav in pairs(F.favorites) do
        if type(fav) == "table" and fav.fav then
            table.insert(list, { key = k, name = fav.title or k, url = fav.script or "", id = fav.id })
        end
    end
    F.favDynamicHolder.CanvasSize = UDim2.new(0, 0, 0, math.max(1, #list * 35), 0)
    local anims = {}
    for i, item in ipairs(list) do
        local r = mk("TextButton", {
            Size = UDim2.new(1, -4, 0, 31), Position = UDim2.fromOffset(2, (i - 1) * 35),
            BackgroundColor3 = T.inner, Text = "", ZIndex = 28, Parent = F.favDynamicHolder,
        })
        cor(r, 8)
        ic(r, "sparkle", UDim2.fromOffset(17, 17), UDim2.fromOffset(8, 7), T.accent).ZIndex = 29
        lbl(r, item.name, UDim2.new(1, -68, 1, 0), UDim2.fromOffset(28, 0), T.text, 9).ZIndex = 29
        local run = mk("TextButton", {
            Size = UDim2.new(0.4, 0, 1, 0), Position = UDim2.fromOffset(2, 0),
            BackgroundTransparency = 1, Text = "", ZIndex = 29, Parent = r,
        })
        run.Size = UDim2.fromOffset(46, 21)
        run.Position = UDim2.new(1, -52, 0.5, -10.5)
        run.BackgroundColor3 = T.accent
        run.BackgroundTransparency = 0
        cor(run, 6)
        local runTxt = lbl(run, "Run", UDim2.new(1, 0, 1, 0), UDim2.fromOffset(0, 0), T.text, 8, true, Enum.TextXAlignment.Center)
        runTxt.ZIndex = 30
        pressAnim(run, function()
            local code = item.url
            if (not code or code == "") and item.id then code = F.fetchRaw(item.id) end
            if code and code ~= "" then
                if code:match("^https?://") then F.exec('loadstring(game:HttpGet("' .. code .. '"))()', item.name)
                else F.exec(code, item.name) end
            else F.toast("Script sem URL/código", "warn") end
        end)
        table.insert(anims, { obj = r, origPos = r.Position, offsetY = 14, offsetX = 6, targetScale = 0.95 })
    end
    F.favAnimList = anims
    F._skipScrollSync = false
    if savedPos and F.favDynamicHolder then
        scheduleDelay(0.01, function()
            F._skipScrollSync = true
            if F.favDynamicHolder then F.favDynamicHolder.CanvasPosition = savedPos end
            F._skipScrollSync = false
        end)
    end
end
F.refreshFavList()

local hubRight = mk("Frame", {
    Size = UDim2.new(0.5, -8, 1, -16), Position = UDim2.new(0.5, 3, 0, 8),
    BackgroundTransparency = 1, ZIndex = 25, Parent = pHub,
})
local hubCardsList = {
    { t = "Cloud Scripts", ic = "cloud", nav = "hot", c1 = Color3.fromRGB(20, 22, 46), c2 = Color3.fromRGB(40, 44, 88) },
    { t = "Script Editor", ic = "scripts", nav = "files", c1 = Color3.fromRGB(14, 17, 30), c2 = Color3.fromRGB(18, 48, 40) },
    { t = "Saved Scripts", ic = "clipboard", nav = "saved", c1 = Color3.fromRGB(14, 16, 28), c2 = Color3.fromRGB(38, 32, 62) },
}
for i, d in ipairs(hubCardsList) do
    local c = mk("TextButton", {
        Size = UDim2.new(1, 0, 1 / 3, -4), Position = UDim2.new(0, 0, (i - 1) / 3, (i - 1) * 4),
        BackgroundColor3 = Color3.new(1, 1, 1), Text = "", ZIndex = 26, Parent = hubRight,
    })
    cor(c, 10)
    local cg = mk("UIGradient", { Color = ColorSequence.new(d.c1, d.c2), Rotation = 120, Parent = c })
    addAnimGrad(cg, 0.4)
    str(c, Color3.fromRGB(46, 49, 86), 1, 0.58)
    lbl(c, d.t, UDim2.new(1, -56, 0, 14), UDim2.fromOffset(12, 9), T.text, 9).ZIndex = 27
    local wm = ic(c, d.ic, UDim2.fromOffset(46, 46), UDim2.new(1, -54, 1, -52), Color3.fromRGB(112, 116, 158))
    wm.ZIndex = 27; wm.ImageTransparency = 0.72
    pressAnim(c, function() if F.show then F.show(d.nav) end end)
    F.regAnim("hub", c, 3 - i, 15, 6, 0.95)
end
F.regAnim("hub", favCard, 6, 16, 6, 0.95)

-- 3. HOT SCRIPTS
local pHot = page("hot")
local topHot = mk("Frame", {
    Size = UDim2.new(1, -20, 0, 24), Position = UDim2.fromOffset(10, 7),
    BackgroundTransparency = 1, ZIndex = 25, Parent = pHot,
})
ic(topHot, "globe", UDim2.fromOffset(14, 14), UDim2.fromOffset(2, 4), T.sub).ZIndex = 26
local searchBtn = mk("TextButton", {
    Size = UDim2.fromOffset(22, 22), Position = UDim2.fromOffset(22, 1),
    BackgroundTransparency = 1, Text = "", ZIndex = 27, Parent = topHot,
})
ic(searchBtn, "search", UDim2.fromOffset(14, 14), UDim2.fromOffset(4, 4), T.sub).ZIndex = 28

local searchBox = mk("TextBox", {
    Size = UDim2.fromOffset(160, 20), Position = UDim2.fromOffset(48, 2),
    BackgroundColor3 = T.input, BorderSizePixel = 0, Text = "",
    PlaceholderText = "Buscar...", PlaceholderColor3 = T.dim,
    TextColor3 = T.text, Font = Enum.Font.Gotham, TextSize = 8,
    ClearTextOnFocus = false, Visible = false, ZIndex = 26, Parent = topHot,
})
cor(searchBox, 6)
str(searchBox, T.stroke, 1, 0.5)
lbl(pHot, "Hot Scripts", UDim2.new(1, 0, 0, 14), UDim2.fromOffset(12, 33), T.text, 9).ZIndex = 26

local hotScroll = mk("ScrollingFrame", {
    Size = UDim2.new(1, -20, 1, -76), Position = UDim2.fromOffset(10, 52),
    BackgroundTransparency = 1, BorderSizePixel = 0, ScrollBarThickness = 1,
    ScrollBarImageColor3 = T.accent, ScrollBarImageTransparency = 0.4,
    CanvasSize = UDim2.new(0, 0, 0, 116),
    ScrollingDirection = Enum.ScrollingDirection.X, ZIndex = 26, Parent = pHot,
})
F.hotScroll = hotScroll

local hotCanvas = mk("Frame", {
    Size = UDim2.new(0, 1, 0, 96), Position = UDim2.fromOffset(0, 18),
    BackgroundTransparency = 1, ZIndex = 26, Parent = hotScroll,
})
F.hotCanvas = hotCanvas

local hotFallback = {
    { _id = "morfos", title = "MorfOS Universal", game = { name = "Universal" }, pt = "morfos", script = 'loadstring(game:HttpGet("https://raw.githubusercontent.com/MorfOS/Universal/main/source.lua"))()' },
    { _id = "nameless", title = "Nameless Admin", game = { name = "Universal" }, pt = "nameless", script = 'loadstring(game:HttpGet("https://raw.githubusercontent.com/FilteringEnabled/NamelessAdmin/master/NamelessAdminSource.lua"))()' },
    { _id = "rochips", title = "Rochips Panel", game = { name = "Universal" }, pt = "rochips", script = 'loadstring(game:HttpGet("https://raw.githubusercontent.com/randomstring0/load/refs/heads/main/rcloader"))()' },
}
function F.refreshHot(q, tokenOverride, skipAnim)
    F._skipScrollSync = true
    local savedPos = F.scrollMemory.hot
    for _, c in ipairs(hotCanvas:GetChildren()) do c:Destroy() end
    local isSearch = (q and q ~= "")
    local list, ok
    if isSearch then
        list, ok = F.fetchScriptBlox(q)
        if #list == 0 then
            hotCanvas.Size = UDim2.new(0, 1, 0, 96)
            hotScroll.CanvasSize = UDim2.new(0, 1, 0, 116)
            F.animGroups["hot_cards"] = {}
            lbl(hotCanvas, ok and "Nenhum script encontrado." or "Falha ao buscar na API.", UDim2.fromOffset(240, 30), UDim2.fromOffset(4, 16), T.sub, 9).ZIndex = 27
            F._skipScrollSync = false
            return
        end
    else
        list = hotFallback
    end

    local CARD_W, CARD_H, GAP = 150, 94, 10
    hotCanvas.Size = UDim2.new(0, math.max(1, #list * (CARD_W + GAP)), 0, 98)
    hotScroll.CanvasSize = UDim2.new(0, math.max(1, #list * (CARD_W + GAP)), 0, 118)
    local token = tokenOverride or F.pageTokens["hot"] or 0
    local anims = {}

    for i, s in ipairs(list) do
        local title = s.title or "Script"
        local code = s.script or ""
        local id = s._id or s.id
        local gInfo = s.game or {}
        local mapName = gInfo.name or s.gameName or "Universal"
        local placeId = getScriptPlaceId(s)
        local key = tostring(id or title)
        local favEntry = F.favorites[key]
        local isFav = (type(favEntry) == "table" and favEntry.fav == true) or favEntry == true
        local bannerUrl = getScriptBanner(s)

        local card = mk("TextButton", {
            Size = UDim2.fromOffset(CARD_W, CARD_H), Position = UDim2.fromOffset((i - 1) * (CARD_W + GAP), 0),
            BackgroundColor3 = T.inner, Text = "", ClipsDescendants = true, ZIndex = 26, Parent = hotCanvas,
        })
        cor(card, 11)
        str(card, Color3.fromRGB(42, 45, 76), 1, 0.55)

        local bg = mk("Frame", {
            Size = UDim2.fromScale(1, 1), BackgroundColor3 = Color3.fromRGB(15, 17, 28),
            BorderSizePixel = 0, ClipsDescendants = true, ZIndex = 25, Parent = card,
        })
        cor(bg, 11)
        local lower = string.lower(title)

        if not isSearch and (s.pt == "morfos" or lower:find("morf")) then
            bg.BackgroundColor3 = Color3.fromRGB(205, 206, 215)
            lbl(bg, "mOS", UDim2.fromScale(1, 1), UDim2.fromOffset(0, -2), Color3.fromRGB(22, 22, 28), 23, true, Enum.TextXAlignment.Center).ZIndex = 27
            local mGlow = mk("Frame", {
                Size = UDim2.fromScale(1, 1), BackgroundColor3 = Color3.new(1, 1, 1),
                BorderSizePixel = 0, ZIndex = 26, Parent = bg,
            })
            cor(mGlow, 11)
            local mg = mk("UIGradient", {
                Color = ColorSequence.new({
                    ColorSequenceKeypoint.new(0, Color3.fromRGB(235, 105, 195)),
                    ColorSequenceKeypoint.new(0.45, Color3.fromRGB(165, 110, 245)),
                    ColorSequenceKeypoint.new(1, Color3.fromRGB(205, 206, 215)),
                }),
                Transparency = NumberSequence.new({
                    NumberSequenceKeypoint.new(0, 0.32), NumberSequenceKeypoint.new(0.35, 0.78),
                    NumberSequenceKeypoint.new(0.70, 0.96), NumberSequenceKeypoint.new(1, 1),
                }),
                Rotation = -90, Parent = mGlow,
            })
            addAnimGrad(mg, 0.6)
        elseif not isSearch and (s.pt == "nameless" or lower:find("nameless")) then
            bg.BackgroundColor3 = Color3.fromRGB(6, 6, 10)
            lbl(bg, "nameless: command(1)", UDim2.new(1, -12, 0, 9), UDim2.fromOffset(8, 15), Color3.fromRGB(190, 195, 215), 6).ZIndex = 27
            lbl(bg, "nameless: toggle(true)", UDim2.new(1, -12, 0, 9), UDim2.fromOffset(8, 25), Color3.fromRGB(115, 120, 145), 6).ZIndex = 27
            makeNeon(bg, 11, "cardBottom").ZIndex = 27
        elseif not isSearch and (s.pt == "rochips" or lower:find("rochips")) then
            bg.BackgroundColor3 = Color3.fromRGB(38, 32, 72)
            local rg = mk("UIGradient", {
                Color = ColorSequence.new({
                    ColorSequenceKeypoint.new(0, Color3.fromRGB(195, 140, 100)),
                    ColorSequenceKeypoint.new(0.45, Color3.fromRGB(95, 65, 195)),
                    ColorSequenceKeypoint.new(1, Color3.fromRGB(45, 95, 185)),
                }),
                Rotation = 25, Parent = bg,
            })
            addAnimGrad(rg, 0.4)
            local mini = mk("Frame", {
                Size = UDim2.fromOffset(54, 40), Position = UDim2.new(0.5, -23, 0.5, -18),
                BackgroundColor3 = Color3.fromRGB(14, 14, 24), ZIndex = 26, Parent = bg,
            })
            cor(mini, 4)
            str(mini, Color3.fromRGB(85, 75, 145), 1, 0.45)
            makeNeon(bg, 11, "cardBottom").ZIndex = 27
        else
            local bannerAsset = loadImageAsset(bannerUrl)
            if not bannerAsset and placeId then bannerAsset = fetchGameIconAsset(placeId) end
            if bannerAsset then
                local bImg = mk("ImageLabel", {
                    Size = UDim2.fromScale(1, 1), BackgroundTransparency = 1,
                    BorderSizePixel = 0, Image = bannerAsset, ScaleType = Enum.ScaleType.Crop,
                    ZIndex = 26, Parent = bg,
                })
                cor(bImg, 11)
            else
                bg.BackgroundColor3 = Color3.fromRGB(18, 20, 34)
            end
            local topShade = mk("Frame", {
                Size = UDim2.new(1, 0, 0.62, 0), BackgroundColor3 = Color3.fromRGB(8, 9, 15),
                BackgroundTransparency = 0.22, BorderSizePixel = 0, ZIndex = 27, Parent = bg,
            })
            mk("UIGradient", {
                Color = ColorSequence.new(Color3.fromRGB(8, 9, 15), Color3.fromRGB(8, 9, 15)),
                Transparency = NumberSequence.new({
                    NumberSequenceKeypoint.new(0, 0.05), NumberSequenceKeypoint.new(0.70, 0.65),
                    NumberSequenceKeypoint.new(1, 1),
                }),
                Rotation = 90, Parent = topShade,
            })
            makeNeon(bg, 11, "cardBottom").ZIndex = 28
        end

        local cp = mk("TextButton", {
            Size = UDim2.fromOffset(20, 20), Position = UDim2.fromOffset(6, 6),
            BackgroundTransparency = 1, Text = "", ZIndex = 30, Parent = card,
        })
        ic(cp, "execClip", UDim2.fromOffset(13, 13), UDim2.fromOffset(3.5, 3.5), Color3.fromRGB(205, 208, 230)).ZIndex = 31
        cp.MouseButton1Click:Connect(function()
            local toCopy = code ~= "" and code or (id and ("loadstring(game:HttpGet('https://scriptblox.com/api/script/raw/" .. tostring(id) .. "'))()") or "")
            local okc = copyClipboard(toCopy)
            F.toast(okc and "Copiado!" or "Clipboard indisponível", okc and "success" or "warn")
        end)

        local heartBtn = mk("TextButton", {
            Size = UDim2.fromOffset(22, 22), Position = UDim2.new(1, -28, 0, 5),
            BackgroundTransparency = 1, Text = "", ZIndex = 30, Parent = card,
        })
        local heartImg = mk("ImageLabel", {
            Size = UDim2.fromOffset(18, 18), Position = UDim2.fromOffset(2, 2),
            BackgroundTransparency = 1, BorderSizePixel = 0, Image = ICONS.heart,
            ImageColor3 = isFav and T.redFav or Color3.fromRGB(195, 200, 225),
            ImageTransparency = isFav and 0 or 0.15,
            ScaleType = Enum.ScaleType.Fit, ZIndex = 31, Parent = heartBtn,
        })
        heartBtn.MouseButton1Click:Connect(function()
            local curFav = F.favorites[key]
            local currentlyFav = (type(curFav) == "table" and curFav.fav == true) or curFav == true
            local newState = not currentlyFav
            if newState then
                F.favorites[key] = {
                    fav = true, title = title, map = mapName, id = id, banner = bannerUrl or "",
                    script = code ~= "" and code or ("https://scriptblox.com/api/script/raw/" .. tostring(id)),
                }
            else
                F.favorites[key] = nil
            end
            persistAll()
            heartImg.ImageColor3 = newState and T.redFav or Color3.fromRGB(195, 200, 225)
            heartImg.ImageTransparency = newState and 0 or 0.15
            local sc = ensureScale(heartBtn); sc.Scale = 0.75; twPlay(sc, 0.22, { Scale = 1 }, Enum.EasingStyle.Quint)
            F.refreshFavList()
            F.toast(newState and "Salvo nos favoritos" or "Removido dos favoritos", "success")
        end)

        if isSearch then
            lbl(card, "Nome: " .. title, UDim2.new(1, -14, 0, 12), UDim2.fromOffset(7, 25), Color3.fromRGB(240, 242, 255), 8, true).ZIndex = 29
            lbl(card, "Mapa: " .. mapName, UDim2.new(1, -14, 0, 12), UDim2.fromOffset(7, 39), Color3.fromRGB(175, 180, 210), 7).ZIndex = 29
        else
            lbl(card, title, UDim2.new(1, -14, 0, 14), UDim2.new(0, 8, 1, -18), T.text, 8, true).ZIndex = 29
        end

        card.MouseButton1Click:Connect(function()
            if code == "" and id then code = F.fetchRaw(id) end
            if code ~= "" then F.exec(code, title) else F.toast("Script sem código", "warn") end
        end)
        table.insert(anims, { obj = card, origPos = card.Position, offsetY = 16, offsetX = 0, targetScale = 0.92 })
    end
    F.animGroups["hot_cards"] = anims
    F._skipScrollSync = false
    if pHot.Visible and not skipAnim then
        F.playCascadeList(anims, 0.018, F.settings.fullscreen == true, token, "hot")
    else
        F.snapList(anims)
    end
    if savedPos and hotScroll then
        scheduleDelay(0.01, function()
            F._skipScrollSync = true
            if hotScroll then hotScroll.CanvasPosition = savedPos end
            F._skipScrollSync = false
        end)
    end
end
searchBtn.MouseButton1Click:Connect(function()
    searchBox.Visible = true
    searchBox:CaptureFocus()
end)

local searchDebounceToken = 0
searchBox:GetPropertyChangedSignal("Text"):Connect(function()
    searchDebounceToken = searchDebounceToken + 1
    local myTok = searchDebounceToken
    local query = searchBox.Text
    scheduleDelay(0.4, function()
        if myTok ~= searchDebounceToken then return end
        if not searchBox or not searchBox.Parent then return end
        local tok = F.nextToken("hot")
        F.scrollMemory.hot = Vector2.new(0, 0)
        F.refreshHot(query, tok)
    end)
end)

searchBox.FocusLost:Connect(function(enter)
    if enter then
        searchDebounceToken = searchDebounceToken + 1
        local tok = F.nextToken("hot")
        F.scrollMemory.hot = Vector2.new(0, 0)
        F.refreshHot(searchBox.Text, tok)
    end
end)

F.regAnim("hot", topHot, 1, 12, 6, 0.96)

-- 4. YOUR FILES / EDITOR
local pFiles = page("files")
local fLeft = mk("Frame", {
    Size = UDim2.new(0.36, -6, 1, -16), Position = UDim2.fromOffset(9, 8),
    BackgroundColor3 = T.card, BackgroundTransparency = 0.05, ClipsDescendants = true, ZIndex = 25, Parent = pFiles,
})
cor(fLeft, 12)
str(fLeft, Color3.fromRGB(32, 35, 58), 1, 0.55)
makeNeon(fLeft, 12, "topLeft")
lbl(fLeft, "Your Files", UDim2.new(0, 110, 0, 15), UDim2.fromOffset(13, 9), T.text, 9).ZIndex = 29

local plusBtn = mk("TextButton", {
    Size = UDim2.new(0, 24, 0, 24), Position = UDim2.new(1, -30, 0, 6),
    BackgroundTransparency = 1, Text = "", ZIndex = 29, Parent = fLeft,
})
cor(plusBtn, 6)
ic(plusBtn, "plus", UDim2.fromOffset(15, 15), UDim2.fromOffset(4.5, 4.5), T.sub).ZIndex = 30

local filesBox = mk("Frame", {
    Size = UDim2.new(1, -16, 1, -40), Position = UDim2.fromOffset(8, 32),
    BackgroundColor3 = Color3.fromRGB(10, 12, 20), BackgroundTransparency = 0.04,
    BorderSizePixel = 0, ClipsDescendants = true, ZIndex = 27, Parent = fLeft,
})
cor(filesBox, 10)
str(filesBox, Color3.fromRGB(38, 42, 70), 1, 0.5)

F.fileListHolder = mk("ScrollingFrame", {
    Size = UDim2.new(1, -8, 1, -8), Position = UDim2.fromOffset(4, 4),
    BackgroundTransparency = 1, BorderSizePixel = 0, ScrollBarThickness = 1,
    ScrollBarImageColor3 = T.accent, ScrollBarImageTransparency = 0.4,
    CanvasSize = UDim2.new(), ScrollingDirection = Enum.ScrollingDirection.Y,
    ZIndex = 28, Parent = filesBox,
})

function F.refreshFiles(tokenOverride, skipAnim)
    F._skipScrollSync = true
    local savedPos = F.scrollMemory.files
    for _, c in ipairs(F.fileListHolder:GetChildren()) do c:Destroy() end
    if #F.files == 0 then
        F.sel = 1
        F.fileListHolder.CanvasSize = UDim2.new(0, 0, 0, 0)
        F.animGroups["files_list"] = {}
        F._skipScrollSync = false
        return
    end
    F.sel = math.clamp(F.sel, 1, #F.files)
    F.fileListHolder.CanvasSize = UDim2.new(0, 0, 0, math.max(1, #F.files * 34), 0)
    local token = tokenOverride or F.pageTokens["files"] or 0
    local anims = {}
    for i, f in ipairs(F.files) do
        local sel = (i == F.sel)
        local b = mk("TextButton", {
            Size = UDim2.new(1, -6, 0, 30), Position = UDim2.fromOffset(2, (i - 1) * 34),
            BackgroundColor3 = sel and T.hover or T.inner, Text = "", ZIndex = 28, Parent = F.fileListHolder,
        })
        cor(b, 7)
        if sel then str(b, Color3.fromRGB(88, 78, 160), 1, 0.45) end
        ic(b, "scripts", UDim2.fromOffset(15, 15), UDim2.fromOffset(8, 7.5), sel and T.accent or T.dim).ZIndex = 29
        lbl(b, f.name, UDim2.new(1, -56, 1, 0), UDim2.fromOffset(29, 0), sel and T.text or T.sub, 8).ZIndex = 29
        if f.saved then ic(b, "star", UDim2.fromOffset(12, 12), UDim2.new(1, -38, 0.5, -6), T.redFav).ZIndex = 29 end
        local delBtn = mk("TextButton", {
            Size = UDim2.fromOffset(18, 18), Position = UDim2.new(1, -22, 0.5, -9),
            BackgroundTransparency = 1, Text = "", ZIndex = 35, Active = true, Parent = b,
        })
        local delIcon = mk("ImageLabel", {
            Size = UDim2.fromOffset(10, 10), Position = UDim2.new(0.5, -5, 0.5, -5),
            BackgroundTransparency = 1, BorderSizePixel = 0,
            Image = ICONS.close, ImageColor3 = Color3.new(1, 1, 1),
            ScaleType = Enum.ScaleType.Fit, ZIndex = 36, Parent = delBtn,
        })
        pressAnim(delBtn, function()
            F._ignoreRowClick = true
            table.remove(F.files, i)
            if #F.files == 0 then
                F.sel = 1
                F._suppressEditor = true
                if F.editor then F.editor.Text = "" end
                F._suppressEditor = false
            else
                F.sel = math.clamp(F.sel, 1, #F.files)
                F._suppressEditor = true
                if F.editor then F.editor.Text = F.files[F.sel].code or "" end
                F._suppressEditor = false
            end
            persistAll()
            F.refreshFiles(nil, true)
            F.refreshSaved(nil, true)
            F.toast("Arquivo excluído: " .. f.name, "warn")
            scheduleDelay(0.15, function() F._ignoreRowClick = false end)
        end)
        b.MouseButton1Click:Connect(function()
            if F._ignoreRowClick then return end
            if F.editor and F.files[F.sel] then F.files[F.sel].code = F.editor.Text end
            F.sel = i
            persistAll()
            F.refreshFiles(nil, true)
            F._suppressEditor = true
            if F.editor then F.editor.Text = f.code or "" end
            F._suppressEditor = false
        end)
        table.insert(anims, { obj = b, origPos = b.Position, offsetY = 12, offsetX = 6, targetScale = 0.96 })
    end
    F.animGroups["files_list"] = anims
    F._skipScrollSync = false
    if pFiles.Visible and not skipAnim then
        F.playCascadeList(anims, 0.018, F.settings.fullscreen == true, token, "files")
    else
        F.snapList(anims)
    end
    if savedPos and F.fileListHolder then
        scheduleDelay(0.01, function()
            F._skipScrollSync = true
            if F.fileListHolder then F.fileListHolder.CanvasPosition = savedPos end
            F._skipScrollSync = false
        end)
    end
end

plusBtn.MouseButton1Click:Connect(function()
    if F.editor and F.files[F.sel] then F.files[F.sel].code = F.editor.Text end
    table.insert(F.files, { name = uniqueFileName(), code = "", saved = false })
    F.sel = #F.files
    persistAll()
    F.refreshFiles(nil, true)
    F._suppressEditor = true
    if F.editor then F.editor.Text = "" end
    F._suppressEditor = false
    F.toast("Novo arquivo criado", "success")
end)
local fRight = mk("Frame", {
    Size = UDim2.new(0.64, -12, 1, -16), Position = UDim2.new(0.36, 3, 0, 8),
    BackgroundColor3 = Color3.fromRGB(13, 15, 24), BackgroundTransparency = 0.05,
    ClipsDescendants = false, ZIndex = 25, Parent = pFiles,
})
cor(fRight, 12)
str(fRight, Color3.fromRGB(22, 25, 42), 1, 0.65)

local rightGlow = mk("Frame", {
    Size = UDim2.fromScale(1, 1), BackgroundColor3 = Color3.new(1, 1, 1),
    BorderSizePixel = 0, ClipsDescendants = true, ZIndex = 26, Parent = fRight,
})
cor(rightGlow, 12)
local rgGrad = mk("UIGradient", {
    Color = ColorSequence.new({
        ColorSequenceKeypoint.new(0, Color3.fromRGB(88, 48, 215)),
        ColorSequenceKeypoint.new(0.35, Color3.fromRGB(45, 32, 105)),
        ColorSequenceKeypoint.new(0.75, Color3.fromRGB(13, 15, 24)),
        ColorSequenceKeypoint.new(1, Color3.fromRGB(13, 15, 24)),
    }),
    Transparency = NumberSequence.new({
        NumberSequenceKeypoint.new(0, 0.76), NumberSequenceKeypoint.new(0.28, 0.90),
        NumberSequenceKeypoint.new(0.60, 1), NumberSequenceKeypoint.new(1, 1),
    }),
    Rotation = 45, Parent = rightGlow,
})
addAnimGrad(rgGrad, 0.5)

lbl(fRight, "Did you know? Shahsy is truly amazing!", UDim2.new(1, -22, 0, 13), UDim2.fromOffset(13, 7), T.pink, 8).ZIndex = 28

local defaultCode = (F.files[F.sel] and F.files[F.sel].code) or ""
local editor = mk("TextBox", {
    Size = UDim2.new(1, -22, 1, -60), Position = UDim2.fromOffset(11, 24),
    BackgroundTransparency = 1, BorderSizePixel = 0, Text = defaultCode,
    PlaceholderText = '-- Escreva seu script Luau aqui... (ex: print("hello word"))',
    PlaceholderColor3 = T.dim, TextColor3 = T.text,
    Font = Enum.Font.Code, TextSize = 10, MultiLine = true,
    ClearTextOnFocus = false, TextEditable = true, Active = true,
    TextXAlignment = Enum.TextXAlignment.Left, TextYAlignment = Enum.TextYAlignment.Top,
    ZIndex = 50, Parent = fRight,
})
mk("UIPadding", {
    PaddingLeft = UDim.new(0, 4), PaddingRight = UDim.new(0, 4),
    PaddingTop = UDim.new(0, 4), PaddingBottom = UDim.new(0, 4), Parent = editor,
})
F.editor = editor
editor:GetPropertyChangedSignal("Text"):Connect(function()
    if F._suppressEditor then return end
    if F.files[F.sel] then F.files[F.sel].code = editor.Text end
end)

local tBar = mk("Frame", {
    Size = UDim2.fromOffset(132, 28), Position = UDim2.new(1, -144, 1, -36),
    BackgroundColor3 = Color3.fromRGB(16, 18, 28), BackgroundTransparency = 0.04,
    ZIndex = 36, Parent = fRight,
})
cor(tBar, 9)
str(tBar, Color3.fromRGB(32, 35, 56), 1, 0.55)

local toolDefs = {
    { ic = "execute", cb = function()
        local currentText = editor.Text
        if not F.files[F.sel] then
            table.insert(F.files, { name = uniqueFileName(), code = currentText, saved = false })
            F.sel = #F.files
        else
            F.files[F.sel].code = currentText
        end
        persistAll(); F.refreshFiles(nil, true)
        F.exec(currentText, F.files[F.sel] and F.files[F.sel].name or "Script")
    end },
    { ic = "execClip", cb = function()
        local okc = copyClipboard(editor.Text)
        F.toast(okc and "Código copiado!" or "Clipboard indisponível", okc and "success" or "warn")
    end },
    { ic = "clipboard", cb = function()
        local currentText = editor.Text
        local fileName = uniqueFileName()
        if not F.files[F.sel] then
            table.insert(F.files, { name = fileName, code = currentText, saved = true })
            F.sel = #F.files
        else
            F.files[F.sel].code = currentText
            F.files[F.sel].saved = true
            fileName = F.files[F.sel].name
        end
        persistAll(); F.refreshFiles(nil, true); F.refreshSaved(nil, true)
        F.toast("Salvo: " .. fileName, "success")
    end },
    { ic = "trash", cb = function()
        if editor.Text ~= "" then
            F._suppressEditor = true; editor.Text = ""; F._suppressEditor = false
            if F.files[F.sel] then
                F.files[F.sel].code = ""
                F.files[F.sel].saved = false
            end
            persistAll(); F.refreshFiles(nil, true)
            F.toast("Editor limpo", "warn")
            return
        end
        if #F.files >= 1 and F.files[F.sel] then
            table.remove(F.files, F.sel)
            if #F.files == 0 then
                F.sel = 1
                F._suppressEditor = true; editor.Text = ""; F._suppressEditor = false
            else
                F.sel = math.clamp(F.sel, 1, #F.files)
                F._suppressEditor = true; editor.Text = F.files[F.sel].code or ""; F._suppressEditor = false
            end
        else
            F._suppressEditor = true; editor.Text = ""; F._suppressEditor = false
        end
        persistAll(); F.refreshFiles(nil, true); F.refreshSaved(nil, true)
        F.toast("Arquivo excluído", "warn")
    end },
}
for i, d in ipairs(toolDefs) do
    local b = mk("TextButton", {
        Size = UDim2.fromOffset(28, 22), Position = UDim2.fromOffset(8 + (i - 1) * 30, 3),
        BackgroundTransparency = 1, Text = "", Active = true, ZIndex = 37, Parent = tBar,
    })
    ic(b, d.ic, UDim2.fromOffset(15, 15), UDim2.new(0.5, -7.5, 0.5, -7.5), i == 1 and T.text or T.sub).ZIndex = 38
    pressAnim(b, d.cb)
end

F.regAnim("files", fLeft, 3, 15, 6, 0.95)
F.regAnim("files", fRight, 2, 15, 6, 0.95)
F.regAnim("files", tBar, 1, 10, 0, 0.96)

-- 5. SAVED SCRIPTS
local pSaved = page("saved")
lbl(pSaved, "Saved scripts", UDim2.new(1, -20, 0, 15), UDim2.fromOffset(12, 9), T.text, 9).ZIndex = 26
local savedHolder = mk("ScrollingFrame", {
    Size = UDim2.new(1, -20, 1, -36), Position = UDim2.fromOffset(10, 28),
    BackgroundTransparency = 1, BorderSizePixel = 0, ScrollBarThickness = 1,
    ScrollBarImageColor3 = T.accent, ScrollBarImageTransparency = 0.4,
    CanvasSize = UDim2.new(), ScrollingDirection = Enum.ScrollingDirection.Y,
    ZIndex = 26, Parent = pSaved,
})

function F.refreshSaved(tokenOverride, skipAnim)
    F._skipScrollSync = true
    local savedPos = F.scrollMemory.saved
    for _, c in ipairs(savedHolder:GetChildren()) do c:Destroy() end
    local token = tokenOverride or F.pageTokens["saved"] or 0
    local anims, idx = {}, 0
    for i, f in ipairs(F.files) do
        if f.saved then
            idx = idx + 1
            local r = mk("TextButton", {
                Size = UDim2.new(1, -4, 0, 32), Position = UDim2.fromOffset(2, (idx - 1) * 36),
                BackgroundColor3 = T.inner, Text = "", ZIndex = 26, Parent = savedHolder,
            })
            cor(r, 7)
            ic(r, "star", UDim2.fromOffset(15, 15), UDim2.fromOffset(8, 8.5), T.redFav).ZIndex = 27
            lbl(r, f.name, UDim2.new(1, -104, 1, 0), UDim2.fromOffset(27, 0), T.text, 8).ZIndex = 27
            local eb = mk("TextButton", {
                Size = UDim2.fromOffset(42, 21), Position = UDim2.new(1, -90, 0.5, -10.5),
                BackgroundColor3 = T.accent, Text = "Edit", TextColor3 = T.text,
                Font = Enum.Font.GothamMedium, TextSize = 8, ZIndex = 27, Parent = r,
            })
            cor(eb, 5)
            local rb = mk("TextButton", {
                Size = UDim2.fromOffset(42, 21), Position = UDim2.new(1, -44, 0.5, -10.5),
                BackgroundColor3 = Color3.fromRGB(48, 160, 100), Text = "Run", TextColor3 = T.text,
                Font = Enum.Font.GothamMedium, TextSize = 8, ZIndex = 27, Parent = r,
            })
            cor(rb, 5)
            pressAnim(eb, function()
                F.sel = i
                F._suppressEditor = true
                if F.editor then F.editor.Text = f.code end
                F._suppressEditor = false
                persistAll()
                if F.show then F.show("files") end
            end)
            pressAnim(rb, function() F.exec(f.code, f.name) end)
            table.insert(anims, { obj = r, origPos = r.Position, offsetY = 14, offsetX = 6, targetScale = 0.95 })
        end
    end
    savedHolder.CanvasSize = UDim2.new(0, 0, 0, math.max(1, idx * 36), 0)
    F.animGroups["saved_list"] = anims
    F._skipScrollSync = false
    if pSaved.Visible and not skipAnim then
        F.playCascadeList(anims, 0.018, F.settings.fullscreen == true, token, "saved")
    else
        F.snapList(anims)
    end
    if savedPos and savedHolder then
        scheduleDelay(0.01, function()
            F._skipScrollSync = true
            if savedHolder then savedHolder.CanvasPosition = savedPos end
            F._skipScrollSync = false
        end)
    end
end
-- SCROLL SYNC
local function bindScrollSync(frame, key, isActive)
    if frame then
        frame:GetPropertyChangedSignal("CanvasPosition"):Connect(function()
            if F._skipScrollSync then return end
            if isActive() then
                F.scrollMemory[key] = frame.CanvasPosition
            end
        end)
    end
end
bindScrollSync(F.fileListHolder, "files", function() return F.currentPage == "files" end)
bindScrollSync(savedHolder, "saved", function() return F.currentPage == "saved" end)
bindScrollSync(F.favDynamicHolder, "hub", function() return F.currentPage == "hub" end)
bindScrollSync(hotScroll, "hot", function() return F.currentPage == "hot" end)

-- AÇÕES DE CONFIGURAÇÃO
local function openRobloxConsole()
    print("[Fluxus] Tentando abrir console...")
    local ok = pcall(function()
        SG:SetCore("DevConsoleVisible", true)
    end)
    if ok then
        print("[Fluxus] Console ativado via SetCore.")
    else
        warn("[Fluxus] SetCore falhou, tentando F9...")
        pcall(function()
            local VIM = game:GetService("VirtualInputManager")
            VIM:SendKeyEvent(true, Enum.KeyCode.F9, false, game)
            scheduleDelay(0.05, function()
                pcall(function() VIM:SendKeyEvent(false, Enum.KeyCode.F9, false, game) end)
            end)
        end)
    end
end

local function serverHop()
    print("[Fluxus] Iniciando Server Hop...")
    local url = "https://games.roblox.com/v1/games/" .. tostring(game.PlaceId) .. "/servers/Public?sortOrder=Asc&limit=10"
    local raw = rawHttpGet(url)
    if not raw then
        warn("[Fluxus] Falha ao consultar servidores (HTTP). Tentando Teleport padrão.")
        pcall(function() TS:Teleport(game.PlaceId, LP) end)
        return
    end
    print("[Fluxus] Resposta da API recebida, decodificando...")
    local ok, d = pcall(HS.JSONDecode, HS, raw)
    if not ok or type(d) ~= "table" or not d.data then
        warn("[Fluxus] Resposta inválida da API.")
        pcall(function() TS:Teleport(game.PlaceId, LP) end)
        return
    end
    for _, s in ipairs(d.data) do
        if s.id and s.id ~= game.JobId and s.playing < s.maxPlayers then
            print("[Fluxus] Teleportando para servidor " .. tostring(s.id))
            local ok2 = pcall(function()
                TS:TeleportToPlaceInstance(game.PlaceId, s.id, LP)
            end)
            if ok2 then return end
        end
    end
    warn("[Fluxus] Nenhum servidor disponível, tentando Teleport padrão.")
    pcall(function() TS:Teleport(game.PlaceId, LP) end)
end

local function rejoinServer()
    print("[Fluxus] Rejoin no mesmo servidor...")
    local ok = pcall(function()
        TS:TeleportToPlaceInstance(game.PlaceId, game.JobId, LP)
    end)
    if not ok then
        warn("[Fluxus] TeleportToPlaceInstance falhou, tentando Teleport padrão.")
        pcall(function() TS:Teleport(game.PlaceId, LP) end)
    end
end

local function applyFpsCap(v)
    print("[Fluxus] Aplicando FPS cap: " .. tostring(v))
    local done = false
    if type(setfpscap) == "function" then done = pcall(setfpscap, v)
    elseif syn and type(syn.setfpscap) == "function" then done = pcall(syn.setfpscap, v)
    elseif fluxus and type(fluxus.setfpscap) == "function" then done = pcall(fluxus.setfpscap, v) end
    print("[Fluxus] Resultado: " .. (done and "aplicado" or "indisponível"))
end

local function resetCharacter()
    local char = LP.Character
    if char then
        local hum = char:FindFirstChildOfClass("Humanoid")
        if hum then
            pcall(function() hum.Health = 0 end)
            pcall(function() hum:ChangeState(Enum.HumanoidStateType.Dead) end)
        end
        pcall(function() char:BreakJoints() end)
        print("[Fluxus] Personagem resetado.")
    end
end

-- 6. SETTINGS
local pSet = page("settings")
local setTitle = lbl(pSet, "Fluxus settings", UDim2.new(1, -24, 0, 16), UDim2.fromOffset(12, 8), T.text, 9)
setTitle.ZIndex = 26
local setBody = mk("Frame", {
    Size = UDim2.new(1, -20, 1, -66), Position = UDim2.fromOffset(10, 27),
    BackgroundColor3 = T.card, BackgroundTransparency = 0.05, ClipsDescendants = true, ZIndex = 25, Parent = pSet,
})
cor(setBody, 11)
str(setBody, Color3.fromRGB(24, 27, 44), 1, 0.65)

local subPages = {}
local function sub(name)
    if not subPages[name] then
        local s = mk("ScrollingFrame", {
            Size = UDim2.new(1, -20, 1, -14), Position = UDim2.fromOffset(10, 7),
            BackgroundTransparency = 1, BorderSizePixel = 0, ScrollBarThickness = 1,
            ScrollBarImageColor3 = T.accent, ScrollBarImageTransparency = 0.6,
            CanvasSize = UDim2.new(0, 0, 0, 0), ScrollingDirection = Enum.ScrollingDirection.Y,
            Visible = false, ZIndex = 26, Parent = setBody,
        })
        subPages[name] = s
    end
    return subPages[name]
end

local pageY = {}
local function nextY(pageName, h)
    pageY[pageName] = pageY[pageName] or 4
    local y = pageY[pageName]
    pageY[pageName] = y + h
    return y
end

local function sHeader(parent, pageName, text)
    local y = nextY(pageName, 26)
    local h = lbl(parent, text, UDim2.new(1, -12, 0, 16), UDim2.fromOffset(4, y + 4), T.sub, 8)
    h.ZIndex = 27
    return h
end

local function sRow(parent, pageName, title, desc, kind, initial, cb, customBtnText)
    if kind == "tap" and not cb and type(initial) == "function" then
        cb = initial
        initial = nil
    end
    local y = nextY(pageName, 42)
    local r = mk("Frame", {
        Size = UDim2.new(1, -8, 0, 40), Position = UDim2.fromOffset(4, y),
        BackgroundTransparency = 1, ZIndex = 26, Parent = parent,
    })
    lbl(r, title, UDim2.new(1, -130, 0, 13), UDim2.fromOffset(2, 5), T.text, 9).ZIndex = 27
    lbl(r, desc, UDim2.new(1, -130, 0, 11), UDim2.fromOffset(2, 20), T.sub, 8).ZIndex = 27

    if kind == "toggle" then
        local sw = mk("TextButton", {
            Size = UDim2.fromOffset(36, 18), Position = UDim2.new(1, -44, 0.5, -9),
            BackgroundColor3 = initial and T.accent or T.off, Text = "", ZIndex = 27, Active = true, Parent = r,
        })
        cor(sw, 9); str(sw, Color3.fromRGB(42, 45, 66), 1, 0.55)
        local kn = mk("Frame", {
            Size = UDim2.fromOffset(14, 14),
            Position = initial and UDim2.fromOffset(20, 2) or UDim2.fromOffset(2, 2),
            BackgroundColor3 = T.text, ZIndex = 28, Parent = sw,
        })
        cor(kn, 7)
        local on = initial and true or false
        sw.MouseButton1Click:Connect(function()
            on = not on
            twPlay(sw, 0.14, { BackgroundColor3 = on and T.accent or T.off }, Enum.EasingStyle.Quint)
            twPlay(kn, 0.16, { Position = on and UDim2.fromOffset(20, 2) or UDim2.fromOffset(2, 2) }, Enum.EasingStyle.Quint)
            if cb then cb(on) end
        end)
    elseif kind == "tap" then
        local b = mk("TextButton", {
            Size = UDim2.fromOffset(64, 20), Position = UDim2.new(1, -72, 0.5, -10),
            BackgroundColor3 = Color3.fromRGB(14, 16, 26), BackgroundTransparency = 0.1,
            Text = "› Tap!", TextColor3 = T.sub, Font = Enum.Font.Gotham, TextSize = 8,
            ZIndex = 27, Active = true, Parent = r,
        })
        cor(b, 6)
        pressAnim(b, function() if cb then cb() end end)
    elseif kind == "mode" then
        local b = mk("TextButton", {
            Size = UDim2.fromOffset(112, 20), Position = UDim2.new(1, -118, 0.5, -10),
            BackgroundColor3 = Color3.fromRGB(14, 16, 26),
            Text = "≡ " .. tostring(customBtnText or "Floating Button"),
            TextColor3 = T.sub, Font = Enum.Font.Gotham, TextSize = 8,
            ZIndex = 27, Active = true, Parent = r,
        })
        cor(b, 6)
        pressAnim(b, function() if cb then cb(b) end end)
    elseif kind == "fps" then
        local b = mk("TextButton", {
            Size = UDim2.fromOffset(44, 20), Position = UDim2.new(1, -52, 0.5, -10),
            BackgroundColor3 = Color3.fromRGB(14, 16, 26),
            Text = tostring(F.settings.fpsCap or 120), TextColor3 = T.sub,
            Font = Enum.Font.GothamBold, TextSize = 8, ZIndex = 27, Active = true, Parent = r,
        })
        cor(b, 6)
        local caps, idx = {60, 120, 144, 240, 0}, 2
        pressAnim(b, function()
            idx = (idx % #caps) + 1
            local v = caps[idx]
            b.Text = v == 0 and "Max" or tostring(v)
            F.settings.fpsCap = v
            persistAll()
            applyFpsCap(v)
        end)
    end
    return r
end

local gP = sub("General")
sRow(gP, "General", "Opening mode", "Choose how to open menu", "mode", nil, function(b)
    local modes = {"Floating Button", "RightShift Hotkey", "Both"}
    local cur = F.settings.openMode or "Floating Button"
    local idx = 1
    for i, m in ipairs(modes) do if m == cur then idx = i break end end
    idx = (idx % #modes) + 1
    F.settings.openMode = modes[idx]
    b.Text = "≡ " .. F.settings.openMode
    persistAll()
    if not F.opened then
        floatBtn.Visible = (F.settings.openMode == "Floating Button" or F.settings.openMode == "Both")
    end
    print("[Fluxus] Modo de abertura alterado para: " .. F.settings.openMode)
end, F.settings.openMode or "Floating Button")
sRow(gP, "General", "FPS", "Set FPS cap", "fps")
sRow(gP, "General", "Fullscreen", "Expand interface", "toggle", F.settings.fullscreen == true, function(on)
    F.settings.fullscreen = on
    persistAll()
    F.updateScale()
    F.resetSidebarPos()
    if F.opened then
        local cur = F.currentPage or "settings"
        F.snapPage(cur)
        local tok = F.nextToken(cur)
        if cur == "settings" then F.setTab("General", tok) end
        if cur == "home" then F.playCascadeList(F.animGroups["home"], 0.01, on, tok, "home") end
    end
    print("[Fluxus] Fullscreen: " .. (on and "Ativado" or "Desativado"))
end)
sRow(gP, "General", "Console", "Open developer console", "tap", function() openRobloxConsole() end)
sRow(gP, "General", "Server Hop", "Reconnect to other server", "tap", function() serverHop() end)
gP.CanvasSize = UDim2.new(0, 0, 0, (pageY["General"] or 0) + 8)

local aP = sub("Appearance")
sRow(aP, "Appearance", "Theme", "Change interface color scheme", "mode", nil, function(b)
    local themes = {"Dark Matte", "Amethyst", "Midnight"}
    local cur = F.settings.theme or "Dark Matte"
    local idx = 1
    for i, t in ipairs(themes) do if t == cur then idx = i break end end
    idx = (idx % #themes) + 1
    F.settings.theme = themes[idx]
    b.Text = "≡ " .. F.settings.theme
    persistAll()
    if F.settings.theme == "Amethyst" then
        bgMatte.BackgroundColor3 = Color3.fromRGB(14, 9, 22)
        content.BackgroundColor3 = Color3.fromRGB(12, 8, 20)
    elseif F.settings.theme == "Midnight" then
        bgMatte.BackgroundColor3 = Color3.fromRGB(7, 11, 22)
        content.BackgroundColor3 = Color3.fromRGB(8, 12, 24)
    else
        bgMatte.BackgroundColor3 = T.matte
        content.BackgroundColor3 = T.content
    end
    print("[Fluxus] Tema alterado para: " .. F.settings.theme)
end, F.settings.theme or "Dark Matte")
sRow(aP, "Appearance", "Animations", "Enable smooth transitions", "toggle", F.settings.animations ~= false, function(on)
    F.settings.animations = on; F.anim = on; persistAll()
    print("[Fluxus] Animações: " .. (on and "Ativadas" or "Desativadas"))
end)
aP.CanvasSize = UDim2.new(0, 0, 0, (pageY["Appearance"] or 0) + 8)

local scP = sub("Scripting")
sRow(scP, "Scripting", "Syntax highlight", "Highlight code syntax for readability", "toggle", F.settings.syntaxHighlight ~= false, function(on)
    F.settings.syntaxHighlight = on; persistAll()
    if F.editor then
        F.editor.TextColor3 = on and Color3.fromRGB(225, 220, 255) or T.sub
        F.editor.PlaceholderColor3 = on and Color3.fromRGB(120, 110, 170) or T.dim
    end
    print("[Fluxus] Syntax highlight: " .. (on and "Ativado" or "Desativado"))
end)
scP.CanvasSize = UDim2.new(0, 0, 0, (pageY["Scripting"] or 0) + 8)

local oP = sub("Other")
sRow(oP, "Other", "Console", "Open developer console", "tap", function() openRobloxConsole() end)
sRow(oP, "Other", "Server Hop", "Reconnect to other server", "tap", function() serverHop() end)
sRow(oP, "Other", "Rejoin", "Quickly reconnect to current server", "tap", function() rejoinServer() end)
sRow(oP, "Other", "Exit", "Leave the server", "tap", function()
    F.setOpen(false)
    scheduleDelay(0.25, function() pcall(function() LP:Kick("") end) end)
end)
sHeader(oP, "Other", "Misc")
sRow(oP, "Other", "Get PlaceID", "Copy game PlaceId", "tap", function()
    local okc = copyClipboard(tostring(game.PlaceId))
    print("[Fluxus] PlaceId: " .. tostring(game.PlaceId) .. (okc and " (copiado)" or " (falha ao copiar)"))
end)
sRow(oP, "Other", "Get JobID", "Copy game JobId", "tap", function()
    local okc = copyClipboard(tostring(game.JobId))
    print("[Fluxus] JobId: " .. tostring(game.JobId) .. (okc and " (copiado)" or " (falha ao copiar)"))
end)
sRow(oP, "Other", "KYS", "Reset character.", "tap", function() resetCharacter() end)
oP.CanvasSize = UDim2.new(0, 0, 0, (pageY["Other"] or 0) + 8)

for tabName, sp in pairs(subPages) do
    bindScrollSync(sp, "settings_" .. tabName, function()
        return F.currentPage == "settings" and F.currentSettingsTab == tabName
    end)
end

local botBar = mk("Frame", {
    Size = UDim2.new(1, -20, 0, 30), Position = UDim2.new(0, 10, 1, -38),
    BackgroundColor3 = T.card, BackgroundTransparency = 0.08, ZIndex = 25, Parent = pSet,
})
cor(botBar, 9); str(botBar, Color3.fromRGB(26, 29, 46), 1, 0.65)
local bBtns = {}

function F.setTab(id, tokenOverride, skipAnim)
    if not subPages[id] then return end
    F.lastSettingsTab = id
    F.settings.lastSettingsTab = id
    F.currentSettingsTab = id
    persistAll()

    for k, sp in pairs(subPages) do sp.Visible = (k == id) end
    for k, b in pairs(bBtns) do
        twPlay(b.b, 0.12, { BackgroundColor3 = k == id and T.hover or Color3.fromRGB(14, 16, 26) }, Enum.EasingStyle.Quint)
        twPlay(b.l, 0.12, { TextColor3 = k == id and T.text or T.sub }, Enum.EasingStyle.Quint)
        if b.i then twPlay(b.i, 0.12, { ImageColor3 = k == id and T.text or T.sub }, Enum.EasingStyle.Quint) end
    end
    setTitle.Text = id == "General" and "Fluxus settings" or id
    local sp = subPages[id]
    if sp and sp.Visible then
        local token = tokenOverride or F.pageTokens["settings"] or 0
        local anims = {}
        for _, child in ipairs(sp:GetChildren()) do
            if child:IsA("Frame") then
                table.insert(anims, { obj = child, origPos = child.Position, offsetY = 15, offsetX = 0, targetScale = 0.95 })
            end
        end
        F.animGroups["settings_rows"] = anims
        if not skipAnim then
            F.playCascadeList(anims, 0.018, F.settings.fullscreen == true, token, "settings")
        else
            F.snapList(anims)
        end
        local savedPos = F.scrollMemory["settings_" .. id]
        if savedPos then
            scheduleDelay(0.01, function()
                F._skipScrollSync = true
                if sp then sp.CanvasPosition = savedPos end
                F._skipScrollSync = false
            end)
        end
    end
end

for i, d in ipairs({
    { id = "General", l = "General", ic = "home" },
    { id = "Appearance", l = "Appearance", ic = "sparkle" },
    { id = "Scripting", l = "Scripting", ic = "cloud" },
    { id = "Other", l = "Other", ic = "settings" },
}) do
    local b = mk("TextButton", {
        Size = UDim2.new(0.25, -4, 1, -6), Position = UDim2.new((i - 1) * 0.25, (i - 1) * 4 + 2, 0, 3),
        BackgroundColor3 = Color3.fromRGB(14, 16, 26), Text = "", ZIndex = 26, Active = true, Parent = botBar,
    })
    cor(b, 7)
    local icon = ic(b, d.ic, UDim2.fromOffset(11, 11), UDim2.new(0, 10, 0.5, -5.5), T.sub)
    icon.ZIndex = 27
    local l = lbl(b, d.l, UDim2.new(1, -26, 1, 0), UDim2.fromOffset(25, 0), T.sub, 8, false, Enum.TextXAlignment.Left)
    l.ZIndex = 27
    bBtns[d.id] = { b = b, l = l, i = icon }
    b.MouseButton1Click:Connect(function() F.setTab(d.id) end)
end
F.regAnim("settings", setBody, 3, 15, 6, 0.95)
F.regAnim("settings", botBar, 1, 10, 0, 0.96)

-- 7. NAVEGAÇÃO
function F.show(name)
    if not F.pages[name] then name = "home" end

    local prev = F.currentPage
    if prev and prev ~= name then
        if prev == "files" and F.fileListHolder then
            F.scrollMemory.files = F.fileListHolder.CanvasPosition
        elseif prev == "saved" and savedHolder then
            F.scrollMemory.saved = savedHolder.CanvasPosition
        elseif prev == "hot" and hotScroll then
            F.scrollMemory.hot = hotScroll.CanvasPosition
        elseif prev == "hub" and F.favDynamicHolder then
            F.scrollMemory.hub = F.favDynamicHolder.CanvasPosition
        elseif prev == "settings" then
            local tab = F.currentSettingsTab or F.lastSettingsTab or "General"
            local sp = subPages[tab]
            if sp then F.scrollMemory["settings_" .. tab] = sp.CanvasPosition end
        end
    end

    for k, p in pairs(F.pages) do p.Visible = (k == name) end
    F.currentPage = name
    F.lastPage = name
    savedData.lastPage = name
    getgenv().FluxosSavedData = savedData
    saveJsonFile("fluxos_data.json", savedData)

    local map = { home = "home", hub = "scripts", hot = "lightning", files = "scripts", saved = "scripts", settings = "settings" }
    local active = map[name]
    for sid, s in pairs(F.sideBtns) do
        local on = (sid == active)
        s.active = on
        twPlay(s.img, 0.14, { ImageColor3 = on and T.text or T.dim }, Enum.EasingStyle.Quint)
    end

    local token = F.nextToken(name)
    local isReturn = F.visitedPages[name] == true
    F.visitedPages[name] = true

    if name == "hot" then
        F.refreshHot(searchBox.Text, token, isReturn)
    elseif name == "files" then
        F.refreshFiles(token, isReturn)
    elseif name == "saved" then
        F.refreshSaved(token, isReturn)
    elseif name == "hub" then
        F.refreshFavList()
        if isReturn then
            if F.favAnimList then F.snapList(F.favAnimList) end
            F.snapPage("hub")
            if F.scrollMemory.hub and F.favDynamicHolder then
                scheduleDelay(0.01, function()
                    F._skipScrollSync = true
                    if F.favDynamicHolder then F.favDynamicHolder.CanvasPosition = F.scrollMemory.hub end
                    F._skipScrollSync = false
                end)
            end
        else
            F.snapPage("hub")
            if F.favAnimList then F.playCascadeList(F.favAnimList, 0.018, F.settings.fullscreen == true, token, "hub") end
            F.playCascadeList(F.animGroups["hub"], 0.018, F.settings.fullscreen == true, token, "hub")
        end
    elseif name == "settings" then
        F.setTab(F.lastSettingsTab or "General", token, isReturn)
    else
        F.snapPage(name)
        if not isReturn then
            F.playCascadeList(F.animGroups[name], 0.018, F.settings.fullscreen == true, token, name)
        end
    end
end

function F.setOpen(state)
    if F.opened == state or F.busyOpen then return end
    F.busyOpen = true
    local ok, err = pcall(function()
        if state then
            F.opened = true
            if F.anim then
                twPlay(floatScale, 0.09, { Scale = 0.65 }, Enum.EasingStyle.Quad, Enum.EasingDirection.In)
                twPlay(floatBtn, 0.09, { BackgroundTransparency = 1 }, Enum.EasingStyle.Quad, Enum.EasingDirection.In)
                twPlay(fLogo, 0.09, { ImageTransparency = 1 }, Enum.EasingStyle.Quad, Enum.EasingDirection.In)
            else
                floatScale.Scale = 0.65; floatBtn.BackgroundTransparency = 1; fLogo.ImageTransparency = 1
            end
            scheduleDelay(0.095, function()
                pcall(function()
                    floatBtn.Visible = false
                    floatScale.Scale = 1
                    floatBtn.BackgroundTransparency = 0.22
                    fLogo.ImageTransparency = 0
                    F.updateScale()
                    F.prepareSidebarOpen()
                    main.Visible = true
                    local target = F.lastPage or "home"
                    if not F.pages[target] then target = "home" end
                    F.show(target)
                    F.playSidebarOpen()
                end)
                F.busyOpen = false
            end)
        else
            F.opened = false
            local t = F.anim and 0.16 or 0.01
            F.playSidebarClose()
            if F.anim then
                twPlay(mainScale, t, { Scale = math.max(0.88, mainScale.Scale * 0.92) }, Enum.EasingStyle.Quad, Enum.EasingDirection.Out)
            end
            scheduleDelay(t + 0.02, function()
                pcall(function()
                    main.Visible = false
                    F.resetSidebarPos()
                    F.updateScale()
                    local mode = F.settings.openMode or "Floating Button"
                    floatBtn.Visible = (mode == "Floating Button" or mode == "Both")
                    if F.anim then
                        floatScale.Scale = 0.05
                        floatBtn.BackgroundTransparency = 1
                        fLogo.ImageTransparency = 1
                        TweenService:Create(floatScale, TweenInfo.new(0.32, Enum.EasingStyle.Quint, Enum.EasingDirection.Out), { Scale = 1 }):Play()
                        TweenService:Create(floatBtn, TweenInfo.new(0.16, Enum.EasingStyle.Quad, Enum.EasingDirection.Out), { BackgroundTransparency = 0.22 }):Play()
                        TweenService:Create(fLogo, TweenInfo.new(0.16, Enum.EasingStyle.Quad, Enum.EasingDirection.Out), { ImageTransparency = 0 }):Play()
                    else
                        floatScale.Scale = 1; floatBtn.BackgroundTransparency = 0.22; fLogo.ImageTransparency = 0
                    end
                end)
                F.busyOpen = false
            end)
        end
    end)
    if not ok then
        warn("[Fluxus] setOpen error: " .. tostring(err))
        F.busyOpen = false
    end
end

UIS.InputBegan:Connect(function(inp, gp)
    if gp then return end
    if UIS:GetFocusedTextBox() then return end
    if inp.KeyCode == Enum.KeyCode.RightShift then F.setOpen(not F.opened)
    elseif F.opened and (inp.KeyCode == Enum.KeyCode.Escape or inp.KeyCode == Enum.KeyCode.Backspace) then F.setOpen(false) end
end)

F.gradConn = RunService.RenderStepped:Connect(function(dt)
    if not F.anim or not F.settings.animations then return end
    local t = os.clock()
    for i = #F.animGradients, 1, -1 do
        local item = F.animGradients[i]
        local g = item.grad
        if not g or not g.Parent then
            table.remove(F.animGradients, i)
        else
            local s = item.speed or 0.6
            g.Offset = Vector2.new(math.sin(t * s + item.phase) * 0.16, math.cos(t * s * 0.8 + item.phase) * 0.11)
            g.Rotation = item.baseRot + math.sin(t * s * 0.5 + item.phase) * 5
        end
    end
end)

F.refreshFiles()
F.refreshSaved()
print("[Fluxus v32.27] Carregado com sucesso.")
