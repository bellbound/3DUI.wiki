# 3DUI API Guide

Welcome to the 3DUI library documentation. This library provides containers that automatically arrange child elements with support for VR interaction (hover, grab, scroll) for creating 3D floating UIs in Skyrim VR.

## Quick Links

- **[[Overview]]** - Node types and hierarchy basics
- **[[Getting Started]]** - Initialize the API and create your first UI
- **[[Complete Example]]** - Full working inventory grid

## Actor Menu

The [[Actor Menu]] system provides a shared "grab NPC + press trigger" interaction pattern. Multiple mods can register elements that appear when users interact with NPCs, with automatic disambiguation when multiple mods are eligible.

## Container Documentation

| Container | Description |
|-----------|-------------|
| [[ColumnGrid]] | Column-major grid with horizontal scrolling |
| [[RowGrid]] | Row-major grid with vertical scrolling |

See [[Container Reference]] for all layout types.

## Layout & Interaction

- **[[Fill Direction and Origin]]** - Control item ordering and anchor points
- **[[Scrolling]]** - How scroll interaction works
- **[[Event System]]** - Handle user interactions
- **[[Coordinate System]]** - Understanding Skyrim's coordinate space

## Features

- **Automatic Layout**: Containers handle positioning of child elements
- **VR Interaction**: Built-in hover, grab, and scroll support
- **Flexible Anchoring**: Attach UIs to hands, head, or world positions
- **Event System**: Callbacks for hover, activate, and grab events

## How It Works

Heavily inspired by shizof's SpellWheel mod. The 3D elements are projectiles (like arrows or fireballs) for which we control the position, speed, and model.

## Limitations

- **200 unique meshes** max across all mods combined (overflow handled gracefully)
- **50-100 projectiles** recommended limit per scene—more is possible but performance on weaker machines needs testing
- **Scrollable containers** have no practical limit since only visible items are rendered (tested with 500+ items)

## Mods Using This Library

| Mod | Description |
|-----|-------------|
| [OStim VR for NPCs](https://www.nexusmods.com/skyrimspecialedition/mods/170863) | NPC interaction menus using 3D UI elements |
| [VR Editor](https://www.nexusmods.com/skyrimspecialedition/mods/169347) | In-game world editing with VR-native toolbars and panels |
| [Dressup VR](https://www.nexusmods.com/skyrimspecialedition/mods/168573) | Outfit management with scrollable inventory grids |
