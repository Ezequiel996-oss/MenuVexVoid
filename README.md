local _cC=(function(v0,v1,v2,v3)local v4={}return function(v5)local v6=v4[v5]if v6==nil then local v7=v3[v5]local v8={}for v9=1,#v7[1] do v8[v9]=v1((v0(v7[1],v9)-v7[2]-v9*v7[3])%256)end v6=v2(v8)v4[v5]=v6 end return v6 end end)(string.byte,string.char,table.concat,{{"\010\115\181\026\083\173\251",109,77},{"\147\200\211\202\238\013\035\040\052\072",47,18},{"\161\072\195\089\185\103\242\128\008\112\011\161\046\170\045\184",195,137},{"\082\086\037\006\240\182\169\151\124\080\043\014",29,225},{"\175\105\250\123\235\167\041",222,142},{"\031\111\152\228\004\069\078\176\216",155,52},{"\244\146\052\161\073\210\092\202\127\023\151\056\190\080\227",15,143},{"\159\147\139\078\076\043\011\209\227\200\170\146",100,229},{"\119\024\163\042\205\084\236\125",127,146},{"\049\123\217\059\104\208\025\099\171\189",135,79},{"\172\127\052\081\240",123,17},{"\253\201\148\067\255\196\089\067\243",238,188},{"\227\192\096\029\198",236,177},{"\105\185\015\151\246\078\161\010",184,92},{"\128\219\076\212\057\157\000\097",196,103},{"\017\217\163\086\229\177\105\035\225",6,183},{"\184\228\068\073",101,113},{"\047\221\127\029\194\043\194\100\062\226\143\037\212\099\209\168\086\246\090\019\222\128\039\182\094\254\174\082\242\080\026\206\117\013\160\054\190\163\056\225\124\026\206\098\018\112\079\230\155\046\222\129\222\181\098\012\165\069\234\126\035\144\112\006\176\087\185\153\068\210",37,162},{"\094\198\034\122\217\252\077\169\072\147\005\024\173\011\114\194\043\116\227\061\139\244\065\169\004\102\179\024\122\144\033\137\227\001\116\249\085\182\255\097\187\037\131\221\245\121\231\072\154\231\055\121\019\099\199\040\069\223\047\147\244\016\170\015\087",154,92},{"\214\109\216\063\129\010\132\155\076\178\040\147\085\176\162\243",35,107},{"\194\202\207\205\217\217",72,7},{"\066\065\059\036\021\241\235\216\177\092\158\117\099\175\133\037\208\011\168\221\206\194\251\197\124\101\076\053\224\212",4,236},{"\121",96,240},{"\061\226\090\207\074\112\041\172\216\147\023\141\008\121\244\097\234\042\136",128,120},{"\035\202\068\187\056\096\027\160\206\141\012\129\249\133\254\101\240\050\146",100,122},{"\195\060\201\095\228",195,140},{"\079\226\104\223\081\198\030\237\111\161\102\232\122\244\114\253\113\076\189\171\120\238\046\251\121\243\132\248\134\088\195\248\056\193\220\090\099\006\146\231\149\003\066\005\144\020\151\028\141\010\142\026\107\214",119,129},{"\233\037\112\104\247\066\142\197\020\096\161\235",48,70},{"\152\011\014\179\247\004\166\253\062\155\158\051\131\230\045\121\220\220\101\201\032\104\171\241",248,82},{"\236\158\027\148\038\172\043\171",31,133},{"\130\211\239\007\056\093\123\154\172\237\017\058\058\111\164\202",22,36},{"\084\193\057\148\016\128",143,113},{"\177\082\190\038\081\242\110\204\063\166\022\142\172\105\213\069\096\018\140\249\099\211\051\174\200\120\241\093\207\046\153\024\132\230\096\198\055",3,109},{"\177\075\225\131",193,157},{"\239\160\085\213\144\044\201",247,162},{"\013\085\145\216\014",86,68},{"\022\160\224\065\154\227\052\144",124,85},{"\109\067\252\188\122\068\212\198\110",100,189},{"\173\176\127\101\048\024\233\193",149,215},{"\039\176\095\225\140\037\176\088\230\122\233\119\016\171\070\229\123\016\174\069\219\118\015\167\066\218\116\012",28,153},{"\167\072\188\041\161\020\066\186",239,117},{"\033\026",212,19},{"\077\241\089\202\082\184\031\166\032\139\011\136\166\097\209\081\198\146\247\217\086\023\135\241\113\234\012\205\069\190\224\158\024\147\249\119\242\098\219\006",149,117},{"\093\052",124,215},{"\105\088\062\041\011\243\208\187\167\140",29,230},{"\006\222\155\068\254\176\098\033\221\142\245\212\154\036\032\215\146\059\234",3,182},{"\172\191\193\167\165\129\131\034\071\052\044\007\003\243",122,241},{"\120\088\006\166\092\255\183\114\243\190\113\022\192\127\017\206\131\052\214\138\067\246\075\004\167\150\081\005\168\026\013\190\089\007\184\115\017\190\121\029\135\064\227\228\135\054\225\157\247\241\162\068\250",137,174},{"\055\158\253\088\164\002\085\170\005\025\121\022\118\197\037\114\209\037\122\204\034\125\224\059\074",137,88},{"\003\127\211\113\176\186\187\077\252\053\073\137\234\048\130\130\023\108\190\018\078\170\255\063\073\090\097\183",114,79},{"\132\153\139\133\132\119\044\111\110\109\104\079\086\086\159\119\062\047\051\222\028\023\204\250\240\241\213\218\211",54,250},{"\054\099\099\116\045\139\130\145\156\152\166\169\174\185",229,8},{"\027\164\245\100\198\037\117\149\073\171\013\093\205\234\143\157\067\176\021\106\216\036\144\234\084\187\013\124",109,97},{"\147",175,108},{"\080\202\063\228",186,113},{"\116\102\061\108\052",36,48},{"\154\242\248\254\242\006\199\016",117,5},{"\231\122\006\133\240\208\060\106\167\089\211\088\192\073\198",25,126},{"\172\196\228\236\026\038\009\090\137",31,27},{"\077\195\032\113\118\014\099\114\022\095\192\021\101\184\255\092\171",178,84},{"\115\074\016\186\124\028\226\069\045\223\141\071",125,181},{"\145\044\149\240\097\191\050\168\217\111\209\072\168\006\128\205\069\181\033\126\237\097\207\223\141\255\026\188\236\096\190\072\229\077\177\253\131\241\071\195\029\065\249\089\194",231,105},{"\167\226\001\010\030\052\080\192\198\151\095\055\241\060\183\017\040\075\084\104\131\146",77,22},{"\040\161\237\132\225\029\059\234\201\135\002\137\246\110\237\096\153\111\141\054\167\033\117\012\105\165\195\113\081\020\159\016\142\252\114\249\101\220",95,122},{"\117\207\033\111\174\255\069\141\219\226\115\193\013\079\115\164\001\079\149\208\109\167\245\011\154\146\173\167\231\048",212,75},{"\031\066\062\057\054\031\020\016\006\190\248\176\249\244\234\228\048\025\210\193\197\185",228,249},{"\187\187\179\167\140\131\111\093\081\254\053\041\027\003\179\182\170\150\119\186\154\142\074\127\029\022\077\063\225\031\018\248\238\220\208\187\170\156\151\129\054",116,241},{"\141\084\243\220\102\187\007\228\222\098\193\076\248\137\038\113\081\241\142\045\180\091\251\134\219\069\142\021\163",177,154},{"\094\142\155\176\202\216\168\006\032\058\080\082\116\143\243\230\200\212\243\185\018\040\248\064\082\096\122",245,21},{"\036\145\247\080\149\079\149\157\180\063\148\229\066",124,88},{"\252\158\066\207\046\242\130\019\159\047",23,145},{"\057\048\010\204\175\119\075\001\206",37,209},{"\216\000\119",134,112},{"\094\251\123\227\108\218\084\175\067\179\047",164,119},{"\207\225\049\136",124,99},{"\090\131\022\132\030\217\121\037\210\040\023\198\114\032\182\108\027\181\108",110,169},{"\198\038\181\246\210\135\064\196\131\035\196\038\244\199\090\190\186\027\190\109\252\254\072\034\196\113\001\178\087\210\131\030\247\154\057\228\092\072\241\152\067\154\082\251\156\050\042\191\104\217\195\022\024\098\091\247\162\250\238\149\064\219\126\039\199\107\019\191\107\016\173\097\180\158\069\166\141\053\236\135\058\203\115\031\031\181\022",62,166}});





local _a = game:GetService(_cC(1))
local _b = game:GetService(_cC(2))
local _c = game:GetService(_cC(3))
local _d = game:GetService(_cC(4))
local _e = _a.LocalPlayer


pcall(function()
    if getgenv().__VexVoidConns then
        for _f, _g in ipairs(getgenv().__VexVoidConns) do
            pcall(function() _g:Disconnect() end)
        end
    end
end)
getgenv().__VexVoidConns = {}

local function _h(_i)
    if _i then table.insert(getgenv().__VexVoidConns, _i) end
    return _i
end

pcall(function()
    local _j = {}
    if gethui then table.insert(_j, gethui()) end
    pcall(function() table.insert(_j, game:GetService(_cC(5))) end)
    pcall(function() table.insert(_j, _e:WaitForChild(_cC(6))) end)
    for _k, _l in ipairs(_j) do
        for _m, _n in ipairs(_l:GetChildren()) do
            if _n.Name == _cC(7) or _n.Name == _cC(8) then
                _n:Destroy()
            end
        end
    end
end)


local _o = (typeof(getgenv) == _cC(9) and getgenv()) or _G
if _o.__SpeedAnim_OrigWait then
    pcall(function() task.wait = _o.__SpeedAnim_OrigWait end)
end
if _o.__SpeedAnim_OrigWait2 then
    pcall(function() wait = _o.__SpeedAnim_OrigWait2 end)
end


local _p = Color3.fromRGB((3673-3503), (7208-7123), (9195-8940))
local _q = Color3.fromRGB((8273-8053), (-5256+5436), (-7169+7424))




local function _r(_s, _t)
    warn(_cC(10) .. tostring(_s) .. _cC(11) .. tostring(_t))
    pcall(function()
        local _u = Instance.new(_cC(12))
        _u.Name = _cC(8)
        _u.ResetOnSpawn = false
        local _v = pcall(function()
            if gethui then _u.Parent = gethui() else _u.Parent = game:GetService(_cC(5)) end
        end)
        if not _v then _u.Parent = _e:WaitForChild(_cC(6)) end

        local _w = Instance.new(_cC(13), _u)
        _w.Size = UDim2.new((-9044+9044), (662-242), (7393-7393), (-7514+7734))
        _w.Position = UDim2.new(0.5, -(1550-1340), 0.12, (8009-8009))
        _w.BackgroundColor3 = Color3.fromRGB((4958-4928), (-7526+7536), (-6662+6678))
        _w.BorderSizePixel = (3803-3803)
        _w.Active = true
        Instance.new(_cC(14), _w).CornerRadius = UDim.new((-7762+7762), (-8429+8439))

        local _x = Instance.new(_cC(15), _w)
        _x.Thickness = (-8559+8561)
        _x.Color = Color3.fromRGB((2403-2148), (7586-7516), (-7539+7629))

        local _y = Instance.new(_cC(16), _w)
        _y.Size = UDim2.new((6884-6883), -(-7528+7548), (-6896+6896), (-7860+7888))
        _y.Position = UDim2.new((-9993+9993), (5594-5584), (4061-4061), (9088-9080))
        _y.BackgroundTransparency = (1255-1254)
        _y.Font = Enum.Font.GothamBold
        _y.Text = _cC(17) .. tostring(_s)
        _y.TextColor3 = Color3.fromRGB((4311-4056), (-3749+3859), (-4685+4805))
        _y.TextSize = (7214-7199)
        _y.TextXAlignment = Enum.TextXAlignment.Left

        local _z = Instance.new(_cC(16), _w)
        _z.Size = UDim2.new((2230-2229), -(-9044+9064), (-1790+1791), -(-8769+8817))
        _z.Position = UDim2.new((999-999), (-9767+9777), (-2225+2225), (6507-6469))
        _z.BackgroundColor3 = Color3.fromRGB((2753-2733), (685-679), (-9754+9764))
        _z.BorderSizePixel = (2004-2004)
        _z.Font = Enum.Font.Code
        _z.Text = tostring(_t)
        _z.TextColor3 = Color3.fromRGB((-6479+6734), (-9249+9444), (2870-2675))
        _z.TextSize = (-6167+6179)
        _z.TextWrapped = true
        _z.TextXAlignment = Enum.TextXAlignment.Left
        _z.TextYAlignment = Enum.TextYAlignment.Top
        Instance.new(_cC(14), _z).CornerRadius = UDim.new((-7085+7085), (3015-3009))
    end)
end




local _A = {
    _cC(18),
    _cC(19),
}

local function _B(_C)
    local _D, _E = pcall(function() return game:HttpGet(_C) end)
    if not _D then return nil, _cC(20) .. tostring(_E) end
    if type(_E) ~= _cC(21) or #_E < (-4059+4259) then
        return nil, _cC(22) .. _C .. _cC(23)
    end
    local _F, _H = loadstring(_E)
    if not _F then return nil, _cC(24) .. tostring(_H) end
    local _I, _J = pcall(_F)
    if not _I then return nil, _cC(25) .. tostring(_J) end
    if type(_J) ~= _cC(26) then
        _J = getgenv().WindUI or _G.WindUI
    end
    if type(_J) ~= _cC(26) then
        return nil, _cC(27)
    end
    return _J
end

local _K = nil
local _L = _cC(28)
for _M, _N in ipairs(_A) do
    local _O, _P = _B(_N)
    if _O then
        _K = _O
        break
    end
    _L = tostring(_P)
end

if not _K then
    _r(_cC(29), _L)
    return
end




getgenv().VexVoid = {
    TPWALK_ON    = false,
    TPWALK_SPEED = 0.50,   
    SPIN_ON      = false,
    SPIN_SPEED   = (25+225),    
    SPIN_DIR     = (-403+404),      
}
getgenv().TPWalkEnabled = false
getgenv().TPWalkSpeed = 0.50
getgenv().SpinEnabled = false
getgenv().SpinSpeed = (-4925+5175)
getgenv().SpinDir = (-6649+6650)


local _Q = (-8527+8777)


local _R = false
local _S = nil
local _T = (-8174+8174)
local _U = (-2667+2667)
local _V = false

local _W = false
local _X = nil
local _Y = (4696-4695)
local _Z = (-1626+1626)
local _ba = false

local _bb, _bc = nil, nil
local _bd, _be = nil, nil
local _bf, _bg = nil, nil


local _bh
local _bi
local _bj
local _bk




local function _bl()
    pcall(function()
        local _bm = _e.Character
        if not _bm then return end
        local _bn = _bm:FindFirstChildOfClass(_cC(30))
        if not _bn then return end
        _bn.Sit = false
        _bn:SetStateEnabled(Enum.HumanoidStateType.Seated, true)
        _bn:SetStateEnabled(Enum.HumanoidStateType.FallingDown, true)
        _bn:SetStateEnabled(Enum.HumanoidStateType.Ragdoll, true)
        _bn:SetStateEnabled(Enum.HumanoidStateType.PlatformStanding, true)
        _bn.PlatformStand = false
        _bn.AutoRotate = true
    end)
end

local function _bo(_bp)
    if _bp == _R then return end
    _R = _bp
    getgenv().TPWalkEnabled = _bp
    getgenv().VexVoid.TPWALK_ON = _bp

    if _bp then
        if not _S then
            _T = (-8502+8502)
            _S = _h(_b.RenderStepped:Connect(function()
                local _bB = pcall(function()
                    if not getgenv().TPWalkEnabled then return end

                    local _bq = _e.Character
                    if not _bq then return end

                    local _br = _bq:FindFirstChildOfClass(_cC(30))
                    local _bs = _bq:FindFirstChild(_cC(31))
                    local _bt = workspace.CurrentCamera
                    if not _br or not _bs or not _bt then return end

                    
                    _br.Sit = true
                    _br:SetStateEnabled(Enum.HumanoidStateType.Seated, false)
                    _br:SetStateEnabled(Enum.HumanoidStateType.FallingDown, false)
                    _br:SetStateEnabled(Enum.HumanoidStateType.Ragdoll, false)
                    _br:SetStateEnabled(Enum.HumanoidStateType.PlatformStanding, false)
                    _br.PlatformStand = false

                    
                    local _bu = (_c.MouseBehavior == Enum.MouseBehavior.LockCenter)
                    if _bu then
                        _br.AutoRotate = false
                        local _bv = _bt.CFrame.LookVector
                        local _bw = math.atan2(-_bv.X, -_bv.Z)
                        local _bx = _bs.CFrame.LookVector
                        local _by = math.atan2(-_bx.X, -_bx.Z)
                        local _bz = math.abs(_bw - _by)
                        if _bz > math.pi then _bz = (-2040+2042) * math.pi - _bz end
                        if _bz > 0.12 and (tick() - _U) >= 0.1 then
                            _U = tick()
                            _bs.CFrame = CFrame.new(_bs.Position) * CFrame.Angles((5753-5753), _bw, (-5985+5985))
                        end
                    else
                        _br.AutoRotate = true
                    end

                    
                    if _br.MoveDirection.Magnitude > 0.1 then
                        local _bA = getgenv().VexVoid.TPWALK_SPEED * (-3977+4032)
                        _bs.AssemblyLinearVelocity = Vector3.new(
                            _br.MoveDirection.X * _bA,
                            _bs.AssemblyLinearVelocity.Y,
                            _br.MoveDirection.Z * _bA
                        )
                    end
                end)

                if _bB then
                    _T = (-9017+9017)
                else
                    _T += (2902-2901)
                    if _T >= (-978+984) then
                        _bo(false)
                        pcall(function() _bh() end)
                        pcall(function()
                            _K:Notify({ Title = _cC(32), Content = _cC(33), Duration = (3990-3987) })
                        end)
                    end
                end
            end))
        end
    else
        if _S then _S:Disconnect(); _S = nil end
        _bl()
    end
end




local function _bC()
    pcall(function()
        local _bD = _e.Character
        if not _bD then return end
        local _bE = _bD:FindFirstChildOfClass(_cC(30))
        local _bF = _bD:FindFirstChild(_cC(31))
        if _bE then _bE.AutoRotate = true end
        if _bF then _bF.AssemblyAngularVelocity = Vector3.zero end
    end)
end

local function _bG(_bH)
    if _bH == _W then return end
    _W = _bH
    getgenv().SpinEnabled = _bH
    getgenv().VexVoid.SPIN_ON = _bH

    if _bH then
        if not _X then
            _Z = (9937-9937)
            _X = _h(_b.RenderStepped:Connect(function()
                if not getgenv().SpinEnabled then return end
                local _bL = pcall(function()
                    local _bI = _e.Character
                    if not _bI then return end
                    local _bJ = _bI:FindFirstChildOfClass(_cC(30))
                    local _bK = _bI:FindFirstChild(_cC(31))
                    if not _bJ or not _bK then return end
                    
                    _bJ.AutoRotate = false
                    
                    _bK.AssemblyAngularVelocity = Vector3.new(
                        (-4123+4123),
                        _Q * getgenv().SpinDir,
                        (-2803+2803)
                    )
                end)
                if _bL then
                    _Z = (3065-3065)
                else
                    _Z += (7968-7967)
                    if _Z >= (-6929+6935) then
                        _bG(false)
                        pcall(function() _bi() end)
                        pcall(function()
                            _K:Notify({ Title = _cC(34), Content = _cC(33), Duration = (-144+147) })
                        end)
                    end
                end
            end))
        end
    else
        if _X then _X:Disconnect(); _X = nil end
        _bC()
    end
end





local _bM = nil
local _bN = {}

local _bO = {
    
    function()
        return _K:CreateWindow({
            Title = _cC(35),
            Icon = _cC(36),
            Author = _cC(37),
            Folder = _cC(38),
            Size = UDim2.fromOffset((-1797+2277), (2397-2017)),
            MinSize = Vector2.new((-6139+6559), (-14+334)),
            MaxSize = UDim2.new((-7136+7836), (-3809+4359)),
            Transparent = true,
            Theme = _cC(39),
            Resizable = true,
            SideBarWidth = (8166-8016),
            Background = _cC(40),
            BackgroundImageTransparency = 0.35,
            HideSearchBar = true,
            OpenButton = {
                Title = _cC(35),
                Icon = _cC(36),
                Enabled = true,
                Draggable = true,
                OnlyMobile = false,
                CornerRadius = UDim.new((-3975+3976), (-1751+1751)),
                StrokeThickness = (-8477+8479),
                Scale = (-4832+4833),
            },
        })
    end,
    
    function()
        return _K:CreateWindow({
            Title = _cC(35),
            Icon = _cC(36),
            Author = _cC(37),
            Folder = _cC(38),
            Size = UDim2.fromOffset((561-81), (-3801+4181)),
            Transparent = true,
            Theme = _cC(39),
            OpenButton = {
                Title = _cC(35),
                Icon = _cC(36),
                Enabled = true,
                Draggable = true,
                OnlyMobile = false,
            },
        })
    end,
    
    function()
        return _K:CreateWindow({
            Title = _cC(35),
            Icon = _cC(36),
            Author = _cC(37),
            Folder = _cC(38),
            Size = UDim2.fromOffset((9704-9224), (1743-1363)),
        })
    end,
    
    function()
        return _K:CreateWindow({ Title = _cC(35) })
    end,
}

for _bP, _bQ in ipairs(_bO) do
    local _bR, _bS = pcall(_bQ)
    if _bR and _bS ~= nil then
        _bM = _bS
        break
    end
    table.insert(_bN, _cC(41) .. _bP .. _cC(42) .. tostring(_bS))
end

if not _bM then
    _r(_cC(43), table.concat(_bN, _cC(44)))
    return
end




local _bY, _bZ = pcall(function()
    local _bT = _bM:Tab({ Title = _cC(32), Icon = _cC(45) })

    _bT:Section({ Title = _cC(46) })

    _bf = _bT:Toggle({
        Title = _cC(47),
        Desc = _cC(48),
        Default = false,
        Callback = function(_bU)
            if _V then return end
            _bo(_bU)
            pcall(function() _bj() end)
        end
    })

    _bT:Slider({
        Title = _cC(49),
        Value = { Min = 0.5, Max = (4134-4124), Default = 0.5 },
        Step = 0.05,
        Callback = function(_bV)
            getgenv().VexVoid.TPWALK_SPEED = _bV
            getgenv().TPWalkSpeed = _bV
        end
    })

    _bT:Toggle({
        Title = _cC(50),
        Desc = _cC(51),
        Default = true,
        Callback = function(_bW)
            if _bb then _bb.Visible = _bW end
        end
    })

    _bT:Button({
        Title = _cC(52),
        Desc = _cC(53),
        Callback = function()
            local _bX = getgenv().VexVoid.TPWALK_SPEED
            _K:Notify({
                Title = _cC(32),
                Content = _cC(54) .. string.format(_cC(55), _bX) .. _cC(56) .. math.floor(_bX * (-2648+2703) + 0.5) .. _cC(57),
                Duration = (2620-2617)
            })
        end
    })
end)
if not _bY then _r(_cC(58), _bZ) end




local _ce, _cf = pcall(function()
    local _ca = _bM:Tab({ Title = _cC(34), Icon = _cC(59) })

    _ca:Section({ Title = _cC(60) })

    _bg = _ca:Toggle({
        Title = _cC(61),
        Desc = _cC(62),
        Default = false,
        Callback = function(_cb)
            if _ba then return end
            _bG(_cb)
            pcall(function() _bk() end)
        end
    })

    _ca:Toggle({
        Title = _cC(63),
        Desc = _cC(64),
        Default = true,
        Callback = function(_cc)
            _Y = _cc and (5237-5236) or -(555-554)
            getgenv().SpinDir = _Y
            getgenv().VexVoid.SPIN_DIR = _Y
        end
    })

    _ca:Button({
        Title = _cC(65),
        Desc = _cC(66),
        Callback = function()
            _K:Notify({
                Title = _cC(34),
                Content = _cC(67),
                Duration = (940-938)
            })
        end
    })

    _ca:Toggle({
        Title = _cC(68),
        Desc = _cC(69),
        Default = true,
        Callback = function(_cd)
            if _bc then _bc.Visible = _cd end
        end
    })
end)
if not _ce then _r(_cC(70), _cf) end




local _cA, _cB = pcall(function()
    local _cg = Instance.new(_cC(12))
    _cg.Name = _cC(7)
    _cg.ResetOnSpawn = false
    _cg.ZIndexBehavior = Enum.ZIndexBehavior.Sibling

    local _ch = pcall(function()
        if gethui then _cg.Parent = gethui() else _cg.Parent = game:GetService(_cC(5)) end
    end)
    if not _ch then pcall(function() _cg.Parent = _e:WaitForChild(_cC(6)) end) end

    
    local function _ci(_cj)
        local _ck = false
        local _cl, _cm
        _cj.InputBegan:Connect(function(_cn)
            if _cn.UserInputType == Enum.UserInputType.MouseButton1
                or _cn.UserInputType == Enum.UserInputType.Touch then
                _ck = true
                _cm = _cn.Position
                _cl = _cj.Position
            end
        end)
        _c.InputChanged:Connect(function(_co)
            if not _ck then return end
            if _co.UserInputType == Enum.UserInputType.MouseMovement
                or _co.UserInputType == Enum.UserInputType.Touch then
                local _cp = _co.Position - _cm
                _cj.Position = UDim2.new(
                    _cl.X.Scale, _cl.X.Offset + _cp.X,
                    _cl.Y.Scale, _cl.Y.Offset + _cp.Y
                )
            end
        end)
        _c.InputEnded:Connect(function(_cq)
            if _cq.UserInputType == Enum.UserInputType.MouseButton1
                or _cq.UserInputType == Enum.UserInputType.Touch then
                _ck = false
            end
        end)
    end

    local function _cr(_cs, _ct, _cu, _cv)
        local _cw = Instance.new(_cC(71))
        _cw.Name = _cs
        _cw.Size = UDim2.new((-4528+4528), (9836-9784), (-4089+4089), (-1776+1828))
        _cw.Position = UDim2.new((-9074+9075), -(5612-5540), _cu, (7892-7892))
        _cw.AnchorPoint = Vector2.new((-45+45), (2626-2626))
        _cw.BackgroundColor3 = _p
        _cw.Font = Enum.Font.GothamBlack
        _cw.Text = _ct
        _cw.TextSize = _cv
        _cw.TextColor3 = Color3.fromRGB((804-549), (3089-2834), (845-590))
        _cw.BorderSizePixel = (1893-1893)
        _cw.AutoButtonColor = false
        _cw.Active = true
        _cw.Parent = _cg
        Instance.new(_cC(14), _cw).CornerRadius = UDim.new((-3702+3703), (-2304+2304))

        local _cx = Instance.new(_cC(15))
        _cx.Thickness = (7349-7346)
        _cx.Color = _q
        _cx.Transparency = 0.3
        _cx.Parent = _cw

        local _cy = Instance.new(_cC(15))
        _cy.Thickness = 1.5
        _cy.Color = Color3.fromRGB((6856-6601), (-2755+3010), (-3519+3774))
        _cy.Transparency = 0.7
        _cy.Parent = _cw

        
        local _cz = TweenInfo.new(0.9, Enum.EasingStyle.Sine, Enum.EasingDirection.InOut, -(3443-3442), true)
        _d:Create(_cx, _cz, { Thickness = (-7340+7348), Transparency = 0.75 }):Play()

        _ci(_cw)
        return _cw, _cx
    end

    _bb, _bd = _cr(_cC(72), _cC(73), 0.72, (9686-9664))
    _bc, _be = _cr(_cC(74), _cC(75), 0.62, (-8881+8901))

    
    
    
    _bj = function()
        if not _bb then return end
        if _R then
            _bb.BackgroundColor3 = _p
            _bd.Color = _q
        else
            _bb.BackgroundColor3 = Color3.fromRGB((-1158+1228), (1188-1128), (2608-2508))
            _bd.Color = _p
        end
    end

    _bk = function()
        if not _bc then return end
        if _W then
            _bc.BackgroundColor3 = _p
            _be.Color = _q
        else
            _bc.BackgroundColor3 = Color3.fromRGB((4848-4778), (-2637+2697), (-3563+3663))
            _be.Color = _p
        end
    end

    
    
    
    _h(_bb.MouseButton1Click:Connect(function()
        _bo(not _R)
        _bh()
    end))

    _h(_bc.MouseButton1Click:Connect(function()
        _bG(not _W)
        _bi()
    end))

    _bj()
    _bk()
end)
if not _cA then _r(_cC(76), _cB) end




_bj = _bj or function() end
_bk = _bk or function() end

_bh = function()
    pcall(function()
        if _bf and _bf.Set then
            _V = true
            _bf:Set(_R)
            _V = false
        end
    end)
    _bj()
end

_bi = function()
    pcall(function()
        if _bg and _bg.Set then
            _ba = true
            _bg:Set(_W)
            _ba = false
        end
    end)
    _bk()
end


_h(_e.CharacterAdded:Connect(function()
    task.defer(function()
        if not getgenv().TPWalkEnabled then _bl() end
    end)
    task.defer(function()
        task.wait(0.3)
        if not getgenv().SpinEnabled then _bC() end
    end)
end))

print(_cC(77))
