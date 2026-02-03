# RowGrid

A **row-major** grid that arranges children horizontally first, then wraps to the next row. Scrolls **vertically** when there are more rows than fit in the visible height.

## Item Order

Items fill left-to-right within each row before moving to the next row:

```
numColumns = 3:

          Col 0    Col 1    Col 2
         +------+ +------+ +------+
  Row 0  |  0   | |  1   | |  2   |
         +------+ +------+ +------+
  Row 1  |  3   | |  4   | |  5   |   ↑
         +------+ +------+ +------+   scroll
  Row 2  |  6   | |  7   | |  8   |   ↓
         +------+ +------+ +------+
```

## Basic Usage

```cpp
P3DUI::RowGridConfig config = P3DUI::RowGridConfig::Default("category-list");
config.numColumns = 3;         // Items per row before wrapping
config.columnSpacing = 15.0f;  // Horizontal distance between columns
config.rowSpacing = 12.0f;     // Vertical distance between rows
config.visibleHeight = 50.0f;  // Visible area height (enables scrolling)

auto* grid = ui->CreateRowGrid(config);
root->AddChild(grid);
```

## Configuration Fields

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `id` | `const char*` | required | Unique identifier |
| `numColumns` | `uint32_t` | 1 | Columns per row (items wrap after this) |
| `columnSpacing` | `float` | 10.0 | Horizontal gap between columns |
| `rowSpacing` | `float` | 10.0 | Vertical gap between rows |
| `visibleHeight` | `float` | 50.0 | Height of visible area (game units) |

## Scrolling Behavior

RowGrid scrolls along the **Z axis** (vertical):
- Grab a non-anchor item and move your hand **up/down** to scroll
- Content outside `visibleHeight` is clipped

## Customizing Layout

You can change the fill direction and origin:

```cpp
// Items fill from bottom-right instead of top-left
grid->SetFillDirection(P3DUI::VerticalFill::BottomToTop,
                       P3DUI::HorizontalFill::RightToLeft);

// Anchor the grid from its top-center
grid->SetOrigin(P3DUI::VerticalOrigin::Top,
                P3DUI::HorizontalOrigin::Center);
```

See [[Fill Direction and Origin]] for details.

## See Also

- [[ColumnGrid]] - Alternative grid that fills vertically first
- [[Scrolling]] - How scroll interaction works
- [[Complete Example]] - Full inventory implementation
