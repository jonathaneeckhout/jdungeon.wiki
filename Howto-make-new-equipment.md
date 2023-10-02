# Guideline to making new equipment items
This guide will walk you through the process of creating new items that can be seamlessly integrated into the game.

## Weapons
The initial step involves crafting the image asset for your weapon. How should it appear? The weapon image should align with the established visual style of other weapons in the game and maintain a resolution of either 1024x1024 or 1024x2048 pixels. The other weapon assets can be found in the [weapons assetsdirectory](https://github.com/jonathaneeckhout/jdungeon/tree/main/assets/equipment/weapons).

Store the weapon asset within a dedicated folder in the [weapons asset directory](https://github.com/jonathaneeckhout/jdungeon/tree/main/assets/equipment/weapons).

Following this, you can generate a new scene. The simplest approach is to create a StaticBody2D and assign it the name of your weapon. Subsequently, attach a new script to it, extending it from the JItem class.

The node layout should be like this:
* Your weapon -> StaticBody2D with script extending JItem
  * Collisionshape2D -> This shape is utilized for picking up your weapon when it's looted; it should match the dimensions of the "Sprite" node.
  * Sprite -> This sprite is used to visually represent the weapon when it's dropped in the game world.
  * EquipmentSprite -> This sprite is employed when the weapon is wielded.
  * Icon ->  This sprite is used in bags, equipment panels, and similar contexts.


Regarding the EquipmentSprite, it's crucial to ensure that its original point (coordinate 0,0) corresponds to the exact position where the character will grip the weapon. Additionally, all weapons should be oriented in an upward direction.


You should also modify the script to align with the weapon's name. An example script for an Axe would appear like this:

``` python
extends JItem


func _init():
	super()

	item_class = "Axe"
	equipment = true
	equipment_slot = "RightHand"
```

In the majority of cases, it should be adequate to only update the "item_class" variable to match the name of your weapon, paying attention to uppercase letters.


Ensure that only the "Item" sprite is visible.
Next, you should register your weapon within the game, enabling its availability in vendors and potential drops by enemies. This registration can be accomplished in the [Root scene](https://github.com/jonathaneeckhout/jdungeon/blob/main/scenes/root/Root.gd) using the following code (modify it to the name and scene path of your weapon):

```python
func register_items():
...
	J.register_item_scene("Axe", "res://scenes/items/equipment/weapons/axe/Axe.tscn")
...
```

Finally, be sure to thoroughly test the weapon within the game environment. Wander around, engage in combat with enemies, and assess whether the weapon seamlessly integrates with the overall gaming experience.

TODO: The weapons do not have a stat value yet, this will be implemented soon

## Armours
Just as with weapons, the initial step for armor creation involves designing and drawing the images.

The armor image should be divided into separate images for each body piece. In this game, the body pieces consist of the head, body, left arm, right arm, left leg, and right leg. Each body piece should cover the [base character images](https://github.com/jonathaneeckhout/jdungeon/tree/main/assets/player/base). You can refer to an example of armor sprites here: [armor sprites example](https://github.com/jonathaneeckhout/jdungeon/tree/main/assets/equipment/armour/chainmail).

Ensure that the armor images maintain the same resolutions as the base character's images.

Store the armour assets within a dedicated folder in the [armour asset directory](https://github.com/jonathaneeckhout/jdungeon/tree/main/assets/equipment/armour).

Following this, you can generate a new scene. The simplest approach is to create a StaticBody2D and assign it the name of your armour piece. The name of the armour piece should contain the part were it is worn.

Example names:
- ChainMailArms
- ChainMailBody
- ChainMailHelm
- ChainMailLegs

Subsequently, attach a new script to it, extending it from the JItem class.

For single sprite body pieces (Body and Helm) the node layout should be like this:

* Your armour piece -> StaticBody2D with script extending JItem
  * Collisionshape2D -> This shape is utilized for picking up your armour piece when it's looted; it should match the dimensions of the "Sprite" node.
  * Sprite -> This sprite is used to visually represent the armour piece when it's dropped in the game world.
  * EquipmentSprite -> This sprite is employed when the armour is wielded.
  * Icon ->  This sprite is used in bags, equipment panels, and similar contexts.

For double sprite body pieces (arms and legs) the node layout should be like this:

* Your armour piece -> StaticBody2D with script extending JItem
  * Collisionshape2D -> This shape is utilized for picking up your armour piece when it's looted; it should match the dimensions of the "Sprite" node.
  * Sprite -> This sprite is used to visually represent the armour piece when it's dropped in the game world.
    * Right (optional)
    * Left (optional)
  * EquipmentSpriteRight -> This sprite is employed when the armour is wielded for the right arm.
  * EquipmentSpriteLeft -> This sprite is employed when the armour is wielded for the left arm.
  * Icon ->  This sprite is used in bags, equipment panels, and similar contexts.

You should also modify the script to align with the armour piece's name. An example script for an Axe would appear like this:

``` python
extends JItem


func _init():
	super()

	item_class = "ChainMailArms"
	equipment = true
	equipment_slot = "Arms"
```


Ensure that only the "Item" sprite is visible.
Next, you should register your armour piece within the game, enabling its availability in vendors and potential drops by enemies. This registration can be accomplished in the [Root scene](https://github.com/jonathaneeckhout/jdungeon/blob/main/scenes/root/Root.gd) using the following code (modify it to the name and scene path of your armour piece):

```python
func register_items():
...
	J.register_item_scene("LeatherLegs", "res://scenes/items/equipment/armour/leatherlegs/LeatherLegs.tscn")
...
```

Finally, be sure to thoroughly test the armour piece within the game environment. Wander around, engage in combat with enemies, and assess whether the armour piece seamlessly integrates with the overall gaming experience.


TODO: The armours do not have a stat value yet, this will be implemented soon
