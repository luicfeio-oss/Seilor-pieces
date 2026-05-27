local npc = script.Parent
local humanoid = npc:WaitForChild("Humanoid")

-- Função que roda quando o NPC morre
humanoid.Died:Connect(function()
    -- Procura quem deu o último golpe (Tag de Criador)
    local creatorTag = humanoid:FindFirstChild("creator")
    
    if creatorTag and creatorTag.Value then
        local player = creatorTag.Value
        local leaderstats = player:FindFirstChild("leaderstats")
        
        if leaderstats then
            local xp = leaderstats:FindFirstChild("XP")
            if xp then
                xp.Value = xp.Value + 19990 -- Adiciona 100 de XP
                print("O jogador " .. player.Name .. " subiu de XP!")
            end
        end
    end
end)
