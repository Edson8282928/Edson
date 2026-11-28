-- Clown Hub // Interface V75 Lite PRO (Ilha Bela RP - Hitbox Ignorar Pessoa + Quadrado Visível + Seletor Compartilhado + Tecla [4])
local Players = game:GetService("Players")
local UserInputService = game:GetService("UserInputService")
local TweenService = game:GetService("TweenService")
local TeleportService = game:GetService("TeleportService")
local HttpService = game:GetService("HttpService")
local RunService = game:GetService("RunService")

local LocalPlayer = Players.LocalPlayer or Players.PlayerAdded:Wait()

-- =========================================================================
-- UTILITÁRIOS DE INTERFACE E AMBIENTE
-- =========================================================================
local function resolverGuiParent()
	local destino = nil
	pcall(function()
		if gethui then
			destino = gethui()
		end
	end)
	if not destino then
		pcall(function()
			local core = game:GetService("CoreGui")
			if core and core:FindFirstChild("RobloxGui") then
				destino = core
			end
		end)
	end
	if not destino then
		destino = LocalPlayer:WaitForChild("PlayerGui")
	end
	return destino
end

local GuiParent = resolverGuiParent()

pcall(function()
	local anterior = GuiParent:FindFirstChild("ClownInterface_V64")
	if anterior then
		anterior:Destroy()
	end
end)

local ScreenGui = Instance.new("ScreenGui")
ScreenGui.Name = "ClownInterface_V64"
ScreenGui.ResetOnSpawn = false
ScreenGui.IgnoreGuiInset = true
ScreenGui.ZIndexBehavior = Enum.ZIndexBehavior.Sibling
ScreenGui.Parent = GuiParent

local Tema = {
	Fundo = Color3.fromRGB(11, 13, 18),
	Painel = Color3.fromRGB(16, 19, 26),
	Cabecalho = Color3.fromRGB(20, 24, 33),
	Card = Color3.fromRGB(24, 28, 39),
	CardSec = Color3.fromRGB(20, 24, 33),
	Borda = Color3.fromRGB(38, 44, 58),
	BordaAtiva = Color3.fromRGB(74, 84, 108),
	Acento = Color3.fromRGB(218, 42, 74),
	AcentoBorda = Color3.fromRGB(145, 25, 48),
	Rec = Color3.fromRGB(232, 48, 56),
	Texto = Color3.fromRGB(246, 248, 252),
	TextoSec = Color3.fromRGB(154, 164, 184),
	TextoMuted = Color3.fromRGB(102, 112, 132),
	Verde = Color3.fromRGB(42, 196, 118),
	Amarelo = Color3.fromRGB(251, 191, 36),
	AzulFov = Color3.fromRGB(56, 189, 248),
	RosaQuad = Color3.fromRGB(232, 67, 147),
	SwitchOff = Color3.fromRGB(45, 51, 66)
}

local function arredondar(instancia, raio)
	local corner = Instance.new("UICorner")
	corner.CornerRadius = UDim.new(0, raio or 8)
	corner.Parent = instancia
	return corner
end

local function borda(instancia, cor, espessura, transparencia)
	local stroke = Instance.new("UIStroke")
	stroke.Color = cor or Tema.Borda
	stroke.Thickness = espessura or 1
	stroke.Transparency = transparencia or 0
	stroke.ApplyStrokeMode = Enum.ApplyStrokeMode.Border
	stroke.Parent = instancia
	return stroke
end

local function detectarExecutor()
	local nome = "Xeno"
	pcall(function()
		if identifyexecutor then
			local out = identifyexecutor()
			if out and tostring(out) ~= "" then
				nome = tostring(out)
			end
		elseif getexecutorname then
			local out = getexecutorname()
			if out and tostring(out) ~= "" then
				nome = tostring(out)
			end
		end
	end)
	return nome
end

local function habilitarArraste(alavanca, alvo, aoClicar)
	local arrastando = false
	local moveu = false
	local inicioInput, inicioPos

	alavanca.InputBegan:Connect(function(input)
		if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
			arrastando = true
			moveu = false
			inicioInput = input.Position
			inicioPos = alvo.Position
		end
	end)

	UserInputService.InputChanged:Connect(function(input)
		if arrastando and (input.UserInputType == Enum.UserInputType.MouseMovement or input.UserInputType == Enum.UserInputType.Touch) then
			local delta = input.Position - inicioInput
			if delta.Magnitude > 4 then
				moveu = true
			end
			alvo.Position = UDim2.new(
				inicioPos.X.Scale,
				inicioPos.X.Offset + delta.X,
				inicioPos.Y.Scale,
				inicioPos.Y.Offset + delta.Y
			)
		end
	end)

	alavanca.InputEnded:Connect(function(input)
		if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
			if arrastando and not moveu and aoClicar then
				aoClicar()
			end
			arrastando = false
		end
	end)
end

-- =========================================================================
-- 1. BOTÃO FLUTUANTE (DISFARCE REC) + JANELA DISFARCE + SINAL TOPO
-- =========================================================================
local FloatingBtn = Instance.new("TextButton")
FloatingBtn.Name = "ClownFloatingRec"
FloatingBtn.Parent = ScreenGui
FloatingBtn.Size = UDim2.new(0, 48, 0, 48)
FloatingBtn.Position = UDim2.new(0.035, 0, 0.36, 0)
FloatingBtn.BackgroundColor3 = Color3.fromRGB(18, 20, 26)
FloatingBtn.BackgroundTransparency = 0.08
FloatingBtn.Text = ""
FloatingBtn.AutoButtonColor = false
FloatingBtn.Visible = true
FloatingBtn.Active = true
FloatingBtn.ZIndex = 30
arredondar(FloatingBtn, 24)
borda(FloatingBtn, Color3.fromRGB(255, 255, 255), 1.5, 0.68)

local RecRing = Instance.new("Frame")
RecRing.Parent = FloatingBtn
RecRing.Size = UDim2.new(0, 32, 0, 32)
RecRing.Position = UDim2.new(0.5, -16, 0.5, -16)
RecRing.BackgroundTransparency = 1
RecRing.ZIndex = 31
arredondar(RecRing, 16)
borda(RecRing, Color3.fromRGB(242, 244, 248), 1.5, 0.18)

local RecDot = Instance.new("Frame")
RecDot.Parent = FloatingBtn
RecDot.Size = UDim2.new(0, 18, 0, 18)
RecDot.Position = UDim2.new(0.5, -9, 0.5, -9)
RecDot.BackgroundColor3 = Tema.Rec
RecDot.BorderSizePixel = 0
RecDot.ZIndex = 32
arredondar(RecDot, 9)

local DisfarceRecWin = Instance.new("Frame")
DisfarceRecWin.Name = "ClownRecDisfarceWindow"
DisfarceRecWin.Parent = ScreenGui
DisfarceRecWin.Size = UDim2.new(0, 248, 0, 114)
DisfarceRecWin.Position = UDim2.new(0.5, -124, 0.22, 0)
DisfarceRecWin.BackgroundColor3 = Tema.Painel
DisfarceRecWin.BorderSizePixel = 0
DisfarceRecWin.Visible = false
DisfarceRecWin.Active = true
DisfarceRecWin.ZIndex = 38
arredondar(DisfarceRecWin, 10)
borda(DisfarceRecWin, Tema.BordaAtiva, 1.2, 0.15)

local DisfarceTop = Instance.new("Frame")
DisfarceTop.Parent = DisfarceRecWin
DisfarceTop.Size = UDim2.new(1, 0, 0, 30)
DisfarceTop.BackgroundColor3 = Tema.Cabecalho
DisfarceTop.BorderSizePixel = 0
DisfarceTop.ZIndex = 39
arredondar(DisfarceTop, 10)

local DisfarceDot = Instance.new("Frame")
DisfarceDot.Parent = DisfarceTop
DisfarceDot.Size = UDim2.new(0, 8, 0, 8)
DisfarceDot.Position = UDim2.new(0, 12, 0.5, -4)
DisfarceDot.BackgroundColor3 = Tema.Rec
DisfarceDot.BorderSizePixel = 0
DisfarceDot.ZIndex = 40
arredondar(DisfarceDot, 4)

local DisfarceTitulo = Instance.new("TextLabel")
DisfarceTitulo.Parent = DisfarceTop
DisfarceTitulo.Size = UDim2.new(1, -60, 1, 0)
DisfarceTitulo.Position = UDim2.new(0, 26, 0, 0)
DisfarceTitulo.BackgroundTransparency = 1
DisfarceTitulo.Text = "Gravador de Tela"
DisfarceTitulo.TextColor3 = Tema.Texto
DisfarceTitulo.TextXAlignment = Enum.TextXAlignment.Left
DisfarceTitulo.Font = Enum.Font.GothamBold
DisfarceTitulo.TextSize = 12
DisfarceTitulo.ZIndex = 40

local DisfarceFechar = Instance.new("TextButton")
DisfarceFechar.Parent = DisfarceTop
DisfarceFechar.Size = UDim2.new(0, 22, 0, 22)
DisfarceFechar.Position = UDim2.new(1, -26, 0.5, -11)
DisfarceFechar.BackgroundColor3 = Tema.Card
DisfarceFechar.Text = "×"
DisfarceFechar.TextColor3 = Tema.TextoSec
DisfarceFechar.Font = Enum.Font.GothamBold
DisfarceFechar.TextSize = 15
DisfarceFechar.AutoButtonColor = false
DisfarceFechar.ZIndex = 40
arredondar(DisfarceFechar, 6)

DisfarceFechar.MouseButton1Click:Connect(function()
	DisfarceRecWin.Visible = false
end)

local DisfarceStatusLbl = Instance.new("TextLabel")
DisfarceStatusLbl.Parent = DisfarceRecWin
DisfarceStatusLbl.Size = UDim2.new(1, -24, 0, 22)
DisfarceStatusLbl.Position = UDim2.new(0, 12, 0, 36)
DisfarceStatusLbl.BackgroundTransparency = 1
DisfarceStatusLbl.Text = "Pronto • 00:00"
DisfarceStatusLbl.TextColor3 = Tema.TextoSec
DisfarceStatusLbl.TextXAlignment = Enum.TextXAlignment.Left
DisfarceStatusLbl.Font = Enum.Font.GothamMedium
DisfarceStatusLbl.TextSize = 12
DisfarceStatusLbl.ZIndex = 39

local function criarBotaoDisfarce(texto, corFundo, posX)
	local btn = Instance.new("TextButton")
	btn.Parent = DisfarceRecWin
	btn.Size = UDim2.new(0, 70, 0, 30)
	btn.Position = UDim2.new(0, posX, 0, 68)
	btn.BackgroundColor3 = corFundo
	btn.Text = texto
	btn.TextColor3 = Tema.Texto
	btn.Font = Enum.Font.GothamBold
	btn.TextSize = 11
	btn.AutoButtonColor = false
	btn.ZIndex = 39
	arredondar(btn, 7)
	return btn
end

local BtnIniciarRec = criarBotaoDisfarce("Iniciar", Tema.Verde, 12)
local BtnPausarRec = criarBotaoDisfarce("Pausar", Tema.Amarelo, 89)
local BtnPararRec = criarBotaoDisfarce("Parar", Tema.Rec, 166)

local recEstadoDisfarce = "parado"
local recSegundosDisfarce = 0

local function formatarTempoRec(seg)
	local m = math.floor(seg / 60)
	local s = seg % 60
	return string.format("%02d:%02d", m, s)
end

local function atualizarVisualDisfarce()
	if recEstadoDisfarce == "gravando" then
		DisfarceStatusLbl.Text = "Gravando • " .. formatarTempoRec(recSegundosDisfarce)
		DisfarceStatusLbl.TextColor3 = Tema.Verde
		RecDot.BackgroundColor3 = Tema.Verde
	elseif recEstadoDisfarce == "pausado" then
		DisfarceStatusLbl.Text = "Pausado • " .. formatarTempoRec(recSegundosDisfarce)
		DisfarceStatusLbl.TextColor3 = Tema.Amarelo
		RecDot.BackgroundColor3 = Tema.Amarelo
	else
		DisfarceStatusLbl.Text = "Pronto • " .. formatarTempoRec(recSegundosDisfarce)
		DisfarceStatusLbl.TextColor3 = Tema.TextoSec
		RecDot.BackgroundColor3 = Tema.Rec
	end
end

