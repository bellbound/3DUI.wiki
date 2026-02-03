# Coordinate System

3DUI uses Skyrim's coordinate system for all positioning operations.

## Axes

| Axis | Direction | Description |
|------|-----------|-------------|
| **+X** | Right | Positive X moves rightward |
| **+Y** | Forward | Positive Y moves away from the player (into the screen) |
| **+Z** | Up | Positive Z moves upward |

## Visual Reference

```
        +Z (Up)
         │
         │
         │
         └───────── +X (Right)
        ╱
       ╱
      +Y (Forward)
```

## Grid Scroll Axes

Each grid type scrolls along a specific axis:

| Container | Scroll Axis | Direction |
|-----------|-------------|-----------|
| [[ColumnGrid]] | X axis | Horizontal (left/right) |
| [[RowGrid]] | Z axis | Vertical (up/down) |

## Positioning Elements

When using `SetLocalPosition(x, y, z)`:

```cpp
// Position 20 units forward and 5 units up from anchor
grid->SetLocalPosition(0.0f, 20.0f, 5.0f);
```

- **X = 0**: Centered horizontally relative to anchor
- **Y = 20**: 20 units forward (away from hand/head)
- **Z = 5**: 5 units above the anchor point

## VR Anchor Considerations

When anchored to a hand or head, the coordinate system follows that anchor:

- **Hand anchor**: +Y points where the palm faces, +Z points along fingers
- **Head anchor**: +Y points where player is looking, +Z points up
- **World anchor**: Uses absolute world coordinates

## Units

All measurements are in Skyrim's game units:
- 1 unit ≈ 1.4 centimeters (approximate)
- A typical item icon might be 5-10 units in size
- Hand-to-UI distances are typically 15-30 units
