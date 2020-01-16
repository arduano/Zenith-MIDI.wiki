Please learn C# first before using this.

# The IO Class

## `IO.LoadTexture()`
### Load a texture from a relative path
By default, the UV coordinates are set to loop (instead of clip), and filtering is nearest neighbor
- `LoadTexture(string path)`
- `LoadTexture(string path, bool linear)` Linear texture filtering
- `LoadTexture(string path, bool uvLoop, bool linear)` Clipped UV coordinates

## `IO.RenderQuad()`
### Render a rectangle (textured or untextured)
- `RenderQuad(double left, double top, double right, double bottom, Color4 col)`
- `RenderQuad(double left, double top, double right, double bottom, Color4 col, Texture tex)`
- `RenderQuad(double left, double top, double right, double bottom, Color4 col, Texture tex, double uvLeft, double uvTop, double uvRight, double uvBottom)`
- `RenderQuad(double left, double top, double right, double bottom, Color4 topLeft, Color4 topRight, Color4 bottomRight, Color4 bottomLeft)`
- `RenderQuad(double left, double top, double right, double bottom, Color4 topLeft, Color4 topRight, Color4 bottomRight, Color4 bottomLeft, Texture tex)`
- `RenderQuad(double left, double top, double right, double bottom, Color4 topLeft, Color4 topRight, Color4 bottomRight, Color4 bottomLeft, Texture tex, double uvLeft, double uvTop, double uvRight, double uvBottom)`

## `IO.RenderShape()`
### Render a 4-angle shape (textured or untextured)
- `RenderShape(Vector2d v1, Vector2d v2, Vector2d v3, Vector2d v4, Color4 col)`
- `RenderShape(Vector2d v1, Vector2d v2, Vector2d v3, Vector2d v4, Color4 col, Texture tex)`
- `RenderShape(Vector2d v1, Vector2d v2, Vector2d v3, Vector2d v4, Color4 col, Texture tex, Vector2d uv1, Vector2d uv2, Vector2d uv3, Vector2d uv4)`
- `RenderShape(Vector2d v1, Vector2d v2, Vector2d v3, Vector2d v4, Color4 topLeft, Color4 topRight, Color4 bottomRight, Color4 bottomLeft)`
- `RenderShape(Vector2d v1, Vector2d v2, Vector2d v3, Vector2d v4, Color4 topLeft, Color4 topRight, Color4 bottomRight, Color4 bottomLeft, Texture tex)`
- `RenderShape(Vector2d v1, Vector2d v2, Vector2d v3, Vector2d v4, Color4 topLeft, Color4 topRight, Color4 bottomRight, Color4 bottomLeft, Texture tex, Vector2d uv1, Vector2d uv2, Vector2d uv3, Vector2d uv4)`
