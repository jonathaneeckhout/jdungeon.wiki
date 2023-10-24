# Lore

## Lore Snippet (Thievery_Fritz)
"The world? What are you talking about kid? Look around. There *is* no world anymore. Might as well be living on the back of a Pebbleman in the middle of the desert, but humans don't like uncertainty do we? No...we see something different, unknown...strange. We gotta slap a name on it. Well, for better or worse, you can call this little slice of purgatory Radix. The very last Rooted Shard...though we'll see how long that lasts. Speaking of slapping a name on the unknown, who the hell are ya kid?" *Cut to Character Creation*

World Name: Frangere (Fragnum? Frangitur? Trying to find some base word within latin to represent a Fragmenting of the world, or a shattering and I do *not* speak Latin lol We could also just *not* name it.)

Lore wise (probably cliche and overdone, but that's okay): Centuries ago the world was whole. The kingdoms were diverse, numerous, and fruitful. The world enjoyed relative peace barring the occasional border conflict. Not much is known anymore of this bright past. The histories are as fragmented as the world itself, each Shard possessing a modicum of knowledge. We don't know what happened. We don't know why. We don't know who. All we know is that the Shards drift further and faster every year. The land itself is not gone. There's no magic that can do that. But to move it? To encourage the very foundation of the earth to shift and set sail? Well, apparently *that* is possible. In the past there were several Rooted Shards. The last vestiges of normalcy. You could charter transport between them. The magnetic poles of each Root were set and were navigable. They didn't just blip in and out of existence. The Shard would not be persuaded. It liked where it was and it would damn well remain there. But just as water chisels away at the earth, so does time carve away bits of the soul. Now all that's left is...us. Formerly South Radix, now just Radix. You can't be "South" if there's nothing to be South of eh?

## Gameplay + Development Implications (Thievery_Fritz)
While Radix remains Rooted, it has the property to pull Stray Shards into its "orbit". This results in anywhere from 4-8 additional Shards being conjoined to Radix at anytime. Think of a Compass with Radix at the middle and Shards latching onto it as if a puzzle piece. This essentially would give us isolated "Zones", "Instances" or even "Continents" that would latch onto the main player hub. Why do we want this? I want to approach this from the angle of enabling prolonged Open Source development of the world/game. By breaking the world into Shards, we can create separate development flows for each one. We can also allow for the introduction of brand new Shards during the game's lifespan. As the game is being actively played, development of new Shards can always be ongoing. This will give new comers an opportunity to work on a brand new fresh piece of content for the game rather than just doing Maintenance tasks. By rotating the Shards, we keep the world fresh for existing players and can essentially have a "Seasonal" model of content releases. This has proven over the years to work VERY well. I primarily look at Destiny, Path of Exile, and Fortnite as examples of this. Every new season that is released spikes player count by an absurd number. This will give contributors a "showcase" every so often and that would probably feel good.

I would encourage each Shard to have a theme or biome. We could have "seasonal" shards as well like Halloween, Christmas, etc...
As well each new shard would reveal additional information about the history of the Shattering. I reallllly hate lore dumps, so I would opt for describing the histories through item descriptions, tombstones, maybe an odd journal or book here and there. Think the Dark Souls games/Elden Ring. There's no massive exposition, just tid bits that have to be pieced together, or just ignore it and murderhobo your way through the playthrough. The player base would need to collate these to form a full picture of the past. I have an outline of this in mind, but I won't share for now to keep the mystery incase you decide this sounds fun. As far as a direction for the game to take, story-wise, the players would play the part of Heroes with the ultimate goal being to "reform" the world. The plot-line would end a certain point for various lore reasons, the players cannot reform the world in its entirety. All they can do is make Radix a bit safer by defending it from threats of Adhered Shards.

I would forecast at some point in the future being able to re-establish the missing three Radix's as additional player hubs, possibly allowing for player housing at some point, but that's neither here nor there.

# Map
## The Waking Forest (Thievery_Fritz & Mawakajaka)

"The Waking Forest" as in the tree's  have woken up. Or since they have axes sticking out of their stumps, it evokes a feeling that this forest was ravaged by lumberjacks of the nearby village and rose up in anger.


Inside the forest there are treetrunkguys and zombie lumberjacks: controlled by a mushroom on their head (yes I did watch the last of us)

# Skills (Nancok)

## Skills and abilities 
For reference, a skill refers to any unlockable class related feature, while ability refers to any skill that requires the player to perform an action of some sort(other than being in an applicable situations). 
These are merely ideas to consider

### Percentage based effects: 
abilities like healing and damage use a percentage based on the character’s stats rather than having any static or additive values. Healing is based on maximum health of the target and the user’s healing skill. Damage is based on the strength stat (being listed as a % of said stat, for example, “Attack that deals 50% damage”). This makes balance a breeze and comparing values becomes easier for the player.   


### Non-spammable skills:
non-spammable skills refers to abilities that don’t have much benefit when used without thought, be it because they have a considerable cost or simply because of a downside.


### Stat boost skills: 
some skills could simply grant a plain stat boost that benefits the user. 

Define optimal kill times: we should get an idea of the kill time that we want in average. This really depends on how active the combat is, the expected skill ceiling and how strategic we want it to feel.



## Skill effect examples
Some examples of what we want to be possible as to know what we should implement code-wise to support it.

### Status effects: 
it should be possible to attach an effect to a target that will proceed to keep triggering without any need to reference the original user. Status effects should have no need to know about their user or have a fail safe as to keep them working even if their user is no longer available.

### Selective targeting: 
abilities that can selectively affect specific kinds of targets. For example, an AoE heal will try to find allied creatures to heal within it’s activation area.

### Temporary stat changes: 
stats should be capable of being altered for an arbitrary amount of time and then have them return to normal. 

### World affecting skills: 
an ability could potentially need access to the world in order to do something. Like an ability that causes the ground to become impassable.  

### Arbitrary conditional effects: 
some effects may need access to arbitrary data in order to perform their effect. An ability could cause an status effect that deals damage per distance traveled by the target. This means that the ability would need to constantly monitor the target’s position changes. Some effects may simply have a different appearance during certain times of the day or in certain environments, etc.

### Override certain mechanics: 
abilities may need to prevent and replace certain mechanics from characters, this could be done by making certain effects like dealing damage be stored in a variable, and replacing said Callable with a different function (the getter would always return the default Callable if it the replacement where to become invalid unexpectedly)
Main way would be to use status effects and have characters take them into account for certain methods (for example, have health check if it has a defense boost before reducing damage). This can be slow and hard to scale for complex abilities, however
Another way is to have abilities simply pass a Resource with a bunch of information on it’s effects instead of directly affecting the target. This means that abilities simply construct the Resource (with things like the amount of damage dealt and whatnot) which the target reads and applies on themselves.

## Passive ability examples
Keep in mind that all mentions of “mana” refer to a resource of sorts. Not necessarily actual magical mana

### Mana shield: 
when the user takes damage, a percentage of the damage is reduced from the user’s mana instead.   

### Berserk: 
attack speed increases as health decreases

### Mana steal: 
gain mana/energy when using abilities that don’t cost mana

### Protection: 
allies redirect part of their damage to the user which is then reduced (perfect for a summoner type character that can guarantee having allies)

### First strike:
attacks against targets at full health deal extra damage

### Evasive:
when not attacking, all damage is reduced.

### Opportunist: 
enemies that are not currently attacking you take increased damage from you (only once every X seconds, cooldown is separate per target).

### Power grip: 
two handed weapons can be wielded in one hand

### Doom bringer: 
all attacks deal less damage, but deal an extra damage over time which totals to more than the original amount

### Tackle: 
pushes the target away

### Ghost cuts: 
basic attack’s hitboxes do not disappear upon attack completion, instead they linger for a certain amount of time, only a limited amount of these can exist at a time

## Active ability examples
### Seeking shards: 
spawn a group of projectiles, that seek and hit the nearest enemy, cannot choose the target

### Empower: 
next attack deals extra damage (for use during combat downtime, interrupted by attack actions if done before it finishes) 

### Blind: 
target becomes unable to target non-allies for a duration (requires denying the target from acquiring specific targets)

### Equalize:
reduces target health based on the user’s missing health

### Entrench: 
reduces movement speed, but raises defense

### Magic circle: 
sets a trap that explodes if a hostile steps on it
  
