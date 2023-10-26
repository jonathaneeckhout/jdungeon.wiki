This page lists all F.A.Q.,have a look if this page answers your questions.

## Does the game automatically update?
Answer: Not at this time. You will need to re-download the executable from https://jdungeon.org/#downloads whenever there is a new release. In the future, we will either include auto-updating or it will be handled be a deployment platform such as Steam or itch.io.

## Why aren't we using Skeleton2D (Inverse Kinematics, IK) for our animations?
Answer: Skeleton2D and IK are currently bugged with flipping on the horizontal axis (to produce a mirrored animation going left or right). See https://github.com/godotengine/godot/issues/75224.

## How can we contribute to the wiki?
Answer: Right now, we don't have a solution in place to collaborate on the wiki, if you would like to contribute, just let us know in the Discord and @Mawakajaka will add it in if we think it's a good addition.

## What is the art-style for the game? How can I contribute?
Answer: We're going for more of a hand-drawn, cartoony style, with a slant towards a "dark" cartoon world. Think Rick and Morty, late episodes of Gravity Falls, or Primal/Samurai Jack gets the vibes pretty close I *think*. You can find some of the brushes that are being used here https://github.com/jonathaneeckhout/jdungeon/tree/main/assets/brushes. Any assets that are currently in the game are considered "approved" so you can try to mimic the style of existing assets. For additional help on styling, or feedback on your designs, join us in the #art-direction channel on Discord! Even if you just have a fun idea for an enemy, weapon, NPC, or anything, feel free to contribute the asset! We may not immediately have a use for it, but we can find something in the future.

## What is the lore direction for the game?
Answer: We have a loose direction outlined for it here https://github.com/jonathaneeckhout/jdungeon#lore and some other ideas here: https://github.com/jonathaneeckhout/jdungeon/wiki/Idea-Page#lore. We also discuss lore related things in the #lore-direction channel on our Discord if you want to come join us! We aren't focusing too much on the minutiae right now, but general direction is helpful when designing the world and we have that right now. Later in the development cycle, we'll focus more on this. If you have ideas or want to join the brainstorming though, come find us on Discord!

## Why are we using the .NET version of Godot?
Answer: There are certain integrations that just work better from the C#/C++ side of the house. We get access to the full .NET framework/package ecosystem. Note: While we will have some C# in the project, we are very much still writing the majority in GDScript. This may change overtime, but just because we're using the .NET release, don't feel like you can't contribute if you don't know C#. We use both C# and GDScript and welcome contributions in either.

## Will JDungeon be exported to web?
JDungeon will probably never be exported to web as the game relies on UDP packets to sync between server and client. UDP is not supported in web thus this is a technical barrier to have it running there.

## Why am I seeing a "Could not find base class "_BASE_" Error?
This is a known issue with script templates and using an external editor. See here: https://github.com/godotengine/godot/issues/79236
Shouldn't impact your ability to run the project or even use the script_templates that are included.