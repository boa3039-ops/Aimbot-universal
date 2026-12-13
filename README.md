-- ==============================================================================
--   BOXING BETA - STRATEGIC IQ PRO AI v110.0 (ORÇAMENTO DE ESTAMINA + <=10 HP)
--   + PROTOCOLO <=10 HP (SEGURA ESCUDO ATÉ 5 -> DESVIO+SOCO -> ENCHE ESCUDO)
--   + SOCO ESTRATÉGICO SOB PRESSÃO (<10 HP) + RECUO VIDA/ESTAMINA BAIXAS
--   + ORÇAMENTO DE ESQUIVA EM 4 FAIXAS (INTERCALA ESCUDO + NUNCA SECA ESTAMINA)
--   + AGRESSIVA COM ESCUDO REGENERANDO + STUN RUSH + ANTI-SHIELD + 670ms + LH HUD
-- ==============================================================================
if type(_G.BoxingBetaAI_Cleanup) == "function" then
    pcall(_G.BoxingBetaAI_Cleanup)
end
if type(_G.BoxingBetaUI_Cleanup) == "function" then
    pcall(_G.BoxingBetaUI_Cleanup)
end

local Players = game:GetService("Players")
local RunService = game:GetService("RunService")
local UserInputService = game:GetService("UserInputService")
local VirtualInputManager = game:GetService("VirtualInputManager")
local ReplicatedStorage = game:GetService("ReplicatedStorage")
local CoreGui = game:GetService("CoreGui")
local TweenService = game:GetService("TweenService")

local LocalPlayer = Players.LocalPlayer

local SESSION_ID = tick()
_G.BoxingBetaAI_Session = SESSION_ID
local MOVE_STEP_NAME = "BoxingBetaAI_NativeMove"

pcall(function() RunService:UnbindFromRenderStep(MOVE_STEP_NAME) end)

-- ------------------------------------------------------------------------------
-- CONFIGURAÇÕES DA IA v110.0 (ESTRATÉGIA REAL DE ESTAMINA, ESCUDO E <=10 HP)
-- ------------------------------------------------------------------------------
local AI_Config = {
    MasterEnabled            = true,  -- [TECLA K] Interruptor Mestre Geral
    AutoMovement             = true,  -- [TECLA M] Movimentação Automática Nativa 3D
    ManualSparringActive     = false, -- Sparring livre fora do ringue

    -- Locomoção Nativa 3D (Agressiva no Bolso + Recuo Inteligente em <=10 HP / Estamina Baixa)
    IdealPocketDist          = 2.85,  -- Bolso agressivo (inclusive quando escudo está regenerando c/ estamina!)
    PressurePocketDist       = 2.72,  -- Cola no rival quando escudo dele está quebrando/regenerando
    KillerPocketDist         = 2.65,  -- Cola no máximo em STUN RUSH / FINISH
    ShieldRegenPocketDist    = 2.95,  -- Mantém pressão no bolso com guarda aberta p/ regenerar escudo sem ser passiva!
    StaminaRetreatDist       = 4.90,  -- Recuo controlado segurando escudo p/ recuperar estamina
    CriticalRetreatDist      = 5.45,  -- Recuo estratégico abaixo de 10 HP (segurando escudo até 5 Blk!)
    CriticalDodgeDist        = 4.55,  -- Distância segura na fase CRIT:DODGE (esquiva + soco enchendo escudo)
    EmergencyEscapeDist      = 6.40,  -- Fuga emergencial se escudo <= 5 E estamina <= 24 juntos!
    TooCloseBackstepDist     = 2.10,
    PocketForwardPressure    = 0.50,
    ChaseStartDist           = 3.55,
    ChaseStopDist            = 2.95,
    RetreatRecoverBlock      = 14,
    RetreatRecoverStam       = 45,
    StrafeSwitchMin          = 0.45,
    StrafeSwitchMax          = 0.82,
    StrafeStrength           = 0.54,
    MoveAccelRate            = 9.2,
    MoveCutAccelRate         = 13.8,
    MoveDecelRate            = 10.5,
    GuardOnDist              = 4.1,
    GuardOffDist             = 4.8,
    GuardAntiFlickerTime     = 0.11,

    -- Corte de Ringue Diagonal Forte + Sprint Sem Escudo
    RingCutMinSpeed          = 1.7,
    RingCutLeadMult          = 1.18,
    RingCutMaxLead           = 1.35,
    RingCutInsideBias        = 0.70,
    RingCutDiagMinRatio      = 0.65,
    RingCutDiagMaxRatio      = 1.15,
    RingCutDropGuardDist     = 3.35,
    AntiRegenDropGuardDist   = 3.05,

    -- Alcances Reais de Combate
    StrikeDistanceFar        = 4.25,
    DodgeThreatDistance      = 4.45,
    PowerThreatDistance      = 5.20,

    -- CALIBRAÇÃO DE DANO MÁXIMO (670ms — ZERO SPAM DE 1 DE DANO!)
    FullDamagePunchInterval  = 0.670, -- 670 ms MÍNIMOS entre socos (sempre 9 de dano!)
    BasePunchCadence         = 0.675,
    PressurePunchCadence     = 0.672,
    ClosedGuardBaitCadence   = 0.735,
    PunchHoldDuration        = 0.115, -- 115 ms segurando clique (seu relatório 3-0: 114ms)
    CounterPunchHold         = 0.115,
    ShieldToPunchGap         = 0.020,
    ShieldRaiseAfterPunch    = 0.024,
    PunchSlipDelay           = 0.050,
    GuardHoldAfterPunch      = 0.205,

    -- Punição Pré-Fim da Esquiva + Contra-Golpe na Guarda Aberta
    PreEndDodgeLeadTime      = 0.065,
    PreEndDodgeAnimRatio     = 0.72,
    OpenGuardCounterWindow   = 0.360,
    OpenGuardCounterDelay    = 0.050,
    AntiFlurryHoldWindow     = 0.380,

    -- Detector Anti-Regen de Escudo & Estamina do Rival
    OppRegenHoldWindow       = 1.85,
    OppStallDetectTime       = 1.30,
    GuardBreakPushThreshold  = 18,

    -- =========================================================================
    -- PROTOCOLO CRÍTICO <= 10 HP (SEGURA ESCUDO ATÉ 5 -> DESVIO+SOCO -> ENCHE!)
    -- =========================================================================
    CriticalHPThreshold      = 10,    -- <= 10 HP ativa o modo crítico de recuo e estratégia!
    CriticalHPExit           = 22,    -- Só sai do modo crítico quando recuperar vida p/ >= 22 HP
    CriticalShieldFloor      = 5,     -- Segura escudo firme até chegar em 5 pontos de escudo!
    CriticalShieldRefilled   = 22,    -- Na fase CRIT:DODGE, quando escudo encher >= 22 volta a segurar escudo!
    CriticalStopPunchDist    = 3.75,  -- Se rival pressionar <= 3.75 studs em CRIT:SHIELD -> soco estratégico p/ afastar!
    CriticalStopPunchMinStam = 38,    -- Só dá o soco estratégico em CRIT:SHIELD se tiver estamina sobrando (>= 38)
    CriticalEscapeStamFloor  = 24,    -- Se escudo <= 5 E estamina <= 24 -> Backdash [F] + fuga!

    -- Vida Baixa (11-35 HP) + Estamina Baixa -> Recua curto, recupera estamina e volta pra cima!
    LowHPThreshold           = 35,
    LowHPLowStamTrigger      = 28,
    LowHPStamRecoverExit     = 68,

    -- =========================================================================
    -- ORÇAMENTO INTELIGENTE DE ESQUIVAS (NUNCA ABUSA NEM SECA ESTAMINA!)
    -- =========================================================================
    DodgeReactionDelay       = 0.000,
    PostBlockIgnoreWindow    = 0.16,
    EnableTruePredict        = true,
    PredictDodgeRange        = 4.45,
    PredictMinFacingDot      = 0.42,

    -- 4 Faixas de Orçamento de Estamina para Predict / Esquiva Estratégica:
    StamTierFull             = 68,    -- >= 68: esquiva livre (cd 0.72s, até 2 seguidas antes de intercalar escudo)
    StamTierMid              = 42,    -- 42-67: intercala (1 esquiva -> segura escudo -> 1 esquiva, cd 1.15s)
    StamTierLow              = 26,    -- 26-41: econômico (cd 1.55s, só sinais fortes, zero pocket aleatório!)
    -- < 26: RESERVA DE SEGURANÇA (0 esquivas opcionais — só Power Punch / Escudo <= 5 / Backdash!)

    DodgeCooldownFull        = 0.72,
    DodgeCooldownMid         = 1.15,
    DodgeCooldownLow         = 1.55,
    MidTierMinShieldPause    = 1.35,  -- Na faixa média, se ainda não bloqueou, espera 1.35s antes de esquivar de novo

    GuardDropMinHoldTime     = 0.12,
    GuardDropPredictChance   = 76,
    PostPunchBaitMinDelay    = 0.09,
    PostPunchBaitMaxDelay    = 0.15,
    PostPunchPredictChance   = 62,
    LungeOutsideResetDist    = 4.25,
    LungeTriggerDist         = 4.05,
    LungeEntryMinSpeed       = 3.5,
    LungeEntryPredictChance  = 74,
    PredictCadenceEarlyMin   = 0.58,
    PredictCadenceEarlyMax   = 0.84,
    PredictCadenceChance     = 74,
    PredictPocketChance      = 54,
    PredictPocketCheckMin    = 0.85,
    PredictPocketCheckMax    = 1.45,
    AntiComboPreDodgeChance  = 70,

    -- Modo Finalizador Implacável
    KillerOppHealthThreshold = 42,
    KillerOppStamThreshold   = 38,
    KillerOppCriticalHealth  = 25,
    KillerOppBlockThreshold  = 6,
    KillerMinStamina         = 14,

    -- Gestão Normal de Estamina & Escudo
    ShieldCriticalBreak      = 5,     -- Limite crítico exato em 5 pontos de escudo!
    ShieldRegenTrigger       = 11,    -- Escudo <= 11: deixa guarda aberta p/ encher ENQUANTO esquiva e bate agressivo!
    ShieldRegenReady         = 20,    -- Volta a usar escudo normal quando encher >= 20
    ShieldPunchSlipZone      = 11,

    StaminaSaveThreshold     = 22,
    StaminaRecoverExit       = 62,
    StaminaRecoverEarlyBreak = 32,
    StaminaProtectRiseCap    = 44,

    MinStaminaToAttack       = 12,
    MinStaminaToDodgeCombo   = 24,
    MinStaminaForSingleDodge = 14,
    StaminaHardFloor         = 8,

    -- Teclas Nativas do Boxing Beta
    DodgeLeftKey             = Enum.KeyCode.Q,
    DodgeRightKey            = Enum.KeyCode.E,
    DodgeBackKey             = Enum.KeyCode.F,
    BlockKey                 = Enum.KeyCode.Space,
    UltimateKey              = Enum.KeyCode.R,

    -- Atalhos do Script
    MasterKey                = Enum.KeyCode.K,
    MenuKey                  = Enum.KeyCode.L,
    MoveToggleKey            = Enum.KeyCode.M,
    CursorKey                = Enum.KeyCode.T,
}

-- ------------------------------------------------------------------------------
-- ESTADO DE COMBATE & TELEMETRIA EM TEMPO REAL
-- ------------------------------------------------------------------------------
local AI_State = {
    InCombatMode             = false,
    WasInCombat              = false,
    IsHoldingShield          = false,
    LastShieldUpTick         = 0,
    IsAttacking              = false,
    IsClickingPunch          = false,
    IsDodging                = false,
    PendingDodge             = false,
    PendingBlockCounter      = false,
    PendingDodgePunish       = false,
    PendingOpenGuardCounter  = false,
    PreEndPunishFiredForDodge= false,
    LastDodgeTick            = 0,
    ConsecutiveDodges        = 0,
    StrategicDodgeStreak     = 0,      -- Controla "esquiva -> segura escudo -> esquiva" sem abusar!
    BlocksSinceLastDodge     = 0,
    LastDecisionTick         = 0,
    LastBlockLossTick        = 0,
    LastBlockLossAmount      = 0,
    LastObservedBlock        = 30,
    LastObservedStamina      = 100,
    LastStaminaGainTick      = 0,
    BoundSelfChar            = nil,
    SelfBlockConn            = nil,
    SelfStamConn             = nil,
    LastPredictDodgeTick     = 0,
    PredictFlashUntil        = 0,
    LastCadencePredForAttack = 0,
    NextPocketPredictAt      = tick() + 1.0,
    ShieldRegenMode          = false,
    StaminaRecoveryMode      = false,
    IsKillerFinishMode       = false,
    IsPressureHuntMode       = false,
    OppIsStunned             = false,
    CriticalHPMode           = false,  -- true quando HP <= 10 (até recuperar >= 22 HP!)
    CriticalHPPhase          = "NONE", -- "NONE", "SHIELD" (segura até 5 Blk), "DODGE" (esquiva+soco enchendo escudo)
    SlipBackdashCounter      = 0,
    OpponentModel            = nil,
    OpponentName             = nil,

    -- Monitor Anti-Regen do Oponente
    LastObservedOppStamina   = 100,
    LastObservedOppBlock     = 30,
    OppRegenUntil            = 0,
    OppShieldRegenUntil      = 0,
    OppIsRetreating          = false,

    -- Leitura Antecipada do Rival
    OppWasBlocking           = false,
    OppBlockStartTick        = 0,
    OppWasOutsidePocket      = true,
    OppDodgeCount            = 0,
    OppComboCount            = 0,
    OppIsInFlurryUntil       = 0,
    OppGuardOpenUntil        = 0,
    EstimatedOppDodgeDuration= 0.265,
    AdaptiveTag              = "BALANCED",

    -- Locomoção Nativa 3D
    MoveMode                 = "POCKET",
    IsCuttingRing            = false,
    DesiredMoveDir           = Vector3.zero,
    CurrentMoveDir           = Vector3.zero,
    StrafeSign               = 1,
    SmoothStrafe             = 0,
    NextStrafeSwitchAt       = tick() + 0.7,
    RetreatDashUsed          = false,
    RingCenter               = nil,
    RingRadius               = 16,
    OppSmoothVel             = Vector3.zero,

    LastPunchTick            = 0,
    StatusText               = "⚡ IA v110 Pronta: Strategic IQ + <=10 HP + Orçamento Estamina",

    CursorUnlocked           = false,

    CoreConnections          = {},
    OpponentConnections      = {},
    NextAttackAllowed        = 0,
    LastOppPos               = Vector3.new(0, 0, 0),
    OpponentDodgeStart       = 0,
    OpponentDodgeEndTick     = 0,
    LastOppAttackTick        = 0,
    EstimatedOppCadence      = 0.80,
    OppAttackIntervalHistory = { 0.78, 0.80, 0.82 },
}

local function IsAliveSession()
    return _G.BoxingBetaAI_Session == SESSION_ID
end

local function RandRange(a, b)
    return a + math.random() * (b - a)
end

-- ------------------------------------------------------------------------------
-- 1. CONTROLE LIMPO DE PARADA + MONITOR DE ESCUDO & REGEN DE ESTAMINA
-- ------------------------------------------------------------------------------
local function StopMovement()
    AI_State.MoveMode = "POCKET"
    AI_State.IsCuttingRing = false
    AI_State.DesiredMoveDir = Vector3.zero
    AI_State.CurrentMoveDir = Vector3.zero
    AI_State.SmoothStrafe = 0
    AI_State.RetreatDashUsed = false
end

local function BindSelfListeners(char)
    if AI_State.BoundSelfChar == char then return end
    if AI_State.SelfBlockConn then
        pcall(function() AI_State.SelfBlockConn:Disconnect() end)
        AI_State.SelfBlockConn = nil
    end
    if AI_State.SelfStamConn then
        pcall(function() AI_State.SelfStamConn:Disconnect() end)
        AI_State.SelfStamConn = nil
    end
    AI_State.BoundSelfChar = char
    if not char then return end

    AI_State.LastObservedBlock = char:GetAttribute("BlockHealth") or 30
    AI_State.LastObservedStamina = char:GetAttribute("Stamina") or 100

    AI_State.SelfBlockConn = char:GetAttributeChangedSignal("BlockHealth"):Connect(function()
        if not IsAliveSession() then return end
        local cur = char:GetAttribute("BlockHealth") or 30
        local loss = AI_State.LastObservedBlock - cur
        if loss > 0 then
            AI_State.LastBlockLossTick = tick()
            AI_State.LastBlockLossAmount = loss
            AI_State.BlocksSinceLastDodge = AI_State.BlocksSinceLastDodge + 1
            AI_State.StrategicDodgeStreak = 0

            if AI_State.CriticalHPPhase == "SHIELD" then
                if cur <= AI_Config.CriticalShieldFloor then
                    AI_State.CriticalHPPhase = "DODGE"
                    AI_State.ShieldRegenMode = true
                end
            elseif AI_State.StaminaRecoveryMode then
                if cur <= AI_Config.ShieldCriticalBreak then
                    AI_State.StaminaRecoveryMode = false
                    AI_State.ShieldRegenMode = true
                end
            else
                if cur <= AI_Config.ShieldRegenTrigger or loss >= 12 then
                    AI_State.ShieldRegenMode = true
                end
            end
        elseif cur >= AI_Config.ShieldRegenReady then
            if AI_State.CriticalHPPhase ~= "DODGE" or cur >= AI_Config.CriticalShieldRefilled then
                AI_State.ShieldRegenMode = false
                AI_State.SlipBackdashCounter = 0
            end
        end
        AI_State.LastObservedBlock = cur
    end)

    AI_State.SelfStamConn = char:GetAttributeChangedSignal("Stamina"):Connect(function()
        if not IsAliveSession() then return end
        local curStam = char:GetAttribute("Stamina") or 100
        if curStam > AI_State.LastObservedStamina then
            AI_State.LastStaminaGainTick = tick()
        end
        AI_State.LastObservedStamina = curStam
    end)
end

local function IsStaminaActivelyRising(myStamina)
    return (myStamina < 92) and ((tick() - AI_State.LastStaminaGainTick) <= 0.55)
end

local function ForceAbortAllOffense()
    local wasClicking = AI_State.IsClickingPunch or AI_State.IsAttacking
    local wasHoldingShield = AI_State.IsHoldingShield

    AI_State.IsAttacking = false
    AI_State.IsClickingPunch = false
    AI_State.IsHoldingShield = false
    AI_State.PendingBlockCounter = false
    AI_State.PendingDodge = false
    AI_State.PendingDodgePunish = false
    AI_State.PendingOpenGuardCounter = false
    AI_State.PreEndPunishFiredForDodge = false
    AI_State.StrategicDodgeStreak = 0
    AI_State.BlocksSinceLastDodge = 0
    AI_State.LastDecisionTick = 0
    AI_State.LastCadencePredForAttack = 0
    AI_State.ShieldRegenMode = false
    AI_State.StaminaRecoveryMode = false
    AI_State.IsKillerFinishMode = false
    AI_State.IsPressureHuntMode = false
    AI_State.OppIsStunned = false
    AI_State.CriticalHPMode = false
    AI_State.CriticalHPPhase = "NONE"
    AI_State.SlipBackdashCounter = 0
    AI_State.OppIsInFlurryUntil = 0
    AI_State.OppGuardOpenUntil = 0
    AI_State.OppRegenUntil = 0
    AI_State.OppShieldRegenUntil = 0
    AI_State.OppIsRetreating = false
    AI_State.OppWasBlocking = false
    AI_State.OppWasOutsidePocket = true
    AI_State.PredictFlashUntil = 0
    AI_State.RingCenter = nil
    AI_State.OppSmoothVel = Vector3.zero

    StopMovement()

    if wasClicking then
        local viewport = workspace.CurrentCamera and workspace.CurrentCamera.ViewportSize or Vector2.new(1280, 720)
        local cx, cy = math.floor(viewport.X / 2), math.floor(viewport.Y / 2)
        pcall(function()
            VirtualInputManager:SendMouseButtonEvent(cx, cy, 0, false, game, 1)
        end)
    end

    if wasHoldingShield then
        pcall(function()
            VirtualInputManager:SendKeyEvent(false, AI_Config.BlockKey, false, game)
        end)
    end
end

-- ------------------------------------------------------------------------------
-- 2. VIDA REAL, DETECTOR DE STUN/TONTO, GUARDA & RINGUE
-- ------------------------------------------------------------------------------
local function GetFighterHealth(model)
    if not model then return 100 end
    local attrs = { "Health", "HP", "MatchHealth", "BoxingHealth", "CurrentHealth", "KnockdownHealth" }
    for _, attrName in ipairs(attrs) do
        local v = model:GetAttribute(attrName)
        if type(v) == "number" then
            return v
        end
    end
    for _, childName in ipairs({ "Health", "HP", "BoxingHealth" }) do
        local obj = model:FindFirstChild(childName)
        if obj and (obj:IsA("NumberValue") or obj:IsA("IntValue")) then
            return obj.Value
        end
    end
    local hum = model:FindFirstChildOfClass("Humanoid")
    if hum then
        if hum.MaxHealth > 0 and hum.MaxHealth ~= 100 then
            return (hum.Health / hum.MaxHealth) * 100
        end
        return hum.Health
    end
    return 100
end

local function IsOpponentBlockingNow(oppModel)
    if not oppModel then return false end
    if oppModel:GetAttribute("Blocking") == true
        or oppModel:GetAttribute("IsBlocking") == true
        or oppModel:GetAttribute("Guarding") == true
        or oppModel:GetAttribute("InBlockingState") == true then
        return true
    end
    local oppHum = oppModel:FindFirstChildOfClass("Humanoid")
    local animator = oppHum and (oppHum:FindFirstChildOfClass("Animator") or oppHum:FindFirstChild("Animator"))
    if animator then
        local ok, tracks = pcall(function() return animator:GetPlayingAnimationTracks() end)
        if ok and tracks then
            for _, track in ipairs(tracks) do
                local name = (track.Animation and track.Animation.Name or ""):lower()
                if string.find(name, "block") or string.find(name, "guard") then
                    return true
                end
            end
        end
    end
    return false
end

local function IsOpponentDowned(oppModel, oppHum)
    if not oppModel or not oppHum then return true end
    if oppHum.Health <= 0 then return true end
    if oppModel:GetAttribute("KnockedOut") == true then return true end
    if oppModel:GetAttribute("Downed") == true then return true end

    local state = oppHum:GetState()
    if state == Enum.HumanoidStateType.Ragdoll
       or state == Enum.HumanoidStateType.Physics
       or state == Enum.HumanoidStateType.Dead then
        return true
    end
    return false
end

local function IsOpponentStunnedOrDizzy(oppModel, oppBlock, oppStamina)
    if not oppModel then return false end
    if oppModel:GetAttribute("ActionsDisabled") == true then return true end

    for _, attrName in ipairs({ "Stunned", "Dizzy", "Staggered", "GuardBroken", "BlockBroken", "Exhausted", "Dazed", "OutOfStamina" }) do
        if oppModel:GetAttribute(attrName) == true then
            return true
        end
    end

    if (oppBlock or 30) <= 1 or (oppStamina or 100) <= 3 then
        return true
    end

    local oppHum = oppModel:FindFirstChildOfClass("Humanoid")
    if oppHum and oppHum:GetState() == Enum.HumanoidStateType.PlatformStanding then
        return true
    end

    local animator = oppHum and (oppHum:FindFirstChildOfClass("Animator") or oppHum:FindFirstChild("Animator"))
    if animator then
        local ok, tracks = pcall(function() return animator:GetPlayingAnimationTracks() end)
        if ok and tracks then
            for _, track in ipairs(tracks) do
                local name = (track.Animation and track.Animation.Name or ""):lower()
                if string.find(name, "stun") or string.find(name, "dizzy") or string.find(name, "daze")
                   or string.find(name, "stagger") or string.find(name, "guardbreak")
                   or string.find(name, "exhaust") or string.find(name, "tired")
                   or string.find(name, "wobble") or string.find(name, "groggy") then
                    return true
                end
            end
        end
    end
    return false
end

local function OpponentIsDodging()
    local opp = AI_State.OpponentModel
    if not opp then return false end
    return (opp:GetAttribute("InDodgingState") == true) or ((tick() - AI_State.OpponentDodgeStart) < 0.16)
end

