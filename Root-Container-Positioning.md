# Root Container Positioning

This page covers positioning menus **at the player** — within hand reach. Two common patterns emerge depending on how the menu's lifetime is managed.

---

## Persistent Menu

A persistent menu is shown once and stays visible until explicitly dismissed. Its positioned within reach of the player & follows them around. This is ideal for menus the player interacts with over time (settings panels, scene controllers, inventories).

**Key functions:**

| Function | Purpose |
|----------|---------|
| `SetVRAnchor(HMD)` | Anchors the root's coordinate system to the player's head |
| `SetFacingMode(Full)` | Rotates the menu to always face the anchor (the HMD) |
| `SetLocalPosition(x, y, z)` | Offsets the menu from the anchor (forward, sideways, up/down) |

**Pattern outline** (from matchmaker-vr's `ThreadMenu`):

```cpp
// Setup: create a center orb as grab handle
P3DUI::ElementConfig orbConfig = P3DUI::ElementConfig::Default("my_center_orb");
orbConfig.modelPath = "meshes\\3DUI\\orb.nif";
orbConfig.scale = 1.02f;
orbConfig.isAnchorHandle = true;                // Lets player grab & reposition the menu
orbConfig.facingMode = P3DUI::FacingMode::None;
auto* orb = api->CreateElement(orbConfig);
root->AddChild(orb);

// Show the menu anchored in front of the player at hip height
void ShowMenu() {
    constexpr float kForwardDistance = 25.0f;   // Forward from HMD
    constexpr float kHipHeightOffset = -25.0f;  // Below HMD (hip height)

    root->SetLocalPosition(0.0f, kForwardDistance, kHipHeightOffset);
    root->SetVRAnchor(P3DUI::VRAnchorType::HMD);
    root->SetFacingMode(P3DUI::FacingMode::Full);
    root->SetVisible(true);
}

// Later, dismiss it
void HideMenu() {
    root->SetVisible(false);
}
```

The orb acts as a **grab handle**: with `isAnchorHandle = true`, the player can hold the grab key (controller grip by default) on the orb to drag and reposition the menu in space.

Because the anchor is `HMD`, the local position is **relative to the player's head**: Y pushes it forward, Z moves it up/down. With `FacingMode::Full`, the menu automatically rotates to face the player regardless of where they look.

---

## Quick Menu

A quick menu appears while a button is held and disappears when released. On release, whichever element is under the player's hand is considered "selected". This is ideal for fast radial-style selection (spell wheels, tool pickers).

**Key functions:**

| Function | Purpose |
|----------|---------|
| `SetVRAnchor(HMD)` | Anchors to HMD so `SetLocalPosition` is relative to the head |
| `SetFacingMode(Full)` | Menu faces the player |
| `SetLocalPosition(...)` | Positions the menu at the hand (computed relative to HMD) |
| `GetHoveredItem(isLeftHand)` | On release, queries which element the hand is hovering |

**Pattern outline** (from in-game-patcher-vr's `SelectionMenu`):

```cpp
// Setup: create a center orb
P3DUI::ElementConfig orbConfig = P3DUI::ElementConfig::Default("my_center_orb");
orbConfig.modelPath = "meshes\\3DUI\\orb.nif";
orbConfig.scale = 1.02f;
orbConfig.isAnchorHandle = true;                // Centers the menu on this element when spawned
orbConfig.facingMode = P3DUI::FacingMode::None;
auto* orb = api->CreateElement(orbConfig);
root->AddChild(orb);

// Button pressed → show menu at the hand
void OnButtonPressed(bool isLeft) {
    m_menuOpenedByLeftHand = isLeft;

    // Calculate hand position relative to HMD
    auto* hand = isLeft ? VRNodes::GetLeftHand() : VRNodes::GetRightHand();
    auto* hmd  = VRNodes::GetHMD();
    RE::NiPoint3 relativePos = hand->world.translate - hmd->world.translate;

    root->SetLocalPosition(relativePos.x, relativePos.y, relativePos.z);
    root->SetVRAnchor(P3DUI::VRAnchorType::HMD);
    root->SetFacingMode(P3DUI::FacingMode::Full);
    root->SetVisible(true);
}

// Button released → check what's hovered, then hide
void OnButtonReleased() {
    P3DUI::Positionable* hovered = api->GetHoveredItem(m_menuOpenedByLeftHand);

    if (hovered) {
        const char* id = hovered->GetID();
        ExecuteAction(id);  // Do something with the selection
    }

    root->SetVisible(false);
}
```

The orb with `isAnchorHandle = true` ensures the menu is **centered on the orb** when spawned at the hand. This is important: if the player just taps the button quickly, their hand lands on the neutral orb center rather than accidentally selecting a surrounding option.

The consumer is responsible for listening to button press/release events (via SKSE VR input callbacks) and calling `GetHoveredItem()` at the right moment. The 3DUI framework handles hover tracking — you just need to query it on release.

---

## Choosing Between Patterns

| | Persistent Menu | Quick Menu |
|---|---|---|
| **Lifetime** | Shown until dismissed | Visible while button held |
| **Selection** | User activates elements via EventCallback | Check `GetHoveredItem()` on release |
| **Use case** | Settings, inventories, scene control | Spell wheels, tool pickers, quick actions |
| **Input** | Uses 3DUI's built-in event system | Consumer manages button state manually |

Both patterns use the same positioning primitives (`SetVRAnchor`, `SetFacingMode`, `SetLocalPosition`). The difference is in **when** you show/hide the menu and **how** you detect the user's selection.

---

## The Center Orb Convention

Both examples above include a center orb element. This convention & model was originally introduced by Shizof, who allowed me to include it here.  The orb mesh (`meshes\3DUI\orb.nif`) is included with the 3DUI library.

The orb serves a dual purpose via `isAnchorHandle = true`:

- **Persistent menus:** The orb is a visible grab handle. The player holds the grab key (grip button by default) on the orb to drag the menu to a new position.
- **Quick menus:** The orb marks the center point. When the menu spawns at the hand, the hand lands on the orb — a neutral zone — so a quick tap won't accidentally select a surrounding option.

```cpp
P3DUI::ElementConfig orbConfig = P3DUI::ElementConfig::Default("my_center_orb");
orbConfig.modelPath = "meshes\\3DUI\\orb.nif";
orbConfig.scale = 1.02f;
orbConfig.isAnchorHandle = true;
orbConfig.facingMode = P3DUI::FacingMode::None;
```

Every menu that the player can interact with at hand range should include this orb. It provides a consistent, recognizable interaction point across mods.

## See Also

- [[Input Events]] — Handling hover, grab, and activate events
- [[Coordinate System]] — Axis definitions for `SetLocalPosition`
- [[Overview]] — Node hierarchy basics
