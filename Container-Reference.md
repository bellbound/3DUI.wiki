# Container Reference

Containers automatically arrange children and handle VR scroll interaction.

## Quick Reference

| Container | Fill Order | Scrolls | Create With |
|-----------|------------|---------|-------------|
| [[RowGrid]] | Left-to-right, then next row | Vertical | `CreateRowGrid()` |
| [[ColumnGrid]] | Top-to-bottom, then next column | Horizontal | `CreateColumnGrid()` |
| [[ScrollWheel]] | Radial rings from center | Radial | `CreateScrollWheel()` |
| [[Wheel]] | Concentric rings (360°) | No | `CreateWheel()` |

## Grid Containers

For inventory and list UIs, use the grid containers:

- **[[RowGrid]]** - Items read left-to-right like text. Vertical scrolling.
- **[[ColumnGrid]]** - Items read top-to-bottom in columns. Horizontal scrolling.

Both support [[Fill Direction and Origin]] customization.

## Wheel Containers

For radial menus:

- **[[ScrollWheel]]** - Half-wheel (semicircle) layout with radial scrolling for large item sets
- **[[Wheel]]** - Full 360° ring layout for fixed small item sets

> **Note:** Wheel containers have automatic radial layout but do not support [[Fill Direction and Origin]] customization—those features are exclusive to grid containers.

## Common Operations

All containers share these methods:

```cpp
container->AddChild(element);      // Add a child
container->Clear();                // Remove all children
container->GetChildCount();        // Query child count
container->SetVisible(false);      // Hide container and children
```

Grid containers additionally support:

```cpp
grid->SetFillDirection(VerticalFill::BottomToTop, HorizontalFill::LeftToRight);
grid->SetOrigin(VerticalOrigin::Center, HorizontalOrigin::Center);
grid->ResetScroll();               // Return to start position
```

## See Also

- [[Scrolling]] - How scroll interaction works
- [[Fill Direction and Origin]] - Layout customization
