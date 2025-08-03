local Players = game:GetService("Players")
local RunService = game:GetService("RunService")
local ReplicatedStorage = game:GetService("ReplicatedStorage")
local Workspace = game:GetService("Workspace")
local CoreGui = game:GetService("CoreGui")

local localPlayer = Players.LocalPlayer
local camera = Workspace.CurrentCamera

-- Setup or find GameActive flag
local gameActiveFlag = ReplicatedStorage:FindFirstChild("GameActive")
if not gameActiveFlag then
	gameActiveFlag = Instance.new("BoolValue")
	gameActiveFlag.Name = "GameActive"
	gameActiveFlag.Value = true
	gameActiveFlag.Parent = ReplicatedStorage
end

-- 🟥 ESP Setup
local espBoxes = {}

local function createESP(part, playerName)
	local box = Instance.new("BoxHandleAdornment")
	box.Adornee = part
	box.Size = part.Size + Vector3.new(0.1, 0.1, 0.1)
	box.Color3 = Color3.fromRGB(255, 50, 50)
	box.Transparency = 0.4
	box.AlwaysOnTop = true -- Show through walls
	box.ZIndex = 5
	box.Name = "WallESP_" .. playerName
	box.Parent = CoreGui
	return box
end

local function updateESP()
	for name, box in pairs(espBoxes) do
		if box and box.Parent then
			box:Destroy()
		end
	end
	table.clear(espBoxes)

	for _, player in ipairs(Players:GetPlayers()) do
		if player ~= localPlayer and player.Team ~= localPlayer.Team then
			local char = player.Character
			if char and char:FindFirstChild("HumanoidRootPart") then
				local box = createESP(char.HumanoidRootPart, player.Name)
				espBoxes[player.Name] = box
			end
		end
	end
end

Players.PlayerAdded:Connect(function(player)
	player.CharacterAdded:Connect(updateESP)
end)

Players.PlayerRemoving:Connect(function(player)
	if espBoxes[player.Name] then
		espBoxes[player.Name]:Destroy()
		espBoxes[player.Name] = nil
	end
end)

-- 🎯 Aimbot - Closest VISIBLE enemy head
local function getClosestVisibleEnemyHead()
	local closestHead = nil
	local shortestDistance = math.huge

	for _, player in ipairs(Players:GetPlayers()) do
		if player ~= localPlayer and player.Team ~= localPlayer.Team then
			local char = player.Character
			if char and char:FindFirstChild("Head") then
				local head = char.Head
				local screenPoint, onScreen = camera:WorldToViewportPoint(head.Position)

				if onScreen then
					-- ✅ Raycast to check visibility (not behind wall)
					local origin = camera.CFrame.Position
					local direction = (head.Position - origin)
					local rayParams = RaycastParams.new()
					rayParams.FilterType = Enum.RaycastFilterType.Blacklist
					rayParams.FilterDescendantsInstances = {localPlayer.Character}

					local ray = Workspace:Raycast(origin, direction, rayParams)
					if not ray or ray.Instance:IsDescendantOf(char) then
						local dirToEnemy = direction.Unit
						local forward = camera.CFrame.LookVector

						if forward:Dot(dirToEnemy) > 0.75 then
							local distance = (Vector2.new(screenPoint.X, screenPoint.Y) - Vector2.new(camera.ViewportSize.X / 2, camera.ViewportSize.Y / 2)).Magnitude
							if distance < shortestDistance then
								shortestDistance = distance
								closestHead = head
							end
						end
					end
				end
			end
		end
	end

	return closestHead
end

-- 🚧 Obstacle check in front of head (call this when firing)
local function isObstacleInFrontOfHead()
	local char = localPlayer.Character
	if not char or not char:FindFirstChild("Head") then return false end

	local head = char.Head
	local origin = head.Position
	local direction = head.CFrame.LookVector * 5 -- Adjust distance if needed

	local rayParams = RaycastParams.new()
	rayParams.FilterType = Enum.RaycastFilterType.Blacklist
	rayParams.FilterDescendantsInstances = {char}

	local result = Workspace:Raycast(origin, direction, rayParams)
	return result ~= nil
end

-- 🔁 Main Loop: ESP + Aimbot
RunService.RenderStepped:Connect(function()
	if not gameActiveFlag.Value then return end

	updateESP()

	local targetHead = getClosestVisibleEnemyHead()
	if targetHead then
		camera.CFrame = CFrame.lookAt(camera.CFrame.Position, targetHead.Position)
	end
end)

-- 🧪 Example shooting check:
-- if isObstacleInFrontOfHead() then
--     warn("Blocked by wall or object!")
-- else
--     print("Clear shot")
-- end
