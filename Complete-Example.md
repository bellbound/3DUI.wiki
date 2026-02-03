# Complete Example

This example demonstrates creating an inventory grid with hover events and VR interaction.

## Inventory Grid Implementation

```cpp
// Event handler (must be static or free function)
bool OnInventoryEvent(const P3DUI::Event* event) {
    if (!event || !event->sourceID) return false;

    if (event->type == P3DUI::EventType::ActivateUp) {
        std::string id(event->sourceID);
        if (id.rfind("item_", 0) == 0) {
            int index = std::stoi(id.substr(5));
            spdlog::info("Selected item {}", index);
            return true;
        }
    }
    return false;
}

void CreateInventoryUI(P3DUI::Interface001* api) {
    // Create root with event handling
    P3DUI::RootConfig rootCfg = P3DUI::RootConfig::Default("inventory_root", "MyMod");
    rootCfg.eventCallback = &OnInventoryEvent;

    auto* root = api->CreateRoot(rootCfg);

    // Anchor to left hand after creation
    root->SetVRAnchor(P3DUI::VRAnchorType::LeftHand);

    // Create 3-column scrollable grid
    P3DUI::RowGridConfig gridCfg = P3DUI::RowGridConfig::Default("inv_grid");
    gridCfg.numColumns = 3;
    gridCfg.columnSpacing = 12.0f;
    gridCfg.rowSpacing = 12.0f;
    gridCfg.visibleHeight = 40.0f;

    auto* grid = api->CreateRowGrid(gridCfg);
    grid->SetOrigin(P3DUI::VerticalOrigin::Top, P3DUI::HorizontalOrigin::Center);
    root->AddChild(grid);

    // Add inventory items
    for (int i = 0; i < 15; i++) {
        std::string itemId = "item_" + std::to_string(i);

        P3DUI::ElementConfig elemCfg = P3DUI::ElementConfig::Default(itemId.c_str());
        elemCfg.texturePath = "textures\\MyMod\\item_icon.dds";
        elemCfg.scale = 1.0f;

        auto* item = api->CreateElement(elemCfg);
        grid->AddChild(item);
    }

    // Position grid relative to hand
    grid->SetLocalPosition(0.0f, 20.0f, 5.0f);

    root->SetVisible(true);
}
```

## Code Breakdown

### 1. Event Callback

```cpp
bool OnInventoryEvent(const P3DUI::Event* event) {
    if (event->type == P3DUI::EventType::ActivateUp) {
        // Handle activation (trigger release)
    }
    return false;  // Don't consume, let event propagate
}
```

The callback receives an Event struct containing the event type, source element, and which hand triggered it. See [[Event System]] for details.

### 2. Root Configuration

```cpp
P3DUI::RootConfig rootCfg = P3DUI::RootConfig::Default("inventory_root", "MyMod");
rootCfg.eventCallback = &OnInventoryEvent;
auto* root = api->CreateRoot(rootCfg);
root->SetVRAnchor(P3DUI::VRAnchorType::LeftHand);
```

The VR anchor is set via method after creation, not in the config.

### 3. Grid Setup

```cpp
P3DUI::RowGridConfig gridCfg = P3DUI::RowGridConfig::Default("inv_grid");
gridCfg.numColumns = 3;
gridCfg.visibleHeight = 40.0f;
```

With 3 columns and `visibleHeight` of 40 units, vertical scrolling activates when content exceeds this height.

### 4. Origin Positioning

```cpp
grid->SetOrigin(P3DUI::VerticalOrigin::Top, P3DUI::HorizontalOrigin::Center);
```

The grid anchors from its top-center. When positioned, this point aligns to the specified local position.

### 5. Adding Items

```cpp
for (int i = 0; i < 15; i++) {
    std::string itemId = "item_" + std::to_string(i);
    // ...
    grid->AddChild(item);
}
```

Items are automatically arranged by the grid. With 3 columns and 15 items, this creates 5 rows.

### 6. Final Positioning

```cpp
grid->SetLocalPosition(0.0f, 20.0f, 5.0f);  // X, Y, Z
```

Position relative to hand anchor: Y=20 pushes forward, Z=5 raises slightly.

## See Also

- [[Getting Started]] - Initial setup
- [[RowGrid]] - Grid configuration details
- [[Event System]] - Event handling reference
- [[Coordinate System]] - Understanding positions