BtnIniciarRec.MouseButton1Click:Connect(function()
	recEstadoDisfarce = "gravando"
	atualizarVisualDisfarce()
end)

BtnPausarRec.MouseButton1Click:Connect(function()
	if recEstadoDisfarce == "gravando" then
		recEstadoDisfarce = "pausado"
		atualizarVisualDisfarce()
	end
end)

BtnPararRec.MouseButton1Click:Connect(function()
	recEstadoDisfarce = "parado"
	recSegundosDisfarce = 0
	atualizarVisualDisfarce()
end)

task.spawn(function()
	while true do
		task.wait(1)
		if recEstadoDisfarce == "gravando" then
			recSegundosDisfarce = recSegundosDisfarce + 1
			atualizarVisualDisfarce()
		end
	end
end)

habilitarArraste(FloatingBtn, FloatingBtn, function()
	DisfarceRecWin.Visible = not DisfarceRecWin.Visible
end)
habilitarArraste(DisfarceTop, DisfarceRecWin)

local SinalAtivoHud = Instance.new("Frame")
SinalAtivoHud.Name = "ClownFakeLagSinal"
SinalAtivoHud.Parent = ScreenGui
SinalAtivoHud.AnchorPoint = Vector2.new(0.5, 0)
SinalAtivoHud.Position = UDim2.new(0.5, 0, 0, 12)
SinalAtivoHud.Size = UDim2.new(0, 212, 0, 28)
SinalAtivoHud.BackgroundColor3 = Color3.fromRGB(17, 19, 25)
SinalAtivoHud.BackgroundTransparency = 0.08
SinalAtivoHud.BorderSizePixel = 0
SinalAtivoHud.Visible = false
SinalAtivoHud.ZIndex = 35
arredondar(SinalAtivoHud, 14)
local SinalBorda = borda(SinalAtivoHud, Tema.Verde, 1.4, 0.1)

local SinalPonto = Instance.new("Frame")
SinalPonto.Parent = SinalAtivoHud
SinalPonto.Size = UDim2.new(0, 8, 0, 8)
SinalPonto.Position = UDim2.new(0, 12, 0.5, -4)
SinalPonto.BackgroundColor3 = Tema.Verde
SinalPonto.BorderSizePixel = 0
SinalPonto.ZIndex = 36
arredondar(SinalPonto, 4)

local SinalTexto = Instance.new("TextLabel")
SinalTexto.Parent = SinalAtivoHud
SinalTexto.Size = UDim2.new(1, -28, 1, 0)
SinalTexto.Position = UDim2.new(0, 26, 0, 0)
SinalTexto.BackgroundTransparency = 1
SinalTexto.Text = "FAKE LAG [E] • ATIVADO"
SinalTexto.TextColor3 = Tema.Texto
SinalTexto.TextXAlignment = Enum.TextXAlignment.Left
SinalTexto.Font = Enum.Font.GothamBold
SinalTexto.TextSize = 11
SinalTexto.ZIndex = 36

-- =========================================================================
-- CÍRCULO FOV (BOLA - AZUL CIANO -> VERDE QUANDO ALVO VISÍVEL)
-- =========================================================================
local FovCirculoAtivo = false
local FovRaio = 115
local FovPuxarAoAtirar = false
local FovSoVisivelVerde = false

local FovGuiCircle = Instance.new("Frame")
FovGuiCircle.Name = "ClownFovBallFallback"
FovGuiCircle.Parent = ScreenGui
FovGuiCircle.AnchorPoint = Vector2.new(0.5, 0.5)
FovGuiCircle.Position = UDim2.new(0.5, 0, 0.5, 0)
FovGuiCircle.Size = UDim2.new(0, FovRaio * 2, 0, FovRaio * 2)
FovGuiCircle.BackgroundTransparency = 1
FovGuiCircle.Visible = false
FovGuiCircle.ZIndex = 20
arredondar(FovGuiCircle, FovRaio)
local FovGuiStroke = borda(FovGuiCircle, Tema.AzulFov, 1.6, 0.15)

local DrawingCircle = nil
pcall(function()
	if Drawing and Drawing.new then
		local c = Drawing.new("Circle")
		c.Thickness = 1.6
		c.NumSides = 64
		c.Radius = FovRaio
		c.Filled = false
		c.Transparency = 0.9
		c.Color = Tema.AzulFov
		c.Visible = false
		DrawingCircle = c
	end
end)

local function atualizarVisualFov(centroTela, estaVerde)
	local cor = estaVerde and Tema.Verde or Tema.AzulFov
	local visivel = FovCirculoAtivo

	if DrawingCircle then
		pcall(function()
			DrawingCircle.Visible = visivel
			DrawingCircle.Radius = FovRaio
			DrawingCircle.Position = Vector2.new(centroTela.X, centroTela.Y)
			DrawingCircle.Color = cor
		end)
		FovGuiCircle.Visible = false
	else
		FovGuiCircle.Visible = visivel
		FovGuiCircle.Size = UDim2.new(0, FovRaio * 2, 0, FovRaio * 2)
		FovGuiCircle.Position = UDim2.new(0, centroTela.X, 0, centroTela.Y)
		arredondar(FovGuiCircle, FovRaio)
		FovGuiStroke.Color = cor
	end
end

-- =========================================================================
-- 2. JANELA PRINCIPAL + OVERLAY "CARREGANDO BYPASS..." NA TECLA [9]
-- =========================================================================
local MainWindow = Instance.new("Frame")
MainWindow.Name = "ClownMainWindow"
MainWindow.Parent = ScreenGui
MainWindow.Size = UDim2.new(0, 520, 0, 348)
MainWindow.Position = UDim2.new(0.5, -260, 0.5, -174)
MainWindow.BackgroundColor3 = Tema.Fundo
MainWindow.BorderSizePixel = 0
MainWindow.Visible = false
MainWindow.Active = true
MainWindow.ClipsDescendants = true
MainWindow.ZIndex = 40
arredondar(MainWindow, 12)
borda(MainWindow, Tema.BordaAtiva, 1.2, 0.15)

local BypassOverlay = Instance.new("Frame")
BypassOverlay.Name = "ClownBypassOverlay"
BypassOverlay.Parent = MainWindow
BypassOverlay.Size = UDim2.new(1, 0, 1, 0)
BypassOverlay.Position = UDim2.new(0, 0, 0, 0)
BypassOverlay.BackgroundColor3 = Tema.Fundo
BypassOverlay.BorderSizePixel = 0
BypassOverlay.Visible = false
BypassOverlay.ZIndex = 60
arredondar(BypassOverlay, 12)

local BypassBadge = Instance.new("TextLabel")
BypassBadge.Parent = BypassOverlay
BypassBadge.Size = UDim2.new(0, 130, 0, 22)
BypassBadge.Position = UDim2.new(0.5, -65, 0.5, -52)
BypassBadge.BackgroundColor3 = Tema.Card
BypassBadge.Text = "CLOWN HUB • V75 PRO"
BypassBadge.TextColor3 = Tema.Acento
BypassBadge.Font = Enum.Font.GothamBold
BypassBadge.TextSize = 10
BypassBadge.ZIndex = 61
arredondar(BypassBadge, 5)
borda(BypassBadge, Tema.AcentoBorda, 1, 0.2)

local BypassTitulo = Instance.new("TextLabel")
BypassTitulo.Parent = BypassOverlay
BypassTitulo.Size = UDim2.new(1, -40, 0, 26)
BypassTitulo.Position = UDim2.new(0, 20, 0.5, -20)
BypassTitulo.BackgroundTransparency = 1
BypassTitulo.Text = "Carregando bypass..."
BypassTitulo.TextColor3 = Tema.Texto
BypassTitulo.Font = Enum.Font.GothamBold
BypassTitulo.TextSize = 16
BypassTitulo.ZIndex = 61

local BypassBarraFundo = Instance.new("Frame")
BypassBarraFundo.Parent = BypassOverlay
BypassBarraFundo.Size = UDim2.new(0, 260, 0, 8)
BypassBarraFundo.Position = UDim2.new(0.5, -130, 0.5, 16)
BypassBarraFundo.BackgroundColor3 = Tema.Card
BypassBarraFundo.BorderSizePixel = 0
BypassBarraFundo.ZIndex = 61
arredondar(BypassBarraFundo, 4)
borda(BypassBarraFundo, Tema.Borda, 1, 0.2)

local BypassBarraFill = Instance.new("Frame")
BypassBarraFill.Parent = BypassBarraFundo
BypassBarraFill.Size = UDim2.new(0, 0, 1, 0)
BypassBarraFill.Position = UDim2.new(0, 0, 0, 0)
BypassBarraFill.BackgroundColor3 = Tema.Acento
BypassBarraFill.BorderSizePixel = 0
BypassBarraFill.ZIndex = 62
arredondar(BypassBarraFill, 4)

local BypassSub = Instance.new("TextLabel")
BypassSub.Parent = BypassOverlay
BypassSub.Size = UDim2.new(1, -40, 0, 18)
BypassSub.Position = UDim2.new(0, 20, 0.5, 32)
BypassSub.BackgroundTransparency = 1
BypassSub.Text = "Preparando módulos para Ilha Bela RP..."
BypassSub.TextColor3 = Tema.TextoSec
BypassSub.Font = Enum.Font.Gotham
BypassSub.TextSize = 11
BypassSub.ZIndex = 61

local bypassEmAndamento = false
local bypassIdExecucao = 0

local function abrirMenuComBypass()
	if MainWindow.Visible then
		MainWindow.Visible = false
		BypassOverlay.Visible = false
		bypassEmAndamento = false
		return
	end

	bypassIdExecucao = bypassIdExecucao + 1
	local meuId = bypassIdExecucao
	bypassEmAndamento = true

	MainWindow.Visible = true
	BypassOverlay.Visible = true
	BypassTitulo.Text = "Carregando bypass..."
	BypassSub.Text = "Sincronizando ambiente e módulos..."
	BypassBarraFill.Size = UDim2.new(0, 0, 1, 0)

	local tween = TweenService:Create(
		BypassBarraFill,
		TweenInfo.new(0.45, Enum.EasingStyle.Quart, Enum.EasingDirection.Out),
		{Size = UDim2.new(1, 0, 1, 0)}
	)
	tween:Play()

	task.delay(0.5, function()
		if meuId ~= bypassIdExecucao or not bypassEmAndamento then return end
		BypassTitulo.Text = "Bypass concluído"
		BypassSub.Text = "Acesso liberado"
		task.wait(0.15)
		if meuId == bypassIdExecucao and bypassEmAndamento then
			BypassOverlay.Visible = false
			bypassEmAndamento = false
		end
	end)
end

local TopBar = Instance.new("Frame")
TopBar.Parent = MainWindow
TopBar.Size = UDim2.new(1, 0, 0, 46)
TopBar.BackgroundColor3 = Tema.Cabecalho
TopBar.BorderSizePixel = 0
TopBar.ZIndex = 41

local TopLinha = Instance.new("Frame")
TopLinha.Parent = TopBar
TopLinha.Size = UDim2.new(1, 0, 0, 1)
TopLinha.Position = UDim2.new(0, 0, 1, -1)
TopLinha.BackgroundColor3 = Tema.Borda
TopLinha.BorderSizePixel = 0
TopLinha.ZIndex = 41

local MarcaPonto = Instance.new("Frame")
MarcaPonto.Parent = TopBar
MarcaPonto.Size = UDim2.new(0, 10, 0, 10)
MarcaPonto.Position = UDim2.new(0, 16, 0.5, -5)
MarcaPonto.BackgroundColor3 = Tema.Acento
MarcaPonto.BorderSizePixel = 0
MarcaPonto.ZIndex = 42
arredondar(MarcaPonto, 5)

local TituloHub = Instance.new("TextLabel")
TituloHub.Parent = TopBar
TituloHub.Size = UDim2.new(0, 148, 1, 0)
TituloHub.Position = UDim2.new(0, 34, 0, 0)
TituloHub.BackgroundTransparency = 1
TituloHub.Text = "CLOWN HUB V75"
TituloHub.TextColor3 = Tema.Texto
TituloHub.TextXAlignment = Enum.TextXAlignment.Left
TituloHub.Font = Enum.Font.GothamBold
TituloHub.TextSize = 14
TituloHub.ZIndex = 42

