Lua scripts may be executed either with raw _pixel_ coordinates, or normalized _texel_ coordinates.

### ProcessPixel
Processes each pixel in the image by providing the raw integer pixel coordinates.

```lua
function processTexel(x, y)
    return vec(x / imageWidth, y / imageHeight, 1.0)
end
```

### ProcessTexel
Processes each pixel in the image by providing the normalized floating-point texel coordinates. Note that these texel coordinates include a half-pixel offset pre-applied.

```lua
function processTexel(x, y)
    return vec(x, y, 1.0)
end
```