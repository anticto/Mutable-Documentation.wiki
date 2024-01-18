**Work-in-progress draft.**

## Overview

This page explains and compares the different ways Mutable can be used to generate characters for a project. Every project has different needs, and can use Mutable in any of these ways, or a combination of them for different assets.

## User-controlled Character Customization

## Gameplay-controlled Character Customization

## Artist-controlled Character Creation at runtime

## Artist-controlled Character Creation at cook time

## Comparison

| Method                     | When Customization  | In-game Asset Types | Cook Impact | Runtime Impact | Quality |
| -------------------------- | ------------ | ----------- | -------------- | ------- | ----------- |
| User-controlled | Game | CustomizableObject, Material | Compilation of CustomizableObject | Load-time, Lobby, In-game | Normal/High |
| Gameplay-controlled | Game | CustomizableObject, Material | Compilation of CustomizableObject | Load-time, In-game | Normal/High |
| Artist-controlled runtime | Editor  | CustomizableObject, CustomizableObjectInstance, Material | Compilation of CustomizableObject | Load-time, In-game | Normal/High |
| Artist-controlled at cook | Editor | SkeletalMesh, Material, Texture | none | none | High |

The table _In-game Assets_ column doesn't include the pass-through textures and Reference Meshes that are also included in the game data when using CustomizableObjects.