local function IsOpponentDodgeEndingSoon(oppModel)
    if not oppModel then return false end
    if oppModel:GetAttribute("InDodgingState") ~= true then return false end
    if AI_State.PreEndPunishFiredForDodge then return false end

    local now = tick()
    local elapsed = now - AI_State.OpponentDodgeStart
    if elapsed < 0.08 then return false end

    local oppHum = oppModel:FindFirstChildOfClass("Humanoid")
    local animator = oppHum and (oppHum:FindFirstChildOfClass("Animator") or oppHum:FindFirstChild("Animator"))
    if animator then
        local ok, tracks = pcall(function() return animator:GetPlayingAnimationTracks() end)
        if ok and tracks then
            for _, track in ipairs(tracks) do
                local name = (track.Animation and track.Animation.Name or ""):lower()
                if string.find(name, "dodge") or string.find(name, "slip") or string.find(name, "weave")
                   or string.find(name, "dash") or string.find(name, "evade") or string.find(name, "step") then
                    local len = track.Length
                    if len and len > 0.12 then
                        local ratio = track.TimePosition / len
                        local timeLeft = len - track.TimePosition
                        if ratio >= AI_Config.PreEndDodgeAnimRatio or timeLeft <= AI_Config.PreEndDodgeLeadTime then
                            return true
                        end
                    end
                end
            end
        end
    end

    local estDur = math.clamp(AI_State.EstimatedOppDodgeDuration or 0.265, 0.19, 0.38)
    local triggerAt = math.max(0.12, estDur - AI_Config.PreEndDodgeLeadTime)
    return elapsed >= triggerAt
end

local function UpdateAdaptiveProfile()
    if AI_State.OppDodgeCount >= 5 and AI_State.OppDodgeCount >= AI_State.OppComboCount then
        AI_State.AdaptiveTag = "ANTI-DODGER"
    elseif AI_State.OppComboCount >= 3 then
        AI_State.AdaptiveTag = "ANTI-FLURRY"
    else
        AI_State.AdaptiveTag = "BALANCED"
    end
end

local function DetectRingGeometry(char, oppRoot)
    local root = char and char:FindFirstChild("HumanoidRootPart")
    if not root or not oppRoot then return nil, 16 end

    local fallbackMid = Vector3.new(
        (root.Position.X + oppRoot.Position.X) * 0.5,
        root.Position.Y,
        (root.Position.Z + oppRoot.Position.Z) * 0.5
    )

    local parent = char.Parent
    local playersFolder = parent and parent.Parent
    local ringContainer = playersFolder and playersFolder.Parent
    if ringContainer and ringContainer:IsA("Model") then
        local ok, cf, size = pcall(function() return ringContainer:GetBoundingBox() end)
        if ok and cf and size and size.X >= 10 and size.X <= 80 and size.Z >= 10 and size.Z <= 80 then
            local cPos = Vector3.new(cf.Position.X, root.Position.Y, cf.Position.Z)
            if (cPos - fallbackMid).Magnitude <= 30 then
                return cPos, math.clamp(math.min(size.X, size.Z) * 0.45, 8, 28)
            end
        end
    end

    return fallbackMid, 16
end

-- ------------------------------------------------------------------------------
-- 3. CONTROLE DE ESCUDO (RESPEITA CRIT:SHIELD ATÉ 5 Blk & GUARDA ABERTA P/ REGEN)
-- ------------------------------------------------------------------------------
local function SetShield(state)
    if not IsAliveSession() or not AI_Config.MasterEnabled or not AI_State.InCombatMode then
        if AI_State.IsHoldingShield then
            AI_State.IsHoldingShield = false
            pcall(function()
                VirtualInputManager:SendKeyEvent(false, AI_Config.BlockKey, false, game)
            end)
        end
        return
    end

    local char = LocalPlayer.Character
    local myBlock = char and char:GetAttribute("BlockHealth") or 30
    local isHoldingForRecover = AI_State.StaminaRecoveryMode or (AI_State.CriticalHPPhase == "SHIELD")
    local isRegenShield = AI_State.ShieldRegenMode or (AI_State.CriticalHPPhase == "DODGE")

    if (not isHoldingForRecover) and myBlock <= AI_Config.ShieldRegenTrigger then
        AI_State.ShieldRegenMode = true
        isRegenShield = true
    end

    -- Segura escudo até 5 pontos no CRIT:SHIELD / RECOVER; solta em <= 5 ou quando enchendo escudo com guarda aberta!
    local mustDropShield = (not state)
        or (myBlock <= AI_Config.ShieldCriticalBreak)
        or ((not isHoldingForRecover) and isRegenShield)
        or AI_State.OppIsStunned

    if mustDropShield then
        if AI_State.IsHoldingShield then
            AI_State.IsHoldingShield = false
            pcall(function()
                VirtualInputManager:SendKeyEvent(false, AI_Config.BlockKey, false, game)
            end)
        end
        return
    end

    if not AI_State.IsHoldingShield then
        AI_State.IsHoldingShield = true
        AI_State.LastShieldUpTick = tick()
        pcall(function()
            VirtualInputManager:SendKeyEvent(true, AI_Config.BlockKey, false, game)
        end)
    end
end

-- ------------------------------------------------------------------------------
-- 4. ESQUIVA COM ORÇAMENTO INTELIGENTE DE ESTAMINA + CONTRA-SOCO 670ms
-- ------------------------------------------------------------------------------
local function CanDealFullDamage(now)
    now = now or tick()
    return (now - AI_State.LastPunchTick) >= AI_Config.FullDamagePunchInterval
end

local function ExecuteInstantDodge(key, reason, skipCounter)
    if not IsAliveSession() or not AI_Config.MasterEnabled or not AI_State.InCombatMode then return false end
    if AI_State.IsDodging or AI_State.PendingDodge then return false end

    local char = LocalPlayer.Character
    local myStamina = char and char:GetAttribute("Stamina") or 100
    local myBlock = char and char:GetAttribute("BlockHealth") or 30
    local isCritDodge = (AI_State.CriticalHPPhase == "DODGE")
    local isUrgent = (reason == "POWER_OR_LOW_SHIELD") or (reason == "RETREAT_BACKDASH") or (reason == "SHIELD_REGEN_RUSH") or AI_State.ShieldRegenMode or isCritDodge or (myBlock <= AI_Config.ShieldCriticalBreak)

    local now = tick()
    local minDelay = isUrgent and 0.24 or ((AI_State.ConsecutiveDodges >= 2) and 0.44 or 0.30)
    if now - AI_State.LastDodgeTick < minDelay then return false end

    if myStamina < AI_Config.StaminaHardFloor then
        if not AI_State.ShieldRegenMode and not isCritDodge and myBlock > AI_Config.ShieldCriticalBreak then SetShield(true) end
        return false
    end
    if (not isUrgent) and AI_State.ConsecutiveDodges >= 2 and myStamina < AI_Config.MinStaminaToDodgeCombo then
        if myBlock > AI_Config.ShieldCriticalBreak then SetShield(true) end
        return false
    end

    if now - AI_State.LastDodgeTick > 1.35 then
        AI_State.ConsecutiveDodges = 0
    end

    AI_State.PendingBlockCounter = false

    local function RunDodgeSequence()
        if not IsAliveSession() or not AI_Config.MasterEnabled or not AI_State.InCombatMode then
            AI_State.IsDodging = false
            AI_State.PendingDodge = false
            return
        end

        AI_State.LastDodgeTick = tick()
        AI_State.ConsecutiveDodges = AI_State.ConsecutiveDodges + 1
        AI_State.StrategicDodgeStreak = AI_State.StrategicDodgeStreak + 1
        AI_State.IsDodging = true
        AI_State.PendingDodge = false

        if AI_State.IsHoldingShield then SetShield(false) end

        pcall(function()
            VirtualInputManager:SendKeyEvent(true, key, false, game)
        end)

        task.spawn(function()
            task.wait(0.028)
            pcall(function()
                VirtualInputManager:SendKeyEvent(false, key, false, game)
            end)

            if not skipCounter then
                task.wait(0.115)

                local sinceLast = tick() - AI_State.LastPunchTick
                local rem670 = AI_Config.FullDamagePunchInterval - sinceLast
                if rem670 > 0 and rem670 <= 0.14 then
                    task.wait(rem670)
                end

                local opp = AI_State.OpponentModel
                local root = char and char:FindFirstChild("HumanoidRootPart")
                local oppRoot = opp and opp:FindFirstChild("HumanoidRootPart")
                local dist = (opp and root and oppRoot) and (oppRoot.Position - root.Position).Magnitude or 99
                local curStam = char and char:GetAttribute("Stamina") or 100
                local oppBlk = opp and (opp:GetAttribute("BlockHealth") or 30) or 30

                local allowCounter = CanDealFullDamage()
                    and ((not AI_State.ShieldRegenMode) or (AI_State.CriticalHPPhase == "DODGE") or (curStam >= 18) or (oppBlk <= AI_Config.KillerOppBlockThreshold))
                if allowCounter and dist <= AI_Config.StrikeDistanceFar and AI_State.InCombatMode and curStam >= 14 and not OpponentIsDodging() then
                    local viewport = workspace.CurrentCamera and workspace.CurrentCamera.ViewportSize or Vector2.new(1280, 720)
                    local cx, cy = math.floor(viewport.X / 2), math.floor(viewport.Y / 2)
                    AI_State.LastPunchTick = tick()
                    AI_State.StatusText = (AI_State.CriticalHPPhase == "DODGE")
                        and "🛡️⚡ CRIT: Esquiva + Soco Estratégico (Enchendo Escudo)!"
                        or "🔮🥊 Esquiva + Contra-Soco (670ms Full Dmg)!"
                    pcall(function()
                        VirtualInputManager:SendMouseButtonEvent(cx, cy, 0, true, game, 1)
                    end)
                    task.wait(AI_Config.CounterPunchHold)
                    pcall(function()
                        VirtualInputManager:SendMouseButtonEvent(cx, cy, 0, false, game, 1)
                    end)
                    AI_State.NextAttackAllowed = tick() + AI_Config.FullDamagePunchInterval
                end
            end

            task.wait(0.055)
            AI_State.IsDodging = false

            local opp = AI_State.OpponentModel
            local root = char and char:FindFirstChild("HumanoidRootPart")
            local oppRoot = opp and opp:FindFirstChild("HumanoidRootPart")
            local curDist = (opp and root and oppRoot) and (oppRoot.Position - root.Position).Magnitude or 99
            local curBlock = char and char:GetAttribute("BlockHealth") or 30
            if (not AI_State.ShieldRegenMode)
                and (AI_State.CriticalHPPhase ~= "DODGE")
                and (not AI_State.IsCuttingRing)
                and (not AI_State.IsKillerFinishMode)
                and (not AI_State.OppIsStunned)
                and (not (AI_State.IsPressureHuntMode and curDist > AI_Config.AntiRegenDropGuardDist))
                and curDist <= AI_Config.GuardOnDist
                and curBlock > AI_Config.ShieldRegenTrigger
                and not AI_State.IsClickingPunch and AI_State.InCombatMode then
                SetShield(true)
            end
        end)
    end

    if AI_Config.DodgeReactionDelay <= 0 or skipCounter then
        RunDodgeSequence()
    else
        AI_State.PendingDodge = true
        task.spawn(function()
            task.wait(AI_Config.DodgeReactionDelay)
            RunDodgeSequence()
        end)
    end

    return true
end

-- ORÇAMENTO DE ESQUIVA EM 4 FAIXAS:
-- Estamina cheia (>=68): livre (até 2 seguidas)
-- Estamina média (42-67): intercala esquiva -> segura escudo -> esquiva (max 1 seguida!)
-- Estamina baixa (26-41): só sinais fortes (zero pocket aleatório)
-- Reserva (<26): ZERO esquiva opcional (guarda estamina p/ não morrer sem defesa!)
local function TryProactivePredictDodge(reasonTag, chancePercent, labelText)
    if not AI_Config.EnableTruePredict then return false, false end
    if not IsAliveSession() or not AI_Config.MasterEnabled or not AI_State.InCombatMode then return false, false end
    if AI_State.OppIsStunned or AI_State.StaminaRecoveryMode or AI_State.CriticalHPPhase == "SHIELD" or AI_State.IsKillerFinishMode or AI_State.MoveMode == "RETREAT" then
        return false, false
    end
    if AI_State.IsDodging or AI_State.PendingDodge or AI_State.IsClickingPunch then return false, false end
    if OpponentIsDodging() then return false, false end

    local char = LocalPlayer.Character
    local opp = AI_State.OpponentModel
    local root = char and char:FindFirstChild("HumanoidRootPart")
    local oppRoot = opp and opp:FindFirstChild("HumanoidRootPart")
    if not root or not oppRoot then return false, false end

    local dist = (oppRoot.Position - root.Position).Magnitude
    if dist > AI_Config.PredictDodgeRange then return false, false end

    local toMeFlat = Vector3.new(root.Position.X - oppRoot.Position.X, 0, root.Position.Z - oppRoot.Position.Z)
    local toMeUnit = (toMeFlat.Magnitude > 0.05) and toMeFlat.Unit or Vector3.zero
    local oppFacingMe = oppRoot.CFrame.LookVector:Dot(toMeUnit)
    if oppFacingMe < AI_Config.PredictMinFacingDot then return false, false end

    local myStamina = char:GetAttribute("Stamina") or 100
    local myHealth = GetFighterHealth(char)
    local isOpenGuardRegen = AI_State.ShieldRegenMode or (AI_State.CriticalHPPhase == "DODGE")
    local isLowHP = (myHealth <= AI_Config.LowHPThreshold)
    local now = tick()

    -- RESERVA DE SEGURANÇA: nunca queima os últimos pontos de estamina em esquiva opcional!
    local reserveFloor = isOpenGuardRegen and 20 or (isLowHP and 34 or AI_Config.StamTierLow)
    if myStamina < reserveFloor then
        return false, false
    end

    -- Calcula faixa de orçamento de estamina (cooldown, streak máximo e multiplicador de chance)
    local tierCooldown, maxStreak, chanceMult
    if myStamina >= AI_Config.StamTierFull then
        tierCooldown = isOpenGuardRegen and 0.55 or AI_Config.DodgeCooldownFull
        maxStreak = isLowHP and 1 or 2
        chanceMult = 1.00
    elseif myStamina >= AI_Config.StamTierMid then
        tierCooldown = isOpenGuardRegen and 0.78 or AI_Config.DodgeCooldownMid
        maxStreak = 1 -- Intercala: 1 esquiva -> segura escudo -> 1 esquiva!
        chanceMult = isOpenGuardRegen and 0.90 or 0.72
    else
        -- Faixa Baixa (26-41): bloqueia pocket predict aleatório; só aceita sinais reais (guard-drop/lunge/regen)!
        if reasonTag == "PREDICT_POCKET" and not isOpenGuardRegen then
            return false, false
        end
        tierCooldown = isOpenGuardRegen and 0.95 or AI_Config.DodgeCooldownLow
        maxStreak = 1
        chanceMult = isOpenGuardRegen and 0.75 or 0.45
    end

    if (now - AI_State.LastPredictDodgeTick) < tierCooldown then return false, false end
    if (now - AI_State.LastDodgeTick) < 0.36 then return false, false end

    -- Controle de alternância "dá esquiva -> segura um pouco o escudo -> dá esquiva":
    -- Se já atingiu o limite de esquivas seguidas (sem regenerar escudo aberto) e ainda não intercalou bloqueio,
    -- espera a pausa de guarda (MidTierMinShieldPause) antes de esquivar de novo!
    if (not isOpenGuardRegen) and AI_State.StrategicDodgeStreak >= maxStreak then
        if (now - AI_State.LastDodgeTick) < AI_Config.MidTierMinShieldPause then
            return false, false
        else
            AI_State.StrategicDodgeStreak = 0
        end
    end

    local bonus = isOpenGuardRegen and 14 or 0
    local finalChance = math.clamp(math.floor(chancePercent * chanceMult + bonus), 10, 94)
    if math.random(1, 100) > finalChance then return false, true end

    local dodgeKey = (math.random(1, 2) == 1) and AI_Config.DodgeLeftKey or AI_Config.DodgeRightKey
    if ExecuteInstantDodge(dodgeKey, reasonTag, false) then
        AI_State.LastPredictDodgeTick = now
        AI_State.PredictFlashUntil = now + 0.65
        AI_State.BlocksSinceLastDodge = 0
        AI_State.StatusText = labelText .. " (" .. dodgeKey.Name .. ")!"
        return true, true
    end
    return false, false
end

-- ------------------------------------------------------------------------------
-- 5. MOTOR DE SOCO PRECISION 670ms (AGRESSIVO MESMO REGENERANDO ESCUDO!)
-- ------------------------------------------------------------------------------
local function ExecutePunch(reason, customCadence, allowPreEndDodge)
    if not IsAliveSession() or not AI_Config.MasterEnabled or not AI_State.InCombatMode then return false end
    local now = tick()

    if not CanDealFullDamage(now) then return false end
    if now < AI_State.NextAttackAllowed and not allowPreEndDodge and not AI_State.PendingOpenGuardCounter and not AI_State.PendingDodgePunish and not AI_State.OppIsStunned then
        return false
    end
    if AI_State.IsAttacking or AI_State.IsClickingPunch or AI_State.IsDodging or AI_State.PendingDodge then return false end
    if (not allowPreEndDodge) and (not AI_State.OppIsStunned) and OpponentIsDodging() then return false end

    local char = LocalPlayer.Character
    local myStamina = char and char:GetAttribute("Stamina") or 100
    local myBlock = char and char:GetAttribute("BlockHealth") or 30
    if myStamina < AI_Config.MinStaminaToAttack then
        return false
    end

    AI_State.IsAttacking = true
    AI_State.IsClickingPunch = true
    AI_State.LastPunchTick = now
    AI_State.PendingOpenGuardCounter = false
    AI_State.PendingDodgePunish = false

    local isStunRush = AI_State.OppIsStunned
    local isKillerFinish = AI_State.IsKillerFinishMode
    local isPressureHunt = AI_State.IsPressureHuntMode
    local isCritDodge = (AI_State.CriticalHPPhase == "DODGE")
    local isCritShieldStop = (AI_State.CriticalHPPhase == "SHIELD")

    -- Quando o escudo está regenerando (ou CRIT:DODGE) e temos boa estamina (>= 34), usa Punch-Slip (Soco + Esquiva)
    -- para bater agressivo enquanto o escudo enche; se estamina está entre 18-33, bate soco limpo de guarda aberta sem secar!
    local usePunchSlip = (not isStunRush) and (not isKillerFinish) and (not isCritShieldStop)
        and (AI_State.ShieldRegenMode or myBlock <= AI_Config.ShieldPunchSlipZone or isCritDodge)
        and (myStamina >= 34)

    local cadence = math.max(AI_Config.FullDamagePunchInterval, customCadence or AI_Config.BasePunchCadence)
    AI_State.NextAttackAllowed = now + cadence + RandRange(0.000, 0.022)

    task.spawn(function()
        if AI_State.IsHoldingShield then
            SetShield(false)
            task.wait(AI_Config.ShieldToPunchGap)
        end

        if not IsAliveSession() or not AI_State.InCombatMode or AI_State.IsDodging then
            AI_State.IsClickingPunch = false
            AI_State.IsAttacking = false
            return
        end

        local viewport = workspace.CurrentCamera and workspace.CurrentCamera.ViewportSize or Vector2.new(1280, 720)
        local cx, cy = math.floor(viewport.X / 2), math.floor(viewport.Y / 2)

        if usePunchSlip then
            AI_State.StatusText = isCritDodge
                and string.format("🌪️🥊 CRIT: Soco + Esquiva (Escudo %d/%d)!", math.floor(myBlock), AI_Config.CriticalShieldRefilled)
                or string.format("🌪️🥊 Agressivo c/ Guarda Aberta (Escudo %d/%d)!", math.floor(myBlock), AI_Config.ShieldRegenReady)
        else
            AI_State.StatusText = "🥊 " .. (reason or "Soco Calibrado 670ms (Dano Máximo)!")
        end

        AI_State.LastPunchTick = tick()
        pcall(function()
            VirtualInputManager:SendMouseButtonEvent(cx, cy, 0, true, game, 1)
        end)

        if usePunchSlip then
            task.wait(AI_Config.PunchSlipDelay)
            if IsAliveSession() and AI_State.InCombatMode and (not AI_State.IsDodging) and (tick() - AI_State.LastDodgeTick) >= 0.34 then
                AI_State.LastDodgeTick = tick()
                AI_State.StrategicDodgeStreak = AI_State.StrategicDodgeStreak + 1
                AI_State.IsDodging = true

                local slipKey
                if myBlock <= AI_Config.ShieldCriticalBreak then
                    AI_State.SlipBackdashCounter = AI_State.SlipBackdashCounter + 1
                    if AI_State.SlipBackdashCounter >= 2 then
                        AI_State.SlipBackdashCounter = 0
                        slipKey = AI_Config.DodgeBackKey
                        AI_State.StatusText = "💨 Punch-Backdash [F] -> Regenerando Escudo!"
                    else
                        slipKey = (math.random(1, 2) == 1) and AI_Config.DodgeLeftKey or AI_Config.DodgeRightKey
                    end
                else
                    slipKey = (math.random(1, 2) == 1) and AI_Config.DodgeLeftKey or AI_Config.DodgeRightKey
                end

                pcall(function()
                    VirtualInputManager:SendKeyEvent(true, slipKey, false, game)
                    task.wait(0.028)
                    VirtualInputManager:SendKeyEvent(false, slipKey, false, game)
                end)
                AI_State.IsDodging = false
            end
            local remHold = math.max(0.020, AI_Config.PunchHoldDuration - AI_Config.PunchSlipDelay - 0.028)
            task.wait(remHold)
            pcall(function()
                VirtualInputManager:SendMouseButtonEvent(cx, cy, 0, false, game, 1)
            end)
            AI_State.IsClickingPunch = false
            AI_State.IsAttacking = false
            return
        end

        local overlapWait = math.min(AI_Config.ShieldRaiseAfterPunch, AI_Config.PunchHoldDuration)
        task.wait(overlapWait)

        local root = char and char:FindFirstChild("HumanoidRootPart")
        local curOpp = AI_State.OpponentModel
        local oppRoot = curOpp and curOpp:FindFirstChild("HumanoidRootPart")
        local dist = (root and oppRoot) and (oppRoot.Position - root.Position).Magnitude or 99
        if isCritShieldStop then
            -- No soco estratégico (<10 HP), reergue o escudo imediatamente!
            SetShield(true)
        elseif (not isStunRush)
            and (not isKillerFinish)
            and (not isCritDodge)
            and (not (isPressureHunt and AI_State.OppIsRetreating and dist > AI_Config.AntiRegenDropGuardDist))
            and dist <= AI_Config.GuardOnDist
            and not AI_State.IsDodging and not AI_State.PendingDodge
            and not AI_State.ShieldRegenMode and not AI_State.IsCuttingRing then
            SetShield(true)
        end

        local remainingMouse = math.max(0.015, AI_Config.PunchHoldDuration - overlapWait)
        task.wait(remainingMouse)
        pcall(function()
            VirtualInputManager:SendMouseButtonEvent(cx, cy, 0, false, game, 1)
        end)

        AI_State.IsClickingPunch = false

        local rivalActiveRecently = (tick() - AI_State.LastOppAttackTick) < 1.65
        local curStam = char and char:GetAttribute("Stamina") or 100
        local baitChance = isCritDodge and 75 or (isPressureHunt and 30 or AI_Config.PostPunchPredictChance)
        local wantBaitPredict = AI_Config.EnableTruePredict
            and (rivalActiveRecently or isCritDodge)
            and (not isStunRush)
            and (not isKillerFinish)
            and (not isCritShieldStop)
            and (not AI_State.StaminaRecoveryMode)
            and (not AI_State.OppIsRetreating)
            and dist <= AI_Config.PredictDodgeRange
            and curStam >= AI_Config.StamTierMid
            and math.random(1, 100) <= baitChance

        if wantBaitPredict then
            local baitWait = RandRange(AI_Config.PostPunchBaitMinDelay, AI_Config.PostPunchBaitMaxDelay)
            task.wait(baitWait)
            AI_State.IsAttacking = false
            local didPredict = TryProactivePredictDodge("PREDICT_POST_PUNCH", 100, isCritDodge and "🛡️🔮 CRIT: Esquiva Pós-Soco" or "🔮 Predict Pós-Soco (Antecipando Contra)")
            if didPredict then
                return
            end
        else
            local holdDuration = (isStunRush or isKillerFinish or isPressureHunt) and 0.08 or (AI_Config.GuardHoldAfterPunch + RandRange(-0.02, 0.02))
            local guardStart = os.clock()
            while (os.clock() - guardStart) < holdDuration do
                local canBreakForOpening = CanDealFullDamage() and (
                    AI_State.OppIsStunned
                    or AI_State.PendingDodgePunish
                    or AI_State.PendingOpenGuardCounter
                    or IsOpponentDodgeEndingSoon(AI_State.OpponentModel)
                )
                if not IsAliveSession() or not AI_State.InCombatMode or AI_State.IsDodging or AI_State.PendingDodge or canBreakForOpening then
                    break
                end
                RunService.Heartbeat:Wait()
            end
            AI_State.IsAttacking = false
        end

        if not AI_State.IsDodging and not AI_State.PendingDodgePunish and not AI_State.PendingOpenGuardCounter then
            if isStunRush then
                AI_State.StatusText = "💥🔥 STUN RUSH: Rival Tonto — Finalizando 670ms!"
            elseif isCritShieldStop then
                AI_State.StatusText = string.format("🛡️ CRIT:SHIELD (<=10 HP | Escudo %d -> 5)", math.floor(myBlock))
            elseif isCritDodge then
                AI_State.StatusText = string.format("🛡️⚡ CRIT:DODGE (Enchendo Escudo: %d/%d)", math.floor(myBlock), AI_Config.CriticalShieldRefilled)
            elseif isKillerFinish then
                AI_State.StatusText = "🩸🔥 MODO FINISH: Pressionando p/ Nocaute!"
            elseif isPressureHunt then
                AI_State.StatusText = "🔥 PRESSURE: Impedindo Escudo do Rival Regenerar!"
            elseif AI_State.ShieldRegenMode then
                AI_State.StatusText = string.format("⚡ Agressivo c/ Guarda Aberta (Escudo %d/%d)", math.floor(myBlock), AI_Config.ShieldRegenReady)
            else
                AI_State.StatusText = "🛡️ Guarda Overlap Ativa (670ms)"
            end
        end
    end)

    return true
