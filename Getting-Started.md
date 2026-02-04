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
    auto* root = ui->CreateRoot(P3DUI::RootConfig::Default("my-root", "MyMod"));

    // Center orb — acts as grab handle and neutral center point
    P3DUI::ElementConfig orbCfg = P3DUI::ElementConfig::Default("my_center_orb");
    orbCfg.modelPath = "meshes\\3DUI\\orb.nif";
    orbCfg.scale = 1.02f;
    orbCfg.isAnchorHandle = true;
    orbCfg.facingMode = P3DUI::FacingMode::None;
    root->AddChild(ui->CreateElement(orbCfg));

    // Add more elements to the root...

    // Show at the player's left hand
    root->SetVRAnchor(P3DUI::VRAnchorType::HMD);
    root->SetFacingMode(P3DUI::FacingMode::Full);
    root->ShowAtHand(true);  // true = left hand
}
```

## The Center Orb

By convention, every menu includes a center orb element (`meshes\3DUI\orb.nif`, included with 3DUI). Setting `isAnchorHandle = true` lets the player grab it to reposition the menu, and ensures the hand lands on a neutral center point when the menu spawns — preventing accidental selections.

See [[Root Container Positioning]] for detailed placement patterns.

## Next Steps

- Learn about available [[Containers Overview|container types]]
- See a [[Complete Example]] of an inventory grid
- Understand the [[Coordinate System]]
