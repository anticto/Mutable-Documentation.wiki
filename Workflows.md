**Work-in-progress draft.**

## Overview

This page explains and compares the different ways Mutable can be used to generate characters for a project. Every project has different needs, and can use Mutable in any of these ways, or a combination of them for different assets.

## 1. Player customization

## 2. Gameplay effects

## 3. Predefined instances

## 4. Baked instances

## Comparison

|                             | 1. Player customization      | 2. Gameplay effects  | 3. Predefined instances | 4. Baked instances |
| --------------------------- | ---------------------------- | -------------------- | ----------------------- | ------------------ |
| **Who Customizes**          |  Player                      | Gameplay code        | Artist/Designer         | Artist/Designer    |
| **When are parameters set** | Game                         | Gameplay programming | Editor                  | Editor             |
| **When does Mutable run**   | Game                         | Game                 | Game                    | Editor             |
| **In-game Asset Types**     | CustomizableObject, Material | CustomizableObject, Material | CustomizableObject, CustomizableObjectInstance, Material | SkeletalMesh, Material, Texture |
| **In-game Impact**          | Generation of CustomizableObjectInstances | Generation of CustomizableObjectInstances | Generation of CustomizableObjectInstances | None |
| **Cook Impact**             | Compilation of CustomizableObject | Compilation of CustomizableObject | Compilation of CustomizableObject | None |
| **Editor Impact**           | None                         | None                 | None                    | Manual Baking of CustomizableObjectInstances  |
| **Quality**                 | Normal                       | Normal               | Normal                  | High               |

The table _In-game Assets_ column doesn't include the pass-through textures and Reference Meshes that are also included in the game data when using CustomizableObjects.