end

local function ExecuteUltimate()
    if not IsAliveSession() or not AI_Config.MasterEnabled or not AI_State.InCombatMode or AI_State.IsAttacking or AI_State.IsDodging then return end
    AI_State.IsAttacking = true
    AI_State.IsClickingPunch = true
    AI_State.StatusText = "⚡💥 ULTIMATE POWER PUNCH [Tecla R]!"

    task.spawn(function()
        if AI_State.IsHoldingShield then SetShield(false) task.wait(0.01) end
        pcall(function()
            VirtualInputManager:SendKeyEvent(true, AI_Config.UltimateKey, false, game)
            task.wait(0.04)
            VirtualInputManager:SendKeyEvent(false, AI_Config.UltimateKey, false, game)
        end)
        task.wait(0.35)
        AI_State.IsClickingPunch = false
        AI_State.IsAttacking = false
        AI_State.LastPunchTick = tick()
        AI_State.NextAttackAllowed = tick() + AI_Config.FullDamagePunchInterval
        if not AI_State.ShieldRegenMode and AI_State.CriticalHPPhase ~= "DODGE" and not AI_State.OppIsStunned then
            SetShield(true)
        end
    end)
end

-- ------------------------------------------------------------------------------
-- 6. REATOR DEFENSIVO + SOCO ESTRATÉGICO (<10 HP) + CONTRA NA GUARDA ABERTA
-- ------------------------------------------------------------------------------
local function ScheduleOpenGuardCounter(oppModel)
    if AI_State.PendingBlockCounter then return end
    if AI_State.StaminaRecoveryMode and not AI_State.IsKillerFinishMode and not AI_State.OppIsStunned then
        return
    end
    AI_State.PendingBlockCounter = true

    local now = tick()
    local delayTime = AI_Config.OpenGuardCounterDelay
    if now < AI_State.OppIsInFlurryUntil and not AI_State.IsKillerFinishMode and not AI_State.OppIsStunned then
        delayTime = math.max(0.19, AI_State.OppIsInFlurryUntil - now)
    end

    local waitFor670 = (AI_State.LastPunchTick + AI_Config.FullDamagePunchInterval) - (now + delayTime)
    if waitFor670 > 0 and waitFor670 <= 0.24 then
        delayTime = delayTime + waitFor670
    end

    task.delay(delayTime, function()
        AI_State.PendingBlockCounter = false
        if not IsAliveSession() or not AI_Config.MasterEnabled or not AI_State.InCombatMode then return end
        if AI_State.IsAttacking or AI_State.IsDodging or AI_State.PendingDodge then return end
        if AI_State.StaminaRecoveryMode and not AI_State.IsKillerFinishMode and not AI_State.OppIsStunned then
            return
        end

        local char = LocalPlayer.Character
        local myBlock = char and char:GetAttribute("BlockHealth") or 30
        local myStamina = char and char:GetAttribute("Stamina") or 100
        if tick() < AI_State.OppIsInFlurryUntil and myBlock >= 14 and not AI_State.IsKillerFinishMode then
            return
        end

        local root = char and char:FindFirstChild("HumanoidRootPart")
        local oppRoot = oppModel and oppModel:FindFirstChild("HumanoidRootPart")
        local oppHum = oppModel and oppModel:FindFirstChild("Humanoid")
        if not root or not oppRoot or IsOpponentDowned(oppModel, oppHum) then return end

        local dist = (oppRoot.Position - root.Position).Magnitude

        -- Em CRIT:SHIELD (<=10 HP), só dá o soco estratégico se o rival colou pressionando E temos estamina sobrando!
        if AI_State.CriticalHPPhase == "SHIELD" then
            if dist <= AI_Config.CriticalStopPunchDist and myStamina >= AI_Config.CriticalStopPunchMinStam and CanDealFullDamage() and not OpponentIsDodging() then
                ExecutePunch("🎯🥊 Soco Estratégico (<=10 HP) — Afastando Rival!", AI_Config.FullDamagePunchInterval, false)
            end
            return
        end

        if dist <= AI_Config.StrikeDistanceFar and myStamina >= AI_Config.MinStaminaToAttack and not OpponentIsDodging() then
            if CanDealFullDamage() then
                AI_State.PendingOpenGuardCounter = true
                ExecutePunch(
                    AI_State.IsKillerFinishMode and "🩸🥊 FINISH na Guarda Aberta (9 Dmg)!" or "⚡🥊 Contra-Golpe na Guarda Aberta (9 Dmg)!",
                    AI_Config.FullDamagePunchInterval,
                    false
                )
            end
        end
    end)
end

local function OnOpponentAttackSignal(oppModel, isPowerPunch, signalSource)
    if not IsAliveSession() or not AI_Config.MasterEnabled or not AI_State.InCombatMode then return end
    if AI_State.IsDodging or AI_State.PendingDodge then return end

    local now = tick()
    AI_State.OppGuardOpenUntil = now + AI_Config.OpenGuardCounterWindow
    if not AI_State.StaminaRecoveryMode and AI_State.CriticalHPPhase ~= "SHIELD" then
        AI_State.PendingOpenGuardCounter = true
    end

    if AI_State.LastOppAttackTick > 0 then
        local deltaAttack = now - AI_State.LastOppAttackTick
        if deltaAttack >= 0.25 and deltaAttack <= 2.20 then
            table.insert(AI_State.OppAttackIntervalHistory, deltaAttack)
            if #AI_State.OppAttackIntervalHistory > 4 then
                table.remove(AI_State.OppAttackIntervalHistory, 1)
            end
            local sum = 0
            for _, val in ipairs(AI_State.OppAttackIntervalHistory) do sum = sum + val end
            AI_State.EstimatedOppCadence = sum / #AI_State.OppAttackIntervalHistory

            if deltaAttack <= 0.48 then
                AI_State.OppComboCount = AI_State.OppComboCount + 1
                AI_State.OppIsInFlurryUntil = now + AI_Config.AntiFlurryHoldWindow
                UpdateAdaptiveProfile()
            end
        end
    end
    AI_State.LastOppAttackTick = now

    local oppHum = oppModel:FindFirstChild("Humanoid")
    if IsOpponentDowned(oppModel, oppHum) then return end

    local char = LocalPlayer.Character
    if not char then return end
    local root = char:FindFirstChild("HumanoidRootPart")
    local oppRoot = oppModel:FindFirstChild("HumanoidRootPart")
    if not root or not oppRoot then return end

    local dist = (oppRoot.Position - root.Position).Magnitude
    local threatRange = isPowerPunch and AI_Config.PowerThreatDistance or AI_Config.DodgeThreatDistance
    if dist > threatRange then return end

    if (not isPowerPunch) and (now - AI_State.LastDecisionTick) < 0.16 then
        return
    end
    AI_State.LastDecisionTick = now

    local myBlock = char:GetAttribute("BlockHealth") or 30
    local myStamina = char:GetAttribute("Stamina") or 100
    local isHoldingShieldRecover = AI_State.StaminaRecoveryMode or (AI_State.CriticalHPPhase == "SHIELD")
    local isCritDodge = (AI_State.CriticalHPPhase == "DODGE")

    if (not isHoldingShieldRecover) and myBlock <= AI_Config.ShieldRegenTrigger then
        AI_State.ShieldRegenMode = true
    elseif myBlock >= AI_Config.ShieldRegenReady and not isCritDodge then
        AI_State.ShieldRegenMode = false
    end

    -- ESQUIVA 0ms EM POWER PUNCH / ULT OU ESCUDO <= 5 PONTOS
    if (isPowerPunch or myBlock <= AI_Config.ShieldCriticalBreak) and myStamina >= AI_Config.MinStaminaForSingleDodge then
        local dodgeKey = (math.random(1, 2) == 1) and AI_Config.DodgeLeftKey or AI_Config.DodgeRightKey
        if ExecuteInstantDodge(dodgeKey, "POWER_OR_LOW_SHIELD", false) then
            AI_State.BlocksSinceLastDodge = 0
            AI_State.StatusText = isPowerPunch
                and "⚡ Esquiva 0ms (Power Punch / Ult)!"
                or "⚡ Esquiva Estratégica (Escudo <= 5)!"
            return
        end
    end

    -- FASE CRIT:SHIELD (<= 10 HP, escudo > 5) -> Segura escudo até 5 pontos; se rival pressionar colado, devolve 1 soco estratégico!
    if AI_State.CriticalHPPhase == "SHIELD" then
        if myBlock > AI_Config.CriticalShieldFloor then
            AI_State.BlocksSinceLastDodge = AI_State.BlocksSinceLastDodge + 1
            AI_State.StrategicDodgeStreak = 0
            if not AI_State.IsClickingPunch then
                SetShield(true)
            end
            if dist <= AI_Config.CriticalStopPunchDist and myStamina >= AI_Config.CriticalStopPunchMinStam then
                ScheduleOpenGuardCounter(oppModel)
            end
        end
        return
    end

    -- RECOVER NORMAL / BAIXA ESTAMINA -> Segura escudo firme p/ recuperar estamina!
    if AI_State.StaminaRecoveryMode or (myStamina <= AI_Config.StaminaSaveThreshold and myBlock > AI_Config.ShieldCriticalBreak) then
        if myBlock > AI_Config.ShieldCriticalBreak then
            AI_State.BlocksSinceLastDodge = AI_State.BlocksSinceLastDodge + 1
            AI_State.StrategicDodgeStreak = 0
            if not AI_State.IsClickingPunch then
                SetShield(true)
                AI_State.StatusText = string.format("🛡️ Segurando Escudo -> Recuperando Estamina (%d)", math.floor(myStamina))
            end
        end
        return
    end

    -- FASE CRIT:DODGE ou ShieldRegen (guarda aberta enchendo escudo): esquiva com orçamento + devolve 670ms!
    if isCritDodge or AI_State.ShieldRegenMode then
        if myStamina >= 24 then
            task.delay(0.17, function()
                TryProactivePredictDodge("OPEN_GUARD_DODGE", 80, isCritDodge and "🛡️🔮 CRIT: Desvio + Soco (Enchendo Escudo)" or "🔮 Esquiva + Soco (Regen Escudo)")
            end)
        end
        ScheduleOpenGuardCounter(oppModel)
        return
    end

    -- SOCO NORMAL COM GUARDA SAUDÁVEL: Absorve limpo (reseta streak de esquiva!) + Contra 670ms + Anti-Combo Predict se estamina permitir!
    if myBlock > AI_Config.ShieldCriticalBreak then
        AI_State.BlocksSinceLastDodge = AI_State.BlocksSinceLastDodge + 1
        AI_State.StrategicDodgeStreak = 0
        if not AI_State.IsClickingPunch then
            SetShield(true)
        end

        if AI_Config.EnableTruePredict and (not AI_State.IsKillerFinishMode) and (not AI_State.OppIsStunned)
            and myStamina >= AI_Config.StamTierMid
            and (AI_State.OppComboCount >= 1 or AI_State.EstimatedOppCadence <= 0.68) then
            task.delay(0.17, function()
                TryProactivePredictDodge("PREDICT_ANTI_COMBO", AI_Config.AntiComboPreDodgeChance, "🔮 Predict Anti-Combo (Antes do 2º Hit)")
            end)
        end

        AI_State.StatusText = AI_State.IsKillerFinishMode
            and "🩸🛡️ Absorveu -> FINISH na Guarda Aberta!"
            or "🛡️ Absorveu Limpo -> Contra na Guarda Aberta (670ms)!"
        ScheduleOpenGuardCounter(oppModel)
        return
    end
end

-- ------------------------------------------------------------------------------
-- 7. SINAIS DO OPONENTE (MONITOR ESCUDO/ESTAMINA + QUEDA DE GUARDA + ESQUIVA)
-- ------------------------------------------------------------------------------
local function DisconnectOpponentSignals()
    for _, conn in ipairs(AI_State.OpponentConnections) do
        pcall(function() conn:Disconnect() end)
    end
    AI_State.OpponentConnections = {}
end

local function IsNonAttackAnimName(animName)
    return string.find(animName, "idle") or string.find(animName, "walk")
        or string.find(animName, "run") or string.find(animName, "block")
        or string.find(animName, "guard") or string.find(animName, "dodge")
        or string.find(animName, "slip") or string.find(animName, "weave")
        or string.find(animName, "dash") or string.find(animName, "step")
        or string.find(animName, "roll") or string.find(animName, "evade")
        or string.find(animName, "stun") or string.find(animName, "dizzy")
        or string.find(animName, "stagger") or string.find(animName, "knock")
        or string.find(animName, "down") or string.find(animName, "emote")
        or string.find(animName, "taunt") or string.find(animName, "jump")
        or string.find(animName, "fall") or string.find(animName, "climb")
        or string.find(animName, "hurt") or string.find(animName, "damage")
        or string.find(animName, "hitreact") or string.find(animName, "equip")
end

local function BindOpponentSignals(oppModel)
    DisconnectOpponentSignals()
    if not oppModel then return end

    AI_State.OppWasBlocking = IsOpponentBlockingNow(oppModel)
    AI_State.OppBlockStartTick = AI_State.OppWasBlocking and tick() or 0
    AI_State.LastObservedOppStamina = oppModel:GetAttribute("Stamina") or 100
    AI_State.LastObservedOppBlock = oppModel:GetAttribute("BlockHealth") or 30

    local oppStamConn = oppModel:GetAttributeChangedSignal("Stamina"):Connect(function()
        if not IsAliveSession() or not AI_State.InCombatMode then return end
        local cur = oppModel:GetAttribute("Stamina") or 100
        if cur > AI_State.LastObservedOppStamina and cur < 98 then
            AI_State.OppRegenUntil = tick() + AI_Config.OppRegenHoldWindow
        end
        AI_State.LastObservedOppStamina = cur
    end)
    table.insert(AI_State.OpponentConnections, oppStamConn)

    local oppBlkConn = oppModel:GetAttributeChangedSignal("BlockHealth"):Connect(function()
        if not IsAliveSession() or not AI_State.InCombatMode then return end
        local cur = oppModel:GetAttribute("BlockHealth") or 30
        if cur > AI_State.LastObservedOppBlock and cur < 29 then
            AI_State.OppShieldRegenUntil = tick() + AI_Config.OppRegenHoldWindow
            AI_State.OppRegenUntil = tick() + AI_Config.OppRegenHoldWindow
        end
        AI_State.LastObservedOppBlock = cur
    end)
    table.insert(AI_State.OpponentConnections, oppBlkConn)

    local function HandleGuardAttrChange()
        if not IsAliveSession() or not AI_State.InCombatMode then return end
        local now = tick()
        local isBlocking = IsOpponentBlockingNow(oppModel)
        if isBlocking then
            if not AI_State.OppWasBlocking then
                AI_State.OppBlockStartTick = now
            end
            AI_State.OppWasBlocking = true
        else
            local heldFor = now - AI_State.OppBlockStartTick
            local wasRealGuard = AI_State.OppWasBlocking and (heldFor >= AI_Config.GuardDropMinHoldTime)
            AI_State.OppWasBlocking = false
            if wasRealGuard and oppModel:GetAttribute("InDodgingState") ~= true and not AI_State.OppIsRetreating and not AI_State.OppIsStunned then
                TryProactivePredictDodge("PREDICT_GUARD_DROP", AI_Config.GuardDropPredictChance, "🔮 Predict Queda de Guarda (Antes do Soco)")
            end
        end
    end

    for _, attrName in ipairs({ "Blocking", "IsBlocking", "Guarding", "InBlockingState" }) do
        table.insert(AI_State.OpponentConnections, oppModel:GetAttributeChangedSignal(attrName):Connect(HandleGuardAttrChange))
    end

    local dodgeConn = oppModel:GetAttributeChangedSignal("InDodgingState"):Connect(function()
        if not IsAliveSession() then return end
        local isDodging = oppModel:GetAttribute("InDodgingState")
        if isDodging then
            AI_State.OpponentDodgeStart = tick()
            AI_State.PreEndPunishFiredForDodge = false
            AI_State.OppDodgeCount = AI_State.OppDodgeCount + 1
            UpdateAdaptiveProfile()
            AI_State.StatusText = "👀 Rival Esquivando: Mirando Pré-Fim da Animação..."
        else
            local now = tick()
            AI_State.OpponentDodgeEndTick = now
            local dur = now - AI_State.OpponentDodgeStart
            if dur >= 0.15 and dur <= 0.45 then
                AI_State.EstimatedOppDodgeDuration = AI_State.EstimatedOppDodgeDuration * 0.65 + dur * 0.35
            end
            if not AI_State.PreEndPunishFiredForDodge then
                AI_State.PendingDodgePunish = true
            end
        end
    end)
    table.insert(AI_State.OpponentConnections, dodgeConn)

    local conn1 = oppModel:GetAttributeChangedSignal("LastPunchTime"):Connect(function()
        OnOpponentAttackSignal(oppModel, false, "ATTR_TIME")
    end)
    table.insert(AI_State.OpponentConnections, conn1)

    local conn2 = oppModel:GetAttributeChangedSignal("Action"):Connect(function()
        if oppModel:GetAttribute("Action") == true and oppModel:GetAttribute("InDodgingState") ~= true then
            OnOpponentAttackSignal(oppModel, false, "ATTR_ACTION")
        end
    end)
    table.insert(AI_State.OpponentConnections, conn2)

    local conn3 = oppModel:GetAttributeChangedSignal("PowerPunchThrown"):Connect(function()
        if oppModel:GetAttribute("PowerPunchThrown") == true then
            OnOpponentAttackSignal(oppModel, true, "ATTR_POWER")
        end
    end)
    table.insert(AI_State.OpponentConnections, conn3)

    local oppHum = oppModel:FindFirstChild("Humanoid")
    local oppAnimator = oppHum and (oppHum:FindFirstChildOfClass("Animator") or oppHum:FindFirstChild("Animator"))
    if oppAnimator then
        local animConn = oppAnimator.AnimationPlayed:Connect(function(track)
            if not IsAliveSession() or not AI_State.InCombatMode then return end

            local animName = track.Animation and track.Animation.Name:lower() or ""

            if string.find(animName, "block") or string.find(animName, "guard") then
                local startAt = tick()
                AI_State.OppWasBlocking = true
                AI_State.OppBlockStartTick = startAt
                local stopConn
                stopConn = track.Stopped:Connect(function()
                    if stopConn then pcall(function() stopConn:Disconnect() end) end
                    if not IsAliveSession() or not AI_State.InCombatMode then return end
                    local heldFor = tick() - startAt
                    AI_State.OppWasBlocking = false
                    if heldFor >= AI_Config.GuardDropMinHoldTime and oppModel:GetAttribute("InDodgingState") ~= true and not AI_State.OppIsRetreating and not AI_State.OppIsStunned then
                        TryProactivePredictDodge("PREDICT_GUARD_ANIM_DROP", AI_Config.GuardDropPredictChance, "🔮 Predict Soltou Guarda (Antes do Soco)")
                    end
                end)
                table.insert(AI_State.OpponentConnections, stopConn)
                return
            end

            if oppModel:GetAttribute("InDodgingState") == true or (tick() - AI_State.OpponentDodgeStart) < 0.20 then
                return
            end

            if IsNonAttackAnimName(animName) then return end

            local isHeavy = string.find(animName, "heavy") or string.find(animName, "power")
                or string.find(animName, "ult") or string.find(animName, "super")
            local isNamedPunch = isHeavy or string.find(animName, "punch") or string.find(animName, "jab")
                or string.find(animName, "hook") or string.find(animName, "upper")
                or string.find(animName, "cross") or string.find(animName, "straight")
                or string.find(animName, "swing") or string.find(animName, "combo")
                or string.find(animName, "body") or string.find(animName, "m1")
                or string.find(animName, "m2") or string.find(animName, "light")
                or string.find(animName, "attack") or string.find(animName, "strike")

            if isNamedPunch then
                OnOpponentAttackSignal(oppModel, isHeavy, "ANIM_NAME")
            end
        end)
        table.insert(AI_State.OpponentConnections, animConn)
    end
end

-- ------------------------------------------------------------------------------
-- 8. DETECÇÃO DE COMBATE NO RINGUE (JOGADORES E BOTS)
-- ------------------------------------------------------------------------------
local function DetectActiveCombat(char)
    if not char then return false, nil end

    local parent = char.Parent
    local inRing = parent and (parent.Name == "Player1" or parent.Name == "Player2")

    if not inRing then
        if AI_Config.ManualSparringActive then
            local myRoot = char:FindFirstChild("HumanoidRootPart")
            if myRoot then
                local closestOpp = nil
                local closestDist = 20
                for _, obj in ipairs(workspace:GetChildren()) do
                    if obj:IsA("Model") and obj ~= char and obj:FindFirstChild("Humanoid") and obj:FindFirstChild("HumanoidRootPart") then
                        local d = (obj.HumanoidRootPart.Position - myRoot.Position).Magnitude
                        if d < closestDist then
                            local oppHum = obj:FindFirstChild("Humanoid")
                            if oppHum and oppHum.Health > 0 then
                                closestDist = d
                                closestOpp = obj
                            end
                        end
                    end
                end
                if closestOpp then return true, closestOpp end
            end
        end
        return false, nil
    end

    local playersFolder = parent.Parent
    if playersFolder and playersFolder.Name == "Players" then
        local oppSlot = (parent.Name == "Player1") and "Player2" or "Player1"
        local slotObj = playersFolder:FindFirstChild(oppSlot)
        if slotObj then
            for _, child in ipairs(slotObj:GetChildren()) do
                if child:IsA("Model") and child ~= char then
                    local oppHum = child:FindFirstChild("Humanoid")
                    local oppRoot = child:FindFirstChild("HumanoidRootPart")
                    if oppHum and oppHum.Health > 0 and oppRoot then
                        return true, child
                    end
                end
            end
        end
    end

    return false, nil
end

-- ------------------------------------------------------------------------------
-- 9. LOCOMOÇÃO PRO-HUMANA + RECUO <=10 HP + SPRINT STUN RUSH
-- ------------------------------------------------------------------------------
local function IsPlayerManuallyMoving()
    return UserInputService:IsKeyDown(Enum.KeyCode.W)
        or UserInputService:IsKeyDown(Enum.KeyCode.A)
        or UserInputService:IsKeyDown(Enum.KeyCode.S)
        or UserInputService:IsKeyDown(Enum.KeyCode.D)
end

