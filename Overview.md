# Overview

3DUI organizes UI elements in a tree hierarchy. Understanding the four node types and their relationships is essential.

## Node Types

| Type | Purpose | Can Have Children |
|------|---------|-------------------|
| **Root** | Top-level container with VR interaction | Yes |
| **Container** | Arranges children  | Yes |
| **Element** | Visual item (3D model or texture icon) | No |
| **Text** | Floating text display | No |

## Hierarchy

```
Root (anchored to HMD/Hand)
 ├── Container (ScrollWheel)
 │    ├── Element (icon_1)
 │    ├── Element (icon_2)
 │    └── Element (icon_3)
 ├── Container (RowGrid)
 │    ├── Element (item_1)
 │    └── Element (item_2)
 ├── Element (my_mod_orb)
 └── Text (status_text)
```

- **Root** is always the top. Create with `CreateRoot()`, attach children with `AddChild()`.
- **Containers** let you position Elements and Text in their local coordinate system
- **Special Containers** such as ScrollWheel or RowGrid handle local positioning of their child Elements for like scrolling & predefined layouting
- **Elements** and **Text** are leaf nodes—they display content but cannot have children.

## Positioning

Each node has a **local position** relative to its parent:

```cpp
element->SetLocalPosition(x, y, z);  // Offset from parent
```

Containers override child positions based on their layout algorithm. Manual positioning is typically only needed for direct children of Root.
You can, for example, rotate or position the root menu and have all its children move or rotate as one, keeping their relative layouts.

See [[Coordinate System]] for axis definitions.

## Pitfalls

### IDs Must Be Globally Unique

Every node ID must be unique **across your entire mod**, not just within a container. The event system uses IDs to identify interaction targets.

```cpp
// WRONG - duplicate IDs
api->CreateElement(ElementConfig::Default("button"));  // In menu A
api->CreateElement(ElementConfig::Default("button"));  // In menu B - conflict!

// CORRECT - prefixed IDs
api->CreateElement(ElementConfig::Default("menuA_button"));
api->CreateElement(ElementConfig::Default("menuB_button"));
```

### Single Parent Only

A node can only belong to one parent. Adding it to a second container silently removes it from the first.

```cpp
container1->AddChild(element);
container2->AddChild(element);  // element is now ONLY in container2
```

If you need the same visual in multiple places, create separate Element instances.

## Next Steps

- [[Getting Started]] - Initialize the API
- [[Container Reference]] - Available layout types
- [[Input Events]] - Handle user interaction
