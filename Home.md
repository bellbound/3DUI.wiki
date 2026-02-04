# 3DUI API Guide

Welcome to the 3DUI library documentation. This library provides containers that automatically arrange child elements with support for VR interaction (hover, grab, scroll) for creating 3D floating UIs in Skyrim VR.

## What can I build with this?

This library is well suited for everything that can be built using a composition floating icons or meshes. 

Some examples that 3DUI would be well suited for:
- Wheel menus attached the the player's hand
- A skill tree placed in the world where the player can choose which skill to level
- A motion controlled flying sword 
- Giving npcs a sims plumbob
- Selecting from hundreds of options using the scrolling menu

Some examples that 3DUI would not be well suited for:
- Creating complex text based layouts: While Text is supported & can be positioned just like any other element, it would likely be difficult to layout properly
- Anything with more than 50-100 elements shown at the same time (not a hard limit, but going over might push the engines limits)

## Examples
A wheel menu
![](images/controlled-projectile.gif)

You can also position it anywhere and only use the arbitrary mesh rendering without hand interactivity
![](images/controlled-projectile.gif)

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