local function UpdateGuardForDistance(dist, isCuttingRunner, readyToStrikeNow)
    if AI_State.IsClickingPunch or AI_State.IsDodging or AI_State.PendingDodge then return end

    if AI_State.OppIsStunned then
        SetShield(false)
        return
    end

    -- CRIT:SHIELD (<=10 HP com escudo > 5) ou RECOVER ou RETREAT -> SEGURA ESCUDO FIRME!
    if AI_State.CriticalHPPhase == "SHIELD" or AI_State.StaminaRecoveryMode or AI_State.MoveMode == "RETREAT" then
        SetShield(true)
        return
    end

    -- CRIT:DODGE ou ShieldRegenMode -> GUARDA ABERTA p/ encher escudo enquanto esquiva e bate!
    if AI_State.CriticalHPPhase == "DODGE" or AI_State.ShieldRegenMode then
        SetShield(false)
        return
    end

    if readyToStrikeNow then
        return
    end

    local now = tick()
    local canDropSmoothly = (now - AI_State.LastShieldUpTick) >= AI_Config.GuardAntiFlickerTime
    local recentOppAttack = (now - AI_State.LastOppAttackTick) < 0.45

    if (AI_State.IsPressureHuntMode or AI_State.OppIsRetreating or AI_State.IsKillerFinishMode)
        and dist > AI_Config.AntiRegenDropGuardDist and (not recentOppAttack) and canDropSmoothly then
        SetShield(false)
        return
    end

    if isCuttingRunner and dist > AI_Config.RingCutDropGuardDist and (not recentOppAttack) and canDropSmoothly then
        SetShield(false)
        return
    end

    if dist <= AI_Config.GuardOnDist then
        SetShield(true)
    elseif dist >= AI_Config.GuardOffDist and canDropSmoothly then
        SetShield(false)
    end
end

local function ComputeRingCutDirection(root, oppRoot, hum, dist, dirToOpp, rightVec, oppLatSigned, oppLatSpeed)
    local oppVel = AI_State.OppSmoothVel
    local mySpeed = math.max(hum and hum.WalkSpeed or 15, 12)
    local tLead = math.clamp((dist / mySpeed) * AI_Config.RingCutLeadMult, 0.40, AI_Config.RingCutMaxLead)

    local latSign = (oppLatSigned >= 0) and 1 or -1
    local diagRatio = math.clamp(oppLatSpeed / 5.5, AI_Config.RingCutDiagMinRatio, AI_Config.RingCutDiagMaxRatio)
    local diagCutVec = (dirToOpp + rightVec * (latSign * diagRatio)).Unit

    local chordDir = diagCutVec
    local center = AI_State.RingCenter
    if center then
        local cx = oppRoot.Position.X - center.X
        local cz = oppRoot.Position.Z - center.Z
        local rSq = cx * cx + cz * cz
        local oppR = math.sqrt(rSq)

        if oppR >= 2.2 then
            local omega = math.clamp((cx * oppVel.Z - cz * oppVel.X) / rSq, -3.2, 3.2)
            local predAngle = math.clamp(omega * tLead, -1.35, 1.35)
            local cosA = math.cos(predAngle)
            local sinA = math.sin(predAngle)
            local rotX = cx * cosA - cz * sinA
            local rotZ = cx * sinA + cz * cosA

            local arcTarget = Vector3.new(
                center.X + rotX * AI_Config.RingCutInsideBias,
                root.Position.Y,
                center.Z + rotZ * AI_Config.RingCutInsideBias
            )
            local toArc = Vector3.new(arcTarget.X - root.Position.X, 0, arcTarget.Z - root.Position.Z)
            if toArc.Magnitude > 0.15 then
                chordDir = toArc.Unit
            end
        end
    end

    local farBlend = math.clamp((dist - 3.5) / 4.5, 0.25, 0.75)
    local combined = diagCutVec:Lerp(chordDir, farBlend)

    local curLat = rightVec:Dot(combined)
    if oppLatSpeed >= 2.2 and (curLat * latSign) < 0.48 then
        combined = (dirToOpp * 0.78 + rightVec * (latSign * 0.65)).Unit
    end

    return (combined.Magnitude > 0.05) and combined.Unit or diagCutVec
end

local function UpdateNativeMovementIntent(dt, dist, myStamina, myBlock, oppRoot, root, hum, readyToStrikeNow)
    if not AI_Config.MasterEnabled or not AI_State.InCombatMode then
        StopMovement()
        return
    end

    if not AI_Config.AutoMovement then
        StopMovement()
        UpdateGuardForDistance(dist, false, readyToStrikeNow)
        return
    end

    if AI_State.IsDodging then
        AI_State.IsCuttingRing = false
        AI_State.DesiredMoveDir = Vector3.zero
        return
    end

    local now = tick()
    local toOpp = Vector3.new(oppRoot.Position.X - root.Position.X, 0, oppRoot.Position.Z - root.Position.Z)
    local flatDist = toOpp.Magnitude
    local dirToOpp = (flatDist > 0.05) and toOpp.Unit or Vector3.zero
    local rightVec = Vector3.new(-dirToOpp.Z, 0, dirToOpp.X)

    local oppFlatVel = AI_State.OppSmoothVel
    local oppLatSigned = rightVec:Dot(oppFlatVel)
    local oppLatSpeed = math.abs(oppLatSigned)
    local oppAwaySpeed = dirToOpp:Dot(oppFlatVel)
    AI_State.OppIsRetreating = (oppAwaySpeed >= 1.35)

    -- Fuga emergencial APENAS quando escudo <= 5 E estamina baixa ao mesmo tempo!
    local needEmergencyRetreat = (not AI_State.OppIsStunned)
        and (myBlock <= AI_Config.ShieldCriticalBreak)
        and (myStamina <= (AI_State.CriticalHPMode and AI_Config.CriticalEscapeStamFloor or 18))
    local recoveredEmergency = (myStamina >= AI_Config.RetreatRecoverStam) or (myBlock >= AI_Config.RetreatRecoverBlock and myStamina >= 28)

    local chaseTrigger = (AI_State.OppIsStunned or AI_State.IsPressureHuntMode or AI_State.IsKillerFinishMode) and 3.15 or AI_Config.ChaseStartDist

    if AI_State.OppIsStunned then
        AI_State.MoveMode = (dist > 2.95) and "CHASE" or "POCKET"
        AI_State.RetreatDashUsed = false
    elseif AI_State.MoveMode == "RETREAT" then
        if recoveredEmergency then
            AI_State.MoveMode = AI_State.CriticalHPMode and "CRIT_KITE" or ((dist > chaseTrigger) and "CHASE" or "POCKET")
            AI_State.RetreatDashUsed = false
        end
    elseif needEmergencyRetreat then
        AI_State.MoveMode = "RETREAT"
        if (not AI_State.RetreatDashUsed) and dist < 4.6 and myStamina >= 10 then
            AI_State.RetreatDashUsed = true
            AI_State.StatusText = "💨 Backdash [F] -> Fuga Segura (Escudo+Estamina)!"
            ExecuteInstantDodge(AI_Config.DodgeBackKey, "RETREAT_BACKDASH", true)
        end
    elseif AI_State.CriticalHPMode then
        AI_State.MoveMode = "CRIT_KITE"
    elseif AI_State.StaminaRecoveryMode then
        AI_State.MoveMode = "RECOVER"
    else
        if AI_State.MoveMode == "RECOVER" or AI_State.MoveMode == "CRIT_KITE" then
            AI_State.MoveMode = (dist > chaseTrigger) and "CHASE" or "POCKET"
        end
        if AI_State.MoveMode == "CHASE" then
            if dist <= AI_Config.StrikeDistanceFar and CanDealFullDamage(now)
                and not AI_State.IsAttacking and not AI_State.PendingDodge
                and myStamina >= (AI_Config.MinStaminaToAttack + 2) and not OpponentIsDodging() then
                ExecutePunch(
                    AI_State.IsPressureHuntMode and "🔥🥊 Cortando Escudo na Corrida (670ms)!" or "🚶🥊 Entrada Calibrada (670ms)!",
                    AI_Config.PressurePunchCadence,
                    false
                )
            end
            if dist <= AI_Config.ChaseStopDist then
                AI_State.MoveMode = "POCKET"
            end
        elseif dist > chaseTrigger then
            AI_State.MoveMode = "CHASE"
        end
    end

    local isRivalCircling = (oppLatSpeed >= AI_Config.RingCutMinSpeed) and (oppAwaySpeed > -3.5)
    local isRivalFleeing = (oppAwaySpeed >= 1.6)
    local shouldCutRing = (not AI_State.OppIsStunned)
        and (AI_State.MoveMode ~= "RETREAT")
        and (AI_State.MoveMode ~= "RECOVER")
        and (AI_State.MoveMode ~= "CRIT_KITE")
        and ((AI_State.MoveMode == "CHASE" and (isRivalCircling or isRivalFleeing))
            or (isRivalCircling and dist > 3.00))

    AI_State.IsCuttingRing = shouldCutRing

    if now >= AI_State.NextStrafeSwitchAt then
        AI_State.NextStrafeSwitchAt = now + RandRange(AI_Config.StrafeSwitchMin, AI_Config.StrafeSwitchMax)
        local r = math.random()
        if AI_State.StrafeSign == 0 then
            AI_State.StrafeSign = (r < 0.5) and 1 or -1
        elseif r < 0.14 then
            AI_State.StrafeSign = 0
        else
            AI_State.StrafeSign = -AI_State.StrafeSign
        end
    end

    local strafeAlpha = 1 - math.exp(-4.5 * math.min(dt, 0.05))
    AI_State.SmoothStrafe = AI_State.SmoothStrafe + (AI_State.StrafeSign - AI_State.SmoothStrafe) * strafeAlpha

    if AI_State.OppIsStunned then
        if dist > AI_Config.KillerPocketDist then
            AI_State.DesiredMoveDir = dirToOpp
        elseif dist < 2.00 then
            AI_State.DesiredMoveDir = -dirToOpp * 0.25
        else
            AI_State.DesiredMoveDir = dirToOpp * 0.35 + rightVec * (AI_State.SmoothStrafe * 0.18)
        end
    elseif AI_State.MoveMode == "RETREAT" then
        if dist < AI_Config.EmergencyEscapeDist then
            local retreatScale = math.clamp((AI_Config.EmergencyEscapeDist - dist) / 1.2, 0.35, 1.0)
            local rawRetreat = (-dirToOpp + rightVec * (AI_State.SmoothStrafe * 0.35))
            AI_State.DesiredMoveDir = (rawRetreat.Magnitude > 0.05) and (rawRetreat.Unit * retreatScale) or Vector3.zero
            AI_State.StatusText = string.format("⚠️ Fuga Segura (Stam:%d Blk:%d)", math.floor(myStamina), math.floor(myBlock))
        else
            AI_State.DesiredMoveDir = rightVec * (AI_State.SmoothStrafe * 0.25)
            AI_State.StatusText = string.format("🛡️ Recuperando Estamina (%d/%d)", math.floor(myStamina), AI_Config.RetreatRecoverStam)
        end
    elseif AI_State.MoveMode == "CRIT_KITE" then
        -- <= 10 HP: recuo estratégico p/ recuperar vida/estamina circulando sem se encurralar!
        local targetSafeDist = (AI_State.CriticalHPPhase == "SHIELD") and AI_Config.CriticalRetreatDist or AI_Config.CriticalDodgeDist
        if dist < targetSafeDist then
            local backScale = math.clamp((targetSafeDist - dist) / 1.2, 0.32, 0.95)
            local rawBack = (-dirToOpp + rightVec * (AI_State.SmoothStrafe * 0.55))
            AI_State.DesiredMoveDir = (rawBack.Magnitude > 0.05) and (rawBack.Unit * backScale) or Vector3.zero
        else
            local latOrbit = rightVec * (AI_State.SmoothStrafe * 0.45)
            AI_State.DesiredMoveDir = (latOrbit.Magnitude > 0.05) and latOrbit or Vector3.zero
        end
    elseif AI_State.MoveMode == "RECOVER" then
        if dist < AI_Config.StaminaRetreatDist then
            local backScale = math.clamp((AI_Config.StaminaRetreatDist - dist) / 1.1, 0.30, 0.90)
            local rawBack = (-dirToOpp + rightVec * (AI_State.SmoothStrafe * 0.45))
            AI_State.DesiredMoveDir = (rawBack.Magnitude > 0.05) and (rawBack.Unit * backScale) or Vector3.zero
        else
            local latOnly = rightVec * (AI_State.SmoothStrafe * 0.36)
            AI_State.DesiredMoveDir = (latOnly.Magnitude > 0.05) and latOnly or Vector3.zero
        end
    elseif shouldCutRing then
        local cutDir = ComputeRingCutDirection(root, oppRoot, hum, dist, dirToOpp, rightVec, oppLatSigned, oppLatSpeed)
        AI_State.DesiredMoveDir = cutDir

        local cutSide = rightVec:Dot(cutDir)
        local sideTag = (cutSide > 0.14) and "W+D" or ((cutSide < -0.14) and "W+A" or "W")
        if not AI_State.IsAttacking then
            AI_State.StatusText = AI_State.IsPressureHuntMode
                and ("🔥 Cortando Fuga/Escudo (" .. sideTag .. " Sprint)!")
                or ("📐 Cortando Ringue (" .. sideTag .. " Diagonal)!")
        end
    elseif AI_State.MoveMode == "CHASE" then
        local vec = dirToOpp + rightVec * (AI_State.SmoothStrafe * 0.22)
        AI_State.DesiredMoveDir = (vec.Magnitude > 0.05) and vec.Unit or dirToOpp
    else
        local idealDist = AI_State.IsKillerFinishMode and AI_Config.KillerPocketDist
            or (AI_State.IsPressureHuntMode and AI_Config.PressurePocketDist
            or (AI_State.ShieldRegenMode and AI_Config.ShieldRegenPocketDist or AI_Config.IdealPocketDist))

        local radialBias = 0
        if dist > (idealDist + 0.08) then
            radialBias = math.clamp(AI_Config.PocketForwardPressure + (dist - idealDist) / 0.75, 0.42, 0.98)
        elseif dist > 2.35 then
            radialBias = (AI_State.IsKillerFinishMode or AI_State.IsPressureHuntMode) and 0.54 or (AI_Config.PocketForwardPressure * 0.72)
        elseif dist < AI_Config.TooCloseBackstepDist then
            radialBias = -math.clamp((AI_Config.TooCloseBackstepDist - dist) / 0.70, 0, 0.38)
        end

        local footworkWave = math.sin(now * 2.4) * 0.08
        local lateralBias = (AI_State.SmoothStrafe * AI_Config.StrafeStrength) + footworkWave
        local vec = dirToOpp * radialBias + rightVec * lateralBias

        if vec.Magnitude > 1.0 then
            vec = vec.Unit
        elseif vec.Magnitude < 0.06 then
            vec = Vector3.zero
        end
        AI_State.DesiredMoveDir = vec
    end

    UpdateGuardForDistance(dist, shouldCutRing, readyToStrikeNow)
end

RunService:BindToRenderStep(MOVE_STEP_NAME, Enum.RenderPriority.Input.Value + 1, function(dt)
    if not IsAliveSession() then
        pcall(function() RunService:UnbindFromRenderStep(MOVE_STEP_NAME) end)
        return
    end

    if not AI_Config.MasterEnabled or not AI_State.InCombatMode or not AI_Config.AutoMovement then
        AI_State.CurrentMoveDir = Vector3.zero
        return
    end

    if IsPlayerManuallyMoving() then
        AI_State.CurrentMoveDir = Vector3.zero
        return
    end

    local char = LocalPlayer.Character
    local hum = char and char:FindFirstChild("Humanoid")
    if not hum or hum.Health <= 0 then return end

    local target = AI_State.DesiredMoveDir
    local safeDt = math.min(dt, 0.05)
    local rate
    if target.Magnitude < 0.05 then
        rate = AI_Config.MoveDecelRate
    elseif AI_State.OppIsStunned or AI_State.IsCuttingRing or AI_State.MoveMode == "CHASE" or AI_State.IsPressureHuntMode then
        rate = AI_Config.MoveCutAccelRate
    else
        rate = AI_Config.MoveAccelRate
    end
    local alpha = 1 - math.exp(-rate * safeDt)

    AI_State.CurrentMoveDir = AI_State.CurrentMoveDir:Lerp(target, alpha)
    if AI_State.CurrentMoveDir.Magnitude < 0.02 and target.Magnitude < 0.05 then
        AI_State.CurrentMoveDir = Vector3.zero
    end

    hum:Move(AI_State.CurrentMoveDir, false)
end)

