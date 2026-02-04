# Scrolling

Scrolling is supported by [[ColumnGrid]], [[RowGrid]], and [[ScrollWheel]].

## Input
- Hold the grab button while hovering a non-anchor item (RootConfig.grabButtonMask, default: grip).
- Move your hand to scroll; release to stop.

## Movement
- **ColumnGrid**: move hand left/right (X) to scroll columns.
- **RowGrid**: move hand up/down (Z) to scroll rows.
- **ScrollWheel**: move hand left/right (X) to advance the semicircle.

## Notes
- Scroll uses hand movement measured in a fixed local frame captured at scroll start, so rotation during scroll won't flip directions.
- On release, the scroll position snaps to the nearest column/row/item if you're close.