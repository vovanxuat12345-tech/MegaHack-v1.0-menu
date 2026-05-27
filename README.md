-- [[ MEGA HACK v9 STYLE UI - RETRO PIXEL EDITION ]]
local ScreenGui = Instance.new("ScreenGui")
local MainFrame = Instance.new("Frame")
local Container = Instance.new("ScrollingFrame")
local UIGridLayout = Instance.new("UIGridLayout")
local ToggleIcon = Instance.new("TextButton")

ScreenGui.Name = "MegaHackV9_PixelEdition"
ScreenGui.Parent = game:GetService("CoreGui")
ScreenGui.ResetOnSpawn = false

-- CỤC VUÔNG BẬT TẮT (ẨN Ô VUÔNG - GIỮ NGUYÊN HITBOX VÀ CHỮ M)
ToggleIcon.Name = "ToggleIcon"
ToggleIcon.Parent = ScreenGui
ToggleIcon.BackgroundTransparency = 1.0 -- Làm trong suốt nền ô vuông
ToggleIcon.BorderSizePixel = 0          -- Xóa viền ô vuông để chỉ lộ ra chữ M
ToggleIcon.Position = UDim2.new(0.01, 0, 0.01, 0)

-- ĐÃ SỬA: Tăng kích thước nút để chữ M to hơn
ToggleIcon.Size = UDim2.new(0, 64, 0, 64) 

-- ĐÃ SỬA: Đặt ZIndex cao để đảm bảo nút luôn nằm trên cùng, không bị UI khác đè lên
ToggleIcon.ZIndex = 10

-- CÀI ĐẶT PHÔNG CHỮ PIXEL CHO CHỮ M
ToggleIcon.Font = Enum.Font.Arcade 
ToggleIcon.Text = "M"
ToggleIcon.TextColor3 = Color3.fromRGB(0, 168, 107)
ToggleIcon.TextScaled = true -- ĐÃ SỬA: Phóng to chữ M theo kích thước mới của nút

-- Hệ thống logic kéo thả cục vuông
local UserInputService = game:GetService("UserInputService")
local iconDragging, iconDragInput, iconDragStart, iconStartPos
local function updateIcon(input)
	local delta = input.Position - iconDragStart
	ToggleIcon.Position = UDim2.new(iconStartPos.X.Scale, iconStartPos.X.Offset + delta.X, iconStartPos.Y.Scale, iconStartPos.Y.Offset + delta.Y)
end
ToggleIcon.InputBegan:Connect(function(input)
	if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
		iconDragging = true
		iconDragStart = input.Position
		iconStartPos = ToggleIcon.Position
		input.Changed:Connect(function()
			if input.UserInputState == Enum.UserInputState.End then iconDragging = false end
		end)
	end
end)
ToggleIcon.InputChanged:Connect(function(input)
	if input.UserInputType == Enum.UserInputType.MouseMovement or input.UserInputType == Enum.UserInputType.Touch then iconDragInput = input end
end)
UserInputService.InputChanged:Connect(function(input)
	if input == iconDragInput and iconDragging then updateIcon(input) end
end)

-- KHUNG CHÍNH (TỰ ĐỘNG FIT THEO TỶ LỆ MÀN HÌNH - DÀN PHẲNG 1 HÀNG)
MainFrame.Name = "MainFrame"
MainFrame.Parent = ScreenGui
MainFrame.BackgroundTransparency = 1.0
MainFrame.BorderSizePixel = 0
MainFrame.Position = UDim2.new(0.01, 0, 0.07, 0)
MainFrame.Size = UDim2.new(0.98, 0, 0, 120)
MainFrame.Visible = false 

-- ĐÃ SỬA: Đặt ZIndex thấp hơn nút M để nút M không bị đè
MainFrame.ZIndex = 1

Container.Name = "Container"
Container.Parent = MainFrame
Container.BackgroundTransparency = 1.0
Container.BorderSizePixel = 0
Container.Size = UDim2.new(1, 0, 1, 0)
Container.CanvasSize = UDim2.new(0, 0, 0, 0)
Container.ScrollBarThickness = 0
Container.ZIndex = 1 -- Đảm bảo nội dung cũng nằm dưới

UIGridLayout.Parent = Container
UIGridLayout.SortOrder = Enum.SortOrder.LayoutOrder
UIGridLayout.CellPadding = UDim2.new(0.004, 0, 0, 0) 
UIGridLayout.CellSize = UDim2.new(0.121, 0, 1, 0) 

-- Hàm khởi tạo các mục với thanh header ngọc lục bảo kéo dài ôm chữ
local function CreateSection(Name, LayoutOrder)
	local SectionFrame = Instance.new("Frame")
	local SectionHeader = Instance.new("Frame")
	local SectionTitle = Instance.new("TextLabel")
	local ContentFrame = Instance.new("Frame")
	
	SectionFrame.Name = Name .. "Section"
	SectionFrame.Parent = Container
	SectionFrame.BackgroundColor3 = Color3.fromRGB(10, 13, 20)
	SectionFrame.BorderColor3 = Color3.fromRGB(25, 30, 40)
	SectionFrame.BorderSizePixel = 1
	SectionFrame.LayoutOrder = LayoutOrder
	SectionFrame.ZIndex = 1 -- Đặt ZIndex
	
	SectionHeader.Name = "Header"
	SectionHeader.Parent = SectionFrame
	SectionHeader.BackgroundColor3 = Color3.fromRGB(0, 168, 107)
	SectionHeader.BorderSizePixel = 0
	SectionHeader.Size = UDim2.new(1, 0, 0, 18)
	SectionHeader.ZIndex = 1 -- Đặt ZIndex
	
	SectionTitle.Name = "Title"
	SectionTitle.Parent = SectionHeader
	SectionTitle.BackgroundTransparency = 1.0
	SectionTitle.Position = UDim2.new(0, 5, 0, 0)
	SectionTitle.Size = UDim2.new(1, -5, 1, 0)
	SectionTitle.Font = Enum.Font.SourceSansBold
	SectionTitle.Text = "— " .. string.upper(Name)
	SectionTitle.TextColor3 = Color3.fromRGB(10, 15, 20)
	SectionTitle.TextSize = 10
	SectionTitle.TextXAlignment = Enum.TextXAlignment.Left
	SectionTitle.ZIndex = 2 -- Đặt ZIndex cao hơn Header một chút
	
	ContentFrame.Name = "Content"
	ContentFrame.Parent = SectionFrame
	ContentFrame.BackgroundTransparency = 1.0
	ContentFrame.Position = UDim2.new(0, 0, 0, 18)
	ContentFrame.Size = UDim2.new(1, 0, 1, -18)
	ContentFrame.ZIndex = 1 -- Đặt ZIndex
	return ContentFrame
end

-- Khởi tạo đồng loạt 8 mục
local Sections = {"World", "Instance", "Macro", "Config", "Misc", "Combat", "Local Player", "Visual"}
for i, sectionName in ipairs(Sections) do CreateSection(sectionName, i) end

-- Xử lý bật/tắt ẩn hiện UI
local function ToggleUI() MainFrame.Visible = not MainFrame.Visible end
ToggleIcon.MouseButton1Click:Connect(ToggleUI)
UserInputService.InputBegan:Connect(function(input, gameProcessed)
	if not gameProcessed and input.KeyCode == Enum.KeyCode.Insert then ToggleUI() end
end)
