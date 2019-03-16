## Functions

### newContainer
`newContainer(width, height, [padding, canGrow]): Container`

Return a new bin packing [[container]].

**Parameters:**
* **width:** The width of the container
* **height:** The height of the container
* **padding:** (optional) The amount of padding inside each container cell (defaults to 0)
* **canGrow:** (optional) Indicates whether the container can grow if a rectangle does not fit (defaults to true)

**Example:**
```lua
local container = binpack.newContainer(256, 256)
```