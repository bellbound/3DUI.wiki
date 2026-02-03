# Wheel

A **full-circle radial container** that arranges children in concentric 360° rings. Designed for small, fixed item sets where all items should be visible at once.

## Item Layout

Items are distributed evenly around the full 360° circle. When more items are added than fit in one ring, additional concentric rings are created outward.

## Basic Usage

```cpp
P3DUI::WheelConfig config = P3DUI::WheelConfig::Default("quick-menu");
config.itemSpacing = 15.0f;  // Target distance between items within a ring
config.ringSpacing = 15.0f;  // Distance between concentric rings

auto* wheel = ui->CreateWheel(config);
root->AddChild(wheel);
```

## Configuration Fields

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `id` | `const char*` | required | Unique identifier |
| `itemSpacing` | `float` | 15.0 | Target arc distance between items in the same ring |
| `ringSpacing` | `float` | 15.0 | Radial distance between concentric rings |

## No Scrolling

Unlike [[ScrollWheel]], the Wheel container does **not** scroll. All items are visible at once. This makes it ideal for:

- Quick-access menus (favorites, hotkeys)
- Fixed option sets (difficulty, settings)
- Small inventories (8 or fewer items)

## Automatic Ring Distribution

Items are distributed automatically based on `itemSpacing`:

| Items | Typical Layout |
|-------|----------------|
| 1-8 | Single ring |
| 9-16 | Two rings |
| 17+ | Three or more rings |

The actual count per ring depends on the ring radius and `itemSpacing`.

## Comparison with ScrollWheel

| Feature | Wheel | [[ScrollWheel]] |
|---------|-------|-----------------|
| Arc Coverage | Full (360°) | Half (semicircle) |
| Scrolling | No | Yes (radial) |
| Best For | Small fixed item sets (≤8) | Large/dynamic item sets |

## See Also

- [[ScrollWheel]] - Scrollable alternative for large item sets
- [[Container Reference]] - Overview of all container types
