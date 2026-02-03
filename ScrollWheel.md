# ScrollWheel

A **radial container** that arranges children in concentric arcs emanating from the center. Designed for large item sets with radial scrolling.

## Item Layout

Items fill outward in concentric arcs from the center. When a ring is full, items wrap to the next ring.

## Basic Usage

```cpp
P3DUI::ScrollWheelConfig config = P3DUI::ScrollWheelConfig::Default("spell-wheel");
config.itemSpacing = 8.0f;       // Distance between items within a ring
config.ringSpacing = 10.0f;      // Distance between concentric rings
config.firstRingSpacing = 15.0f; // Distance from center to first ring

auto* wheel = ui->CreateScrollWheel(config);
root->AddChild(wheel);
```

## Configuration Fields

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `id` | `const char*` | required | Unique identifier |
| `itemSpacing` | `float` | 8.0 | Arc distance between items in the same ring |
| `ringSpacing` | `float` | 10.0 | Radial distance between rings |
| `firstRingSpacing` | `float` | 15.0 | Distance from center to first ring (0 = use `ringSpacing`) |

## Scrolling Behavior

ScrollWheel supports radial scrolling when there are more items than can fit in the visible area:
- Grab an item and rotate your wrist to scroll through rings
- The wheel presents a half-arc (semicircle) layout facing the player

## Comparison with Wheel

| Feature | ScrollWheel | [[Wheel]] |
|---------|-------------|-----------|
| Arc Coverage | Half (semicircle) | Full (360°) |
| Scrolling | Yes (radial) | No |
| Best For | Large/dynamic item sets | Small fixed item sets (≤8) |

## See Also

- [[Wheel]] - Full-circle alternative for small item sets
- [[Container Reference]] - Overview of all container types
