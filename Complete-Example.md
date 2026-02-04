# Complete Example

This example demonstrates creating an inventory grid with activation events and VR interaction.

> **Note:** This is an untested example designed to illustrate the correct patterns and values. For production-tested implementations, see:
> - [ThreadMenu.cpp](https://github.com/bellbound/VR-Sex-Menu/blob/master/src/menu/ThreadMenu.cpp) — Persistent RowGrid menu with dynamic navigations
> - [SelectionMenu.h](https://github.com/bellbound/VR-Editor/blob/main/src/ui/SelectionMenu.h) — Quick menu, similar to spell wheel in behaviour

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
    // Create root with event handling and VR button bindings
    P3DUI::RootConfig rootCfg = P3DUI::RootConfig::Default("inventory_root", "MyMod");
    rootCfg.interactive = true;
    rootCfg.eventCallback = &OnInventoryEvent;
    rootCfg.activationButtonMask = vr::ButtonMaskFromId(vr::k_EButton_SteamVR_Trigger);
    rootCfg.grabButtonMask = vr::ButtonMaskFromId(vr::k_EButton_Grip);

    auto* root = api->CreateRoot(rootCfg);

    // Anchor to left hand, face the player, position slightly above hand
    root->SetVRAnchor(P3DUI::VRAnchorType::LeftHand);
    root->SetFacingMode(P3DUI::FacingMode::Full);
    root->SetLocalPosition(0.0f, 0.0f, 5.0f);

    // Create 3-column scrollable grid
    P3DUI::RowGridConfig gridCfg = P3DUI::RowGridConfig::Default("inv_grid");
    gridCfg.numColumns = 3;
    gridCfg.columnSpacing = 7.0f;
    gridCfg.rowSpacing = 7.0f;
    gridCfg.visibleHeight = 70.0f;

    auto* grid = api->CreateRowGrid(gridCfg);
    root->AddChild(grid);
    grid->SetOrigin(P3DUI::VerticalOrigin::Bottom, P3DUI::HorizontalOrigin::Center);
    grid->SetFillDirection(P3DUI::VerticalFill::BottomToTop, P3DUI::HorizontalFill::LeftToRight);

    // Add inventory items
    for (int i = 0; i < 15; i++) {
        std::string itemId = "item_" + std::to_string(i);

        P3DUI::ElementConfig elemCfg = P3DUI::ElementConfig::Default(itemId.c_str());
        elemCfg.texturePath = "textures\\MyMod\\item_icon.dds";
        elemCfg.scale = 1.02f;
        elemCfg.facingMode = P3DUI::FacingMode::Full;

        auto* item = api->CreateElement(elemCfg);
        grid->AddChild(item);
    }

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

The callback receives an Event struct containing the event type, source element, and which hand triggered it. See [[Input Events]] for details.

### 2. Root Configuration

```cpp
P3DUI::RootConfig rootCfg = P3DUI::RootConfig::Default("inventory_root", "MyMod");
rootCfg.interactive = true;
rootCfg.eventCallback = &OnInventoryEvent;
rootCfg.activationButtonMask = vr::ButtonMaskFromId(vr::k_EButton_SteamVR_Trigger);
rootCfg.grabButtonMask = vr::ButtonMaskFromId(vr::k_EButton_Grip);
auto* root = api->CreateRoot(rootCfg);
root->SetVRAnchor(P3DUI::VRAnchorType::LeftHand);
root->SetFacingMode(P3DUI::FacingMode::Full);
root->SetLocalPosition(0.0f, 0.0f, 5.0f);
```

`interactive = true` enables event processing. The button masks define which VR controller buttons trigger activation and grab. `FacingMode::Full` makes the UI always rotate to face the player. The root's local position offsets from the VR anchor — here, Z=5 raises the menu slightly above the hand.

### 3. Grid Setup

```cpp
P3DUI::RowGridConfig gridCfg = P3DUI::RowGridConfig::Default("inv_grid");
gridCfg.numColumns = 3;
gridCfg.columnSpacing = 7.0f;
gridCfg.rowSpacing = 7.0f;
gridCfg.visibleHeight = 70.0f;
```

With 3 columns and `visibleHeight` of 70 units, vertical scrolling activates when content exceeds this height.

### 4. Grid Layout

```cpp
root->AddChild(grid);
grid->SetOrigin(P3DUI::VerticalOrigin::Bottom, P3DUI::HorizontalOrigin::Center);
grid->SetFillDirection(P3DUI::VerticalFill::BottomToTop, P3DUI::HorizontalFill::LeftToRight);
```

Add to the root first, then configure. Bottom origin with BottomToTop fill means items stack upward from the grid's anchor point.

### 5. Adding Items

```cpp
for (int i = 0; i < 15; i++) {
    std::string itemId = "item_" + std::to_string(i);

    P3DUI::ElementConfig elemCfg = P3DUI::ElementConfig::Default(itemId.c_str());
    elemCfg.texturePath = "textures\\MyMod\\item_icon.dds";
    elemCfg.scale = 1.02f;
    elemCfg.facingMode = P3DUI::FacingMode::Full;

    auto* item = api->CreateElement(elemCfg);
    grid->AddChild(item);
}
```

Items are automatically arranged by the grid. Each element needs `facingMode` set so it rotates to face the player. With 3 columns and 15 items, this creates 5 rows.

## See Also

- [[Getting Started]] - Initial setup
- [[RowGrid]] - Grid configuration details
- [[Input Events]] - Event handling reference
- [[Coordinate System]] - Understanding positions
