# Getting Started

This guide covers how to initialize the 3DUI API in your SKSE plugin.

## Include the Interface Header

```cpp
#include "ThreeDUIInterface001.h"
```

## Obtain the API Instance

The 3DUI interface should be obtained during SKSE's `kDataLoaded` messaging phase (or later):

```cpp
// Get the 3DUI interface (typically in your plugin's message handler)
P3DUI::Interface001* ui = nullptr;

void InitializeUI() {
    auto* messaging = SKSE::GetMessagingInterface();
    messaging->RegisterListener([](SKSE::MessagingInterface::Message* msg) {
        if (msg->type == SKSE::MessagingInterface::kDataLoaded) {
            ui = P3DUI::GetInterface001();
        }
    });
}
```

## Creating Your First UI

Once you have the interface, you can create UI elements:

```cpp
void CreateSimpleUI() {
    // Create a root container anchored to the left hand
    P3DUI::RootConfig rootCfg = P3DUI::RootConfig::Default("my-root", "MyMod");
    rootCfg.vrAnchor = P3DUI::VRAnchorType::LeftHand;

    auto* root = ui->CreateRoot(rootCfg);

    // Add elements to the root...

    root->SetVisible(true);
}
```

## Next Steps

- Learn about available [[Containers Overview|container types]]
- See a [[Complete Example]] of an inventory grid
- Understand the [[Coordinate System]]
