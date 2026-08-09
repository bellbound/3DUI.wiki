# Menu Navigation

[[Input Events]] covers how to receive user interactions. This page covers what to do next: updating the UI in response.

## The Pattern

Most menus have content that changes based on user input — selecting an item shows a detail view, clicking a category filters a list, etc. The general approach is:

1. **Handle the event** — identify what was clicked
2. **Update your state** — change which data the menu should display
3. **Rebuild dynamic content** — clear the container and repopulate it

```
User clicks element
  │
  ▼
Event callback fires (ActivateUp)
  │
  ▼
Update state (e.g. currentPage = 2)
  │
  ▼
Clear container → Create new elements → Add to container
```

## Separate Structure from Content

Create your menu's **permanent structure** once (root, containers, fixed buttons) and keep the **dynamic content** in a dedicated container that gets cleared and rebuilt:

```cpp
class MyMenu {
    P3DUI::Interface001* m_api = nullptr;
    P3DUI::Root* m_root = nullptr;
    P3DUI::ScrollableContainer* m_grid = nullptr;     // Dynamic content lives here
    P3DUI::Element* m_backButton = nullptr;            // Permanent — never destroyed

    std::vector<ItemData> m_currentItems;
    int m_currentPage = 0;

    bool CreateMenu();        // Called once — builds permanent structure
    void RefreshContent();    // Called on every state change — rebuilds dynamic elements
};
```

`CreateMenu` runs once and sets up the root, containers, and any fixed controls. `RefreshContent` runs every time the displayed data changes.

## Creating the Permanent Structure

```cpp
bool MyMenu::CreateMenu() {
    if (m_root) return true;  // Already created

    P3DUI::RootConfig rootCfg = P3DUI::RootConfig::Default("my_menu", "MyMod");
    rootCfg.interactive = true;
    rootCfg.eventCallback = &MyMenu::OnEvent;
    rootCfg.activationButtonMask = vr::ButtonMaskFromId(vr::k_EButton_SteamVR_Trigger);
    m_root = m_api->GetOrCreateRoot(rootCfg);

    // Grid for dynamic content
    P3DUI::RowGridConfig gridCfg = P3DUI::RowGridConfig::Default("content_grid");
    gridCfg.numColumns = 3;
    gridCfg.columnSpacing = 7.0f;
    gridCfg.rowSpacing = 7.0f;
    m_grid = m_api->CreateRowGrid(gridCfg);
    m_root->AddChild(m_grid);

    // Fixed back button — lives for the lifetime of the menu
    P3DUI::ElementConfig backCfg = P3DUI::ElementConfig::Default("back_button");
    backCfg.texturePath = "textures\\MyMod\\back.dds";
    backCfg.scale = 1.02f;
    backCfg.facingMode = P3DUI::FacingMode::Full;
    m_backButton = m_api->CreateElement(backCfg);
    m_root->AddChild(m_backButton);

    m_root->SetVisible(false);
    return true;
}
```

## Rebuilding Dynamic Content

Clear the container, then create fresh elements from your current state:

```cpp
void MyMenu::RefreshContent() {
    // 1. Tear down old content
    m_grid->Clear();  // Destroys all child elements

    // 2. Create new elements from current state
    for (int i = 0; i < m_currentItems.size(); i++) {
        std::string id = "item_" + std::to_string(i);

        P3DUI::ElementConfig cfg = P3DUI::ElementConfig::Default(id.c_str());
        cfg.texturePath = m_currentItems[i].icon.c_str();
        cfg.scale = 1.02f;
        cfg.facingMode = P3DUI::FacingMode::Full;
        cfg.tooltip = m_currentItems[i].name.c_str();

        auto* element = m_api->CreateElement(cfg);
        m_grid->AddChild(element);
    }
}
```

> **Why clear and rebuild?** Elements are lightweight (a projectile + texture). Clearing the container and creating new elements is simpler and less error-prone than tracking which elements to add, remove, or reorder individually.

## Connecting Events to Refresh

The event handler updates state, then calls the refresh function:

```cpp
// Static callback — required because eventCallback is a function pointer
bool MyMenu::OnEvent(const P3DUI::Event* event) {
    return GetSingleton()->HandleEvent(event);
}

bool MyMenu::HandleEvent(const P3DUI::Event* event) {
    if (!event || !event->sourceID) return false;

    std::string id(event->sourceID);

    if (event->type == P3DUI::EventType::ActivateUp) {

        // Fixed button — no rebuild needed
        if (id == "back_button") {
            GoBack();
            return true;
        }

        // Dynamic element — update state, then rebuild
        if (id.rfind("item_", 0) == 0) {
            int index = std::stoi(id.substr(5));
            OnItemSelected(index);
            return true;
        }
    }
    return false;
}

void MyMenu::OnItemSelected(int index) {
    // Update state
    m_currentItems = GetItemsForCategory(index);

    // Rebuild UI from new state
    RefreshContent();
}
```

## In-Place Updates

Not every interaction needs a full rebuild. For simple visual changes on existing elements, mutate them directly:

```cpp
// Toggle a button's appearance without rebuilding anything
void MyMenu::SetFilterActive(bool active) {
    m_filterButton->SetTexture(active
        ? "textures\\MyMod\\filter_on.dds"
        : "textures\\MyMod\\filter_off.dds");
    m_filterButton->SetTooltip(active ? L"Filter: ON" : L"Filter: OFF");
}

// Show/hide sections without destroying them
void MyMenu::SetMinimized(bool minimized) {
    m_grid->SetVisible(!minimized);
}
```

Use `SetTexture`, `SetTooltip`, and `SetVisible` when the element itself stays — use `Clear` + rebuild when the *set* of elements changes.

## Summary

| Scenario | Approach |
|----------|----------|
| Content list changes (different items, page change) | `container->Clear()` then create + add new elements |
| Single element changes appearance | `element->SetTexture()` / `SetTooltip()` |
| Section shown or hidden | `node->SetVisible(true/false)` |
| Text label updates | `text->SetText(L"new value")` |

## See Also

- [[Input Events]] - Event types and callback setup
- [[Complete Example]] - Full static UI example
- [[Overview]] - Node hierarchy and ID uniqueness rules
