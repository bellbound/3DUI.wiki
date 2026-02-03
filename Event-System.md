# Event System

Events notify your code when the user interacts with UI elements.

## Setup

Register a callback in your RootConfig:

```cpp
P3DUI::RootConfig config = P3DUI::RootConfig::Default("my_menu", "MyMod");
config.eventCallback = &MyEventHandler;

auto* root = api->CreateRoot(config);
```

## Callback Signature

```cpp
bool MyEventHandler(const P3DUI::Event* event) {
    // Return true to consume the event, false to let it propagate
    return false;
}
```

## Event Structure

```cpp
struct Event {
    uint32_t structSize;        // ABI versioning
    EventType type;             // What happened
    Positionable* source;       // Node that triggered the event
    const char* sourceID;       // ID string of the source
    RE::NiAVObject* handNode;   // VR hand node (may be null)
    bool isLeftHand;            // Which controller
};
```

> **Lifetime:** `source` and `sourceID` are only valid during the callback. Do not store these pointers.

## Event Types

| Type | Trigger |
|------|---------|
| `HoverEnter` | Hand entered element's hover zone |
| `HoverExit` | Hand left element's hover zone |
| `ActivateDown` | Activation button pressed while hovering |
| `ActivateUp` | Activation button released |
| `GrabStart` | Grab button pressed while hovering |
| `GrabEnd` | Grab button released |

> **Per-element threshold:** Set `ElementConfig.hoverThreshold` to override the root's default hover detection radius for individual elements.

## Example Handler

```cpp
bool OnMenuEvent(const P3DUI::Event* event) {
    if (!event || !event->sourceID) return false;

    std::string id(event->sourceID);

    if (event->type == P3DUI::EventType::ActivateUp) {
        if (id == "close_button") {
            CloseMenu();
            return true;
        }
        if (id.rfind("item_", 0) == 0) {
            int index = std::stoi(id.substr(5));
            SelectItem(index);
            return true;
        }
    }

    return false;
}
```

## Button Configuration

Default buttons can be overridden in RootConfig:

```cpp
config.activationButtonMask = vr::ButtonMaskFromId(vr::k_EButton_SteamVR_Trigger);
config.grabButtonMask = vr::ButtonMaskFromId(vr::k_EButton_Grip);
```

## See Also

- [[Overview]] - Node hierarchy basics
- [[Complete Example]] - Full working implementation
