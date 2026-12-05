local Players = game:GetService("Players")
local player = Players.LocalPlayer
if not player then return end

local isEnabled = false
local connections = {}
local clonedParts = {}

local function clearConnections()
	for _, conn in ipairs(connections) do
		if conn then conn:Disconnect() end
	end
	table.clear(connections)
end

local function getDisplayPosition(obj)
	if obj:IsA("BasePart") then
		return obj.Position
	elseif obj:IsA("Model") then
		local cf = obj:GetBoundingBox()
		return cf.Position
	end
	local sub = obj:FindFirstChildWhichIsA("BasePart", true)
	return sub and sub.Position or nil
end

local function findClosestKnifeDisplay(root)
	local wd = workspace:FindFirstChild("WeaponDisplays")
	if not wd then return nil end

	local closest = nil
	local shortest = math.huge

	for _, c in ipairs(wd:GetChildren()) do
		if string.find(c.Name, "KnifeDisplay") then
			local p = getDisplayPosition(c)
			if p then
				local d = (p - root.Position).Magnitude
				if d < shortest then
					shortest = d
					closest = c
				end
			end
		end
	end

	return closest
end

local function disableKnifeCollision()
	isEnabled = false
	for _, p in ipairs(clonedParts) do
		if p and p.Parent then
			p:Destroy()
		end
	end
	table.clear(clonedParts)
end

local function createInvisibleCollider(origPart)
	if origPart.Transparency >= 1 then return end

	local clone = origPart:Clone()
	clone:ClearAllChildren()
	clone.Name = "GhostInvisibleCollider"
	clone.CFrame = origPart.CFrame
	clone.Anchored = false
	clone.CanCollide = true
	clone.Transparency = 1
	clone.Massless = true
	clone.Parent = workspace

	local weld = Instance.new("WeldConstraint")
	weld.Part0 = origPart
	weld.Part1 = clone
	weld.Parent = clone

	table.insert(clonedParts, clone)
end

local function enableKnifeCollision(character)
	local root = character and character:FindFirstChild("HumanoidRootPart")
	if not root then return end

	local closest = findClosestKnifeDisplay(root)
	if not closest then
		disableKnifeCollision()
		return
	end

	disableKnifeCollision()
	isEnabled = true

	if closest:IsA("BasePart") then
		createInvisibleCollider(closest)
	end

	for _, desc in ipairs(closest:GetDescendants()) do
		if desc:IsA("BasePart") then
			createInvisibleCollider(desc)
		end
	end
end

local function isEquippedKnifeLabel(desc)
	if not (desc:IsA("TextLabel") and desc.Name == "Label") then return false end
	local fullName = desc:GetFullName()
	if string.find(fullName, "Shop") then return false end
	if string.find(fullName, "Equipped") and string.find(fullName, "Knife") and string.find(fullName, "ItemName") then
		return true
	end
	return false
end

local function setupCharacterListener(character)
	disableKnifeCollision()
	clearConnections()

	local pg = player:WaitForChild("PlayerGui")
	local mg = pg:WaitForChild("MainGUI", 15)
	if not mg then return end

	local boundLabel = nil

	local function bindLabel(lbl)
		if boundLabel == lbl then return end
		boundLabel = lbl

		local function onWeaponChanged()
			if lbl.Text == "Ghost" then
				task.wait(0.1)
				if lbl.Text == "Ghost" then
					enableKnifeCollision(character)
				end
			else
				if isEnabled then
					disableKnifeCollision()
				end
			end
		end

		onWeaponChanged()
		table.insert(connections, lbl:GetPropertyChangedSignal("Text"):Connect(onWeaponChanged))

		local wd = workspace:FindFirstChild("WeaponDisplays")
		if wd then
			table.insert(connections, wd.ChildAdded:Connect(function(child)
				if string.find(child.Name, "KnifeDisplay") and lbl.Text == "Ghost" then
					task.wait(0.1)
					if lbl.Text == "Ghost" then
						enableKnifeCollision(character)
					end
				end
			end))
		end
	end

	for _, desc in ipairs(mg:GetDescendants()) do
		if isEquippedKnifeLabel(desc) then
			bindLabel(desc)
			break
		end
	end

	if not boundLabel then
		table.insert(connections, mg.DescendantAdded:Connect(function(desc)
			if not boundLabel and isEquippedKnifeLabel(desc) then
				bindLabel(desc)
			end
		end))
	end

	local hum = character:WaitForChild("Humanoid")
	table.insert(connections, hum.Died:Connect(disableKnifeCollision))
end

if player.Character then
	setupCharacterListener(player.Character)
end

player.CharacterAdded:Connect(setupCharacterListener)
