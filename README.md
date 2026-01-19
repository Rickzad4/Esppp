-- ESP para qualquer objeto com Humanoid no Workspace
local function criarESP(model)
    if model:FindFirstChild("Head") and model:FindFirstChildOfClass("Humanoid") then
        -- Evite duplicar ESP
        if model.Head:FindFirstChild("ESP") then return end

        local box = Instance.new("BillboardGui", model.Head)
        box.Name = "ESP"
        box.Size = UDim2.new(2,0,2,0)
        box.AlwaysOnTop = true
        box.Adornee = model.Head

        local frame = Instance.new("Frame", box)
        frame.Size = UDim2.new(1, 0, 1, 0)
        frame.BackgroundTransparency = 0.5
        frame.BackgroundColor3 = Color3.new(1, 0, 0) -- Vermelho
        frame.BorderSizePixel = 0

        local texto = Instance.new("TextLabel", box)
        texto.Size = UDim2.new(1,0,0.3,0)
        texto.Position = UDim2.new(0,0,-0.3,0)
        texto.BackgroundTransparency = 1
        texto.Text = model.Name
        texto.TextColor3 = Color3.new(1,1,1)
        texto.TextStrokeTransparency = 0.2
        texto.Font = Enum.Font.SourceSansBold
        texto.TextScaled = true
    end
end

-- Inicial: adiciona ESP em todos que estão no Workspace
for _, obj in pairs(workspace:GetChildren()) do
    criarESP(obj)
end

-- Novos modelos que aparecerem depois
workspace.ChildAdded:Connect(function(obj)
    -- Aguarda carregar componentes
    obj.ChildAdded:Connect(function()
        criarESP(obj)
    end)
end)
