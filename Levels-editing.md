## Basic concepts
The level files stored at the _res/Levels/_ directory.  
To edit the level files (*.tmx) you need to use Tiled (https://www.mapeditor.org/).  
Each level file has two layers:
* Tile map layer: Blocks (Brick, Empty Question etc) and background decorations (clouds, trees, hills etc).     
* Object layer: Enemies, Pickups, Items (Jumpers, Elavators, Level portals).  
## Tile map layer  
## Mario object
Mario object position determinate spawned position at the level.  

    | Property Name  | Values |
    | -------------- | ------ |
    | Name           | Mario  |
    | InWater        | "True" or "False"|  

 
    | Property Name  | Values |
    | -------------- | ------ |
    | Name           | Koopa  |
    | Flying         | "0" - normal, "1" - jumping, "2" - levitating|

## Background object
## Enemies objects  
* Goomba
* Koopa  
 
    | Property Name  | Values |
    | -------------- | ------ |
    | Name           | Koopa  |
    | Flying         | "0" - normal, "1" - jumping, "2" - levitating|

* BuzzyBeetle
* HammerBro
* LakitySpawner
* CheepCheep
* CheepCheepSpawner
* Blooper
* BulletBillSpawner
* PiranhaPlant
* Podoboo
* FireBar

    | Property Name  | Values |
    | -------------- | ------ |
    | Name           | FireBar|
    | Speed         | "-2.0" ... "2.0" |
    | Height         | used as fire length |

* Bowser

## Pickups objects 
* Coin 
## Items objecs
* Jumper
* MoveablePlatform

    | Property Name  | Values |
    | -------------- | ------ |
    | Name           | MoveablePlatform  |
    | Orientation    | "0" - vertical, "1" - horizontal, "2" - elevator, "3" - skate|
    | Amplitude      | "0" .. "300" (used for 1,2 modes only) |
    | Period         | "0" .. "10" (used for 1,2 modes only) |
    | Phase          | "0" or "1"  (used for 1,2 modes only) |

* FallingPlatform
* PlatformSystem
  
## Level portals  