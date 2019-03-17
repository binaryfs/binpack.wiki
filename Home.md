Welcome to the lua-binpack wiki!

# binpack Functions

## binpack.newContainer
Return a new bin packing container.

**Parameters:**
* **width:** The width of the container
* **height:** The height of the container
* **padding:** (optional) The amount of padding inside each container cell (defaults to 0)
* **canGrow:** (optional) Indicates whether the container can grow if a rectangle does not fit (defaults to true)

**Example:**
```lua
local container = binpack.newContainer(256, 256)
```
# Container Methods

## Container:insert
Insert a rectangle.

**Parameters:**
* **width:** The rectangle's width
* **height:** The rectangle's height
* **data:** Optional data to store along with the rectangle (defaults to nil)

**Returns:**
1. Cell index if insertion succeeds, nil otherwise
2. Error message if insertions fails

**Example:**
```lua
local index, err = container:insert(40, 80)
if index then
  print("Rectangle inserted!")
else
  print(err)
end
```

## Container:getSize
Return the size of the container.

**Returns:**
1. Width of the container
2. Height of the container

## Container:hasGrown
Check if the last insertion caused the container to grow.

**Returns:**\
`true` or `false`

## Container:getCellCount
Return the number of filled cells.

## Container:getCellPosition
```getCellPosition(index)```

Return the position of the specified cell.

**Parameters:**
* **index:** The cell's index

**Returns:**
1. Cell position along x-axis
2. Cell position along y-axis

**Raise:**\
Invalid cell index

## Container:getCellSize
Return the size of the specified cell.

**Parameters:**
* **index:** The cell's index

**Returns:**
1. The cell's width
2. The cell's height

**Raise:**\
Invalid cell index

## Container:getCellBoundings
Return a bounding box that encloses the specified cell and its descendants.

**Parameters:**
* **index:** The cell's index

**Returns:**
1. Bounding box position along x-axis
2. Bounding box position along y-axis
3. Bounding box width
4. Bounding box height

**Raise:**\
Invalid cell index

## Container:getCellData
Return the data that is stored in the specified cell.

**Parameters:**
* **index:** The cell's index

**Returns:**\
Data or nil if the cell doesn't store any data

**Raise:**\
Invalid cell index