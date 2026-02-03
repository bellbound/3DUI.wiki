# ColumnGrid

A **column-major** grid that arranges children vertically first, then wraps to the next column. Scrolls **horizontally** when there are more columns than fit in the visible width.

## Item Order

Items fill top-to-bottom within each column before moving to the next column:

```
numRows = 3:

   Col 0    Col 1    Col 2
  +------+ +------+ +------+
  |  0   | |  3   | |  6   |   Row 0
  +------+ +------+ +------+
  |  1   | |  4   | |  7   |   Row 1
  +------+ +------+ +------+
  |  2   | |  5   | |  8   |   Row 2
  +------+ +------+ +------+
           ← scroll →
```

## Basic Usage

```cpp
P3DUI::ColumnGridConfig config = P3DUI::ColumnGridConfig::Default("my-grid");
config.numRows = 3;           // Items per column before wrapping
config.columnSpacing = 15.0f; // Horizontal distance between columns
config.rowSpacing = 12.0f;    // Vertical distance between rows
config.visibleWidth = 50.0f;  // Visible area width (enables scrolling)

auto* grid = ui->CreateColumnGrid(config);
root->AddChild(grid);
```

## Configuration Fields

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `id` | `const char*` | required | Unique identifier |
| `numRows` | `uint32_t` | 1 | Rows per column (items wrap after this) |
| `columnSpacing` | `float` | 10.0 | Horizontal gap between columns |
| `rowSpacing` | `float` | 10.0 | Vertical gap between rows |
| `visibleWidth` | `float` | 50.0 | Width of visible area (game units) |

## Scrolling Behavior

ColumnGrid scrolls along the **X axis** (horizontal):
- Grab a non-anchor item and move your hand **left/right** to scroll
- Content outside `visibleWidth` is clipped

## Customizing Layout

You can change the fill direction and origin:

```cpp
// Items fill from bottom-right instead of top-left
grid->SetFillDirection(P3DUI::VerticalFill::BottomToTop,
                       P3DUI::HorizontalFill::RightToLeft);

// Center the grid at its local origin
grid->SetOrigin(P3DUI::VerticalOrigin::Center,
                P3DUI::HorizontalOrigin::Center);
```

See [[Fill Direction and Origin]] for details.

## See Also

- [[RowGrid]] - Alternative grid that fills horizontally first
- [[Scrolling]] - How scroll interaction works
- [[Complete Example]] - Full inventory implementation