local TagServidor = Instance.new("TextLabel")
TagServidor.Parent = TopBar
TagServidor.Size = UDim2.new(0, 96, 0, 20)
TagServidor.Position = UDim2.new(0, 144, 0.5, -10)
TagServidor.BackgroundColor3 = Tema.Card
TagServidor.Text = "ILHA BELA RP"
TagServidor.TextColor3 = Tema.AzulFov
TagServidor.Font = Enum.Font.GothamBold
TagServidor.TextSize = 10
TagServidor.ZIndex = 42
arredondar(TagServidor, 4)
borda(TagServidor, Tema.AzulFov, 1, 0.45)

local BotaoFechar = Instance.new("TextButton")
BotaoFechar.Parent = TopBar
BotaoFechar.Size = UDim2.new(0, 28, 0, 28)
BotaoFechar.Position = UDim2.new(1, -38, 0.5, -14)
BotaoFechar.BackgroundColor3 = Tema.Card
BotaoFechar.Text = "×"
BotaoFechar.TextColor3 = Tema.TextoSec
BotaoFechar.Font = Enum.Font.GothamBold
BotaoFechar.TextSize = 18
BotaoFechar.AutoButtonColor = false
BotaoFechar.ZIndex = 42
arredondar(BotaoFechar, 7)

BotaoFechar.MouseButton1Click:Connect(function()
	MainWindow.Visible = false
	BypassOverlay.Visible = false
	bypassEmAndamento = false
end)

habilitarArraste(TopBar, MainWindow)

local Sidebar = Instance.new("Frame")
Sidebar.Parent = MainWindow
Sidebar.Size = UDim2.new(0, 144, 1, -46)
Sidebar.Position = UDim2.new(0, 0, 0, 46)
Sidebar.BackgroundColor3 = Tema.Painel
Sidebar.BorderSizePixel = 0
Sidebar.ZIndex = 41

local SideLinha = Instance.new("Frame")
SideLinha.Parent = Sidebar
SideLinha.Size = UDim2.new(0, 1, 1, 0)
SideLinha.Position = UDim2.new(1, -1, 0, 0)
SideLinha.BackgroundColor3 = Tema.Borda
SideLinha.BorderSizePixel = 0
SideLinha.ZIndex = 41

local SideTitulo = Instance.new("TextLabel")
SideTitulo.Parent = Sidebar
SideTitulo.Size = UDim2.new(1, -24, 0, 16)
SideTitulo.Position = UDim2.new(0, 14, 0, 12)
SideTitulo.BackgroundTransparency = 1
SideTitulo.Text = "CATÁLOGOS"
SideTitulo.TextColor3 = Tema.TextoMuted
SideTitulo.TextXAlignment = Enum.TextXAlignment.Left
SideTitulo.Font = Enum.Font.GothamBold
SideTitulo.TextSize = 10
SideTitulo.ZIndex = 42

local SideLista = Instance.new("Frame")
SideLista.Parent = Sidebar
SideLista.Size = UDim2.new(1, -16, 1, -38)
SideLista.Position = UDim2.new(0, 8, 0, 32)
SideLista.BackgroundTransparency = 1
SideLista.ZIndex = 42

local SideLayout = Instance.new("UIListLayout")
SideLayout.Parent = SideLista
SideLayout.Padding = UDim.new(0, 5)
SideLayout.SortOrder = Enum.SortOrder.LayoutOrder

local AreaConteudo = Instance.new("Frame")
AreaConteudo.Parent = MainWindow
AreaConteudo.Size = UDim2.new(1, -144, 1, -46)
AreaConteudo.Position = UDim2.new(0, 144, 0, 46)
AreaConteudo.BackgroundTransparency = 1
AreaConteudo.ZIndex = 41

-- =========================================================================
-- COMPONENTES DE UI ORGANIZADOS E COLORIDOS POR FUNÇÃO
-- =========================================================================
local paginas = {}
local botoesNav = {}
local setSwitchesRegistrados = {}
local sincronizandoExclusaoMutua = false

local function criarCatalogo(id, texto, ordem, corDestaque)
	local cor = corDestaque or Tema.Acento
	local pagina = Instance.new("ScrollingFrame")
	pagina.Name = "Pagina_" .. id
	pagina.Parent = AreaConteudo
	pagina.Size = UDim2.new(1, 0, 1, 0)
	pagina.BackgroundTransparency = 1
	pagina.BorderSizePixel = 0
	pagina.ScrollBarThickness = 3
	pagina.ScrollBarImageColor3 = cor
	pagina.CanvasSize = UDim2.new(0, 0, 0, 0)
	pagina.AutomaticCanvasSize = Enum.AutomaticSize.Y
	pagina.Visible = false
	pagina.ZIndex = 42

	local lista = Instance.new("UIListLayout")
	lista.Parent = pagina
	lista.Padding = UDim.new(0, 8)
	lista.SortOrder = Enum.SortOrder.LayoutOrder

	local padding = Instance.new("UIPadding")
	padding.Parent = pagina
	padding.PaddingTop = UDim.new(0, 12)
	padding.PaddingBottom = UDim.new(0, 14)
	padding.PaddingLeft = UDim.new(0, 12)
	padding.PaddingRight = UDim.new(0, 12)

	local botao = Instance.new("TextButton")
	botao.Name = "Nav_" .. id
	botao.Parent = SideLista
	botao.LayoutOrder = ordem
	botao.Size = UDim2.new(1, 0, 0, 34)
	botao.BackgroundColor3 = Tema.Card
	botao.BackgroundTransparency = 1
	botao.Text = "    " .. texto
	botao.TextColor3 = Tema.TextoSec
	botao.TextXAlignment = Enum.TextXAlignment.Left
	botao.Font = Enum.Font.GothamMedium
	botao.TextSize = 13
	botao.AutoButtonColor = false
	botao.ZIndex = 43
	arredondar(botao, 7)

	local indicador = Instance.new("Frame")
	indicador.Name = "Indicador"
	indicador.Parent = botao
	indicador.Size = UDim2.new(0, 3, 0, 16)
	indicador.Position = UDim2.new(0, 2, 0.5, -8)
	indicador.BackgroundColor3 = cor
	indicador.BorderSizePixel = 0
	indicador.Visible = false
	indicador.ZIndex = 44
	arredondar(indicador, 2)

	botao.MouseButton1Click:Connect(function()
		for k, p in pairs(paginas) do
			p.Visible = (k == id)
		end
		for k, b in pairs(botoesNav) do
			local ind = b:FindFirstChild("Indicador")
			if k == id then
				b.BackgroundTransparency = 0
				b.TextColor3 = Tema.Texto
				b.Font = Enum.Font.GothamBold
				if ind then ind.Visible = true end
			else
				b.BackgroundTransparency = 1
				b.TextColor3 = Tema.TextoSec
				b.Font = Enum.Font.GothamMedium
				if ind then ind.Visible = false end
			end
		end
	end)

	paginas[id] = pagina
	botoesNav[id] = botao
	return pagina
end

local function criarCabecalhoGrupo(parent, tituloGrupo, corGrupo, ordem)
	local bar = Instance.new("Frame")
	bar.Parent = parent
	bar.LayoutOrder = ordem or 0
	bar.Size = UDim2.new(1, 0, 0, 24)
	bar.BackgroundColor3 = Tema.CardSec
	bar.BorderSizePixel = 0
	bar.ZIndex = 43
	arredondar(bar, 6)
	borda(bar, corGrupo or Tema.Borda, 1, 0.45)

	local dot = Instance.new("Frame")
	dot.Parent = bar
	dot.Size = UDim2.new(0, 7, 0, 7)
	dot.Position = UDim2.new(0, 10, 0.5, -3.5)
	dot.BackgroundColor3 = corGrupo or Tema.Acento
	dot.BorderSizePixel = 0
	dot.ZIndex = 44
	arredondar(dot, 3.5)

	local lbl = Instance.new("TextLabel")
	lbl.Parent = bar
	lbl.Size = UDim2.new(1, -24, 1, 0)
	lbl.Position = UDim2.new(0, 23, 0, 0)
	lbl.BackgroundTransparency = 1
	lbl.Text = string.upper(tituloGrupo)
	lbl.TextColor3 = corGrupo or Tema.Texto
	lbl.TextXAlignment = Enum.TextXAlignment.Left
	lbl.Font = Enum.Font.GothamBold
	lbl.TextSize = 10
	lbl.ZIndex = 44

	return bar
end

local function criarSwitch(parent, titulo, descricao, estadoInicial, corAtivo, aoAlterar, ordem, chaveToggle, destaqueEspecial)
	local cor = corAtivo or Tema.Acento
	local card = Instance.new("Frame")
	card.Parent = parent
	card.LayoutOrder = ordem or 0
	card.Size = UDim2.new(1, 0, 0, destaqueEspecial and 60 or 56)
	card.BackgroundColor3 = destaqueEspecial and Color3.fromRGB(34, 30, 20) or Tema.Card
	card.BorderSizePixel = 0
	card.ZIndex = 43
	arredondar(card, 9)
	borda(card, destaqueEspecial and cor or Tema.Borda, destaqueEspecial and 1.4 or 1, destaqueEspecial and 0.15 or 0.2)

	local faixa = Instance.new("Frame")
	faixa.Parent = card
	faixa.Size = UDim2.new(0, destaqueEspecial and 4 or 3, 1, -14)
	faixa.Position = UDim2.new(0, 6, 0, 7)
	faixa.BackgroundColor3 = cor
	faixa.BorderSizePixel = 0
	faixa.ZIndex = 44
	arredondar(faixa, 2)

	local lblTitulo = Instance.new("TextLabel")
	lblTitulo.Parent = card
	lblTitulo.Size = UDim2.new(1, -82, 0, 20)
	lblTitulo.Position = UDim2.new(0, 16, 0, destaqueEspecial and 10 or 8)
	lblTitulo.BackgroundTransparency = 1
	lblTitulo.Text = titulo
	lblTitulo.TextColor3 = destaqueEspecial and cor or Tema.Texto
	lblTitulo.TextXAlignment = Enum.TextXAlignment.Left
	lblTitulo.Font = Enum.Font.GothamBold
	lblTitulo.TextSize = destaqueEspecial and 13 or 12
	lblTitulo.ZIndex = 44

	local lblDesc = Instance.new("TextLabel")
	lblDesc.Parent = card
	lblDesc.Size = UDim2.new(1, -82, 0, 16)
	lblDesc.Position = UDim2.new(0, 16, 0, destaqueEspecial and 31 or 29)
	lblDesc.BackgroundTransparency = 1
	lblDesc.Text = descricao
	lblDesc.TextColor3 = Tema.TextoSec
	lblDesc.TextXAlignment = Enum.TextXAlignment.Left
	lblDesc.TextTruncate = Enum.TextTruncate.AtEnd
	lblDesc.Font = Enum.Font.Gotham
	lblDesc.TextSize = 11
	lblDesc.ZIndex = 44

	local ativo = estadoInicial or false

	local trilho = Instance.new("TextButton")
	trilho.Parent = card
	trilho.Size = UDim2.new(0, 44, 0, 22)
	trilho.Position = UDim2.new(1, -56, 0.5, -11)
	trilho.BackgroundColor3 = ativo and cor or Tema.SwitchOff
	trilho.Text = ""
	trilho.AutoButtonColor = false
	trilho.ZIndex = 44
	arredondar(trilho, 11)

	local botao = Instance.new("Frame")
	botao.Parent = trilho
	botao.Size = UDim2.new(0, 16, 0, 16)
	botao.Position = ativo and UDim2.new(1, -19, 0.5, -8) or UDim2.new(0, 3, 0.5, -8)
	botao.BackgroundColor3 = Color3.fromRGB(255, 255, 255)
	botao.BorderSizePixel = 0
	botao.ZIndex = 45
	arredondar(botao, 8)

	local function setEstado(novoEstado, disparar)
		ativo = novoEstado
		trilho.BackgroundColor3 = ativo and cor or Tema.SwitchOff
		botao.Position = ativo and UDim2.new(1, -19, 0.5, -8) or UDim2.new(0, 3, 0.5, -8)
		if disparar and aoAlterar then
			aoAlterar(ativo)
		end
	end

	trilho.MouseButton1Click:Connect(function()
		setEstado(not ativo, true)
	end)

	if chaveToggle then
		setSwitchesRegistrados[chaveToggle] = setEstado
	end

	return card, setEstado
end

