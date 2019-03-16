## Methods
### insert
`insert(width, height, [data]): index, error`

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