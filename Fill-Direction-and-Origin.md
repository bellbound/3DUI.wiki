# Fill Direction and Origin

Both grid containers ([[ColumnGrid]] and [[RowGrid]]) support independent control over **fill direction** (item ordering) and **origin** (anchor point).

## Fill Direction

Controls which direction items are laid out within the grid.

### Enums

```cpp
enum class VerticalFill : uint32_t {
    TopToBottom = 0,  // Row 0 at top, subsequent rows go downward (default)
    BottomToTop = 1,  // Row 0 at bottom, subsequent rows go upward
};

enum class HorizontalFill : uint32_t {
    LeftToRight = 0,  // Column 0 at left, subsequent columns go rightward (default)
    RightToLeft = 1,  // Column 0 at right, subsequent columns go leftward
};
```

### Usage

```cpp
// Example: items start at bottom-right and fill upward/leftward
grid->SetFillDirection(P3DUI::VerticalFill::BottomToTop,
                       P3DUI::HorizontalFill::RightToLeft);
```

## Origin (Anchor Point)

Controls where the grid's local `(0,0,0)` point is relative to its content. This is **independent** from fill direction.

### Enums

```cpp
enum class VerticalOrigin : uint32_t {
    Top    = 0,  // Grid's top edge at Z=0 (default)
    Center = 1,  // Grid's vertical center at Z=0
    Bottom = 2,  // Grid's bottom edge at Z=0
};

enum class HorizontalOrigin : uint32_t {
    Left   = 0,  // Grid's left edge at X=0 (default)
    Center = 1,  // Grid's horizontal center at X=0
    Right  = 2,  // Grid's right edge at X=0
};
```

### Usage

```cpp
// Center the grid at its local origin
grid->SetOrigin(P3DUI::VerticalOrigin::Center,
                P3DUI::HorizontalOrigin::Center);
```

### Why Origin Matters

The origin determines how the grid positions itself relative to its parent:

| Origin | Use Case |
|--------|----------|
| Top-Left | Default, content extends right and down |
| Top-Center | Centered horizontally, good for title-aligned lists |
| Center-Center | Grid is centered on its attachment point |
| Bottom-Center | Content extends upward, good for HUD elements |

## Combining Fill Direction and Origin

Fill direction and origin are independent—you can have items fill from bottom-to-top while still anchoring the grid from its top edge:

```cpp
// Items fill upward, but grid anchors from top
// (useful when you want newest items at bottom)
grid->SetFillDirection(P3DUI::VerticalFill::BottomToTop,
                       P3DUI::HorizontalFill::LeftToRight);
grid->SetOrigin(P3DUI::VerticalOrigin::Top,
                P3DUI::HorizontalOrigin::Center);
```