local function criarSeletorOpcoes(parent, titulo, descricao, opcoes, valorInicial, corBotao, aoSelecionar, ordem)
	local cor = corBotao or Tema.BordaAtiva
	local card = Instance.new("Frame")
	card.Parent = parent
	card.LayoutOrder = ordem or 0
	card.Size = UDim2.new(1, 0, 0, 56)
	card.BackgroundColor3 = Tema.Card
	card.BorderSizePixel = 0
	card.ZIndex = 43
	arredondar(card, 9)
	borda(card, Tema.Borda, 1, 0.2)

	local faixa = Instance.new("Frame")
	faixa.Parent = card
	faixa.Size = UDim2.new(0, 3, 1, -14)
	faixa.Position = UDim2.new(0, 6, 0, 7)
	faixa.BackgroundColor3 = cor
	faixa.BorderSizePixel = 0
	faixa.ZIndex = 44
	arredondar(faixa, 2)

	local lblTitulo = Instance.new("TextLabel")
	lblTitulo.Parent = card
	lblTitulo.Size = UDim2.new(1, -162, 0, 20)
	lblTitulo.Position = UDim2.new(0, 16, 0, 8)
	lblTitulo.BackgroundTransparency = 1
	lblTitulo.Text = titulo
	lblTitulo.TextColor3 = Tema.Texto
	lblTitulo.TextXAlignment = Enum.TextXAlignment.Left
	lblTitulo.Font = Enum.Font.GothamBold
	lblTitulo.TextSize = 12
	lblTitulo.ZIndex = 44

	local lblDesc = Instance.new("TextLabel")
	lblDesc.Parent = card
	lblDesc.Size = UDim2.new(1, -162, 0, 16)
	lblDesc.Position = UDim2.new(0, 16, 0, 29)
	lblDesc.BackgroundTransparency = 1
	lblDesc.Text = descricao
	lblDesc.TextColor3 = Tema.TextoSec
	lblDesc.TextXAlignment = Enum.TextXAlignment.Left
	lblDesc.TextTruncate = Enum.TextTruncate.AtEnd
	lblDesc.Font = Enum.Font.Gotham
	lblDesc.TextSize = 11
	lblDesc.ZIndex = 44

	local indiceAtual = 1
	for i, op in ipairs(opcoes) do
		if op == valorInicial then
			indiceAtual = i
			break
		end
	end

	local btnOpcao = Instance.new("TextButton")
	btnOpcao.Parent = card
	btnOpcao.Size = UDim2.new(0, 134, 0, 28)
	btnOpcao.Position = UDim2.new(1, -146, 0.5, -14)
	btnOpcao.BackgroundColor3 = Tema.Fundo
	btnOpcao.Text = opcoes[indiceAtual]
	btnOpcao.TextColor3 = cor
	btnOpcao.Font = Enum.Font.GothamBold
	btnOpcao.TextSize = 11
	btnOpcao.AutoButtonColor = false
	btnOpcao.ZIndex = 44
	arredondar(btnOpcao, 7)
	borda(btnOpcao, cor, 1, 0.35)

	btnOpcao.MouseButton1Click:Connect(function()
		indiceAtual = (indiceAtual % #opcoes) + 1
		local escolhido = opcoes[indiceAtual]
		btnOpcao.Text = escolhido
		if aoSelecionar then
			aoSelecionar(escolhido)
		end
	end)

	return card
end

local function criarVazio(parent, titulo, subtitulo, corDestaque)
	local box = Instance.new("Frame")
	box.Parent = parent
	box.Size = UDim2.new(1, 0, 0, 120)
	box.BackgroundColor3 = Tema.Card
	box.BorderSizePixel = 0
	box.ZIndex = 43
	arredondar(box, 10)
	borda(box, corDestaque or Tema.Borda, 1, 0.3)

	local t = Instance.new("TextLabel")
	t.Parent = box
	t.Size = UDim2.new(1, -28, 0, 22)
	t.Position = UDim2.new(0, 14, 0.5, -22)
	t.BackgroundTransparency = 1
	t.Text = titulo
	t.TextColor3 = Tema.Texto
	t.Font = Enum.Font.GothamBold
	t.TextSize = 14
	t.ZIndex = 44

	local s = Instance.new("TextLabel")
	s.Parent = box
	s.Size = UDim2.new(1, -28, 0, 20)
	s.Position = UDim2.new(0, 14, 0.5, 4)
	s.BackgroundTransparency = 1
	s.Text = subtitulo
	s.TextColor3 = Tema.TextoSec
	s.Font = Enum.Font.Gotham
	s.TextSize = 12
	s.ZIndex = 44

	return box
end

-- =========================================================================
-- CATÁLOGO 1: PERFIL
-- =========================================================================
local pagePerfil = criarCatalogo("PERFIL", "Perfil", 1, Tema.AzulFov)

local BannerPerfil = Instance.new("Frame")
BannerPerfil.Parent = pagePerfil
BannerPerfil.Size = UDim2.new(1, 0, 0, 112)
BannerPerfil.BackgroundColor3 = Tema.Card
BannerPerfil.BorderSizePixel = 0
BannerPerfil.ZIndex = 43
arredondar(BannerPerfil, 10)
borda(BannerPerfil, Tema.BordaAtiva, 1, 0.2)

local AnelAvatar = Instance.new("Frame")
AnelAvatar.Parent = BannerPerfil
AnelAvatar.Size = UDim2.new(0, 78, 0, 78)
AnelAvatar.Position = UDim2.new(0, 16, 0.5, -39)
AnelAvatar.BackgroundColor3 = Tema.Fundo
AnelAvatar.BorderSizePixel = 0
AnelAvatar.ZIndex = 44
arredondar(AnelAvatar, 39)
borda(AnelAvatar, Tema.AzulFov, 1.5, 0.1)

local ImgAvatar = Instance.new("ImageLabel")
ImgAvatar.Parent = AnelAvatar
ImgAvatar.Size = UDim2.new(1, -6, 1, -6)
ImgAvatar.Position = UDim2.new(0, 3, 0, 3)
ImgAvatar.BackgroundTransparency = 1
ImgAvatar.Image = ""
ImgAvatar.ZIndex = 45
arredondar(ImgAvatar, 36)

task.spawn(function()
	local ok, url = pcall(function()
		return Players:GetUserThumbnailAsync(
			LocalPlayer.UserId,
			Enum.ThumbnailType.AvatarBust,
			Enum.ThumbnailSize.Size150x150
		)
	end)
	if ok and url then
		ImgAvatar.Image = url
	end
end)

local LblDisplay = Instance.new("TextLabel")
LblDisplay.Parent = BannerPerfil
LblDisplay.Size = UDim2.new(1, -116, 0, 22)
LblDisplay.Position = UDim2.new(0, 106, 0, 20)
LblDisplay.BackgroundTransparency = 1
LblDisplay.Text = LocalPlayer.DisplayName
LblDisplay.TextColor3 = Tema.Texto
LblDisplay.TextXAlignment = Enum.TextXAlignment.Left
LblDisplay.Font = Enum.Font.GothamBold
LblDisplay.TextSize = 15
LblDisplay.ZIndex = 44

local LblUser = Instance.new("TextLabel")
LblUser.Parent = BannerPerfil
LblUser.Size = UDim2.new(1, -116, 0, 18)
LblUser.Position = UDim2.new(0, 106, 0, 42)
LblUser.BackgroundTransparency = 1
LblUser.Text = "@" .. LocalPlayer.Name
LblUser.TextColor3 = Tema.TextoSec
LblUser.TextXAlignment = Enum.TextXAlignment.Left
LblUser.Font = Enum.Font.Gotham
LblUser.TextSize = 12
LblUser.ZIndex = 44

local BadgeStatus = Instance.new("Frame")
BadgeStatus.Parent = BannerPerfil
BadgeStatus.Size = UDim2.new(0, 92, 0, 22)
BadgeStatus.Position = UDim2.new(0, 106, 0, 68)
BadgeStatus.BackgroundColor3 = Tema.Fundo
BadgeStatus.BorderSizePixel = 0
BadgeStatus.ZIndex = 44
arredondar(BadgeStatus, 6)
borda(BadgeStatus, Tema.Verde, 1, 0.35)

local PontoVerde = Instance.new("Frame")
PontoVerde.Parent = BadgeStatus
PontoVerde.Size = UDim2.new(0, 6, 0, 6)
PontoVerde.Position = UDim2.new(0, 10, 0.5, -3)
PontoVerde.BackgroundColor3 = Tema.Verde
PontoVerde.BorderSizePixel = 0
PontoVerde.ZIndex = 45
arredondar(PontoVerde, 3)

local TextoStatus = Instance.new("TextLabel")
TextoStatus.Parent = BadgeStatus
TextoStatus.Size = UDim2.new(1, -22, 1, 0)
TextoStatus.Position = UDim2.new(0, 22, 0, 0)
TextoStatus.BackgroundTransparency = 1
TextoStatus.Text = "Ativo"
TextoStatus.TextColor3 = Tema.Texto
TextoStatus.TextXAlignment = Enum.TextXAlignment.Left
TextoStatus.Font = Enum.Font.GothamMedium
TextoStatus.TextSize = 11
TextoStatus.ZIndex = 45

local function criarInfoRow(parent, chave, valor, corValor)
	local linha = Instance.new("Frame")
	linha.Parent = parent
	linha.Size = UDim2.new(1, 0, 0, 40)
	linha.BackgroundColor3 = Tema.Card
	linha.BorderSizePixel = 0
	linha.ZIndex = 43
	arredondar(linha, 8)
	borda(linha, Tema.Borda, 1, 0.2)

	local k = Instance.new("TextLabel")
	k.Parent = linha
	k.Size = UDim2.new(0.45, 0, 1, 0)
	k.Position = UDim2.new(0, 14, 0, 0)
	k.BackgroundTransparency = 1
	k.Text = chave
	k.TextColor3 = Tema.TextoSec
	k.TextXAlignment = Enum.TextXAlignment.Left
	k.Font = Enum.Font.Gotham
	k.TextSize = 12
	k.ZIndex = 44

	local v = Instance.new("TextLabel")
	v.Parent = linha
	v.Size = UDim2.new(0.55, -28, 1, 0)
	v.Position = UDim2.new(0.45, 14, 0, 0)
	v.BackgroundTransparency = 1
	v.Text = valor
	v.TextColor3 = corValor or Tema.Texto
	v.TextXAlignment = Enum.TextXAlignment.Right
	v.Font = Enum.Font.GothamBold
	v.TextSize = 12
	v.ZIndex = 44

	return linha
end

criarInfoRow(pagePerfil, "Executor", detectarExecutor(), Tema.AzulFov)
criarInfoRow(pagePerfil, "ID da Conta", tostring(LocalPlayer.UserId), Tema.Texto)
criarInfoRow(pagePerfil, "Idade da Conta", tostring(LocalPlayer.AccountAge) .. " dias", Tema.Verde)

-- =========================================================================
-- CATÁLOGO 2: PLAYERS (ESP LONGE + VIDA GRANDE EM CIMA + NO CLIP)
-- =========================================================================
local pagePlayers = criarCatalogo("PLAYERS", "Players", 2, Tema.Acento)

local EspConfig = {
	Ativo = false,
	Info = true,
	AlcanceLonge = 2500
}

local NoClipAtivo = false
local colisaoSalvaNoClip = {}

local function limparEspJogador(plr)
	if not plr or not plr.Character then return end
	pcall(function()
		local hl = plr.Character:FindFirstChild("ClownEspHighlight")
		if hl then hl:Destroy() end
		local head = plr.Character:FindFirstChild("Head")
		if head and head:FindFirstChild("ClownEspInfo") then
			head.ClownEspInfo:Destroy()
		end
	end)
end

local function limparTodoEsp()
	for _, plr in ipairs(Players:GetPlayers()) do
		limparEspJogador(plr)
	end
end

local function aplicarNoClipPersonagem(char)
	if not char then return end
	for _, filho in ipairs(char:GetChildren()) do
		if filho:IsA("BasePart") then
			if colisaoSalvaNoClip[filho] == nil then
				colisaoSalvaNoClip[filho] = filho.CanCollide
			end
			pcall(function()
				filho.CanCollide = false
			end)
		end
	end
end

local function restaurarNoClip()
	for parte, eraCollide in pairs(colisaoSalvaNoClip) do
		if parte and parte.Parent then
			pcall(function()
				parte.CanCollide = eraCollide
			end)
		end
	end
	colisaoSalvaNoClip = {}
end

local function corVidaGrande(hp, maxHp)
	local pct = (maxHp > 0) and (hp / maxHp) or 0
	if pct >= 0.6 then
		return Tema.Verde
	elseif pct >= 0.3 then
		return Tema.Amarelo
	else
		return Tema.Rec
	end
end

local function atualizarEspJogador(plr, meuPos)
	if plr == LocalPlayer or not plr.Character then return end
	local char = plr.Character
	local hum = char:FindFirstChildOfClass("Humanoid")
	local root = char:FindFirstChild("HumanoidRootPart")
	if not hum or hum.Health <= 0 or not root then
		limparEspJogador(plr)
		return
	end

	local dist = meuPos and math.floor((meuPos - root.Position).Magnitude) or 0
	if meuPos and dist > EspConfig.AlcanceLonge then
		limparEspJogador(plr)
		return
	end

	local hl = char:FindFirstChild("ClownEspHighlight")
	if not hl then
		hl = Instance.new("Highlight")
		hl.Name = "ClownEspHighlight"
		hl.FillColor = Tema.Acento
		hl.OutlineColor = Color3.fromRGB(255, 255, 255)
		hl.FillTransparency = 0.72
		hl.OutlineTransparency = 0.2
		hl.DepthMode = Enum.HighlightDepthMode.AlwaysOnTop
		hl.Parent = char
	end

	local head = char:FindFirstChild("Head")
	if head then
		local tag = head:FindFirstChild("ClownEspInfo")
		if EspConfig.Info then
			if not tag then
				tag = Instance.new("BillboardGui")
				tag.Name = "ClownEspInfo"
				tag.Size = UDim2.new(0, 180, 0, 44)
				tag.StudsOffset = Vector3.new(0, 3.1, 0)
				tag.AlwaysOnTop = true
				tag.MaxDistance = EspConfig.AlcanceLonge
				tag.Parent = head

				local lblVida = Instance.new("TextLabel")
				lblVida.Name = "VidaGrande"
				lblVida.Parent = tag
				lblVida.Size = UDim2.new(1, 0, 0, 22)
				lblVida.Position = UDim2.new(0, 0, 0, 0)
				lblVida.BackgroundTransparency = 1
				lblVida.TextColor3 = Tema.Verde
				lblVida.TextStrokeColor3 = Color3.fromRGB(0, 0, 0)
				lblVida.TextStrokeTransparency = 0.15
				lblVida.Font = Enum.Font.GothamBlack
				lblVida.TextSize = 18
				lblVida.Text = "100 HP"

				local lblMeta = Instance.new("TextLabel")
				lblMeta.Name = "Texto"
				lblMeta.Parent = tag
				lblMeta.Size = UDim2.new(1, 0, 0, 18)
				lblMeta.Position = UDim2.new(0, 0, 0, 22)
				lblMeta.BackgroundTransparency = 1
				lblMeta.TextColor3 = Tema.Texto
				lblMeta.TextStrokeTransparency = 0.3
				lblMeta.Font = Enum.Font.GothamBold
				lblMeta.TextSize = 11
				lblMeta.Text = plr.DisplayName
			end

			tag.MaxDistance = EspConfig.AlcanceLonge
			local lblVida = tag:FindFirstChild("VidaGrande")
			local lblMeta = tag:FindFirstChild("Texto")
			local hpAtual = math.max(0, math.floor(hum.Health))
			local hpMax = math.max(1, math.floor(hum.MaxHealth))

			if lblVida then
				lblVida.Text = string.format("%d", hpAtual)
				lblVida.TextColor3 = corVidaGrande(hpAtual, hpMax)
			end
			if lblMeta then
				lblMeta.Text = string.format("%s • %dm", plr.DisplayName, dist)
			end
		elseif tag then
			tag:Destroy()
		end
	end
end

task.spawn(function()
	while true do
		task.wait(0.25)
		if EspConfig.Ativo then
			local meuRoot = LocalPlayer.Character and LocalPlayer.Character:FindFirstChild("HumanoidRootPart")
			local meuPos = meuRoot and meuRoot.Position
			for _, plr in ipairs(Players:GetPlayers()) do
				pcall(function()
					atualizarEspJogador(plr, meuPos)
				end)
			end
		end
		if NoClipAtivo and LocalPlayer.Character then
			aplicarNoClipPersonagem(LocalPlayer.Character)
		end
	end
end)

criarCabecalhoGrupo(pagePlayers, "Visual e Alcance (Vermelho)", Tema.Acento, 1)

criarSwitch(pagePlayers, "ESP Longe + Vida", "ESP de longo alcance com vida grande em cima (100, 80, 20...)", false, Tema.Acento, function(estado)
	EspConfig.Ativo = estado
	if not estado then
		limparTodoEsp()
	end
end, 2, "EspLonge")

criarSwitch(pagePlayers, "Nome e Distância", "Mostra nome e distância em metros junto da vida grande", true, Tema.Acento, function(estado)
	EspConfig.Info = estado
	if not estado then
		for _, plr in ipairs(Players:GetPlayers()) do
			pcall(function()
				local head = plr.Character and plr.Character:FindFirstChild("Head")
				if head and head:FindFirstChild("ClownEspInfo") then
					head.ClownEspInfo:Destroy()
				end
			end)
		end
	end
end, 3, "EspInfo")

criarSeletorOpcoes(
	pagePlayers,
	"Alcance do ESP",
	"Escolha o alcance máximo para detectar jogadores de longe",
	{"1000m", "2500m", "5000m"},
	"2500m",
	Tema.Acento,
	function(selecionado)
		local num = tonumber(string.match(selecionado, "%d+"))
		if num then
			EspConfig.AlcanceLonge = num
		end
	end,
	4
)

criarCabecalhoGrupo(pagePlayers, "Movimento (Âmbar)", Tema.Amarelo, 5)

criarSwitch(pagePlayers, "No Clip", "Atravessa paredes sem travar o jogo", false, Tema.Amarelo, function(estado)
	NoClipAtivo = estado
	if estado then
		aplicarNoClipPersonagem(LocalPlayer.Character)
	else
		restaurarNoClip()
	end
end, 6, "NoClip")

-- =========================================================================
-- CATÁLOGO 3: PVP (HITBOX IGNORAR PESSOA + QUADRADO + SELETOR + TECLA [4])
-- =========================================================================
local pagePvp = criarCatalogo("PVP", "PvP", 3, Tema.Amarelo)

local FakeLagAtivo = false
local PuxarAoAtirarAtivo = false
local PuxarQuadradoAtivo = false -- Hitbox ativo para entregar tiro no player do quadrado
local MostrarQuadradoHitbox = true -- Mostra o quadrado expandido do hitbox
local HitboxIgnorarAtivo = true -- Ativa/desativa a escolha de pessoa para não puxar/mirar no hitbox
local TamanhoQuadradoHitbox = 10
local ParteAlvoCompartilhada = "Só Cabeça" -- Usado no Hitbox e no Tiro FOV Verde: "Só Cabeça", "Pescoço" ou "Só Peito"
local puxandoNoMomento = false
local jogadoresIgnorados = {} -- [userId] = true (pessoa escolhida que não quer que puxe/mire no hitbox)
local termoBuscaIgnorados = ""
local estadosHumanoidesSalvos = {}
local tirosNoAlvoAtual = {} -- [userId] = quantidade de tiros contados no alvo
local ultimoTiroContadoTick = 0

local atirandoSegurado = false
local jaPuxouNesteClique = false
local adornosQuadrado = {} -- [userId] = BoxHandleAdornment

local funcoesSuspensasPelaTecla4 = false
local estadoSalvoTecla4 = {}

local function limparAdornoJogador(userId)
	local ad = adornosQuadrado[userId]
	if ad then
		pcall(function()
			ad:Destroy()
		end)
		adornosQuadrado[userId] = nil
	end
end

local function limparTodosQuadrados()
	for userId, _ in pairs(adornosQuadrado) do
		limparAdornoJogador(userId)
	end
end

local function estaIgnorado(plr)
	if not plr then return false end
	return HitboxIgnorarAtivo and (jogadoresIgnorados[plr.UserId] == true)
end

local function jogadorEstaVivo(char)
	if not char or not char.Parent then return false end
	local hum = char:FindFirstChildOfClass("Humanoid")
	if not hum or hum.Health <= 0 then return false end
	local vivo = true
	pcall(function()
		if hum:GetState() == Enum.HumanoidStateType.Dead then
			vivo = false
		end
	end)
	if not vivo then return false end
	local root = char:FindFirstChild("HumanoidRootPart")
	if not root or not root:IsA("BasePart") then return false end
	return true
end

local function jogadorOperacional(plr)
	if plr == LocalPlayer then return false end
	return jogadorEstaVivo(plr.Character)
end

local function atualizarSinalTela()
	if funcoesSuspensasPelaTecla4 then
		SinalAtivoHud.Visible = true
		SinalPonto.BackgroundColor3 = Tema.Amarelo
		SinalBorda.Color = Tema.Amarelo
		SinalTexto.Text = "TECLA [4] • TUDO DESATIVADO"
	elseif FakeLagAtivo then
		SinalAtivoHud.Visible = true
		SinalPonto.BackgroundColor3 = Tema.Verde
		SinalBorda.Color = Tema.Verde
		SinalTexto.Text = "FAKE LAG [E] • ATIVADO"
	else
		SinalAtivoHud.Visible = false
	end
end

local function aplicarFakeLagLeve()
	for _, plr in ipairs(Players:GetPlayers()) do
		if plr ~= LocalPlayer and plr.Character then
			local hum = plr.Character:FindFirstChildOfClass("Humanoid")
			if hum and hum.Health > 0 then
				if not estadosHumanoidesSalvos[plr.UserId] then
					estadosHumanoidesSalvos[plr.UserId] = {
						walkSpeed = hum.WalkSpeed,
						jumpPower = hum.JumpPower,
						jumpHeight = hum.JumpHeight,
						autoRotate = hum.AutoRotate
					}
				end
				pcall(function()
					hum.AutoRotate = false
					hum.WalkSpeed = 0
					if hum.UseJumpPower then
						hum.JumpPower = 0
					else
						hum.JumpHeight = 0
					end
				end)
			end
		end
	end
	atualizarSinalTela()
end

local function removerFakeLagLeve()
	for userId, dados in pairs(estadosHumanoidesSalvos) do
		local plr = Players:GetPlayerByUserId(userId)
		local hum = plr and plr.Character and plr.Character:FindFirstChildOfClass("Humanoid")
		if hum then
			pcall(function()
				hum.AutoRotate = (dados.autoRotate ~= nil) and dados.autoRotate or true
				hum.WalkSpeed = dados.walkSpeed or 16
				if hum.UseJumpPower and dados.jumpPower ~= nil then
					hum.JumpPower = dados.jumpPower
				elseif not hum.UseJumpPower and dados.jumpHeight ~= nil then
					hum.JumpHeight = dados.jumpHeight
				end
			end)
		end
		estadosHumanoidesSalvos[userId] = nil
	end
	atualizarSinalTela()
end

local function obterParteCabeca(character)
	if not character then return nil end
	local head = character:FindFirstChild("Head")
	if head and head:IsA("BasePart") then
		return head
	end
	return nil
end

local function obterPartePeito(character)
	if not character then return nil end
	for _, nome in ipairs({"UpperTorso", "Torso", "HumanoidRootPart"}) do
		local parte = character:FindFirstChild(nome)
		if parte and parte:IsA("BasePart") then
			return parte
		end
	end
	return nil
end

local function obterParteAlvoCompartilhada(plr)
	local char = plr and plr.Character
	if not char then return nil, "peito" end

	if ParteAlvoCompartilhada == "Só Cabeça" then
		return obterParteCabeca(char) or obterPartePeito(char), "cabeca"
	elseif ParteAlvoCompartilhada == "Só Peito" then
		return obterPartePeito(char) or obterParteCabeca(char), "peito"
	elseif ParteAlvoCompartilhada == "Pescoço" then
		local tiros = tirosNoAlvoAtual[plr.UserId] or 0
		if tiros < 2 then
			return obterPartePeito(char) or obterParteCabeca(char), "peito"
		else
			return obterParteCabeca(char) or obterPartePeito(char), "cabeca"
		end
	end

	return obterParteCabeca(char) or obterPartePeito(char), "cabeca"
end

local function obterCentroMiraTela(cam)
	if UserInputService.MouseBehavior == Enum.MouseBehavior.LockCenter then
		return Vector2.new(cam.ViewportSize.X * 0.5, cam.ViewportSize.Y * 0.5)
	end
	local mouseLoc = UserInputService:GetMouseLocation()
	if mouseLoc then
		return Vector2.new(mouseLoc.X, mouseLoc.Y)
	end
	return Vector2.new(cam.ViewportSize.X * 0.5, cam.ViewportSize.Y * 0.5)
end

local function ehCarroOuVeiculo(inst)
	local atual = inst
	while atual and atual ~= workspace do
		if atual:IsA("VehicleSeat") then
			return true
		end
		if atual:IsA("Model") and not Players:GetPlayerFromCharacter(atual) and not atual:FindFirstChildOfClass("Humanoid") then
			if atual:FindFirstChildWhichIsA("VehicleSeat", true) ~= nil then
				return true
			end
			local nomeLower = string.lower(atual.Name)
			if string.find(nomeLower, "car", 1, true)
				or string.find(nomeLower, "carro", 1, true)
				or string.find(nomeLower, "veiculo", 1, true)
				or string.find(nomeLower, "vehicle", 1, true) then
				return true
			end
		end
		atual = atual.Parent
	end
	return false
end

local function objetoBloqueiaBala(inst)
	if not inst or not inst:IsA("BasePart") then return false end
	if ehCarroOuVeiculo(inst) then
		return false
	end
	if inst.Transparency >= 0.95 then
		return false
	end
	return inst.CanCollide == true
end

local function jogadorEstaVisivelNaFrente(cam, char, parteFoco)
	if not cam or not char or not parteFoco then return false end
	local origem = cam.CFrame.Position
	local destino = parteFoco.Position
	local direcao = destino - origem
	local distanciaTotal = direcao.Magnitude
	if distanciaTotal <= 0.1 then return true end

	local direcaoUnit = direcao.Unit
	local ignorar = {cam}
	if LocalPlayer.Character then
		table.insert(ignorar, LocalPlayer.Character)
	end

	for _ = 1, 12 do
		local params = RaycastParams.new()
		params.FilterType = Enum.RaycastFilterType.Exclude
		params.FilterDescendantsInstances = ignorar

		local restantes = destino - origem
		if restantes.Magnitude <= 0.05 then
			return true
		end

		local hit = workspace:Raycast(origem, restantes, params)
		if not hit or not hit.Instance then
			return true
		end

		if hit.Instance:IsDescendantOf(char) then
			return true
		end

		if objetoBloqueiaBala(hit.Instance) then
			return false
		end

		table.insert(ignorar, hit.Instance)
		origem = hit.Position + (direcaoUnit * 0.05)
	end

	return false
end

local function avaliarAlvoNoFov(cam, centroFov, exigirVisivel)
	local melhorPlr = nil
	local menorDistTela = math.huge
	local algumVisivelNoFov = false

	for _, plr in ipairs(Players:GetPlayers()) do
		if jogadorOperacional(plr) and not estaIgnorado(plr) then
			local char = plr.Character
			local parte = obterParteAlvoCompartilhada(plr)
				or char:FindFirstChild("HumanoidRootPart")

			if parte then
				local pontoTela, naTela = cam:WorldToViewportPoint(parte.Position)
				if naTela and pontoTela.Z > 0 then
					local pos2D = Vector2.new(pontoTela.X, pontoTela.Y)
					local distTela = (pos2D - centroFov).Magnitude
					if distTela <= FovRaio then
						local visivel = jogadorEstaVisivelNaFrente(cam, char, parte)
						if visivel then
							algumVisivelNoFov = true
						end
						if (not exigirVisivel or visivel) and distTela < menorDistTela then
							menorDistTela = distTela
							melhorPlr = plr
						end
					end
				end
			end
		end
	end

	return melhorPlr, algumVisivelNoFov
end

local function obterQuadradoHitboxTela(cam, plr)
	local char = plr and plr.Character
	if not char then return nil end
	local root = char:FindFirstChild("HumanoidRootPart")
	local foco = obterParteAlvoCompartilhada(plr) or root
	if not root or not foco then return nil end

	local focoScreen, focoNaTela = cam:WorldToViewportPoint(foco.Position)
	local rootScreen, rootNaTela = cam:WorldToViewportPoint(root.Position)
	if not focoNaTela and not rootNaTela then return nil end
	if focoScreen.Z <= 0 and rootScreen.Z <= 0 then return nil end

	local dist = math.max((foco.Position - cam.CFrame.Position).Magnitude, 1)
	local ladoPx = math.clamp((TamanhoQuadradoHitbox / dist) * 200, 48, 300)
	local cx = (focoNaTela and focoScreen.Z > 0) and focoScreen.X or rootScreen.X
	local cy = (focoNaTela and focoScreen.Z > 0) and focoScreen.Y or rootScreen.Y

	return {
		x = cx - ladoPx * 0.5,
		y = cy - ladoPx * 0.5,
		w = ladoPx,
		h = ladoPx,
		cx = cx,
		cy = cy
	}
end

local function miraEstaNoQuadrado(mira, quad)
	return quad
		and mira.X >= quad.x and mira.X <= (quad.x + quad.w)
		and mira.Y >= quad.y and mira.Y <= (quad.y + quad.h)
end

local function buscarAlvoComMiraNoQuadrado()
	local cam = workspace.CurrentCamera
	if not cam then return nil end

	local mira = obterCentroMiraTela(cam)
	local melhorPlr = nil
	local menorDist = math.huge

	for _, plr in ipairs(Players:GetPlayers()) do
		if jogadorOperacional(plr) and not estaIgnorado(plr) then
			local quad = obterQuadradoHitboxTela(cam, plr)
			if quad and miraEstaNoQuadrado(mira, quad) then
				local d = (Vector2.new(quad.cx, quad.cy) - mira).Magnitude
				if d < menorDist then
					menorDist = d
					melhorPlr = plr
				end
			end
		end
	end

	return melhorPlr
end

local function atualizarQuadradosHitbox3D(alvoComMira)
	local ativosAgora = {}
	local deveMostrarQuadrado = (PuxarQuadradoAtivo or MostrarQuadradoHitbox) and not funcoesSuspensasPelaTecla4

	for _, plr in ipairs(Players:GetPlayers()) do
		if jogadorOperacional(plr) and not estaIgnorado(plr) then
			local char = plr.Character
			local foco = obterParteAlvoCompartilhada(plr) or char:FindFirstChild("HumanoidRootPart")
			if foco then
				ativosAgora[plr.UserId] = true
				local ad = adornosQuadrado[plr.UserId]
				if not ad or not ad.Parent then
					pcall(function()
						if ad then ad:Destroy() end
					end)
					ad = Instance.new("BoxHandleAdornment")
					ad.Name = "ClownQuadradoHitbox"
					ad.Adornee = foco
					ad.AlwaysOnTop = true
					ad.ZIndex = 10
					ad.Transparency = 0.72
					ad.Parent = foco
					adornosQuadrado[plr.UserId] = ad
				end

				local temMiraNoHitbox = (alvoComMira == plr)
				pcall(function()
					ad.Adornee = foco
					ad.Size = Vector3.new(TamanhoQuadradoHitbox, TamanhoQuadradoHitbox, TamanhoQuadradoHitbox)
					ad.Color3 = temMiraNoHitbox and Tema.Verde or Tema.RosaQuad
					ad.Visible = deveMostrarQuadrado
				end)
			else
				limparAdornoJogador(plr.UserId)
			end
		else
			limparAdornoJogador(plr.UserId)
		end
	end

	for userId, _ in pairs(adornosQuadrado) do
		if not ativosAgora[userId] then
			limparAdornoJogador(userId)
		end
	end
end

local function buscarJogadorMaisProximo()
	local meuChar = LocalPlayer.Character
	local meuRoot = meuChar and meuChar:FindFirstChild("HumanoidRootPart")
	if not meuRoot then return nil end

	local melhorPlr = nil
	local menorDist = math.huge

	for _, plr in ipairs(Players:GetPlayers()) do
		if jogadorOperacional(plr) and not estaIgnorado(plr) then
			local root = plr.Character and plr.Character:FindFirstChild("HumanoidRootPart")
			if root then
				local dist = (root.Position - meuRoot.Position).Magnitude
				if dist < menorDist then
					menorDist = dist
					melhorPlr = plr
				end
			end
		end
	end

	return melhorPlr
end

local function entregarTiroHitboxNoPlayer(alvoPlr, contarTiro)
	if not alvoPlr then return false end
	if not jogadorOperacional(alvoPlr) or estaIgnorado(alvoPlr) then return false end

	local cam = workspace.CurrentCamera
	local alvoChar = alvoPlr.Character
	local parteAlvo = obterParteAlvoCompartilhada(alvoPlr) or (alvoChar and alvoChar:FindFirstChild("HumanoidRootPart"))
	if not cam or not parteAlvo then return false end

	if contarTiro then
		local agora = os.clock()
		if (agora - ultimoTiroContadoTick) >= 0.09 then
			ultimoTiroContadoTick = agora
			tirosNoAlvoAtual[alvoPlr.UserId] = (tirosNoAlvoAtual[alvoPlr.UserId] or 0) + 1
		end
	end

	local alvoPos = parteAlvo.Position

	pcall(function()
		if not jogadorEstaVivo(alvoChar) then return end
		local origem = cam.CFrame.Position
		local direcao = alvoPos - origem
		if direcao.Magnitude > 0.05 then
			local cfAlinhado = CFrame.lookAt(origem, alvoPos)
			cam.CFrame = cfAlinhado
		end
	end)

	return true
end

local function executarPuxarEmJogador(alvoPlr)
	if not alvoPlr or puxandoNoMomento then return false end
	if not jogadorOperacional(alvoPlr) or estaIgnorado(alvoPlr) then return false end

	local alvoChar = alvoPlr.Character
	local alvoRoot = alvoChar and alvoChar:FindFirstChild("HumanoidRootPart")
	local alvoHead = obterParteCabeca(alvoChar)
	local alvoPeito = obterPartePeito(alvoChar)
	local cam = workspace.CurrentCamera
	if not alvoRoot or not cam then return false end

	puxandoNoMomento = true
	tirosNoAlvoAtual[alvoPlr.UserId] = (tirosNoAlvoAtual[alvoPlr.UserId] or 0) + 1

	local _, focoAtual = obterParteAlvoCompartilhada(alvoPlr)
	local cfRootOriginal = alvoRoot.CFrame
	local pontoNaFrente = cam.CFrame.Position + (cam.CFrame.LookVector * 8)

	pcall(function()
		if not jogadorEstaVivo(alvoChar) then return end
		alvoRoot.AssemblyLinearVelocity = Vector3.zero
		if focoAtual == "cabeca" and alvoHead then
			alvoRoot.CFrame = CFrame.lookAt(pontoNaFrente - Vector3.new(0, 1.35, 0), cam.CFrame.Position)
		elseif focoAtual == "peito" and alvoPeito then
			alvoRoot.CFrame = CFrame.lookAt(pontoNaFrente, cam.CFrame.Position)
		else
			alvoRoot.CFrame = CFrame.lookAt(pontoNaFrente, cam.CFrame.Position)
		end
	end)

	task.delay(0.08, function()
		pcall(function()
			if alvoRoot and alvoRoot.Parent then
				alvoRoot.CFrame = cfRootOriginal
				alvoRoot.AssemblyLinearVelocity = Vector3.zero
			end
		end)
		puxandoNoMomento = false
	end)

	return true
end

local function aplicarEstadoToggle(chave, novoEstado)
	local fnSwitch = setSwitchesRegistrados[chave]
	if fnSwitch then
		fnSwitch(novoEstado, true)
	end
end

local function sincronizarModoHitboxVsPuxar(origem, estadoAtivo)
	if sincronizandoExclusaoMutua or not estadoAtivo then return end
	sincronizandoExclusaoMutua = true

	if origem == "QuadPuxar" then
		if PuxarAoAtirarAtivo then
			aplicarEstadoToggle("PuxarAtirar", false)
		end
		if FovPuxarAoAtirar then
			aplicarEstadoToggle("FovPuxar", false)
		end
	elseif origem == "PuxarAtirar" or origem == "FovPuxar" then
		if PuxarQuadradoAtivo then
			aplicarEstadoToggle("QuadPuxar", false)
		end
		if origem == "PuxarAtirar" and FovPuxarAoAtirar then
			aplicarEstadoToggle("FovPuxar", false)
		elseif origem == "FovPuxar" and PuxarAoAtirarAtivo then
			aplicarEstadoToggle("PuxarAtirar", false)
		end
	end

	sincronizandoExclusaoMutua = false
end

local function processarDisparoNoMomento()
	if PuxarQuadradoAtivo then
		local alvoQuad = buscarAlvoComMiraNoQuadrado()
		if alvoQuad then
			return entregarTiroHitboxNoPlayer(alvoQuad, true)
		end
		return false
	end

	if FovSoVisivelVerde or FovPuxarAoAtirar then
		local cam = workspace.CurrentCamera
		if not cam then return false end
		local centroFov = obterCentroMiraTela(cam)
		local alvoFov, algumVisivelNoFov = avaliarAlvoNoFov(cam, centroFov, FovSoVisivelVerde)
		local podePuxarAgora = (alvoFov ~= nil) and (not FovSoVisivelVerde or algumVisivelNoFov)
		if podePuxarAgora and not jaPuxouNesteClique then
			jaPuxouNesteClique = true
			return executarPuxarEmJogador(alvoFov)
		end
		if not PuxarAoAtirarAtivo then
			return false
		end
	end

	if not PuxarAoAtirarAtivo then return false end
	local alvoPlr = buscarJogadorMaisProximo()
	if alvoPlr and not jaPuxouNesteClique then
		jaPuxouNesteClique = true
		return executarPuxarEmJogador(alvoPlr)
	end
	return false
end

local function alternarTudoTecla4()
	if not funcoesSuspensasPelaTecla4 then
		estadoSalvoTecla4 = {
			FakeLag = FakeLagAtivo,
			PuxarAtirar = PuxarAoAtirarAtivo,
			FovBola = FovCirculoAtivo,
			FovPuxar = FovPuxarAoAtirar,
			FovVerde = FovSoVisivelVerde,
			QuadPuxar = PuxarQuadradoAtivo,
			QuadMostrar = MostrarQuadradoHitbox,
			QuadIgnorar = HitboxIgnorarAtivo,
			EspLonge = EspConfig.Ativo,
			EspInfo = EspConfig.Info,
			NoClip = NoClipAtivo
		}
		funcoesSuspensasPelaTecla4 = true

		aplicarEstadoToggle("FakeLag", false)
		aplicarEstadoToggle("PuxarAtirar", false)
		aplicarEstadoToggle("FovPuxar", false)
		aplicarEstadoToggle("FovVerde", false)
		aplicarEstadoToggle("FovBola", false)
		aplicarEstadoToggle("QuadPuxar", false)
		aplicarEstadoToggle("QuadMostrar", false)
		aplicarEstadoToggle("EspLonge", false)
		aplicarEstadoToggle("EspInfo", false)
		aplicarEstadoToggle("NoClip", false)

		limparTodosQuadrados()
		limparTodoEsp()
		restaurarNoClip()
		atualizarSinalTela()
	else
		funcoesSuspensasPelaTecla4 = false
		local salvo = estadoSalvoTecla4
		estadoSalvoTecla4 = {}

		aplicarEstadoToggle("FakeLag", salvo.FakeLag == true)
		aplicarEstadoToggle("PuxarAtirar", salvo.PuxarAtirar == true)
		aplicarEstadoToggle("FovBola", salvo.FovBola == true)
		aplicarEstadoToggle("FovPuxar", salvo.FovPuxar == true)
		aplicarEstadoToggle("FovVerde", salvo.FovVerde == true)
		aplicarEstadoToggle("QuadPuxar", salvo.QuadPuxar == true)
		aplicarEstadoToggle("QuadMostrar", salvo.QuadMostrar == true)
		if salvo.QuadIgnorar ~= nil then
			aplicarEstadoToggle("QuadIgnorar", salvo.QuadIgnorar == true)
		end
		aplicarEstadoToggle("EspLonge", salvo.EspLonge == true)
		aplicarEstadoToggle("EspInfo", salvo.EspInfo == true)
		aplicarEstadoToggle("NoClip", salvo.NoClip == true)

		atualizarSinalTela()
	end
end

RunService.RenderStepped:Connect(function()
	local cam = workspace.CurrentCamera
	if not cam then return end
	local centroFov = obterCentroMiraTela(cam)
	local exigirVisivel = FovSoVisivelVerde
	local alvoPuxavel, algumVisivelNoFov = avaliarAlvoNoFov(cam, centroFov, exigirVisivel)
	local podePuxarAgora = (FovSoVisivelVerde or FovPuxarAoAtirar) and (alvoPuxavel ~= nil) and (not FovSoVisivelVerde or algumVisivelNoFov)
	atualizarVisualFov(centroFov, podePuxarAgora)

	local alvoQuad = nil
	if PuxarQuadradoAtivo or MostrarQuadradoHitbox then
		alvoQuad = buscarAlvoComMiraNoQuadrado()
		atualizarQuadradosHitbox3D(alvoQuad)
	else
		limparTodosQuadrados()
	end

	if atirandoSegurado then
		if PuxarQuadradoAtivo and alvoQuad then
			entregarTiroHitboxNoPlayer(alvoQuad, false)
		elseif not jaPuxouNesteClique and podePuxarAgora and alvoPuxavel then
			jaPuxouNesteClique = true
			executarPuxarEmJogador(alvoPuxavel)
		end
	end
end)

local function conectarFerramentaDisparo(tool)
	if not tool:IsA("Tool") then return end
	tool.Activated:Connect(function()
		if PuxarQuadradoAtivo then
			local alvoQuad = buscarAlvoComMiraNoQuadrado()
			if alvoQuad then
				entregarTiroHitboxNoPlayer(alvoQuad, true)
			end
		else
			processarDisparoNoMomento()
		end
	end)
end

local function conectarPersonagem(char)
	if not char then return end
	colisaoSalvaNoClip = {}
	if NoClipAtivo then
		aplicarNoClipPersonagem(char)
	end
	for _, filho in ipairs(char:GetChildren()) do
		conectarFerramentaDisparo(filho)
	end
	char.ChildAdded:Connect(function(filho)
		if filho:IsA("Tool") then
			conectarFerramentaDisparo(filho)
		end
	end)
end

if LocalPlayer.Character then
	conectarPersonagem(LocalPlayer.Character)
end
LocalPlayer.CharacterAdded:Connect(conectarPersonagem)

local function alternarFakeLag(estado)
	FakeLagAtivo = estado
	if FakeLagAtivo then
		aplicarFakeLagLeve()
	else
		removerFakeLagLeve()
	end
end

-- PUXAR NORMAL NO TOPO DE TODOS EM DESTAQUE (DESATIVA HITBOX QUANDO LIGADO)
criarSwitch(
	pagePvp,
	"★ Puxar ao Atirar (Normal)",
	"Puxa o alvo ao disparar • Ativar desliga o Hitbox",
	false,
	Tema.Amarelo,
	function(estado)
		PuxarAoAtirarAtivo = estado
		if estado then
			sincronizarModoHitboxVsPuxar("PuxarAtirar", true)
		end
	end,
	1,
	"PuxarAtirar",
	true
)

-- SELETOR COMPARTILHADO PARA HITBOX E TIRO FOV VERDE
criarSeletorOpcoes(
	pagePvp,
	"Alvo: Peito / Pescoço / Só Cabeça",
	"Serve para Hitbox e Tiro FOV Verde • Pescoço: 2 peito e 3º+ cabeça",
	{"Só Cabeça", "Pescoço", "Só Peito"},
	"Só Cabeça",
	Tema.Amarelo,
	function(selecionado)
		ParteAlvoCompartilhada = selecionado
		tirosNoAlvoAtual = {}
	end,
	2
)

criarCabecalhoGrupo(pagePvp, "Quadrado Hitbox (Quadrado + Não Puxar Escolhido)", Tema.RosaQuad, 3)

criarSwitch(
	pagePvp,
	"Hitbox Entregar Tiro no Quadrado",
	"Ao atirar no quadrado, entrega tiro no player • Desliga Puxar",
	false,
	Tema.RosaQuad,
	function(estado)
		PuxarQuadradoAtivo = estado
		if estado then
			MostrarQuadradoHitbox = true
			sincronizarModoHitboxVsPuxar("QuadPuxar", true)
		end
	end,
	4,
	"QuadPuxar"
)

criarSwitch(
	pagePvp,
	"Mostrar Quadrado Hitbox",
	"Exibe o quadrado expandido na tela (verde quando tiver mira nele)",
	true,
	Tema.RosaQuad,
	function(estado)
		MostrarQuadradoHitbox = estado
		if not estado and not PuxarQuadradoAtivo then
			limparTodosQuadrados()
		end
	end,
	5,
	"QuadMostrar"
)

criarSwitch(
	pagePvp,
	"Hitbox: Não Puxar Escolhido",
	"Ativa o filtro para não puxar/mirar na pessoa marcada abaixo",
	true,
	Tema.RosaQuad,
	function(estado)
		HitboxIgnorarAtivo = estado
	end,
	6,
	"QuadIgnorar"
)

criarSeletorOpcoes(
	pagePvp,
	"Tamanho do Quadrado",
	"Ajusta o tamanho expandido do quadrado estilo hitbox",
	{"7", "10", "14"},
	"10",
	Tema.RosaQuad,
	function(selecionado)
		local n = tonumber(selecionado)
		if n then
			TamanhoQuadradoHitbox = n
		end
	end,
	7
)

-- =========================================================================
-- HITBOX: ESCOLHER PESSOA QUE NÃO QUER QUE PUXE / MIRE
-- =========================================================================
local CardIgnorados = Instance.new("Frame")
CardIgnorados.Parent = pagePvp
CardIgnorados.LayoutOrder = 8
CardIgnorados.Size = UDim2.new(1, 0, 0, 176)
CardIgnorados.BackgroundColor3 = Tema.Card
CardIgnorados.BorderSizePixel = 0
CardIgnorados.ZIndex = 43
arredondar(CardIgnorados, 9)
borda(CardIgnorados, Tema.RosaQuad, 1, 0.35)

local TituloIgnorados = Instance.new("TextLabel")
TituloIgnorados.Parent = CardIgnorados
TituloIgnorados.Size = UDim2.new(1, -24, 0, 18)
TituloIgnorados.Position = UDim2.new(0, 12, 0, 10)
TituloIgnorados.BackgroundTransparency = 1
TituloIgnorados.Text = "Hitbox: Escolher Pessoa Que Não Quer Puxar"
TituloIgnorados.TextColor3 = Tema.Texto
TituloIgnorados.TextXAlignment = Enum.TextXAlignment.Left
TituloIgnorados.Font = Enum.Font.GothamBold
TituloIgnorados.TextSize = 12
TituloIgnorados.ZIndex = 44

local SubIgnorados = Instance.new("TextLabel")
SubIgnorados.Parent = CardIgnorados
SubIgnorados.Size = UDim2.new(1, -24, 0, 14)
SubIgnorados.Position = UDim2.new(0, 12, 0, 26)
SubIgnorados.BackgroundTransparency = 1
SubIgnorados.Text = "Marque quem o hitbox NÃO deve puxar ou mirar (quadrado some nela)"
SubIgnorados.TextColor3 = Tema.TextoSec
SubIgnorados.TextXAlignment = Enum.TextXAlignment.Left
SubIgnorados.Font = Enum.Font.Gotham
SubIgnorados.TextSize = 10
SubIgnorados.ZIndex = 44

local BarraBuscaFrame = Instance.new("Frame")
BarraBuscaFrame.Parent = CardIgnorados
BarraBuscaFrame.Size = UDim2.new(1, -20, 0, 28)
BarraBuscaFrame.Position = UDim2.new(0, 10, 0, 44)
BarraBuscaFrame.BackgroundColor3 = Tema.Fundo
BarraBuscaFrame.BorderSizePixel = 0
BarraBuscaFrame.ZIndex = 44
arredondar(BarraBuscaFrame, 7)
borda(BarraBuscaFrame, Tema.BordaAtiva, 1, 0.2)

local CaixaBuscaIgnorados = Instance.new("TextBox")
CaixaBuscaIgnorados.Parent = BarraBuscaFrame
CaixaBuscaIgnorados.Size = UDim2.new(1, -36, 1, 0)
CaixaBuscaIgnorados.Position = UDim2.new(0, 10, 0, 0)
CaixaBuscaIgnorados.BackgroundTransparency = 1
CaixaBuscaIgnorados.Text = ""
CaixaBuscaIgnorados.PlaceholderText = "Pesquisar pessoa por nome ou @..."
CaixaBuscaIgnorados.PlaceholderColor3 = Tema.TextoMuted
CaixaBuscaIgnorados.TextColor3 = Tema.Texto
CaixaBuscaIgnorados.TextXAlignment = Enum.TextXAlignment.Left
CaixaBuscaIgnorados.ClearTextOnFocus = false
CaixaBuscaIgnorados.Font = Enum.Font.Gotham
CaixaBuscaIgnorados.TextSize = 11
CaixaBuscaIgnorados.ZIndex = 45

local BtnLimparBusca = Instance.new("TextButton")
BtnLimparBusca.Parent = BarraBuscaFrame
BtnLimparBusca.Size = UDim2.new(0, 20, 0, 20)
BtnLimparBusca.Position = UDim2.new(1, -24, 0.5, -10)
BtnLimparBusca.BackgroundColor3 = Tema.Card
BtnLimparBusca.Text = "×"
BtnLimparBusca.TextColor3 = Tema.TextoSec
BtnLimparBusca.Font = Enum.Font.GothamBold
BtnLimparBusca.TextSize = 13
BtnLimparBusca.AutoButtonColor = false
BtnLimparBusca.Visible = false
BtnLimparBusca.ZIndex = 45
arredondar(BtnLimparBusca, 5)

local ListaIgnoradosScroll = Instance.new("ScrollingFrame")
ListaIgnoradosScroll.Parent = CardIgnorados
ListaIgnoradosScroll.Size = UDim2.new(1, -20, 0, 88)
ListaIgnoradosScroll.Position = UDim2.new(0, 10, 0, 78)
ListaIgnoradosScroll.BackgroundColor3 = Tema.Fundo
ListaIgnoradosScroll.BorderSizePixel = 0
ListaIgnoradosScroll.ScrollBarThickness = 2
ListaIgnoradosScroll.ScrollBarImageColor3 = Tema.BordaAtiva
ListaIgnoradosScroll.CanvasSize = UDim2.new(0, 0, 0, 0)
ListaIgnoradosScroll.AutomaticCanvasSize = Enum.AutomaticSize.Y
ListaIgnoradosScroll.ZIndex = 44
arredondar(ListaIgnoradosScroll, 7)
borda(ListaIgnoradosScroll, Tema.Borda, 1, 0.25)

local ListaIgnoradosLayout = Instance.new("UIListLayout")
ListaIgnoradosLayout.Parent = ListaIgnoradosScroll
ListaIgnoradosLayout.Padding = UDim.new(0, 4)
ListaIgnoradosLayout.SortOrder = Enum.SortOrder.LayoutOrder

local ListaIgnoradosPad = Instance.new("UIPadding")
ListaIgnoradosPad.Parent = ListaIgnoradosScroll
ListaIgnoradosPad.PaddingTop = UDim.new(0, 5)
ListaIgnoradosPad.PaddingBottom = UDim.new(0, 5)
ListaIgnoradosPad.PaddingLeft = UDim.new(0, 6)
ListaIgnoradosPad.PaddingRight = UDim.new(0, 6)

local function reconstruirListaIgnorados()
	for _, filho in ipairs(ListaIgnoradosScroll:GetChildren()) do
		if filho:IsA("Frame") or filho:IsA("TextLabel") then
			filho:Destroy()
		end
	end

	local filtro = string.lower((termoBuscaIgnorados:gsub("^%s+", ""):gsub("%s+$", "")))
	local outros = {}

	for _, plr in ipairs(Players:GetPlayers()) do
		if plr ~= LocalPlayer then
			local displayLower = string.lower(plr.DisplayName)
			local userLower = string.lower(plr.Name)
			local tagLower = "@" .. userLower
			if filtro == ""
				or string.find(displayLower, filtro, 1, true)
				or string.find(userLower, filtro, 1, true)
				or string.find(tagLower, filtro, 1, true) then
				table.insert(outros, plr)
			end
		end
	end

	table.sort(outros, function(a, b)
		return string.lower(a.DisplayName) < string.lower(b.DisplayName)
	end)

	if #outros == 0 then
		local lblVazio = Instance.new("TextLabel")
		lblVazio.Parent = ListaIgnoradosScroll
		lblVazio.Size = UDim2.new(1, 0, 0, 28)
		lblVazio.BackgroundTransparency = 1
		lblVazio.Text = (filtro ~= "") and "Nenhuma pessoa encontrada na busca" or "Nenhum outro jogador na sala"
		lblVazio.TextColor3 = Tema.TextoMuted
		lblVazio.Font = Enum.Font.Gotham
		lblVazio.TextSize = 11
		lblVazio.ZIndex = 45
		return
	end

	for idx, plr in ipairs(outros) do
		local linha = Instance.new("Frame")
		linha.Parent = ListaIgnoradosScroll
		linha.LayoutOrder = idx
		linha.Size = UDim2.new(1, 0, 0, 26)
		linha.BackgroundColor3 = Tema.Card
		linha.BorderSizePixel = 0
		linha.ZIndex = 45
		arredondar(linha, 6)

		local nomeLbl = Instance.new("TextLabel")
		nomeLbl.Parent = linha
		nomeLbl.Size = UDim2.new(1, -92, 1, 0)
		nomeLbl.Position = UDim2.new(0, 8, 0, 0)
		nomeLbl.BackgroundTransparency = 1
		nomeLbl.Text = plr.DisplayName .. " (@" .. plr.Name .. ")"
		nomeLbl.TextColor3 = Tema.Texto
		nomeLbl.TextXAlignment = Enum.TextXAlignment.Left
		nomeLbl.TextTruncate = Enum.TextTruncate.AtEnd
		nomeLbl.Font = Enum.Font.GothamMedium
		nomeLbl.TextSize = 11
		nomeLbl.ZIndex = 46

		local btnEstado = Instance.new("TextButton")
		btnEstado.Parent = linha
		btnEstado.Size = UDim2.new(0, 78, 0, 20)
		btnEstado.Position = UDim2.new(1, -84, 0.5, -10)
		btnEstado.Font = Enum.Font.GothamBold
		btnEstado.TextSize = 10
		btnEstado.AutoButtonColor = false
		btnEstado.ZIndex = 46
		arredondar(btnEstado, 5)

		local function atualizarBotao()
			if jogadoresIgnorados[plr.UserId] then
				btnEstado.BackgroundColor3 = Tema.Acento
				btnEstado.Text = "NÃO PUXAR"
				btnEstado.TextColor3 = Tema.Texto
			else
				btnEstado.BackgroundColor3 = Tema.SwitchOff
				btnEstado.Text = "ALVO"
				btnEstado.TextColor3 = Tema.TextoSec
			end
		end

		atualizarBotao()

		btnEstado.MouseButton1Click:Connect(function()
			jogadoresIgnorados[plr.UserId] = not jogadoresIgnorados[plr.UserId]
			if not jogadoresIgnorados[plr.UserId] then
				jogadoresIgnorados[plr.UserId] = nil
			else
				limparAdornoJogador(plr.UserId)
			end
			atualizarBotao()
		end)
	end
end

local versaoBusca = 0
CaixaBuscaIgnorados:GetPropertyChangedSignal("Text"):Connect(function()
	termoBuscaIgnorados = CaixaBuscaIgnorados.Text or ""
	BtnLimparBusca.Visible = (termoBuscaIgnorados ~= "")
	versaoBusca = versaoBusca + 1
	local minhaVersao = versaoBusca
	task.delay(0.12, function()
		if minhaVersao == versaoBusca then
			reconstruirListaIgnorados()
		end
	end)
end)

BtnLimparBusca.MouseButton1Click:Connect(function()
	CaixaBuscaIgnorados.Text = ""
	reconstruirListaIgnorados()
end)

reconstruirListaIgnorados()
Players.PlayerAdded:Connect(function()
	task.wait(0.2)
	reconstruirListaIgnorados()
end)
Players.PlayerRemoving:Connect(function(plr)
	jogadoresIgnorados[plr.UserId] = nil
	estadosHumanoidesSalvos[plr.UserId] = nil
	tirosNoAlvoAtual[plr.UserId] = nil
	limparAdornoJogador(plr.UserId)
	reconstruirListaIgnorados()
end)

criarCabecalhoGrupo(pagePvp, "Bola FOV & Tiro FOV Verde (Azul Ciano / Verde)", Tema.AzulFov, 9)

criarSwitch(
	pagePvp,
	"Mostrar Bola FOV",
	"Exibe a bola do FOV na tela para mirar nos alvos",
	false,
	Tema.AzulFov,
	function(estado)
		FovCirculoAtivo = estado
	end,
	10,
	"FovBola"
)

criarSeletorOpcoes(
	pagePvp,
	"Tamanho da Bola FOV",
	"Ajusta o raio da bola do FOV na tela",
	{"80px", "115px", "160px"},
	"115px",
	Tema.AzulFov,
	function(selecionado)
		local n = tonumber(string.match(selecionado, "%d+"))
		if n then
			FovRaio = n
		end
	end,
	11
)

criarSwitch(
	pagePvp,
	"Puxar no FOV ao Atirar",
	"Puxa alvos dentro do FOV ao atirar • Ativar desliga o Hitbox",
	false,
	Tema.AzulFov,
	function(estado)
		FovPuxarAoAtirar = estado
		if estado then
			FovCirculoAtivo = true
			sincronizarModoHitboxVsPuxar("FovPuxar", true)
		end
	end,
	12,
	"FovPuxar"
)

criarSwitch(
	pagePvp,
	"FOV Só Visível (Verde)",
	"Usa Peito / Pescoço / Só Cabeça quando fica verde ao atirar",
	false,
	Tema.Verde,
	function(estado)
		FovSoVisivelVerde = estado
		if estado then
			FovCirculoAtivo = true
		end
	end,
	13,
	"FovVerde"
)

criarCabecalhoGrupo(pagePvp, "Fake Lag (Verde)", Tema.Verde, 14)

local _, setSwitchFakeLag = criarSwitch(
	pagePvp,
	"Fake Lag Players [E]",
	"Reduz velocidade de players vivos • Aperte E para alternar",
	false,
	Tema.Verde,
	alternarFakeLag,
	15,
	"FakeLag"
)

UserInputService.InputBegan:Connect(function(input, processadoPeloJogo)
	if processadoPeloJogo then return end
	if input.KeyCode == Enum.KeyCode.Nine then
		abrirMenuComBypass()
	elseif input.KeyCode == Enum.KeyCode.Four then
		alternarTudoTecla4()
	elseif input.KeyCode == Enum.KeyCode.E then
		setSwitchFakeLag(not FakeLagAtivo, true)
	elseif input.UserInputType == Enum.UserInputType.MouseButton1 then
		atirandoSegurado = true
		jaPuxouNesteClique = false
		if PuxarQuadradoAtivo then
			local alvoQuad = buscarAlvoComMiraNoQuadrado()
			if alvoQuad then
				entregarTiroHitboxNoPlayer(alvoQuad, true)
			end
		else
			processarDisparoNoMomento()
		end
	end
end)

UserInputService.InputEnded:Connect(function(input)
	if input.UserInputType == Enum.UserInputType.MouseButton1 then
		atirandoSegurado = false
		jaPuxouNesteClique = false
	end
end)

-- =========================================================================
-- CATÁLOGO 4: TROOL
-- =========================================================================
local pageTrool = criarCatalogo("TROOL", "Trool", 4, Tema.Amarelo)
criarVazio(pageTrool, "Catálogo Trool", "Funções de carro removidas.", Tema.Amarelo)

-- =========================================================================
-- CATÁLOGO 5: FARME
-- =========================================================================
local pageFarme = criarCatalogo("FARME", "Farme", 5, Tema.Verde)
criarVazio(pageFarme, "Catálogo Farme", "Nenhuma função configurada neste módulo.", Tema.Verde)

-- =========================================================================
-- INICIALIZAÇÃO PADRÃO (PERFIL)
-- =========================================================================
paginas["PERFIL"].Visible = true
botoesNav["PERFIL"].BackgroundTransparency = 0
botoesNav["PERFIL"].TextColor3 = Tema.Texto
botoesNav["PERFIL"].Font = Enum.Font.GothamBold
botoesNav["PERFIL"].Indicador.Visible = true
