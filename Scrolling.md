# Scrolling

Grid containers automatically enable scrolling when content exceeds the visible area.

## When Scrolling Activates

- **[[ColumnGrid]]**: Scrolls when total column width > `visibleWidth`
- **[[RowGrid]]**: Scrolls when total row height > `visibleHeight`

## User Interaction

Scrolling is performed by grabbing and dragging:

| Container | Scroll Direction | Hand Movement |
|-----------|-----------------|---------------|
| ColumnGrid | Horizontal (X axis) | Move hand **left/right** |
| RowGrid | Vertical (Z axis) | Move hand **up/down** |

### How to Scroll

1. Point at an item in the grid
2. Press and hold the grab button
3. Move your hand in the scroll direction
4. Release to stop scrolling

> **Note:** You must grab a non-anchor item. Anchor items (if any) don't participate in scroll gestures.

## Scroll Clipping

Content outside the visible area is automatically clipped:
- Items beyond the scroll bounds fade or hide
- The visible area acts as a viewport into the full content

## Configuration Tips

### Sizing the Visible Area

Set `visibleWidth` or `visibleHeight` based on your UI needs:

```cpp
// Show 3 columns at a time (with 15 unit spacing and ~10 unit items)
config.visibleWidth = 3 * 15.0f + 10.0f;  // ~55 units

// Show 4 rows at a time
config.visibleHeight = 4 * 12.0f + 10.0f;  // ~58 units
```

### Disabling Scrolling

To disable scrolling, set the visible area larger than your maximum expected content:

```cpp
config.visibleWidth = 9999.0f;  // Effectively no horizontal scroll
```

## See Also

- [[ColumnGrid]] - Horizontal scrolling grid
- [[RowGrid]] - Vertical scrolling grid
- [[Coordinate System]] - Understanding scroll axes