-- ------------------------------------------------------------------------------
-- 10. LOOP PRINCIPAL HEARTBEAT (STRATEGIC IQ v110.0)
-- ------------------------------------------------------------------------------
local hbConn = RunService.Heartbeat:Connect(function(dt)
    if not IsAliveSession() then return end

    if not AI_Config.MasterEnabled then
        ForceAbortAllOffense()
        AI_State.StatusText = "⛔ IA DESLIGADA NO MASTER [Tecla K]"
        return
    end

    local char = LocalPlayer.Character
    if not char then return end

    BindSelfListeners(char)

    local hum = char:FindFirstChild("Humanoid")
    local root = char:FindFirstChild("HumanoidRootPart")
    if not hum or hum.Health <= 0 or not root then
        ForceAbortAllOffense()
        return
    end

    local isReplay = (char:GetAttribute("WatchingReplay") == true)
        or (LocalPlayer:GetAttribute("WatchingKnockoutReplay") == true)
        or (char:GetAttribute("ActionsDisabled") == true)

    if isReplay then
        local skipRemote = ReplicatedStorage:FindFirstChild("RemoteEvents") and ReplicatedStorage.RemoteEvents:FindFirstChild("KnockoutReplaySkipRemote")
        if skipRemote then pcall(function() skipRemote:FireServer() end) end
        ForceAbortAllOffense()
        AI_State.StatusText = "🎬 Aguardando Round / Pulando Replay..."
        return
    end

    local inCombat, opponent = DetectActiveCombat(char)

    if AI_State.WasInCombat and not inCombat then
        AI_State.WasInCombat = false
        ForceAbortAllOffense()
    elseif inCombat then
        AI_State.WasInCombat = true
    end

    AI_State.InCombatMode = inCombat

    if not inCombat or not opponent then
        if AI_State.IsAttacking or AI_State.IsHoldingShield then ForceAbortAllOffense() end
        AI_State.StatusText = "💤 Fora de Combate (Lobby Livre)"
        return
    end

    local oppHum = opponent:FindFirstChild("Humanoid")
    local oppRoot = opponent:FindFirstChild("HumanoidRootPart")

    if IsOpponentDowned(opponent, oppHum) then
        if AI_State.IsAttacking or AI_State.IsHoldingShield then ForceAbortAllOffense() end
        AI_State.StatusText = "🏆 Oponente Nocauteado!"
        return
    end

    if AI_State.OpponentModel ~= opponent then
        AI_State.OpponentModel = opponent
        AI_State.OpponentName = opponent.Name
        AI_State.LastOppPos = oppRoot.Position
        AI_State.OppWasOutsidePocket = ((oppRoot.Position - root.Position).Magnitude > AI_Config.LungeOutsideResetDist)
        AI_State.OppSmoothVel = Vector3.zero
        AI_State.OppDodgeCount = 0
        AI_State.OppComboCount = 0
        AI_State.OppIsInFlurryUntil = 0
        AI_State.OppGuardOpenUntil = 0
        AI_State.OppRegenUntil = 0
        AI_State.OppShieldRegenUntil = 0
        AI_State.OppIsStunned = false
        AI_State.CriticalHPMode = false
        AI_State.CriticalHPPhase = "NONE"
        AI_State.StrategicDodgeStreak = 0
        AI_State.EstimatedOppDodgeDuration = 0.265
        AI_State.AdaptiveTag = "BALANCED"
        AI_State.RingCenter, AI_State.RingRadius = DetectRingGeometry(char, oppRoot)
        BindOpponentSignals(opponent)
    end

    local safeDt = math.clamp(dt, 0.001, 0.1)
    local deltaOppPos = oppRoot.Position - AI_State.LastOppPos
    local rawOppVel = (deltaOppPos.Magnitude < 12) and (deltaOppPos / safeDt) or oppRoot.AssemblyLinearVelocity
    local flatRawVel = Vector3.new(rawOppVel.X, 0, rawOppVel.Z)
    local velAlpha = 1 - math.exp(-12 * safeDt)
    AI_State.OppSmoothVel = AI_State.OppSmoothVel:Lerp(flatRawVel, velAlpha)
    AI_State.LastOppPos = oppRoot.Position

    local dist = (oppRoot.Position - root.Position).Magnitude
    local myBlock = char:GetAttribute("BlockHealth") or 30
    local myStamina = char:GetAttribute("Stamina") or 100
    local myHealth = GetFighterHealth(char)
    local myUlt = char:GetAttribute("UltimateLevel") or 0
    local oppStamina = opponent:GetAttribute("Stamina") or 100
    local oppBlock = opponent:GetAttribute("BlockHealth") or 30
    local oppHealth = GetFighterHealth(opponent)
    local now = tick()

    -- 1. DETECTOR DE STUN / TONTO DO OPONENTE
    local oppStunnedNow = IsOpponentStunnedOrDizzy(opponent, oppBlock, oppStamina)
    AI_State.OppIsStunned = oppStunnedNow and (myStamina >= AI_Config.MinStaminaToAttack)

    -- 2. DETECTOR ANTI-REGEN DE ESCUDO & ESTAMINA DO OPONENTE
    local oppShieldRegen = (now <= AI_State.OppShieldRegenUntil) or (oppBlock <= AI_Config.GuardBreakPushThreshold)
    local oppActivelyRegen = (now <= AI_State.OppRegenUntil) or oppShieldRegen
    local oppStallingLow = ((now - AI_State.LastOppAttackTick) >= AI_Config.OppStallDetectTime)
        and (oppStamina < 78 or oppBlock < 26)
    local oppTryingToReset = oppActivelyRegen or oppStallingLow or (AI_State.OppIsRetreating and (oppStamina < 80 or oppBlock < 27))

    -- 3. PROTOCOLO CRÍTICO <= 10 HP (COM HISTERESE ATÉ >= 22 HP):
    --    Fase SHIELD (segura escudo até 5 pontos -> estamina e vida sobem!)
    --    Fase DODGE  (bateu em <= 5 -> desvia + soco estratégico enquanto escudo enche até >= 22!)
    if myHealth <= AI_Config.CriticalHPThreshold then
        AI_State.CriticalHPMode = true
    elseif myHealth >= AI_Config.CriticalHPExit then
        AI_State.CriticalHPMode = false
        AI_State.CriticalHPPhase = "NONE"
    end

    if AI_State.OppIsStunned then
        AI_State.StaminaRecoveryMode = false
        AI_State.CriticalHPPhase = "NONE"
    elseif AI_State.CriticalHPMode then
        if AI_State.CriticalHPPhase == "NONE" then
            AI_State.CriticalHPPhase = (myBlock > AI_Config.CriticalShieldFloor) and "SHIELD" or "DODGE"
        elseif AI_State.CriticalHPPhase == "SHIELD" then
            if myBlock <= AI_Config.CriticalShieldFloor then
                AI_State.CriticalHPPhase = "DODGE"
            end
        elseif AI_State.CriticalHPPhase == "DODGE" then
            if myBlock >= AI_Config.CriticalShieldRefilled or (myStamina <= 28 and myBlock >= 12) then
                AI_State.CriticalHPPhase = "SHIELD"
            end
        end
        AI_State.StaminaRecoveryMode = false
        AI_State.ShieldRegenMode = (AI_State.CriticalHPPhase == "DODGE")
    else
        AI_State.CriticalHPPhase = "NONE"

        -- VIDA BAIXA (11-35 HP) + ESTAMINA BAIXA (<= 28) -> Recua curto, enche estamina até 68 e volta pra cima!
        local isLowHP = (myHealth <= AI_Config.LowHPThreshold)
        local stamTrig = isLowHP and AI_Config.LowHPLowStamTrigger or AI_Config.StaminaSaveThreshold
        local stamExit = isLowHP and AI_Config.LowHPStamRecoverExit or AI_Config.StaminaRecoverExit
        local urgentKOOverride = (not isLowHP) and (oppHealth <= 24 and myStamina >= 28)
        local earlyBreakForRegen = (not isLowHP) and oppTryingToReset and (myStamina >= AI_Config.StaminaRecoverEarlyBreak) and (myBlock > AI_Config.ShieldCriticalBreak)

        if myStamina <= stamTrig and myBlock > AI_Config.ShieldCriticalBreak and not urgentKOOverride then
            AI_State.StaminaRecoveryMode = true
            AI_State.ShieldRegenMode = false
        elseif myStamina >= stamExit or myBlock <= AI_Config.ShieldCriticalBreak or urgentKOOverride or earlyBreakForRegen then
            AI_State.StaminaRecoveryMode = false
        end

        if (not AI_State.StaminaRecoveryMode) and myBlock <= AI_Config.ShieldRegenTrigger then
            AI_State.ShieldRegenMode = true
        elseif myBlock >= AI_Config.ShieldRegenReady then
            AI_State.ShieldRegenMode = false
        end
    end

    -- 4. MODOS FINISH & PRESSURE (desativados no modo crítico <= 10 HP para não fazer suicídio!)
    local oppLowFinish = AI_State.OppIsStunned
        or ((not AI_State.CriticalHPMode) and (
            (oppHealth <= AI_Config.KillerOppHealthThreshold and oppStamina <= AI_Config.KillerOppStamThreshold)
            or (oppHealth <= AI_Config.KillerOppCriticalHealth)
            or (oppBlock <= AI_Config.KillerOppBlockThreshold)
            or (oppStamina <= 16 and oppBlock <= 14)
        ))

    AI_State.IsKillerFinishMode = oppLowFinish
        and (myStamina >= AI_Config.KillerMinStamina)
        and (not AI_State.StaminaRecoveryMode)

    AI_State.IsPressureHuntMode = (not AI_State.OppIsStunned)
        and (not AI_State.CriticalHPMode)
        and (not AI_State.IsKillerFinishMode)
        and (not AI_State.StaminaRecoveryMode)
        and oppTryingToReset
        and (myStamina >= 16)

    if AI_State.PendingDodgePunish and (now - AI_State.OpponentDodgeEndTick) > 0.30 then
        AI_State.PendingDodgePunish = false
    end
    if AI_State.PendingOpenGuardCounter and now > AI_State.OppGuardOpenUntil then
        AI_State.PendingOpenGuardCounter = false
    end

    local preEndDodgeReady = IsOpponentDodgeEndingSoon(opponent)
    local oppGuardOpenNow = (now <= AI_State.OppGuardOpenUntil) or AI_State.PendingOpenGuardCounter
    local fullDmgReady = CanDealFullDamage(now)

    local canAttackBase = (dist <= AI_Config.StrikeDistanceFar)
        and not AI_State.IsAttacking
        and not AI_State.IsClickingPunch
        and not AI_State.IsDodging
        and not AI_State.PendingDodge
        and fullDmgReady

    local readyToStrikeNow = canAttackBase
        and (not AI_State.StaminaRecoveryMode)
        and (AI_State.CriticalHPPhase ~= "SHIELD")
        and myStamina >= AI_Config.MinStaminaToAttack
        and (AI_State.OppIsStunned
            or preEndDodgeReady
            or (not OpponentIsDodging() and (AI_State.PendingDodgePunish or oppGuardOpenNow or AI_State.IsKillerFinishMode or AI_State.IsPressureHuntMode or now >= AI_State.NextAttackAllowed)))

    UpdateNativeMovementIntent(dt, dist, myStamina, myBlock, oppRoot, root, hum, readyToStrikeNow)

    local toMeFlat = Vector3.new(root.Position.X - oppRoot.Position.X, 0, root.Position.Z - oppRoot.Position.Z)
    local toMeUnit = (toMeFlat.Magnitude > 0.05) and toMeFlat.Unit or Vector3.zero
    local approachSpeed = rawOppVel:Dot(toMeUnit)

    if dist > AI_Config.LungeOutsideResetDist then
        AI_State.OppWasOutsidePocket = true
    end

    -- =========================================================================
    -- PRIORIDADE 0: STUN RUSH (RIVAL TONTO -> VAI PRA CIMA SEM HESITAR!)
    -- =========================================================================
    if AI_State.OppIsStunned then
        if canAttackBase then
            if myUlt >= 100 then
                ExecuteUltimate()
                return
            end
            ExecutePunch("💥🔥 STUN RUSH: Rival Tonto — Dano Cheio 670ms!", AI_Config.PressurePunchCadence, true)
            return
        elseif not AI_State.IsAttacking then
            AI_State.StatusText = string.format("💥 STUN RUSH: Finalizando Rival Tonto (%.1fm)!", dist)
        end
        return
    end

    -- =========================================================================
    -- PRIORIDADE 1: PROTOCOLO <= 10 HP (CRIT:SHIELD até 5 Blk <-> CRIT:DODGE!)
    -- =========================================================================
    if AI_State.CriticalHPMode and AI_State.MoveMode ~= "RETREAT" then
        if AI_State.CriticalHPPhase == "SHIELD" then
            -- Se o rival vier com pressão colada (<= 3.75m) e tivermos estamina >= 38 + abertura -> Soco Estratégico p/ afastar ele!
            local oppPressingHard = (dist <= AI_Config.CriticalStopPunchDist)
                and (approachSpeed >= 4.5 or oppGuardOpenNow or preEndDodgeReady)
            if canAttackBase and oppPressingHard and myStamina >= AI_Config.CriticalStopPunchMinStam and not OpponentIsDodging() then
                if myUlt >= 100 then
                    ExecuteUltimate()
                    return
                end
                ExecutePunch("🎯🥊 Soco Estratégico (<=10 HP) — Afastando Pressão!", AI_Config.FullDamagePunchInterval, preEndDodgeReady)
                return
            end
            if not AI_State.IsClickingPunch and not AI_State.IsDodging then
                SetShield(true)
                AI_State.StatusText = string.format("🛡️ CRIT:SHIELD (HP:%d | Segurando Escudo %d -> 5)", math.floor(myHealth), math.floor(myBlock))
            end
            return
        else
            -- CRIT:DODGE (Escudo <= 5 -> desviando estrategicamente + socando p/ afastar enquanto o escudo enche até >= 22!)
            if AI_Config.EnableTruePredict and (not AI_State.IsDodging) and (not AI_State.PendingDodge) and (not AI_State.IsClickingPunch) and (not OpponentIsDodging()) then
                if AI_State.OppWasOutsidePocket and dist <= AI_Config.LungeTriggerDist and approachSpeed >= AI_Config.LungeEntryMinSpeed then
                    AI_State.OppWasOutsidePocket = false
                    if TryProactivePredictDodge("CRIT_LUNGE_DODGE", 85, "🛡️🔮 CRIT: Desvio de Entrada (Enchendo Escudo)") then return end
                elseif dist <= AI_Config.LungeTriggerDist and AI_State.OppWasOutsidePocket then
                    AI_State.OppWasOutsidePocket = false
                end
                if dist <= AI_Config.PredictDodgeRange and approachSpeed >= 7.0 then
                    if TryProactivePredictDodge("CRIT_PRESSURE_DODGE", 82, "🛡️🔮 CRIT: Esquiva + Soco (Enchendo Escudo)") then return end
                end
            end

            if canAttackBase and (preEndDodgeReady or (not OpponentIsDodging() and (oppGuardOpenNow or AI_State.PendingDodgePunish or dist <= 3.75))) and myStamina >= 22 then
                if myUlt >= 100 then
                    ExecuteUltimate()
                    return
                end
                ExecutePunch("🎯🥊 CRIT: Soco Estratégico (Escudo " .. tostring(math.floor(myBlock)) .. "/22)!", AI_Config.FullDamagePunchInterval, preEndDodgeReady)
                return
            end
            if not AI_State.IsAttacking and not AI_State.IsDodging then
                AI_State.StatusText = string.format("🛡️⚡ CRIT:DODGE (HP:%d | Escudo %d/%d | Stam:%d)", math.floor(myHealth), math.floor(myBlock), AI_Config.CriticalShieldRefilled, math.floor(myStamina))
            end
            return
        end
    end

    -- =========================================================================
    -- TRUE PREDICT COM ORÇAMENTO DE ESTAMINA (NUNCA ABUSA!)
    -- =========================================================================
    if AI_Config.EnableTruePredict
        and AI_State.MoveMode ~= "RETREAT"
        and (not AI_State.StaminaRecoveryMode)
        and (not AI_State.IsKillerFinishMode)
        and (not AI_State.IsDodging) and (not AI_State.PendingDodge) and (not AI_State.IsClickingPunch)
        and (not OpponentIsDodging()) then

        if AI_State.OppWasOutsidePocket and dist <= AI_Config.LungeTriggerDist and approachSpeed >= AI_Config.LungeEntryMinSpeed then
            AI_State.OppWasOutsidePocket = false
            if TryProactivePredictDodge("PREDICT_LUNGE_ENTRY", AI_Config.LungeEntryPredictChance, "🔮 Predict Entrada/Lunge") then return end
        elseif dist <= AI_Config.LungeTriggerDist and AI_State.OppWasOutsidePocket then
            AI_State.OppWasOutsidePocket = false
        end

        if AI_State.ShieldRegenMode and dist <= AI_Config.PredictDodgeRange and approachSpeed >= 8.5 then
            if TryProactivePredictDodge("SHIELD_REGEN_RUSH", 86, "🔮 Predict Avanço (Enchendo Escudo)") then return end
        end

        if AI_State.LastOppAttackTick > 0 and AI_State.LastCadencePredForAttack ~= AI_State.LastOppAttackTick and (not AI_State.OppIsRetreating) then
            local cadence = math.clamp(AI_State.EstimatedOppCadence or 0.78, 0.42, 1.35)
            local sinceOppHit = now - AI_State.LastOppAttackTick
            if sinceOppHit >= (cadence * AI_Config.PredictCadenceEarlyMin) and sinceOppHit <= (cadence * AI_Config.PredictCadenceEarlyMax) then
                local didPredict, wasEligible = TryProactivePredictDodge("PREDICT_CADENCE_EARLY", AI_Config.PredictCadenceChance, "🔮 Predict de Ritmo Antecipado")
                if wasEligible then
                    AI_State.LastCadencePredForAttack = AI_State.LastOppAttackTick
                end
                if didPredict then return end
            end
        end

        if now >= AI_State.NextPocketPredictAt then
            AI_State.NextPocketPredictAt = now + RandRange(AI_Config.PredictPocketCheckMin, AI_Config.PredictPocketCheckMax)
            local rivalIsActiveFighter = (not AI_State.IsPressureHuntMode) and (not AI_State.OppIsRetreating) and (oppBlock > AI_Config.GuardBreakPushThreshold) and ((now - AI_State.LastOppAttackTick) < 1.85)
            if rivalIsActiveFighter and dist <= 4.05 and (now - AI_State.LastOppAttackTick) >= 0.45 then
                if TryProactivePredictDodge("PREDICT_POCKET", AI_Config.PredictPocketChance, "🔮 Predict Estratégico no Bolso") then return end
            end
        end
    end

    if AI_State.MoveMode == "RETREAT" then return end

    -- MODO RECOVER (Estamina baixa ou Vida baixa + Estamina baixa -> recua curto segurando escudo!)
    if AI_State.StaminaRecoveryMode then
        if canAttackBase and myUlt >= 100 and not OpponentIsDodging() then
            ExecuteUltimate()
            return
        end
        if not AI_State.IsClickingPunch and not AI_State.IsDodging then
            SetShield(true)
            local targetExit = (myHealth <= AI_Config.LowHPThreshold) and AI_Config.LowHPStamRecoverExit or AI_Config.StaminaRecoverExit
            local riseTag = IsStaminaActivelyRising(myStamina) and "⬆️ Enchendo" or "⏳ Escudo Firme"
            AI_State.StatusText = string.format("🛡️ RECOVER (%s: %d/%d)", riseTag, math.floor(myStamina), targetExit)
        end
        return
    end

    -- =========================================================================
    -- PRIORIDADES DE ATAQUE PRECISION 670ms (AGRESSIVO MESMO REGENERANDO ESCUDO!)
    -- =========================================================================

    -- ATAQUE 1: PUNIÇÃO PRÉ-FIM DA ESQUIVA
    if canAttackBase and preEndDodgeReady and myStamina >= AI_Config.MinStaminaToAttack then
        AI_State.PreEndPunishFiredForDodge = true
        if myUlt >= 100 then
            ExecuteUltimate()
            return
        end
        ExecutePunch("🎯 Punição Pré-Fim da Esquiva (Antes da Guarda)!", AI_Config.FullDamagePunchInterval, true)
        return
    end

    if OpponentIsDodging() then return end

    -- ATAQUE 2: FALLBACK PUNIÇÃO PÓS-ESQUIVA
    if canAttackBase and AI_State.PendingDodgePunish and myStamina >= AI_Config.MinStaminaToAttack then
        if myUlt >= 100 then
            ExecuteUltimate()
            return
        end
        ExecutePunch("🎯🥊 Punição na Saída da Esquiva (670ms)!", AI_Config.FullDamagePunchInterval, false)
        return
    end

    -- ATAQUE 3: CONTRA-GOLPE NA GUARDA ABERTA (9 de dano!)
    if canAttackBase and oppGuardOpenNow and myStamina >= AI_Config.MinStaminaToAttack and not AI_State.PendingBlockCounter then
        if myUlt >= 100 then
            ExecuteUltimate()
            return
        end
        ExecutePunch(
            AI_State.IsKillerFinishMode and "🩸⚡ FINISH na Guarda Aberta (9 Dmg)!" or "⚡🥊 Golpe na Guarda Aberta do Rival (9 Dmg)!",
            AI_Config.FullDamagePunchInterval,
            false
        )
        return
    end

    -- ATAQUE 4: MODO FINISH IMPLACÁVEL
    if canAttackBase and AI_State.IsKillerFinishMode and myStamina >= AI_Config.KillerMinStamina then
        if myUlt >= 100 then
            ExecuteUltimate()
            return
        end
        ExecutePunch("🩸🔥 FINISH (670ms Full Dmg | HP:" .. tostring(math.floor(oppHealth)) .. ")!", AI_Config.FullDamagePunchInterval, false)
        return
    end

    -- ATAQUE 5: PRESSÃO ANTI-REGEN DE ESCUDO / ESTAMINA
    if canAttackBase and AI_State.IsPressureHuntMode and myStamina >= 16 and not AI_State.PendingBlockCounter then
        if myUlt >= 100 then
            ExecuteUltimate()
            return
        end
        ExecutePunch(
            oppShieldRegen and ("🔥 Quebrando Escudo (" .. tostring(math.floor(oppBlock)) .. " Blk | 670ms)!")
                or "🔥 Cortando Regeneração do Rival (670ms)!",
            AI_Config.PressurePunchCadence,
            false
        )
        return
    end

    if now < AI_State.OppIsInFlurryUntil and myBlock >= 14 and AI_State.IsHoldingShield then
        return
    end

    -- ATAQUE 6: PRESSÃO AGRESSIVA NORMAL & COM ESCUDO REGENERANDO (Sem ficar parada esperando escudo!)
    if canAttackBase and now >= AI_State.NextAttackAllowed and myStamina >= 18 and not AI_State.PendingBlockCounter then
        if myUlt >= 100 then
            ExecuteUltimate()
            return
        end

        local oppHoldingClosedGuard = IsOpponentBlockingNow(opponent) and (oppBlock > AI_Config.GuardBreakPushThreshold)
        local oppAlsoFull = (oppStamina >= 82 and oppBlock >= 26)
        if oppHoldingClosedGuard and oppAlsoFull and (not AI_State.ShieldRegenMode) and myStamina < AI_Config.StaminaProtectRiseCap and IsStaminaActivelyRising(myStamina) then
            AI_State.StatusText = string.format("⬆️ Enchendo Estamina (%d/44)", math.floor(myStamina))
            return
        end

        local targetCadence = oppHoldingClosedGuard and AI_Config.ClosedGuardBaitCadence or AI_Config.BasePunchCadence
        if (now - AI_State.LastPunchTick) >= targetCadence then
            ExecutePunch(
                AI_State.ShieldRegenMode and "⚡🥊 Pressão c/ Guarda Aberta (Enchendo Escudo 670ms)!"
                    or (oppHoldingClosedGuard and "🎯 Pressão Firme na Guarda (670ms)" or "⚡ Soco Preciso 670ms (Dano Máximo)!"),
                targetCadence,
                false
            )
            return
        end
    end
end)
table.insert(AI_State.CoreConnections, hbConn)

-- ------------------------------------------------------------------------------
-- 11. HUD ANIMADO BOXING BETA (LOGO LH + 100% ROXO NEON + INTRO 6s + DISCORD)
-- ------------------------------------------------------------------------------
local ScreenGui = Instance.new("ScreenGui")
ScreenGui.Name = "BoxingBetaHub_v110"
ScreenGui.ResetOnSpawn = false
ScreenGui.IgnoreGuiInset = true
ScreenGui.ZIndexBehavior = Enum.ZIndexBehavior.Sibling

