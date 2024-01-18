**Work-in-progress draft.**

## Overview

This page explains and compares the different ways Mutable can be used to generate characters for a project. Every project has different needs, and can use Mutable in any of these ways, or a combination of them for different assets.

## 1. Player customization

## 2. Gameplay effects

## 3. Predefined instances

## 4. Baked instances

## Comparison
In this table, **Object** refers to CustomizableObject assets, and **Instance** refers to **CustomizableObjectInstance*** assets.

|                             | 1. Player customization      | 2. Gameplay effects     | 3. Predefined instances    | 4. Baked instances |
| --------------------------- | ---------------------------- | ----------------------- | -------------------------- | ------------------ |
| **Who Customizes**          |  Player                      | Gameplay code           | Artist/Designer            | Artist/Designer    |
| **When are parameters set** | Game                         | Gameplay programming    | Editor                     | Editor             |
| **When does Mutable run**   | Game                         | Game                    | Game                       | Editor             |
| **In-game Asset Types**     | Object, Material             | Object, Material        | Object, Instance, Material | SkeletalMesh, Material, Texture |
| **In-game Impact**          | Generation of Instances      | Generation of Instances | Generation of Instances    | None |
| **Cook Impact**             | Compilation of Objects       | Compilation of Objects  | Compilation of Objects     | None |
| **Editor Impact**           | None                         | None                    | None                       | Manual Baking of Instances  |
| **Quality**                 | Normal                       | Normal                  | Normal                     | High               |

The table _In-game Asset Types_ row doesn't include the pass-through textures, physics assets, cloth assets and Reference Meshes that are always included in the game data when using CustomizableObjects.


