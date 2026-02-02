# ring-torus

local OUTER_RADIUS = 286
local INNER_RADIUS = 123
local OFFSET = Vector3.new(-66, 0, -56)
local CENTER_POS = Vector3.new(0, 1250, 0)
local BLOCK_SIZE = 4

-- SCALE SETTINGS
local HEIGHT_SCALE = 0.3 -- Controls overall height (0.3 = 30% of full height)

-- KAPPA (Curvature Profile)
-- 2.0 = Perfect Circle (Standard)
-- 3.0 = Semi-Flat
-- 5.0 = Very Flat top (Boxy with rounded edges)
local PROFILE_KAPPA = 10.0 

local folder = Instance.new("Folder", workspace)
folder.Name = "KappaTorus"

-- 1. Create the Building
for x = -OUTER_RADIUS, OUTER_RADIUS, BLOCK_SIZE do
	for z = -OUTER_RADIUS, OUTER_RADIUS, BLOCK_SIZE do
		
		local pos = Vector3.new(x, 0, z)
		
		-- Distance math for Eccentric shape
		local distToCenter = pos.Magnitude
		local distFromOuter = OUTER_RADIUS - distToCenter
		
		local distToOffset = (pos - OFFSET).Magnitude
		local distFromInner = distToOffset - INNER_RADIUS

		if distFromOuter > 0 and distFromInner > 0 then
			
			local localWidth = distFromOuter + distFromInner
			
			-- "Ratio" is 0 at the inner edge, 1 at the outer edge
			local ratio = distFromInner / localWidth
			
			-- CONVERT TO SUPER-ELLIPSE PROFILE (Kappa Curve)
			-- We convert ratio (0 to 1) into a range of (-1 to 1) for the math
			local t = (ratio - 0.5) * 2 
			
			-- Superellipse Equation: y = (1 - |x|^k)^(1/k)
			local curve = (1 - math.abs(t)^PROFILE_KAPPA)^(1/PROFILE_KAPPA)
			
			local finalHeight = (localWidth / 2) * curve * HEIGHT_SCALE
			
			if finalHeight < 1 then finalHeight = 1 end

			local part = Instance.new("Part")
			part.Size = Vector3.new(BLOCK_SIZE, finalHeight, BLOCK_SIZE)
			part.Position = CENTER_POS + Vector3.new(x, finalHeight / 2, z)
			part.Anchored = true
			part.TopSurface = Enum.SurfaceType.Smooth
			part.Color = Color3.fromRGB(150, 150, 150)
			part.Parent = folder
		end
	end
end

-- 2. Spawn Placement (Smart finding the flat area)
local dir = -OFFSET.Unit
local spawnDist = (OUTER_RADIUS + (INNER_RADIUS + OFFSET.Magnitude)) / 2
local spawnPos = dir * spawn