do
    local UI_Config = {
        DiscordInvite           = "https://discord.gg/kg4xCXvKad",
        PlayIntroAnimation      = true,  -- true = animação de abertura | false = abre direto no HUD
        IntroDurationSeconds    = 6.0,   -- DURAÇÃO EXATA DA ABERTURA EM SEGUNDOS (ex: 3.0, 6.0, 8.0)
        IntroVisualScale        = 1.45,  -- Tamanho de tudo na abertura + faixa preta
        HudScale                = 1.00,  -- Tamanho geral do painel HUD
        AmbientMotionSpeed      = 0.85,  -- Velocidade da luva/bordas/anéis no HUD
        EnableAmbientMotion     = true,  -- Movimento suave contínuo no HUD
        CustomLogoAssetId       = "",    -- Opcional: "rbxassetid://SEU_ID"
        CustomBackgroundAssetId = "",    -- Opcional: "rbxassetid://SEU_ID"
    }

    local INTRO_SECONDS = math.max(1.5, tonumber(UI_Config.IntroDurationSeconds) or 6.0)
    local VISUAL_SCALE  = math.max(0.50, tonumber(UI_Config.IntroVisualScale) or 1.45)
    local HUD_SCALE     = math.max(0.50, tonumber(UI_Config.HudScale) or 1.00)
    local MOTION_SPD    = math.max(0.10, tonumber(UI_Config.AmbientMotionSpeed) or 0.85)

    pcall(function()
        for _, g in ipairs(CoreGui:GetChildren()) do
            if string.match(g.Name, "^BoxingBetaHub_") then g:Destroy() end
        end
    end)
    pcall(function()
        local pg = LocalPlayer and LocalPlayer:FindFirstChild("PlayerGui")
        if pg then
            for _, g in ipairs(pg:GetChildren()) do
                if string.match(g.Name, "^BoxingBetaHub_") then g:Destroy() end
            end
        end
    end)

    local okParent = pcall(function() ScreenGui.Parent = CoreGui end)
    if not okParent or not ScreenGui.Parent then
        local pg = LocalPlayer and LocalPlayer:WaitForChild("PlayerGui", 10)
        if pg then ScreenGui.Parent = pg end
    end

    local function EscapeRichText(str)
        str = tostring(str or "")
        return (str:gsub("&", "&amp;"):gsub("<", "&lt;"):gsub(">", "&gt;"))
    end

    local function CopyToClipboard(text)
        local fn = setclipboard or toclipboard or (type(Clipboard) == "table" and Clipboard.set)
        if type(fn) == "function" then
            local ok = pcall(fn, tostring(text or ""))
            if ok then return true end
        end
        return false
    end

    local function CreateLHEmblem(parent, size, pos, anchor, zIndex, isLarge)
        local holder = Instance.new("Frame")
        holder.Name = "LHLogoEmblem"
        holder.Size = size
        holder.Position = pos
        holder.AnchorPoint = anchor or Vector2.new(0.5, 0.5)
        holder.BackgroundTransparency = 1
        holder.BorderSizePixel = 0
        holder.ZIndex = zIndex
        holder.Parent = parent

        local circleBg = Instance.new("Frame")
        circleBg.Name = "CircleBg"
        circleBg.Size = UDim2.fromScale(1, 1)
        circleBg.BackgroundColor3 = Color3.fromRGB(10, 12, 26)
        circleBg.BackgroundTransparency = 0.02
        circleBg.BorderSizePixel = 0
        circleBg.ClipsDescendants = true
        circleBg.ZIndex = zIndex
        circleBg.Parent = holder

        local circleCorner = Instance.new("UICorner")
        circleCorner.CornerRadius = UDim.new(1, 0)
        circleCorner.Parent = circleBg

        local circleGrad = Instance.new("UIGradient")
        circleGrad.Rotation = 135
        circleGrad.Color = ColorSequence.new({
            ColorSequenceKeypoint.new(0.00, Color3.fromRGB(14, 22, 46)),
            ColorSequenceKeypoint.new(0.50, Color3.fromRGB(11, 10, 26)),
            ColorSequenceKeypoint.new(1.00, Color3.fromRGB(28, 10, 46)),
        })
        circleGrad.Parent = circleBg

        local brickLines = {}
        if isLarge then
            for i = 1, 5 do
                local line = Instance.new("Frame")
                line.Size = UDim2.new(1, 0, 0, 1)
                line.Position = UDim2.fromScale(0, i / 6)
                line.BackgroundColor3 = Color3.fromRGB(38, 48, 92)
                line.BackgroundTransparency = 0.84
                line.BorderSizePixel = 0
                line.ZIndex = zIndex + 1
                line.Parent = circleBg
                table.insert(brickLines, line)
            end
        end

        local customImg = nil
        if UI_Config.CustomLogoAssetId ~= "" then
            customImg = Instance.new("ImageLabel")
            customImg.Name = "CustomLogoImage"
            customImg.Size = UDim2.fromScale(1.10, 1.10)
            customImg.AnchorPoint = Vector2.new(0.5, 0.5)
            customImg.Position = UDim2.fromScale(0.5, 0.5)
            customImg.BackgroundTransparency = 1
            customImg.Image = UI_Config.CustomLogoAssetId
            customImg.ScaleType = Enum.ScaleType.Crop
            customImg.ZIndex = zIndex + 2
            customImg.Parent = circleBg
        end

        local outerRing = Instance.new("Frame")
        outerRing.Size = UDim2.fromScale(0.90, 0.90)
        outerRing.AnchorPoint = Vector2.new(0.5, 0.5)
        outerRing.Position = UDim2.fromScale(0.5, 0.5)
        outerRing.BackgroundTransparency = 1
        outerRing.ZIndex = zIndex + 3
        outerRing.Parent = circleBg

        local outerCorner = Instance.new("UICorner")
        outerCorner.CornerRadius = UDim.new(1, 0)
        outerCorner.Parent = outerRing

        local outerStroke = Instance.new("UIStroke")
        outerStroke.Color = Color3.fromRGB(255, 255, 255)
        outerStroke.Thickness = isLarge and 2.8 or 1.8
        outerStroke.Transparency = 0.04
        outerStroke.ApplyStrokeMode = Enum.ApplyStrokeMode.Border
        outerStroke.Parent = outerRing

        local outerGrad = Instance.new("UIGradient")
        outerGrad.Color = ColorSequence.new({
            ColorSequenceKeypoint.new(0.00, Color3.fromRGB(20, 210, 255)),
            ColorSequenceKeypoint.new(0.30, Color3.fromRGB(145, 245, 255)),
            ColorSequenceKeypoint.new(0.65, Color3.fromRGB(0, 145, 255)),
            ColorSequenceKeypoint.new(1.00, Color3.fromRGB(35, 220, 255)),
        })
        outerGrad.Parent = outerStroke

        local innerRing = Instance.new("Frame")
        innerRing.Size = UDim2.fromScale(0.77, 0.77)
        innerRing.AnchorPoint = Vector2.new(0.5, 0.5)
        innerRing.Position = UDim2.fromScale(0.5, 0.5)
        innerRing.BackgroundTransparency = 1
        innerRing.ZIndex = zIndex + 3
        innerRing.Parent = circleBg

        local innerCorner = Instance.new("UICorner")
        innerCorner.CornerRadius = UDim.new(1, 0)
        innerCorner.Parent = innerRing

        local innerStroke = Instance.new("UIStroke")
        innerStroke.Color = Color3.fromRGB(255, 255, 255)
        innerStroke.Thickness = isLarge and 2.5 or 1.6
        innerStroke.Transparency = 0.04
        innerStroke.ApplyStrokeMode = Enum.ApplyStrokeMode.Border
        innerStroke.Parent = innerRing

        local innerGrad = Instance.new("UIGradient")
        innerGrad.Rotation = 180
        innerGrad.Color = ColorSequence.new({
            ColorSequenceKeypoint.new(0.00, Color3.fromRGB(228, 62, 255)),
            ColorSequenceKeypoint.new(0.35, Color3.fromRGB(255, 168, 255)),
            ColorSequenceKeypoint.new(0.70, Color3.fromRGB(165, 35, 245)),
            ColorSequenceKeypoint.new(1.00, Color3.fromRGB(232, 68, 255)),
        })
        innerGrad.Parent = innerStroke

        local textElements = {}
        if not customImg then
            local lGlow = Instance.new("TextLabel")
            lGlow.Size = UDim2.fromScale(0.40, 0.56)
            lGlow.AnchorPoint = Vector2.new(0.5, 0.5)
            lGlow.Position = UDim2.fromScale(0.355, 0.505)
            lGlow.BackgroundTransparency = 1
            lGlow.Text = "L"
            lGlow.TextScaled = true
            lGlow.Font = Enum.Font.GothamBlack
            lGlow.TextColor3 = Color3.fromRGB(0, 210, 255)
            lGlow.TextTransparency = 0.62
            lGlow.ZIndex = zIndex + 3
            lGlow.Parent = circleBg
            table.insert(textElements, { obj = lGlow, baseTrans = 0.62, hasStroke = false })

            local lCore = Instance.new("TextLabel")
            lCore.Size = UDim2.fromScale(0.34, 0.48)
            lCore.AnchorPoint = Vector2.new(0.5, 0.5)
            lCore.Position = UDim2.fromScale(0.355, 0.505)
            lCore.BackgroundTransparency = 1
            lCore.Text = "L"
            lCore.TextScaled = true
            lCore.Font = Enum.Font.GothamBlack
            lCore.TextColor3 = Color3.fromRGB(190, 248, 255)
            lCore.TextStrokeColor3 = Color3.fromRGB(0, 195, 255)
            lCore.TextStrokeTransparency = 0.08
            lCore.TextTransparency = 0
            lCore.ZIndex = zIndex + 4
            lCore.Parent = circleBg
            table.insert(textElements, { obj = lCore, baseTrans = 0, hasStroke = true, baseStrokeTrans = 0.08 })

            local hGlow = Instance.new("TextLabel")
            hGlow.Size = UDim2.fromScale(0.40, 0.56)
            hGlow.AnchorPoint = Vector2.new(0.5, 0.5)
            hGlow.Position = UDim2.fromScale(0.645, 0.505)
            hGlow.BackgroundTransparency = 1
            hGlow.Text = "H"
            hGlow.TextScaled = true
            hGlow.Font = Enum.Font.GothamBlack
            hGlow.TextColor3 = Color3.fromRGB(228, 55, 255)
            hGlow.TextTransparency = 0.62
            hGlow.ZIndex = zIndex + 3
            hGlow.Parent = circleBg
            table.insert(textElements, { obj = hGlow, baseTrans = 0.62, hasStroke = false })

            local hCore = Instance.new("TextLabel")
            hCore.Size = UDim2.fromScale(0.34, 0.48)
            hCore.AnchorPoint = Vector2.new(0.5, 0.5)
            hCore.Position = UDim2.fromScale(0.645, 0.505)
            hCore.BackgroundTransparency = 1
            hCore.Text = "H"
            hCore.TextScaled = true
            hCore.Font = Enum.Font.GothamBlack
            hCore.TextColor3 = Color3.fromRGB(255, 206, 255)
            hCore.TextStrokeColor3 = Color3.fromRGB(220, 42, 255)
            hCore.TextStrokeTransparency = 0.08
            hCore.TextTransparency = 0
            hCore.ZIndex = zIndex + 4
            hCore.Parent = circleBg
            table.insert(textElements, { obj = hCore, baseTrans = 0, hasStroke = true, baseStrokeTrans = 0.08 })
        end

        local function lerpT(base, alpha)
            return 1 - (1 - base) * alpha
        end

        local controls = {
            outerGrad = outerGrad,
            innerGrad = innerGrad,
            setVisibility = function(alpha)
                circleBg.BackgroundTransparency = lerpT(0.02, alpha)
                outerStroke.Transparency = lerpT(0.04, alpha)
                innerStroke.Transparency = lerpT(0.04, alpha)
                for _, ln in ipairs(brickLines) do
                    ln.BackgroundTransparency = lerpT(0.84, alpha)
                end
                if customImg then customImg.ImageTransparency = lerpT(0, alpha) end
                for _, item in ipairs(textElements) do
                    item.obj.TextTransparency = lerpT(item.baseTrans, alpha)
                    if item.hasStroke then item.obj.TextStrokeTransparency = lerpT(item.baseStrokeTrans, alpha) end
                end
            end,
            tweenVisibility = function(tweenInfo, alpha)
                TweenService:Create(circleBg, tweenInfo, { BackgroundTransparency = lerpT(0.02, alpha) }):Play()
                TweenService:Create(outerStroke, tweenInfo, { Transparency = lerpT(0.04, alpha) }):Play()
                TweenService:Create(innerStroke, tweenInfo, { Transparency = lerpT(0.04, alpha) }):Play()
                for _, ln in ipairs(brickLines) do
                    TweenService:Create(ln, tweenInfo, { BackgroundTransparency = lerpT(0.84, alpha) }):Play()
                end
                if customImg then TweenService:Create(customImg, tweenInfo, { ImageTransparency = lerpT(0, alpha) }):Play() end
                for _, item in ipairs(textElements) do
                    local props = { TextTransparency = lerpT(item.baseTrans, alpha) }
                    if item.hasStroke then props.TextStrokeTransparency = lerpT(item.baseStrokeTrans, alpha) end
                    TweenService:Create(item.obj, tweenInfo, props):Play()
                end
            end,
        }

        return holder, controls
    end

    local function CreateNeonCard(props)
        local card = Instance.new("Frame")
        card.Name = props.Name or "Card"
        card.Size = props.Size
        card.Position = props.Position
        card.BackgroundColor3 = props.BgColor or Color3.fromRGB(10, 8, 16)
        card.BackgroundTransparency = props.BgTransparency or 0.04
        card.BorderSizePixel = 0
        card.ClipsDescendants = true
        card.Parent = props.Parent

        local corner = Instance.new("UICorner")
        corner.CornerRadius = UDim.new(0, props.Radius or 10)
        corner.Parent = card

        local bgGrad = Instance.new("UIGradient")
        bgGrad.Color = ColorSequence.new({
            ColorSequenceKeypoint.new(0.00, Color3.fromRGB(22, 9, 38)),
            ColorSequenceKeypoint.new(0.28, Color3.fromRGB(10, 8, 16)),
            ColorSequenceKeypoint.new(0.75, Color3.fromRGB(9, 7, 15)),
            ColorSequenceKeypoint.new(1.00, Color3.fromRGB(36, 12, 62)),
        })
        bgGrad.Rotation = props.GradRotation or 18
        bgGrad.Parent = card

        local stroke = Instance.new("UIStroke")
        stroke.Color = Color3.fromRGB(255, 255, 255)
        stroke.Thickness = props.StrokeThickness or 1.6
        stroke.Transparency = 0.08
        stroke.ApplyStrokeMode = Enum.ApplyStrokeMode.Border
        stroke.Parent = card

        local strokeGrad = Instance.new("UIGradient")
        strokeGrad.Color = ColorSequence.new({
            ColorSequenceKeypoint.new(0.00, Color3.fromRGB(168, 55, 255)),
            ColorSequenceKeypoint.new(0.22, Color3.fromRGB(224, 148, 255)),
            ColorSequenceKeypoint.new(0.45, Color3.fromRGB(122, 24, 214)),
            ColorSequenceKeypoint.new(0.72, Color3.fromRGB(48, 12, 86)),
            ColorSequenceKeypoint.new(1.00, Color3.fromRGB(162, 48, 255)),
        })
        strokeGrad.Rotation = props.StrokeRotation or 0
        strokeGrad.Parent = stroke

        local topFlare = Instance.new("Frame")
        topFlare.Size = UDim2.new(0.7, 0, 0, 1)
        topFlare.Position = UDim2.new(0.15, 0, 0, 0)
        topFlare.BackgroundColor3 = Color3.fromRGB(195, 95, 255)
        topFlare.BackgroundTransparency = 0.22
        topFlare.BorderSizePixel = 0
        topFlare.ZIndex = 4
        topFlare.Parent = card

        local flareGrad = Instance.new("UIGradient")
        flareGrad.Transparency = NumberSequence.new({
            NumberSequenceKeypoint.new(0, 1),
            NumberSequenceKeypoint.new(0.5, 0),
            NumberSequenceKeypoint.new(1, 1),
        })
        flareGrad.Parent = topFlare

        return card, stroke, strokeGrad
    end

    local MainFrame = Instance.new("Frame")
    MainFrame.Name = "MainFrame"
    MainFrame.Size = UDim2.new(0, 398, 0, 298)
    MainFrame.Position = UDim2.new(0.03, 0, 0.20, 0)
    MainFrame.BackgroundTransparency = 1
    MainFrame.BorderSizePixel = 0
    MainFrame.Visible = not UI_Config.PlayIntroAnimation
    MainFrame.Parent = ScreenGui

    local MainScale = Instance.new("UIScale")
    MainScale.Scale = HUD_SCALE
    MainScale.Parent = MainFrame

    local AnimatedStrokes = {}
    local ActiveSplashLogoCtrl = nil

    -- BLOCO 1: CABEÇALHO
    local HeaderCard, headerStroke, headerStrokeGrad = CreateNeonCard({
        Name = "HeaderCard",
        Size = UDim2.new(1, 0, 0, 56),
        Position = UDim2.new(0, 0, 0, 0),
        Radius = 11,
        StrokeThickness = 1.8,
        StrokeRotation = 15,
        Parent = MainFrame,
    })
    table.insert(AnimatedStrokes, { stroke = headerStroke, grad = headerStrokeGrad, speed = 42, phase = 0 })

    local HeaderShine = Instance.new("Frame")
    HeaderShine.Size = UDim2.new(0, 90, 2.2, 0)
    HeaderShine.Position = UDim2.new(-0.35, 0, -0.6, 0)
    HeaderShine.Rotation = 22
    HeaderShine.BackgroundColor3 = Color3.fromRGB(205, 115, 255)
    HeaderShine.BackgroundTransparency = 0.85
    HeaderShine.BorderSizePixel = 0
    HeaderShine.ZIndex = 2
    HeaderShine.Parent = HeaderCard

    local headerShineGrad = Instance.new("UIGradient")
    headerShineGrad.Transparency = NumberSequence.new({
        NumberSequenceKeypoint.new(0, 1),
        NumberSequenceKeypoint.new(0.5, 0.2),
        NumberSequenceKeypoint.new(1, 1),
    })
    headerShineGrad.Parent = HeaderShine

    local HeaderSlash = Instance.new("Frame")
    HeaderSlash.Size = UDim2.new(0, 14, 0, 82)
    HeaderSlash.Position = UDim2.new(1, -86, 0, -14)
    HeaderSlash.Rotation = 28
    HeaderSlash.BackgroundColor3 = Color3.fromRGB(168, 48, 255)
    HeaderSlash.BackgroundTransparency = 0.72
    HeaderSlash.BorderSizePixel = 0
    HeaderSlash.ZIndex = 2
    HeaderSlash.Parent = HeaderCard

    local HeaderLogo, headerLogoCtrl = CreateLHEmblem(
        HeaderCard,
        UDim2.new(0, 42, 0, 42),
        UDim2.new(0, 31, 0.5, 0),
        Vector2.new(0.5, 0.5),
        4,
        false
    )

    local TitleLabel = Instance.new("TextLabel")
    TitleLabel.Size = UDim2.new(1, -110, 0, 26)
    TitleLabel.Position = UDim2.new(0, 60, 0, 6)
    TitleLabel.BackgroundTransparency = 1
    TitleLabel.RichText = true
    TitleLabel.Text = '<b><i><font color="#FFFFFF">BOXING</font> <font color="#B84DFF">BETA</font></i></b>'
    TitleLabel.TextColor3 = Color3.fromRGB(255, 255, 255)
    TitleLabel.TextStrokeColor3 = Color3.fromRGB(0, 0, 0)
    TitleLabel.TextStrokeTransparency = 0.45
    TitleLabel.Font = Enum.Font.GothamBlack
    TitleLabel.TextSize = 21
    TitleLabel.TextXAlignment = Enum.TextXAlignment.Left
    TitleLabel.ZIndex = 4
    TitleLabel.Parent = HeaderCard

    local SubtitleLabel = Instance.new("TextLabel")
    SubtitleLabel.Size = UDim2.new(1, -110, 0, 16)
    SubtitleLabel.Position = UDim2.new(0, 61, 0, 33)
    SubtitleLabel.BackgroundTransparency = 1
    SubtitleLabel.RichText = true
    SubtitleLabel.Text = '<i>v110.0 (STRATEGIC IQ + 10HP PROTOCOL + 670ms)</i>'
    SubtitleLabel.TextColor3 = Color3.fromRGB(208, 202, 232)
    SubtitleLabel.Font = Enum.Font.GothamMedium
    SubtitleLabel.TextSize = 10
    SubtitleLabel.TextXAlignment = Enum.TextXAlignment.Left
    SubtitleLabel.ZIndex = 4
    SubtitleLabel.Parent = HeaderCard

    local MinimizeBtn = Instance.new("TextButton")
    MinimizeBtn.Size = UDim2.new(0, 26, 0, 26)
    MinimizeBtn.Position = UDim2.new(1, -36, 0.5, -13)
    MinimizeBtn.BackgroundColor3 = Color3.fromRGB(22, 16, 34)
    MinimizeBtn.BackgroundTransparency = 0.12
    MinimizeBtn.BorderSizePixel = 0
    MinimizeBtn.AutoButtonColor = false
    MinimizeBtn.Text = "-"
    MinimizeBtn.TextColor3 = Color3.fromRGB(238, 232, 255)
    MinimizeBtn.Font = Enum.Font.GothamBlack
    MinimizeBtn.TextSize = 18
    MinimizeBtn.ZIndex = 6
    MinimizeBtn.Parent = HeaderCard

    local minCorner = Instance.new("UICorner")
    minCorner.CornerRadius = UDim.new(0, 6)
    minCorner.Parent = MinimizeBtn

    local minStroke = Instance.new("UIStroke")
    minStroke.Color = Color3.fromRGB(130, 52, 205)
    minStroke.Thickness = 1.2
    minStroke.ApplyStrokeMode = Enum.ApplyStrokeMode.Border
    minStroke.Parent = MinimizeBtn

    local BODY_EXPANDED_HEIGHT = 236
    local BodyContainer = Instance.new("Frame")
    BodyContainer.Size = UDim2.new(1, 0, 0, BODY_EXPANDED_HEIGHT)
    BodyContainer.Position = UDim2.new(0, 0, 0, 62)
    BodyContainer.BackgroundTransparency = 1
    BodyContainer.BorderSizePixel = 0
    BodyContainer.ClipsDescendants = false
    BodyContainer.Parent = MainFrame

    -- BLOCO 2: BARRA DE STATUS
    local StatusCard, statusStroke, statusStrokeGrad = CreateNeonCard({
        Name = "StatusCard",
        Size = UDim2.new(1, 0, 0, 34),
        Position = UDim2.new(0, 0, 0, 0),
        Radius = 11,
        StrokeThickness = 1.5,
        StrokeRotation = 90,
        Parent = BodyContainer,
    })
    table.insert(AnimatedStrokes, { stroke = statusStroke, grad = statusStrokeGrad, speed = -34, phase = 1.2 })

    local StatusLabel = Instance.new("TextLabel")
    StatusLabel.Size = UDim2.new(1, -24, 1, 0)
    StatusLabel.Position = UDim2.new(0, 12, 0, 0)
    StatusLabel.BackgroundTransparency = 1
    StatusLabel.Text = AI_State.StatusText
    StatusLabel.TextColor3 = Color3.fromRGB(224, 210, 255)
    StatusLabel.Font = Enum.Font.GothamSemibold
    StatusLabel.TextSize = 13
    StatusLabel.TextTruncate = Enum.TextTruncate.AtEnd
    StatusLabel.ZIndex = 4
    StatusLabel.Parent = StatusCard

    -- BLOCO 3: TELEMETRIA
    local TelemetryCard, telStroke, telStrokeGrad = CreateNeonCard({
        Name = "TelemetryCard",
        Size = UDim2.new(1, 0, 0, 118),
        Position = UDim2.new(0, 0, 0, 41),
        Radius = 11,
        StrokeThickness = 1.7,
        StrokeRotation = 180,
        Parent = BodyContainer,
    })
    table.insert(AnimatedStrokes, { stroke = telStroke, grad = telStrokeGrad, speed = 28, phase = 2.4 })

    local CustomBgImage = nil
    if UI_Config.CustomBackgroundAssetId ~= "" then
        CustomBgImage = Instance.new("ImageLabel")
        CustomBgImage.Size = UDim2.new(1, 24, 1, 24)
        CustomBgImage.Position = UDim2.new(0, -12, 0, -12)
        CustomBgImage.BackgroundTransparency = 1
        CustomBgImage.Image = UI_Config.CustomBackgroundAssetId
        CustomBgImage.ImageTransparency = 0.72
        CustomBgImage.ScaleType = Enum.ScaleType.Crop
        CustomBgImage.ZIndex = 1
        CustomBgImage.Parent = TelemetryCard
    end

    local EnergyBeamA = Instance.new("Frame")
    EnergyBeamA.Size = UDim2.new(0, 22, 0, 145)
    EnergyBeamA.Position = UDim2.new(1, -46, 0, 6)
    EnergyBeamA.Rotation = 34
    EnergyBeamA.BackgroundColor3 = Color3.fromRGB(165, 48, 255)
    EnergyBeamA.BackgroundTransparency = 0.70
    EnergyBeamA.BorderSizePixel = 0
    EnergyBeamA.ZIndex = 2
    EnergyBeamA.Parent = TelemetryCard

    local beamAGrad = Instance.new("UIGradient")
    beamAGrad.Transparency = NumberSequence.new({
        NumberSequenceKeypoint.new(0, 1),
        NumberSequenceKeypoint.new(0.55, 0.25),
        NumberSequenceKeypoint.new(1, 0),
    })
    beamAGrad.Rotation = 90
    beamAGrad.Parent = EnergyBeamA

    local EnergyBeamB = Instance.new("Frame")
    EnergyBeamB.Size = UDim2.new(0, 10, 0, 130)
    EnergyBeamB.Position = UDim2.new(1, -22, 0, 18)
    EnergyBeamB.Rotation = 34
    EnergyBeamB.BackgroundColor3 = Color3.fromRGB(218, 135, 255)
    EnergyBeamB.BackgroundTransparency = 0.75
    EnergyBeamB.BorderSizePixel = 0
    EnergyBeamB.ZIndex = 2
    EnergyBeamB.Parent = TelemetryCard

    local GloveWatermark = Instance.new("TextLabel")
    GloveWatermark.Size = UDim2.new(0, 96, 0, 96)
    GloveWatermark.Position = UDim2.new(1, -104, 0.5, -48)
    GloveWatermark.Rotation = -14
    GloveWatermark.BackgroundTransparency = 1
    GloveWatermark.Text = "🥊"
    GloveWatermark.TextColor3 = Color3.fromRGB(165, 60, 255)
    GloveWatermark.TextTransparency = 0.80
    GloveWatermark.Font = Enum.Font.GothamBlack
    GloveWatermark.TextSize = 68
    GloveWatermark.ZIndex = 2
    GloveWatermark.Parent = TelemetryCard

    local Row1 = Instance.new("Frame")
    Row1.Size = UDim2.new(1, -24, 0, 24)
    Row1.Position = UDim2.new(0, 14, 0, 10)
    Row1.BackgroundTransparency = 1
    Row1.ZIndex = 4
    Row1.Parent = TelemetryCard

    local row1Layout = Instance.new("UIListLayout")
    row1Layout.FillDirection = Enum.FillDirection.Horizontal
    row1Layout.VerticalAlignment = Enum.VerticalAlignment.Center
    row1Layout.HorizontalAlignment = Enum.HorizontalAlignment.Left
    row1Layout.Padding = UDim.new(0, 8)
    row1Layout.Parent = Row1

    local ShieldIcon = Instance.new("TextLabel")
    ShieldIcon.Size = UDim2.new(0, 22, 0, 22)
    ShieldIcon.BackgroundTransparency = 1
    ShieldIcon.Text = "🛡️"
    ShieldIcon.Font = Enum.Font.GothamBold
    ShieldIcon.TextSize = 15
    ShieldIcon.ZIndex = 4
    ShieldIcon.Parent = Row1

    local GuardValueText = Instance.new("TextLabel")
    GuardValueText.Size = UDim2.new(0, 0, 1, 0)
    GuardValueText.AutomaticSize = Enum.AutomaticSize.X
    GuardValueText.BackgroundTransparency = 1
    GuardValueText.RichText = true
    GuardValueText.Text = '<font color="#D4CEE8">Guarda:</font>  <b><i><font color="#FFFFFF">30/30</font></i></b>  <font color="#A855F7">|</font>'
    GuardValueText.TextColor3 = Color3.fromRGB(255, 255, 255)
    GuardValueText.Font = Enum.Font.GothamBold
    GuardValueText.TextSize = 14
    GuardValueText.TextXAlignment = Enum.TextXAlignment.Left
    GuardValueText.ZIndex = 4
    GuardValueText.Parent = Row1

    local ModeBadge = Instance.new("Frame")
    ModeBadge.Size = UDim2.new(0, 0, 0, 20)
    ModeBadge.AutomaticSize = Enum.AutomaticSize.X
    ModeBadge.BackgroundColor3 = Color3.fromRGB(52, 16, 86)
    ModeBadge.BackgroundTransparency = 0.14
    ModeBadge.BorderSizePixel = 0
    ModeBadge.ZIndex = 4
    ModeBadge.Parent = Row1

    local badgeCorner = Instance.new("UICorner")
    badgeCorner.CornerRadius = UDim.new(0, 5)
    badgeCorner.Parent = ModeBadge

    local badgePad = Instance.new("UIPadding")
    badgePad.PaddingLeft = UDim.new(0, 9)
    badgePad.PaddingRight = UDim.new(0, 9)
    badgePad.Parent = ModeBadge

    local ModeBadgeStroke = Instance.new("UIStroke")
    ModeBadgeStroke.Color = Color3.fromRGB(185, 78, 255)
    ModeBadgeStroke.Thickness = 1.2
    ModeBadgeStroke.ApplyStrokeMode = Enum.ApplyStrokeMode.Border
    ModeBadgeStroke.Parent = ModeBadge

    local ModeBadgeText = Instance.new("TextLabel")
    ModeBadgeText.Size = UDim2.new(0, 0, 1, 0)
    ModeBadgeText.AutomaticSize = Enum.AutomaticSize.X
    ModeBadgeText.BackgroundTransparency = 1
    ModeBadgeText.Text = "POCKET"
    ModeBadgeText.TextColor3 = Color3.fromRGB(224, 155, 255)
    ModeBadgeText.Font = Enum.Font.GothamBlack
    ModeBadgeText.TextSize = 11
    ModeBadgeText.ZIndex = 5
    ModeBadgeText.Parent = ModeBadge

    local StaminaBarText = Instance.new("TextLabel")
    StaminaBarText.Size = UDim2.new(1, -28, 0, 24)
    StaminaBarText.Position = UDim2.new(0, 14, 0, 36)
    StaminaBarText.BackgroundTransparency = 1
    StaminaBarText.RichText = true
    StaminaBarText.Text = '⚡  <font color="#D4CEE8">Stm:</font> <b><i><font color="#FFFFFF">100</font></i></b>  <font color="#A855F7">|</font>  <font color="#D4CEE8">HP:</font> <b><i><font color="#FFFFFF">100</font></i></b>  <font color="#A855F7">|</font>  <font color="#D4CEE8">Ult:</font> <b><i><font color="#FFD83D">0%</font></i></b>'
    StaminaBarText.TextColor3 = Color3.fromRGB(255, 255, 255)
    StaminaBarText.Font = Enum.Font.GothamBold
    StaminaBarText.TextSize = 13
    StaminaBarText.TextXAlignment = Enum.TextXAlignment.Left
    StaminaBarText.ZIndex = 4
    StaminaBarText.Parent = TelemetryCard

    local OpponentBarText = Instance.new("TextLabel")
    OpponentBarText.Size = UDim2.new(1, -28, 0, 24)
    OpponentBarText.Position = UDim2.new(0, 14, 0, 62)
    OpponentBarText.BackgroundTransparency = 1
    OpponentBarText.RichText = true
    OpponentBarText.Text = '🎯  <b><font color="#D884FF">Procurando...</font></b>  <font color="#A855F7">|</font>  <font color="#B8B2CC">Dist:</font> <b><font color="#FFFFFF">--</font></b>'
    OpponentBarText.TextColor3 = Color3.fromRGB(255, 255, 255)
    OpponentBarText.Font = Enum.Font.GothamBold
    OpponentBarText.TextSize = 13
    OpponentBarText.TextXAlignment = Enum.TextXAlignment.Left
    OpponentBarText.TextTruncate = Enum.TextTruncate.AtEnd
    OpponentBarText.ZIndex = 4
    OpponentBarText.Parent = TelemetryCard

    local MovementStatusText = Instance.new("TextLabel")
    MovementStatusText.Size = UDim2.new(1, -28, 0, 24)
    MovementStatusText.Position = UDim2.new(0, 14, 0, 88)
    MovementStatusText.BackgroundTransparency = 1
    MovementStatusText.RichText = true
    MovementStatusText.Text = '🏃  <font color="#D4CEE8">Movimentação [M]:</font> <b><font color="#2BFF59">ATIVADA (Pro 3D)</font></b>'
    MovementStatusText.TextColor3 = Color3.fromRGB(255, 255, 255)
    MovementStatusText.Font = Enum.Font.GothamBold
    MovementStatusText.TextSize = 13
    MovementStatusText.TextXAlignment = Enum.TextXAlignment.Left
    MovementStatusText.ZIndex = 4
    MovementStatusText.Parent = TelemetryCard

    -- BLOCO 4: BARRA DE ATALHOS
    local FooterCard, footerStroke, footerStrokeGrad = CreateNeonCard({
        Name = "FooterCard",
        Size = UDim2.new(1, 0, 0, 28),
        Position = UDim2.new(0, 0, 0, 166),
        Radius = 9,
        StrokeThickness = 1.3,
        StrokeRotation = 270,
        Parent = BodyContainer,
    })
    table.insert(AnimatedStrokes, { stroke = footerStroke, grad = footerStrokeGrad, speed = -26, phase = 3.2 })

    local FooterLabel = Instance.new("TextLabel")
    FooterLabel.Size = UDim2.new(1, -16, 1, 0)
    FooterLabel.Position = UDim2.new(0, 8, 0, 0)
    FooterLabel.BackgroundTransparency = 1
    FooterLabel.RichText = true
    FooterLabel.Text = '<font color="#C084FC">[K]</font> Master   <font color="#6B21A8">|</font>   <font color="#C084FC">[L]</font> Ocultar HUD   <font color="#6B21A8">|</font>   <font color="#C084FC">[M]</font> Movimentação   <font color="#6B21A8">|</font>   <font color="#C084FC">[T]</font> Mouse Livre'
    FooterLabel.TextColor3 = Color3.fromRGB(196, 192, 218)
    FooterLabel.Font = Enum.Font.GothamMedium
    FooterLabel.TextSize = 10
    FooterLabel.ZIndex = 4
    FooterLabel.Parent = FooterCard

    -- BLOCO 5: ÁREA DO DISCORD NA BASE DO HUD
    local DiscordCard, discordStroke, discordStrokeGrad = CreateNeonCard({
        Name = "DiscordCard",
        Size = UDim2.new(1, 0, 0, 34),
        Position = UDim2.new(0, 0, 0, 201),
        Radius = 10,
        StrokeThickness = 1.5,
        StrokeRotation = 225,
        Parent = BodyContainer,
    })
    table.insert(AnimatedStrokes, { stroke = discordStroke, grad = discordStrokeGrad, speed = 32, phase = 4.0 })

    local DiscordBadge = Instance.new("Frame")
    DiscordBadge.Size = UDim2.new(0, 74, 0, 22)
    DiscordBadge.Position = UDim2.new(0, 10, 0.5, -11)
    DiscordBadge.BackgroundColor3 = Color3.fromRGB(88, 101, 242)
    DiscordBadge.BackgroundTransparency = 0.18
    DiscordBadge.BorderSizePixel = 0
    DiscordBadge.ZIndex = 4
    DiscordBadge.Parent = DiscordCard

    local discBadgeCorner = Instance.new("UICorner")
    discBadgeCorner.CornerRadius = UDim.new(0, 6)
    discBadgeCorner.Parent = DiscordBadge

    local discBadgeStroke = Instance.new("UIStroke")
    discBadgeStroke.Color = Color3.fromRGB(165, 140, 255)
    discBadgeStroke.Thickness = 1
    discBadgeStroke.ApplyStrokeMode = Enum.ApplyStrokeMode.Border
    discBadgeStroke.Parent = DiscordBadge

    local DiscordBadgeLabel = Instance.new("TextLabel")
    DiscordBadgeLabel.Size = UDim2.new(1, 0, 1, 0)
    DiscordBadgeLabel.BackgroundTransparency = 1
    DiscordBadgeLabel.Text = "💬 DISCORD"
    DiscordBadgeLabel.TextColor3 = Color3.fromRGB(242, 240, 255)
    DiscordBadgeLabel.Font = Enum.Font.GothamBlack
    DiscordBadgeLabel.TextSize = 10
    DiscordBadgeLabel.ZIndex = 5
    DiscordBadgeLabel.Parent = DiscordBadge

    local DiscordLinkBox = Instance.new("TextBox")
    DiscordLinkBox.Size = UDim2.new(1, -176, 1, -6)
    DiscordLinkBox.Position = UDim2.new(0, 92, 0, 3)
    DiscordLinkBox.BackgroundTransparency = 1
    DiscordLinkBox.BorderSizePixel = 0
    DiscordLinkBox.ClearTextOnFocus = false
    DiscordLinkBox.TextEditable = false
    DiscordLinkBox.Text = tostring(UI_Config.DiscordInvite)
    DiscordLinkBox.TextColor3 = Color3.fromRGB(224, 218, 248)
    DiscordLinkBox.Font = Enum.Font.GothamSemibold
    DiscordLinkBox.TextSize = 11
    DiscordLinkBox.TextXAlignment = Enum.TextXAlignment.Left
    DiscordLinkBox.TextTruncate = Enum.TextTruncate.AtEnd
    DiscordLinkBox.ZIndex = 5
    DiscordLinkBox.Parent = DiscordCard

    local CopyDiscordBtn = Instance.new("TextButton")
    CopyDiscordBtn.Size = UDim2.new(0, 72, 0, 22)
    CopyDiscordBtn.Position = UDim2.new(1, -82, 0.5, -11)
    CopyDiscordBtn.BackgroundColor3 = Color3.fromRGB(64, 20, 112)
    CopyDiscordBtn.BackgroundTransparency = 0.08
    CopyDiscordBtn.BorderSizePixel = 0
    CopyDiscordBtn.AutoButtonColor = false
    CopyDiscordBtn.Text = "COPIAR"
    CopyDiscordBtn.TextColor3 = Color3.fromRGB(240, 224, 255)
    CopyDiscordBtn.Font = Enum.Font.GothamBlack
    CopyDiscordBtn.TextSize = 10
    CopyDiscordBtn.ZIndex = 6
    CopyDiscordBtn.Parent = DiscordCard

    local copyBtnCorner = Instance.new("UICorner")
    copyBtnCorner.CornerRadius = UDim.new(0, 6)
    copyBtnCorner.Parent = CopyDiscordBtn

    local copyBtnStroke = Instance.new("UIStroke")
    copyBtnStroke.Color = Color3.fromRGB(182, 74, 255)
    copyBtnStroke.Thickness = 1.2
    copyBtnStroke.ApplyStrokeMode = Enum.ApplyStrokeMode.Border
    copyBtnStroke.Parent = CopyDiscordBtn

    local copyFeedbackToken = 0
    local isCopiedState = false

    CopyDiscordBtn.MouseEnter:Connect(function()
        if isCopiedState then return end
        TweenService:Create(CopyDiscordBtn, TweenInfo.new(0.16), { BackgroundColor3 = Color3.fromRGB(108, 32, 185) }):Play()
        TweenService:Create(copyBtnStroke, TweenInfo.new(0.16), { Color = Color3.fromRGB(224, 150, 255) }):Play()
    end)

    CopyDiscordBtn.MouseLeave:Connect(function()
        if isCopiedState then return end
        TweenService:Create(CopyDiscordBtn, TweenInfo.new(0.16), { BackgroundColor3 = Color3.fromRGB(64, 20, 112) }):Play()
        TweenService:Create(copyBtnStroke, TweenInfo.new(0.16), { Color = Color3.fromRGB(182, 74, 255) }):Play()
    end)

    CopyDiscordBtn.MouseButton1Click:Connect(function()
        local link = tostring(UI_Config.DiscordInvite or DiscordLinkBox.Text)
        local copied = CopyToClipboard(link)
        if not copied then
            pcall(function()
                DiscordLinkBox:CaptureFocus()
                DiscordLinkBox.SelectionStart = 1
                DiscordLinkBox.CursorPosition = #DiscordLinkBox.Text + 1
            end)
        else
            pcall(function() DiscordLinkBox:ReleaseFocus() end)
        end

        copyFeedbackToken = copyFeedbackToken + 1
        local myToken = copyFeedbackToken
        isCopiedState = true

        CopyDiscordBtn.Text = copied and "COPIADO!" or "CTRL + C"
        TweenService:Create(CopyDiscordBtn, TweenInfo.new(0.18), {
            BackgroundColor3 = Color3.fromRGB(122, 36, 210),
            TextColor3 = Color3.fromRGB(246, 228, 255),
        }):Play()
        TweenService:Create(copyBtnStroke, TweenInfo.new(0.18), {
            Color = Color3.fromRGB(232, 165, 255),
        }):Play()

        task.delay(2.0, function()
            if copyFeedbackToken ~= myToken or not CopyDiscordBtn.Parent then return end
            isCopiedState = false
            CopyDiscordBtn.Text = "COPIAR"
            TweenService:Create(CopyDiscordBtn, TweenInfo.new(0.25), {
                BackgroundColor3 = Color3.fromRGB(64, 20, 112),
                TextColor3 = Color3.fromRGB(240, 224, 255),
            }):Play()
            TweenService:Create(copyBtnStroke, TweenInfo.new(0.25), {
                Color = Color3.fromRGB(182, 74, 255),
            }):Play()
        end)
    end)

    -- MINIMIZAR & ARRASTAR PELO CABEÇALHO
    local isMinimized = false
    local isAnimatingMinimize = false

    MinimizeBtn.MouseEnter:Connect(function()
        TweenService:Create(minStroke, TweenInfo.new(0.18), { Color = Color3.fromRGB(210, 115, 255) }):Play()
        TweenService:Create(MinimizeBtn, TweenInfo.new(0.18), { BackgroundColor3 = Color3.fromRGB(58, 22, 96) }):Play()
    end)

    MinimizeBtn.MouseLeave:Connect(function()
        TweenService:Create(minStroke, TweenInfo.new(0.18), { Color = Color3.fromRGB(130, 52, 205) }):Play()
        TweenService:Create(MinimizeBtn, TweenInfo.new(0.18), { BackgroundColor3 = Color3.fromRGB(22, 16, 34) }):Play()
    end)

    MinimizeBtn.MouseButton1Click:Connect(function()
        if isAnimatingMinimize then return end
        isAnimatingMinimize = true
        isMinimized = not isMinimized
        MinimizeBtn.Text = isMinimized and "+" or "-"

        if isMinimized then
            BodyContainer.ClipsDescendants = true
            local tw = TweenService:Create(BodyContainer, TweenInfo.new(0.28, Enum.EasingStyle.Quint, Enum.EasingDirection.Out), {
                Size = UDim2.new(1, 0, 0, 0),
            })
            tw:Play()
            tw.Completed:Connect(function()
                if isMinimized then BodyContainer.Visible = false end
                isAnimatingMinimize = false
            end)
        else
            BodyContainer.Visible = true
            BodyContainer.ClipsDescendants = true
            local tw = TweenService:Create(BodyContainer, TweenInfo.new(0.32, Enum.EasingStyle.Quint, Enum.EasingDirection.Out), {
                Size = UDim2.new(1, 0, 0, BODY_EXPANDED_HEIGHT),
            })
            tw:Play()
            tw.Completed:Connect(function()
                if not isMinimized then BodyContainer.ClipsDescendants = false end
                isAnimatingMinimize = false
            end)
        end
    end)

    local dragging = false
    local dragStartPos, frameStartPos

    table.insert(AI_State.CoreConnections, HeaderCard.InputBegan:Connect(function(input)
        if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
            dragging = true
            dragStartPos = input.Position
            frameStartPos = MainFrame.Position
        end
    end))

    table.insert(AI_State.CoreConnections, UserInputService.InputChanged:Connect(function(input)
        if not dragging then return end
        if input.UserInputType == Enum.UserInputType.MouseMovement or input.UserInputType == Enum.UserInputType.Touch then
            local delta = input.Position - dragStartPos
            MainFrame.Position = UDim2.new(
                frameStartPos.X.Scale, frameStartPos.X.Offset + delta.X,
                frameStartPos.Y.Scale, frameStartPos.Y.Offset + delta.Y
            )
        end
    end))

    table.insert(AI_State.CoreConnections, UserInputService.InputEnded:Connect(function(input)
        if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
            dragging = false
        end
    end))

    -- ABERTURA 100% ROXA DE 6 SEGUNDOS + LOGO LH -> CASCATA DO HUD
    local function RevealHudWithCascade()
        if not IsAliveSession() or not ScreenGui.Parent then return end

        local cards = {
            { obj = HeaderCard,    finalPos = UDim2.new(0, 0, 0, 0)   },
            { obj = StatusCard,    finalPos = UDim2.new(0, 0, 0, 0)   },
            { obj = TelemetryCard, finalPos = UDim2.new(0, 0, 0, 41)  },
            { obj = FooterCard,    finalPos = UDim2.new(0, 0, 0, 166) },
            { obj = DiscordCard,   finalPos = UDim2.new(0, 0, 0, 201) },
        }

        for _, item in ipairs(cards) do
            item.obj.Position = UDim2.new(item.finalPos.X.Scale, item.finalPos.X.Offset - 46, item.finalPos.Y.Scale, item.finalPos.Y.Offset)
        end

        MainScale.Scale = HUD_SCALE * 0.90
        MainFrame.Visible = true
        TweenService:Create(MainScale, TweenInfo.new(0.55, Enum.EasingStyle.Back, Enum.EasingDirection.Out), { Scale = HUD_SCALE }):Play()

        for idx, item in ipairs(cards) do
            task.delay((idx - 1) * 0.095, function()
                if not IsAliveSession() or not item.obj or not item.obj.Parent then return end
                TweenService:Create(item.obj, TweenInfo.new(0.52, Enum.EasingStyle.Quint, Enum.EasingDirection.Out), {
                    Position = item.finalPos,
                }):Play()
            end)
        end
    end

    if UI_Config.PlayIntroAnimation then
        task.spawn(function()
            local S = INTRO_SECONDS / 6.0
            local V = VISUAL_SCALE
            local bandHeightScale = math.clamp(0.42 * V, 0.38, 0.86)

            local SplashOverlay = Instance.new("Frame")
            SplashOverlay.Name = "IntroSplash"
            SplashOverlay.Size = UDim2.new(1, 0, 1, 0)
            SplashOverlay.BackgroundColor3 = Color3.fromRGB(6, 3, 12)
            SplashOverlay.BackgroundTransparency = 1
            SplashOverlay.BorderSizePixel = 0
            SplashOverlay.ZIndex = 50
            SplashOverlay.Parent = ScreenGui

            local CenterBand = Instance.new("Frame")
            CenterBand.Size = UDim2.new(1, 0, 0.04, 0)
            CenterBand.AnchorPoint = Vector2.new(0.5, 0.5)
            CenterBand.Position = UDim2.new(0.5, 0, 0.5, 0)
            CenterBand.BackgroundColor3 = Color3.fromRGB(10, 4, 20)
            CenterBand.BackgroundTransparency = 1
            CenterBand.BorderSizePixel = 0
            CenterBand.ClipsDescendants = true
            CenterBand.ZIndex = 51
            CenterBand.Parent = SplashOverlay

            local bandGrad = Instance.new("UIGradient")
            bandGrad.Rotation = 90
            bandGrad.Transparency = NumberSequence.new({
                NumberSequenceKeypoint.new(0.00, 1),
                NumberSequenceKeypoint.new(0.14, 0.12),
                NumberSequenceKeypoint.new(0.86, 0.12),
                NumberSequenceKeypoint.new(1.00, 1),
            })
            bandGrad.Parent = CenterBand

            local SplashShine = Instance.new("Frame")
            SplashShine.Size = UDim2.new(0, math.floor(280 * V), 2.4, 0)
            SplashShine.Position = UDim2.new(-0.32, 0, -0.7, 0)
            SplashShine.Rotation = 20
            SplashShine.BackgroundColor3 = Color3.fromRGB(185, 78, 255)
            SplashShine.BackgroundTransparency = 0.74
            SplashShine.BorderSizePixel = 0
            SplashShine.ZIndex = 52
            SplashShine.Parent = CenterBand

            local splashShineGrad = Instance.new("UIGradient")
            splashShineGrad.Transparency = NumberSequence.new({
                NumberSequenceKeypoint.new(0, 1),
                NumberSequenceKeypoint.new(0.5, 0.10),
                NumberSequenceKeypoint.new(1, 1),
            })
            splashShineGrad.Parent = SplashShine

            local SplashStage = Instance.new("Frame")
            SplashStage.Size = UDim2.new(0, 780, 0, 320)
            SplashStage.AnchorPoint = Vector2.new(0.5, 0.5)
            SplashStage.Position = UDim2.new(0.5, 0, 0.5, 0)
            SplashStage.BackgroundTransparency = 1
            SplashStage.BorderSizePixel = 0
            SplashStage.ClipsDescendants = false
            SplashStage.ZIndex = 53
            SplashStage.Parent = SplashOverlay

            local stageScale = Instance.new("UIScale")
            stageScale.Scale = V
            stageScale.Parent = SplashStage

            local SplashGloveBg = Instance.new("TextLabel")
            SplashGloveBg.Size = UDim2.new(0, 240, 0, 240)
            SplashGloveBg.AnchorPoint = Vector2.new(0.5, 0.5)
            SplashGloveBg.Position = UDim2.new(0.5, 0, 0.5, -4)
            SplashGloveBg.Rotation = -18
            SplashGloveBg.BackgroundTransparency = 1
            SplashGloveBg.Text = "🥊"
            SplashGloveBg.TextColor3 = Color3.fromRGB(185, 75, 255)
            SplashGloveBg.TextTransparency = 1
            SplashGloveBg.Font = Enum.Font.GothamBlack
            SplashGloveBg.TextSize = 100
            SplashGloveBg.ZIndex = 53
            SplashGloveBg.Parent = SplashStage

            local gloveBgScale = Instance.new("UIScale")
            gloveBgScale.Scale = 1.45
            gloveBgScale.Parent = SplashGloveBg

            local ShockRing1 = Instance.new("Frame")
            ShockRing1.Size = UDim2.new(0, 40, 0, 40)
            ShockRing1.AnchorPoint = Vector2.new(0.5, 0.5)
            ShockRing1.Position = UDim2.new(0.5, 0, 0.5, -78)
            ShockRing1.BackgroundTransparency = 1
            ShockRing1.ZIndex = 54
            ShockRing1.Parent = SplashStage

            local ring1Corner = Instance.new("UICorner")
            ring1Corner.CornerRadius = UDim.new(1, 0)
            ring1Corner.Parent = ShockRing1

            local ring1Stroke = Instance.new("UIStroke")
            ring1Stroke.Color = Color3.fromRGB(178, 55, 255)
            ring1Stroke.Thickness = 4.2
            ring1Stroke.Transparency = 0
            ring1Stroke.Parent = ShockRing1

            local ShockRing2 = Instance.new("Frame")
            ShockRing2.Size = UDim2.new(0, 32, 0, 32)
            ShockRing2.AnchorPoint = Vector2.new(0.5, 0.5)
            ShockRing2.Position = UDim2.new(0.5, 0, 0.5, -78)
            ShockRing2.BackgroundTransparency = 1
            ShockRing2.ZIndex = 54
            ShockRing2.Parent = SplashStage

            local ring2Corner = Instance.new("UICorner")
            ring2Corner.CornerRadius = UDim.new(1, 0)
            ring2Corner.Parent = ShockRing2

            local ring2Stroke = Instance.new("UIStroke")
            ring2Stroke.Color = Color3.fromRGB(45, 212, 255)
            ring2Stroke.Thickness = 2.6
            ring2Stroke.Transparency = 1
            ring2Stroke.Parent = ShockRing2

            local LaserLine = Instance.new("Frame")
            LaserLine.Size = UDim2.new(0, 0, 0, 3)
            LaserLine.AnchorPoint = Vector2.new(0.5, 0.5)
            LaserLine.Position = UDim2.new(0.5, 0, 0.5, 36)
            LaserLine.BackgroundColor3 = Color3.fromRGB(185, 72, 255)
            LaserLine.BorderSizePixel = 0
            LaserLine.ZIndex = 55
            LaserLine.Parent = SplashStage

            local laserGrad = Instance.new("UIGradient")
            laserGrad.Transparency = NumberSequence.new({
                NumberSequenceKeypoint.new(0, 1),
                NumberSequenceKeypoint.new(0.5, 0),
                NumberSequenceKeypoint.new(1, 1),
            })
            laserGrad.Parent = LaserLine

            local SplashLogo, splashLogoCtrl = CreateLHEmblem(
                SplashStage,
                UDim2.new(0, 108, 0, 108),
                UDim2.new(0.5, 0, 0.5, -78),
                Vector2.new(0.5, 0.5),
                55,
                true
            )
            splashLogoCtrl.setVisibility(0)
            ActiveSplashLogoCtrl = splashLogoCtrl

            local logoScale = Instance.new("UIScale")
            logoScale.Scale = 0.2
            logoScale.Parent = SplashLogo

            local SplashTitle = Instance.new("TextLabel")
            SplashTitle.Size = UDim2.new(0, 720, 0, 70)
            SplashTitle.AnchorPoint = Vector2.new(0.5, 0.5)
            SplashTitle.Position = UDim2.new(0.5, 0, 0.5, -2)
            SplashTitle.BackgroundTransparency = 1
            SplashTitle.RichText = true
            SplashTitle.Text = '<b><i><font color="#FFFFFF">BOXING</font> <font color="#B84DFF">BETA</font></i></b>'
            SplashTitle.TextColor3 = Color3.fromRGB(255, 255, 255)
            SplashTitle.TextStrokeColor3 = Color3.fromRGB(18, 4, 34)
            SplashTitle.TextStrokeTransparency = 0.30
            SplashTitle.TextTransparency = 1
            SplashTitle.Font = Enum.Font.GothamBlack
            SplashTitle.TextSize = 58
            SplashTitle.ZIndex = 56
            SplashTitle.Parent = SplashStage

            local titleScale = Instance.new("UIScale")
            titleScale.Scale = 0.78
            titleScale.Parent = SplashTitle

            local SplashSub = Instance.new("TextLabel")
            SplashSub.Size = UDim2.new(0, 620, 0, 28)
            SplashSub.AnchorPoint = Vector2.new(0.5, 0.5)
            SplashSub.Position = UDim2.new(0.5, 0, 0.5, 58)
            SplashSub.BackgroundTransparency = 1
            SplashSub.Text = "v110.0  |  STRATEGIC IQ  |  10HP & STAMINA"
            SplashSub.TextColor3 = Color3.fromRGB(222, 214, 245)
            SplashSub.TextTransparency = 1
            SplashSub.Font = Enum.Font.GothamSemibold
            SplashSub.TextSize = 17
            SplashSub.ZIndex = 56
            SplashSub.Parent = SplashStage

            local LoadTrack = Instance.new("Frame")
            LoadTrack.Size = UDim2.new(0, 410, 0, 7)
            LoadTrack.AnchorPoint = Vector2.new(0.5, 0.5)
            LoadTrack.Position = UDim2.new(0.5, 0, 0.5, 88)
            LoadTrack.BackgroundColor3 = Color3.fromRGB(28, 14, 44)
            LoadTrack.BackgroundTransparency = 1
            LoadTrack.BorderSizePixel = 0
            LoadTrack.ClipsDescendants = true
            LoadTrack.ZIndex = 56
            LoadTrack.Parent = SplashStage

            local trackCorner = Instance.new("UICorner")
            trackCorner.CornerRadius = UDim.new(1, 0)
            trackCorner.Parent = LoadTrack

            local trackStroke = Instance.new("UIStroke")
            trackStroke.Color = Color3.fromRGB(152, 46, 235)
            trackStroke.Thickness = 1.1
            trackStroke.Transparency = 1
            trackStroke.Parent = LoadTrack

            local LoadFill = Instance.new("Frame")
            LoadFill.Size = UDim2.new(0, 0, 1, 0)
            LoadFill.BackgroundColor3 = Color3.fromRGB(178, 62, 255)
            LoadFill.BorderSizePixel = 0
            LoadFill.ZIndex = 57
            LoadFill.Parent = LoadTrack

            local fillCorner = Instance.new("UICorner")
            fillCorner.CornerRadius = UDim.new(1, 0)
            fillCorner.Parent = LoadFill

            local SplashStepText = Instance.new("TextLabel")
            SplashStepText.Size = UDim2.new(0, 440, 0, 22)
            SplashStepText.AnchorPoint = Vector2.new(0.5, 0.5)
            SplashStepText.Position = UDim2.new(0.5, 0, 0.5, 112)
            SplashStepText.BackgroundTransparency = 1
            SplashStepText.Text = "INICIALIZANDO INTERFACE...  [25%]"
            SplashStepText.TextColor3 = Color3.fromRGB(208, 142, 255)
            SplashStepText.TextTransparency = 1
            SplashStepText.Font = Enum.Font.GothamBold
            SplashStepText.TextSize = 14
            SplashStepText.ZIndex = 56
            SplashStepText.Parent = SplashStage

            -- ATO 1 (0.00s -> 0.85s)
            TweenService:Create(SplashOverlay, TweenInfo.new(0.65 * S, Enum.EasingStyle.Quad, Enum.EasingDirection.Out), { BackgroundTransparency = 0.56 }):Play()
            TweenService:Create(CenterBand, TweenInfo.new(0.70 * S, Enum.EasingStyle.Quint, Enum.EasingDirection.Out), {
                BackgroundTransparency = 0.14,
                Size = UDim2.new(1, 0, bandHeightScale, 0),
            }):Play()
            TweenService:Create(SplashGloveBg, TweenInfo.new(1.10 * S, Enum.EasingStyle.Quad, Enum.EasingDirection.Out), { TextTransparency = 0.80, Rotation = -8 }):Play()
            TweenService:Create(gloveBgScale, TweenInfo.new(4.80 * S, Enum.EasingStyle.Sine, Enum.EasingDirection.InOut), { Scale = 2.25 }):Play()
            splashLogoCtrl.tweenVisibility(TweenInfo.new(0.60 * S, Enum.EasingStyle.Quad, Enum.EasingDirection.Out), 1)
            TweenService:Create(logoScale, TweenInfo.new(0.80 * S, Enum.EasingStyle.Back, Enum.EasingDirection.Out), { Scale = 1 }):Play()
            TweenService:Create(ShockRing1, TweenInfo.new(0.95 * S, Enum.EasingStyle.Quint, Enum.EasingDirection.Out), { Size = UDim2.new(0, 320, 0, 320) }):Play()
            TweenService:Create(ring1Stroke, TweenInfo.new(0.95 * S, Enum.EasingStyle.Quad, Enum.EasingDirection.Out), { Transparency = 1, Thickness = 1 }):Play()
            TweenService:Create(LaserLine, TweenInfo.new(0.85 * S, Enum.EasingStyle.Quint, Enum.EasingDirection.Out), { Size = UDim2.new(0, 740, 0, 3) }):Play()

            task.delay(0.24 * S, function()
                if not IsAliveSession() or not ShockRing2.Parent then return end
                ring2Stroke.Transparency = 0.22
                TweenService:Create(ShockRing2, TweenInfo.new(1.15 * S, Enum.EasingStyle.Quint, Enum.EasingDirection.Out), { Size = UDim2.new(0, 440, 0, 440) }):Play()
                TweenService:Create(ring2Stroke, TweenInfo.new(1.15 * S, Enum.EasingStyle.Quad, Enum.EasingDirection.Out), { Transparency = 1, Thickness = 0.5 }):Play()
            end)

            task.wait(0.85 * S)
            if not IsAliveSession() or not ScreenGui.Parent then ActiveSplashLogoCtrl = nil return end

            -- ATO 2 (0.85s -> 2.20s)
            TweenService:Create(SplashTitle, TweenInfo.new(0.75 * S, Enum.EasingStyle.Quint, Enum.EasingDirection.Out), { TextTransparency = 0 }):Play()
            TweenService:Create(titleScale, TweenInfo.new(0.85 * S, Enum.EasingStyle.Back, Enum.EasingDirection.Out), { Scale = 1 }):Play()
            TweenService:Create(SplashSub, TweenInfo.new(0.75 * S, Enum.EasingStyle.Quad, Enum.EasingDirection.Out), { TextTransparency = 0 }):Play()
            TweenService:Create(SplashStepText, TweenInfo.new(0.55 * S, Enum.EasingStyle.Quad, Enum.EasingDirection.Out), { TextTransparency = 0 }):Play()
            TweenService:Create(LoadTrack, TweenInfo.new(0.50 * S), { BackgroundTransparency = 0.16 }):Play()
            TweenService:Create(trackStroke, TweenInfo.new(0.50 * S), { Transparency = 0.35 }):Play()
            TweenService:Create(LoadFill, TweenInfo.new(1.25 * S, Enum.EasingStyle.Quad, Enum.EasingDirection.Out), { Size = UDim2.new(0.35, 0, 1, 0) }):Play()
            TweenService:Create(SplashShine, TweenInfo.new(1.25 * S, Enum.EasingStyle.Sine, Enum.EasingDirection.InOut), { Position = UDim2.new(1.25, 0, -0.7, 0) }):Play()

            task.wait(1.35 * S)
            if not IsAliveSession() or not ScreenGui.Parent then ActiveSplashLogoCtrl = nil return end

            -- ATO 3A (2.20s -> 3.40s)
            SplashStepText.Text = "CALIBRANDO STRATEGIC IQ v110...  [65%]"
            TweenService:Create(LoadFill, TweenInfo.new(1.15 * S, Enum.EasingStyle.Quad, Enum.EasingDirection.InOut), { Size = UDim2.new(0.72, 0, 1, 0) }):Play()
            TweenService:Create(SplashGloveBg, TweenInfo.new(1.20 * S, Enum.EasingStyle.Sine, Enum.EasingDirection.InOut), { Rotation = 2 }):Play()
            TweenService:Create(logoScale, TweenInfo.new(0.45 * S, Enum.EasingStyle.Sine, Enum.EasingDirection.Out), { Scale = 1.09 }):Play()
            task.delay(0.45 * S, function()
                if not IsAliveSession() or not logoScale.Parent then return end
                TweenService:Create(logoScale, TweenInfo.new(0.45 * S, Enum.EasingStyle.Sine, Enum.EasingDirection.Out), { Scale = 1.00 }):Play()
            end)

            ShockRing1.Size = UDim2.new(0, 42, 0, 42)
            ring1Stroke.Transparency = 0.25
            ring1Stroke.Thickness = 3.2
            TweenService:Create(ShockRing1, TweenInfo.new(1.05 * S, Enum.EasingStyle.Quint, Enum.EasingDirection.Out), { Size = UDim2.new(0, 390, 0, 390) }):Play()
            TweenService:Create(ring1Stroke, TweenInfo.new(1.05 * S, Enum.EasingStyle.Quad, Enum.EasingDirection.Out), { Transparency = 1, Thickness = 0.8 }):Play()

            task.wait(1.20 * S)
            if not IsAliveSession() or not ScreenGui.Parent then ActiveSplashLogoCtrl = nil return end

            -- ATO 3B (3.40s -> 4.40s)
            SplashStepText.Text = "SINCRONIZANDO PAINEL & DISCORD...  [92%]"
            SplashShine.Position = UDim2.new(-0.32, 0, -0.7, 0)
            TweenService:Create(SplashShine, TweenInfo.new(0.95 * S, Enum.EasingStyle.Sine, Enum.EasingDirection.InOut), { Position = UDim2.new(1.25, 0, -0.7, 0) }):Play()
            TweenService:Create(LoadFill, TweenInfo.new(0.95 * S, Enum.EasingStyle.Quint, Enum.EasingDirection.Out), { Size = UDim2.new(1, 0, 1, 0) }):Play()

            task.wait(1.00 * S)
            if not IsAliveSession() or not ScreenGui.Parent then ActiveSplashLogoCtrl = nil return end

            -- ATO 4 (4.40s -> 5.25s)
            SplashStepText.Text = "⚡ SISTEMA PRONTO  [100%]"
            SplashStepText.TextColor3 = Color3.fromRGB(234, 182, 255)
            TweenService:Create(LoadFill, TweenInfo.new(0.25 * S), { BackgroundColor3 = Color3.fromRGB(214, 118, 255) }):Play()
            TweenService:Create(trackStroke, TweenInfo.new(0.25 * S), { Color = Color3.fromRGB(232, 165, 255) }):Play()
            TweenService:Create(titleScale, TweenInfo.new(0.32 * S, Enum.EasingStyle.Quad, Enum.EasingDirection.Out), { Scale = 1.05 }):Play()
            task.delay(0.32 * S, function()
                if not IsAliveSession() or not titleScale.Parent then return end
                TweenService:Create(titleScale, TweenInfo.new(0.35 * S, Enum.EasingStyle.Quad, Enum.EasingDirection.Out), { Scale = 1.00 }):Play()
            end)

            task.wait(0.85 * S)
            if not IsAliveSession() or not ScreenGui.Parent then ActiveSplashLogoCtrl = nil return end

            -- ATO 5 (5.25s -> 6.00s)
            local fadeOut = TweenInfo.new(0.68 * S, Enum.EasingStyle.Quint, Enum.EasingDirection.InOut)
            TweenService:Create(SplashOverlay, fadeOut, { BackgroundTransparency = 1 }):Play()
            TweenService:Create(CenterBand, fadeOut, { BackgroundTransparency = 1, Size = UDim2.new(1, 0, bandHeightScale * 0.72, 0) }):Play()
            TweenService:Create(SplashGloveBg, fadeOut, { TextTransparency = 1 }):Play()
            splashLogoCtrl.tweenVisibility(fadeOut, 0)
            TweenService:Create(logoScale, fadeOut, { Scale = 1.15 }):Play()
            TweenService:Create(SplashTitle, fadeOut, { TextTransparency = 1 }):Play()
            TweenService:Create(titleScale, fadeOut, { Scale = 1.12 }):Play()
            TweenService:Create(SplashSub, fadeOut, { TextTransparency = 1 }):Play()
            TweenService:Create(SplashStepText, fadeOut, { TextTransparency = 1 }):Play()
            TweenService:Create(LaserLine, fadeOut, { Size = UDim2.new(0, 0, 0, 3), BackgroundTransparency = 1 }):Play()
            TweenService:Create(LoadTrack, fadeOut, { BackgroundTransparency = 1 }):Play()
            TweenService:Create(trackStroke, fadeOut, { Transparency = 1 }):Play()
            TweenService:Create(LoadFill, fadeOut, { BackgroundTransparency = 1 }):Play()

            RevealHudWithCascade()

            task.wait(0.75 * S)
            ActiveSplashLogoCtrl = nil
            pcall(function() SplashOverlay:Destroy() end)
        end)
    end

    -- LOOP DE TELEMETRIA + ANIMAÇÃO CONTÍNUA
    local observedMaxBlock = 30

    local rsConn = RunService.RenderStepped:Connect(function()
        if not IsAliveSession() or not ScreenGui or not ScreenGui.Parent or not ScreenGui.Enabled then return end

        local rawT = os.clock()
        local t = rawT * MOTION_SPD

        if ActiveSplashLogoCtrl then
            ActiveSplashLogoCtrl.outerGrad.Rotation = (rawT * 65) % 360
            ActiveSplashLogoCtrl.innerGrad.Rotation = (-rawT * 65 + 180) % 360
        end

        if UI_Config.EnableAmbientMotion and MainFrame.Visible then
            for _, item in ipairs(AnimatedStrokes) do
                item.grad.Rotation = (t * item.speed + item.phase * 50) % 360
                item.stroke.Transparency = 0.08 + 0.14 * (0.5 + 0.5 * math.sin(t * 2.6 + item.phase))
            end

            headerLogoCtrl.outerGrad.Rotation = (t * 55) % 360
            headerLogoCtrl.innerGrad.Rotation = (-t * 55 + 180) % 360
            HeaderLogo.Position = UDim2.new(0, 31, 0.5, math.sin(t * 2.0) * 1.4)

            local sweepPhase = (t * 0.30) % 1
            if sweepPhase < 0.42 then
                local norm = sweepPhase / 0.42
                HeaderShine.Position = UDim2.new(-0.35 + norm * 1.75, 0, -0.6, 0)
                HeaderShine.Visible = true
            else
                HeaderShine.Visible = false
            end

            local floatY = math.sin(t * 1.8) * 4.5
            local floatX = math.cos(t * 1.25) * 3.0
            GloveWatermark.Position = UDim2.new(1, -104 + floatX, 0.5, -48 + floatY)
            GloveWatermark.Rotation = -14 + math.sin(t * 1.1) * 3.5
            GloveWatermark.TextTransparency = 0.76 + 0.08 * math.sin(t * 2.0)

            EnergyBeamA.Position = UDim2.new(1, -46 + math.sin(t * 1.4) * 4, 0, 6)
            EnergyBeamB.Position = UDim2.new(1, -22 - math.sin(t * 1.6) * 3, 0, 18)

            if CustomBgImage then
                CustomBgImage.Position = UDim2.new(0, -12 + math.cos(t * 0.9) * 6, 0, -12 + math.sin(t * 1.1) * 5)
            end
        end

        local statusStr = tostring(AI_State.StatusText or "")
        StatusLabel.Text = statusStr
        if not AI_Config.MasterEnabled then
            StatusLabel.TextColor3 = Color3.fromRGB(255, 105, 130)
        elseif AI_State.OppIsStunned then
            StatusLabel.TextColor3 = Color3.fromRGB(255, 95, 165)
        elseif AI_State.CriticalHPMode then
            StatusLabel.TextColor3 = Color3.fromRGB(255, 145, 110)
        elseif tick() < AI_State.PredictFlashUntil then
            StatusLabel.TextColor3 = Color3.fromRGB(110, 240, 255)
        elseif AI_State.IsKillerFinishMode then
            StatusLabel.TextColor3 = Color3.fromRGB(255, 128, 225)
        elseif AI_State.IsPressureHuntMode then
            StatusLabel.TextColor3 = Color3.fromRGB(255, 178, 95)
        elseif AI_State.MoveMode == "RETREAT" or AI_State.MoveMode == "RECOVER" then
            StatusLabel.TextColor3 = Color3.fromRGB(165, 225, 255)
        elseif AI_State.InCombatMode then
            StatusLabel.TextColor3 = Color3.fromRGB(238, 212, 255)
        else
            StatusLabel.TextColor3 = Color3.fromRGB(218, 206, 255)
        end

        local char = LocalPlayer and LocalPlayer.Character
        if char then
            local myBlock = math.floor(char:GetAttribute("BlockHealth") or 30)
            local attrMaxBlk = char:GetAttribute("MaxBlockHealth")
            if type(attrMaxBlk) == "number" and attrMaxBlk > 0 then
                observedMaxBlock = math.floor(attrMaxBlk)
            elseif myBlock > observedMaxBlock then
                observedMaxBlock = myBlock
            end

            local myStamina = math.floor(char:GetAttribute("Stamina") or 100)
            local myHP = math.floor(GetFighterHealth(char))
            local myUlt = math.floor(char:GetAttribute("UltimateLevel") or 0)

            local guardColor = (myBlock <= 5) and "#FF4B75" or ((myBlock <= 11) and "#FFB020" or "#FFFFFF")
            GuardValueText.Text = string.format(
                '<font color="#D4CEE8">Guarda:</font>  <b><i><font color="%s">%d/%d</font></i></b>  <font color="#A855F7">|</font>',
                guardColor, myBlock, observedMaxBlock
            )

            local mode
            if AI_State.OppIsStunned then
                mode = "STUN RUSH"
            elseif AI_State.MoveMode == "RETREAT" then
                mode = "RETREAT"
            elseif AI_State.CriticalHPPhase == "SHIELD" then
                mode = "CRIT:SHIELD"
            elseif AI_State.CriticalHPPhase == "DODGE" then
                mode = "CRIT:DODGE"
            elseif tick() < AI_State.PredictFlashUntil then
                mode = "PREDICT"
            elseif AI_State.IsKillerFinishMode then
                mode = "FINISH"
            elseif AI_State.IsPressureHuntMode then
                mode = "PRESSURE"
            elseif AI_State.IsCuttingRing then
                mode = "CUTTING"
            else
                mode = tostring(AI_State.MoveMode or "POCKET")
            end
            ModeBadgeText.Text = mode

            if mode == "STUN RUSH" then
                ModeBadge.BackgroundColor3 = Color3.fromRGB(130, 12, 54)
                ModeBadgeStroke.Color = Color3.fromRGB(255, 50, 120)
                ModeBadgeText.TextColor3 = Color3.fromRGB(255, 195, 215)
            elseif mode == "CRIT:SHIELD" then
                ModeBadge.BackgroundColor3 = Color3.fromRGB(110, 26, 18)
                ModeBadgeStroke.Color = Color3.fromRGB(255, 115, 60)
                ModeBadgeText.TextColor3 = Color3.fromRGB(255, 210, 185)
            elseif mode == "CRIT:DODGE" or mode == "PREDICT" then
                ModeBadge.BackgroundColor3 = Color3.fromRGB(12, 68, 108)
                ModeBadgeStroke.Color = Color3.fromRGB(45, 228, 255)
                ModeBadgeText.TextColor3 = Color3.fromRGB(180, 250, 255)
            elseif mode == "RECOVER" then
                ModeBadge.BackgroundColor3 = Color3.fromRGB(18, 46, 86)
                ModeBadgeStroke.Color = Color3.fromRGB(80, 205, 255)
                ModeBadgeText.TextColor3 = Color3.fromRGB(180, 238, 255)
            elseif mode == "FINISH" then
                ModeBadge.BackgroundColor3 = Color3.fromRGB(108, 14, 78)
                ModeBadgeStroke.Color = Color3.fromRGB(255, 70, 215)
                ModeBadgeText.TextColor3 = Color3.fromRGB(255, 175, 240)
            elseif mode == "PRESSURE" then
                ModeBadge.BackgroundColor3 = Color3.fromRGB(96, 38, 14)
                ModeBadgeStroke.Color = Color3.fromRGB(255, 145, 45)
                ModeBadgeText.TextColor3 = Color3.fromRGB(255, 214, 155)
            elseif mode == "RETREAT" then
                ModeBadge.BackgroundColor3 = Color3.fromRGB(88, 14, 42)
                ModeBadgeStroke.Color = Color3.fromRGB(255, 65, 115)
                ModeBadgeText.TextColor3 = Color3.fromRGB(255, 150, 180)
            elseif mode == "CUTTING" or mode == "CHASE" then
                ModeBadge.BackgroundColor3 = Color3.fromRGB(76, 22, 68)
                ModeBadgeStroke.Color = Color3.fromRGB(255, 105, 205)
                ModeBadgeText.TextColor3 = Color3.fromRGB(255, 185, 232)
            else
                ModeBadge.BackgroundColor3 = Color3.fromRGB(52, 16, 86)
                ModeBadgeStroke.Color = Color3.fromRGB(185, 78, 255)
                ModeBadgeText.TextColor3 = Color3.fromRGB(224, 155, 255)
            end

            local stamColor = (myStamina <= 24) and "#FF4B75" or (IsStaminaActivelyRising(myStamina) and "#6EE7FF" or "#FFFFFF")
            local hpColor = (myHP <= 10) and "#FF4B75" or ((myHP <= 35) and "#FFB020" or "#FFFFFF")
            local ultColor = (myUlt >= 100) and ((math.sin(rawT * 8) > 0) and "#FFF380" or "#FFD020") or "#FFD83D"
            StaminaBarText.Text = string.format(
                '⚡ <font color="#D4CEE8">Stm:</font> <b><i><font color="%s">%d</font></i></b> <font color="#A855F7">|</font> <font color="#D4CEE8">HP:</font> <b><i><font color="%s">%d</font></i></b> <font color="#A855F7">|</font> <font color="#D4CEE8">Ult:</font> <b><i><font color="%s">%d%%</font></i></b>',
                stamColor, myStamina, hpColor, myHP, ultColor, myUlt
            )

            local opp = AI_State.OpponentModel
            local root = char:FindFirstChild("HumanoidRootPart")
            if opp and root then
                local oppRoot = opp:FindFirstChild("HumanoidRootPart")
                local oppHp = math.floor(GetFighterHealth(opp))
                local oppBlk = math.floor(opp:GetAttribute("BlockHealth") or 30)
                local oppStam = math.floor(opp:GetAttribute("Stamina") or 100)
                local dist = oppRoot and (oppRoot.Position - root.Position).Magnitude or 0
                local safeName = EscapeRichText(AI_State.OpponentName or "Rival")
                OpponentBarText.Text = string.format(
                    '🎯  <b><font color="#D884FF">%s</font></b> <font color="#B8B2CC">HP:</font><b><font color="#FFFFFF">%d</font></b> <font color="#B8B2CC">B:</font><b><font color="#FFFFFF">%d</font></b> <font color="#B8B2CC">S:</font><b><font color="#FFFFFF">%d</font></b> <font color="#A855F7">|</font> <b><font color="#FFFFFF">%.1fm</font></b>',
                    safeName, oppHp, oppBlk, oppStam, dist
                )
            else
                OpponentBarText.Text = '🎯  <b><font color="#D884FF">Procurando...</font></b>  <font color="#A855F7">|</font>  <font color="#B8B2CC">HP:-- B:-- S:--</font>  <font color="#A855F7">|</font>  <b><font color="#FFFFFF">0.0m</font></b>'
            end

            local moveText = AI_Config.AutoMovement and '<font color="#2BFF59">ATIVADA (Pro 3D)</font>' or '<font color="#FF4B75">MANUAL (Desativada)</font>'
            MovementStatusText.Text = '🏃  <font color="#D4CEE8">Movimentação [M]:</font> <b>' .. moveText .. '</b>'
        end
    end)
    table.insert(AI_State.CoreConnections, rsConn)
