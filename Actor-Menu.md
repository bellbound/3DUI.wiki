# Actor Menu

The Actor Menu provides a shared entry point for the "grab NPC + press trigger" VR interaction pattern. Multiple mods can register elements that appear when the user interacts with NPCs, avoiding conflicts between mods that want to use this natural gesture.

## How It Works

1. User grabs an NPC with HIGGS
2. User presses trigger on the other hand
3. ActorMenu queries all registered mods for eligibility
4. Based on eligible elements:
   - **0 eligible** → Nothing happens
   - **1 eligible** → Activation callback fires immediately
   - **2+ eligible** → Tween menu appears, user selects one

## Include the Interface Header

```cpp
#include "ThreeDUIActorMenu.h"
```

## Obtain the Interface

Get the ActorMenu interface after SKSE's `kDataLoaded` phase:

```cpp
P3DUI::ActorMenuInterface* actorMenu = P3DUI::GetActorMenuInterface();
if (!actorMenu) {
    spdlog::error("ActorMenu interface not available");
    return;
}
```

## Registering an Element

### Configuration

Create an element configuration with visual properties:

```cpp
P3DUI::ActorMenuElementConfig config =
    P3DUI::ActorMenuElementConfig::Default("MyMod", "my_action");
config.texturePath = "textures/MyMod/icon.dds";  // Icon to display
config.tooltip = L"My Action";                   // Shown on hover
config.scale = 1.2f;                             // Size multiplier
```

| Field | Type | Description |
|-------|------|-------------|
| `modId` | `const char*` | Your mod's identifier (e.g., "DressUpVR") |
| `elementId` | `const char*` | Unique element ID within your mod |
| `texturePath` | `const char*` | Path to icon texture (mutually exclusive with modelPath) |
| `modelPath` | `const char*` | Path to 3D model (mutually exclusive with texturePath) |
| `formID` | `uint32_t` | Optional: form ID for auto model lookup |
| `tooltip` | `const wchar_t*` | Display name shown on hover |
| `scale` | `float` | Scale multiplier (default 1.2) |

### Callbacks

Define two callbacks - one to check eligibility, one to handle activation:

```cpp
// Called to check if your element should appear for this NPC
bool IsEligible(RE::Actor* actor, void* userData) {
    if (!actor) return false;
    if (actor->IsDead()) return false;
    // Add your mod-specific checks here
    return true;
}

// Called when the user selects your element
void OnActivate(RE::Actor* actor, const char* modId,
                const char* elementId, void* userData) {
    // Do something with the actor
    auto* self = static_cast<MyClass*>(userData);
    self->OpenMenuForActor(actor);
}
```

### Register

Combine configuration and callbacks to register:

```cpp
bool success = actorMenu->RegisterElement(
    config,
    &IsEligible,
    &OnActivate,
    this);  // Optional userData passed to callbacks
```

## Complete Example

```cpp
class MyModActorHandler {
public:
    void Initialize() {
        auto* actorMenu = P3DUI::GetActorMenuInterface();
        if (!actorMenu) return;

        P3DUI::ActorMenuElementConfig config =
            P3DUI::ActorMenuElementConfig::Default("MyMod", "main_action");
        config.texturePath = "textures/MyMod/interact.dds";
        config.tooltip = L"Do Something";

        actorMenu->RegisterElement(
            config,
            &MyModActorHandler::IsEligible,
            &MyModActorHandler::OnActivate,
            this);
    }

    void Shutdown() {
        auto* actorMenu = P3DUI::GetActorMenuInterface();
        if (actorMenu) {
            actorMenu->UnregisterElement("MyMod", "main_action");
        }
    }

private:
    static bool IsEligible(RE::Actor* actor, void* userData) {
        if (!actor || actor->IsDead()) return false;

        // Example: only show for humanoid NPCs
        auto* race = actor->GetRace();
        if (race && !race->AllowsPickpocket()) return false;

        return true;
    }

    static void OnActivate(RE::Actor* actor, const char*,
                          const char*, void* userData) {
        auto* self = static_cast<MyModActorHandler*>(userData);
        spdlog::info("Activated for: {}", actor->GetName());
        // Open your menu, start your feature, etc.
    }
};
```

## API Reference

### ActorMenuInterface Methods

| Method | Description |
|--------|-------------|
| `GetInterfaceVersion()` | Returns interface version for compatibility checking |
| `RegisterElement(config, isEligible, onActivate, userData)` | Register a new menu element |
| `UpdateElement(config)` | Update visual configuration (cannot change callbacks) |
| `UnregisterElement(modId, elementId)` | Remove a specific element |
| `UnregisterMod(modId)` | Remove all elements from a mod |
| `IsElementRegistered(modId, elementId)` | Check if an element exists |
| `IsMenuOpen()` | Check if the actor menu is currently visible |
| `GetCurrentActor()` | Get the NPC being interacted with (null if closed) |
| `ForceClose()` | Force close the menu without activation |

## Best Practices

### Eligibility Checks

Keep eligibility callbacks fast - they may be called multiple times per menu open:

```cpp
static bool IsEligible(RE::Actor* actor, void* userData) {
    // Quick rejections first
    if (!actor) return false;
    if (actor->IsDead()) return false;
    if (actor->IsChild()) return false;

    // More expensive checks last
    return MyMod::IsFeatureEnabled();
}
```

### Cleanup on Shutdown

Always unregister during mod shutdown to prevent dangling callbacks:

```cpp
void OnSKSEUnload() {
    auto* actorMenu = P3DUI::GetActorMenuInterface();
    if (actorMenu) {
        actorMenu->UnregisterMod("MyMod");  // Removes all elements
    }
}
```

### Thread Safety

- Callbacks are invoked on the game's main thread
- Safe to open your own menus from `OnActivate`
- The menu is hidden before `OnActivate` is called

## See Also

- [[Getting Started]] - Initialize the main 3DUI API
- [[Event System]] - Handle VR interactions in custom menus
- [[Overview]] - Node hierarchy for building menus
