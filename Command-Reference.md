 - [take](#take)
 - [go](#go)
 - [equip](#equip)
 - [wield](#wield)
 - [wear](#wear)
 - [examine](#examine)
 - [inspect](#inspect)
 - [look](#look)
 - [search](#search)
 - [strike](#strike)
 - [attack](#attack)
 - [flee](#flee)

####<a name="take">`take <item>` (_Explore only_)</a>####

Take an object from the environment and put it in your bag.

        > take dagger
        You take the Dagger.

The `take` command accepts the `from` keyword, which changes the container you
are taking the item from.

        > take dagger from here
        You take the Dagger.
        > take gold coin from the area
        You take the Gold Coin.

If the `from` keyword is not given then `take` will assume you are trying to
`take` an item from the active container, which is the area by default but may
be changed by certain commands e.g. `search`.

####<a name="go">`go <direction>` (_Explore only_)</a>####
The `go` command allows you to move around the map, and requires a cardinal
direction after it. If the path in that direction isn't blocked, you'll go
that way.

        > go north
        > go east
        > go s

You don't have to write out `north` or `west` every time either, you can use the
shorthand directions `n`, `e`, `s`, and `w`.

####<a name="equip">`equip <item>`</a>####
The behaviour of the `equip` command depends on the target, which should be an
item in your possession. If the target is a weapon then this command acts like
`wield`, if it is armor then this command acts like `wear`, and if it is just an
item then this command acts like `examine`.

        > equip dagger
        You wield the Dagger.

####<a name="wield">`wield <weapon>`</a>####
The `wield` command puts away your current weapon and draws the new one.
If the weapon is not a weapon but another type of item, this command is a
synonym for `equip`.

        > wield dagger
        You wield the Dagger.

####<a name="wear">`wear <armor>`</a>####
The `wear` command removes your currently worn armor and puts on the new set.
If the armor is not armor but instead another type of item, this command is a
synonym for `equip`.

        > wear leather armor
        You put on the Leather Armor

####<a name="examine">`examine <item>`</a>####
Examines the specified item and displays a short description of it.

        > examine dagger
        A small blade, probably made of iron. Keep the sharp end away from your body.

####<a name="inspect">`inspect <item>`</a>####
A synonym for `examine`.

####<a name="look">`look` (_Explore only_)</a>####
The `look` command gives a description of the area around you, and lists the
`doors` and `creatures` nearby. This command is run automatically when you first
enter an area.

        > look
        You are in a meadow surrounded by trees.
        There is a Cave to the North here.

If the `at` keyword is given then `look` will act like `examine`, providing a
description of the target.

        > look at dagger
        A small blade, probably made of iron. Keep the sharp end away from your body.

If the target is `my surroundings` or `the area` then `look` will act in
the same way as if it had no target at all.

####<a name="search">`search <container>` (_Explore only_)</a>####
Searches the specified container for items, and lists what you find. If a
container is not given then your immediate vicinity - items that are lying
around and not in barrels or hidden away - is searched instead.

        > search
        There is a Gold Coin, and a Dagger here.
        > search my bag
        There is nothing here.

Note that `search` does not pick up the items, you must use `take` for that.
Also note that `search` changes the active container, so that any `take`
commands issued after a `search` and up to another container change will assume
you are trying to `take` an item from that container.

####<a name="strike">`strike` (_Combat only_)</a>####
Attack your current foe. `wield`ing a weapon will increase the amount of damage
you do. You are not guaranteed to hit, there is a small chance that your enemy
will evade the attack. See the section on combat for more information.

        ~ strike
        The Rat evades your attack.
        The Rat strikes you for 1 damage.
        ~ strike
        You strike the Rat for 2 damage.
        The Rat dies.

####<a name="attack">`attack` (_Combat only_)</a>####
Synonym for `strike`.

####<a name="flee">`flee` (_Combat only_)</a>####
Attempt to run away from the creature you're fighting. Escape is not guaranteed,
and the likelihood of escape is essentially proportional to the difference in
your and your enemy's agility. The faster you are relative to them the easier
it will be for you to escape.

        ~ flee
        The enemy blocks the way!
        The Rat strikes you for 1 damage.
        ~ flee
        You flee South through the Opening!

In the heat of the battle you can't be picky about your escape direction; a
successful escape will move you through a random exit. If there's
nowhere to go, you won't be able to escape at all and you'll waste an action,
so be careful!