end

-- ------------------------------------------------------------------------------
-- 12. ATALHOS DE TECLADO & LIMPEZA GLOBAL
-- ------------------------------------------------------------------------------
local ibConn = UserInputService.InputBegan:Connect(function(input, gpe)
    if not IsAliveSession() or gpe then return end

    if input.KeyCode == AI_Config.MasterKey then
        AI_Config.MasterEnabled = not AI_Config.MasterEnabled
        if not AI_Config.MasterEnabled then
            ForceAbortAllOffense()
            AI_State.StatusText = "⛔ IA DESLIGADA NO MASTER [Tecla K]"
        else
            AI_State.StatusText = "⚡ IA ATIVADA NO MASTER [Tecla K]"
        end
    end

    if input.KeyCode == AI_Config.MenuKey then
        ScreenGui.Enabled = not ScreenGui.Enabled
    end

    if input.KeyCode == AI_Config.MoveToggleKey then
        AI_Config.AutoMovement = not AI_Config.AutoMovement
        if not AI_Config.AutoMovement then
            StopMovement()
        end
    end

    if input.KeyCode == AI_Config.CursorKey then
        AI_State.CursorUnlocked = not AI_State.CursorUnlocked
        UserInputService.MouseBehavior = AI_State.CursorUnlocked and Enum.MouseBehavior.Default or Enum.MouseBehavior.LockCenter
    end
end)
table.insert(AI_State.CoreConnections, ibConn)

_G.BoxingBetaAI_Cleanup = function()
    pcall(function() RunService:UnbindFromRenderStep(MOVE_STEP_NAME) end)
    if AI_State.SelfBlockConn then
        pcall(function() AI_State.SelfBlockConn:Disconnect() end)
        AI_State.SelfBlockConn = nil
    end
    if AI_State.SelfStamConn then
        pcall(function() AI_State.SelfStamConn:Disconnect() end)
        AI_State.SelfStamConn = nil
    end
    AI_State.BoundSelfChar = nil
    ForceAbortAllOffense()
    DisconnectOpponentSignals()
    for _, c in ipairs(AI_State.CoreConnections) do
        pcall(function() c:Disconnect() end)
    end
    AI_State.CoreConnections = {}
    pcall(function() ScreenGui:Destroy() end)
end

print("[BOXING BETA AI v110.0] Carregada! Strategic IQ (<=10 HP Protocol + 4 Faixas de Esquiva + Agressiva Regenerando Escudo + STUN RUSH + 670ms) + HUD Roxo LH.")
-- === FIM DO SCRIPT ===
×
