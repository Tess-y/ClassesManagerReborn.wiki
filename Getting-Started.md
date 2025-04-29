For this guide we will be using the [Juggernaut Class from the FFC port](https://github.com/Tess-y/FFC_Port/tree/6fc12b2e14b27d86912f652c91708bdc75a310f8/Cards/Juggernaut) as an example

# Understanding the class structure
A basic class consists of an entry point which serves as the first card a player must take to spec into that class, and some number of class specific cards that are locked behind the entry point card.

Juggernaut has the main card of "Juggernaut" which when taken gives access to draw "Conditioning", "Size Matters", and "Armor Plating"
```mermaid
graph TD;
Juggernaut-->id1([Conditioning]);
Juggernaut-->id2([Size Matters]);
Juggernaut-->id3([Armor Plating]);
```

<sub>Note: more complicated classes may contain "Sub-Class" cards; which act like nested entry points allowing players to choose a specialization within their selected class. </sub>

# Defining a class

In order for CMR to handle your class you need to register all of the class cards to it. This is done by implementing a `ClassHandler` for your class.

<sub>Note: you will need some way to reference the `CardInfo`s of your class cards in order to register them.</sub>

Juggurnaut's ClassHandler looks like this
```C#
    public class JuggernautClass : ClassHandler
    {
        internal static string name = "Juggernaut";

        public override IEnumerator Init()
        {
            UnityEngine.Debug.Log("Regestering: " + name);
            while (!(Juggernaut.Card && Conditioning.Card && SizeMatters.Card && ArmorPlating.Card)) yield return null;
            ClassesRegistry.Register(Juggernaut.Card, CardType.Entry);
            ClassesRegistry.Register(Conditioning.Card, CardType.Card, Juggernaut.Card);
            ClassesRegistry.Register(SizeMatters.Card, CardType.Card, Juggernaut.Card);
            ClassesRegistry.Register(ArmorPlating.Card, CardType.Card, Juggernaut.Card);
        }
    }
```

Braking it down, the `name` string is added just as a convenient way for PFFC to keep track of the class name, and is not actually needed for anything as far as CMR is concerned.

The `Init` function is called automatically by CMR when it is ready to start registering class cards.
* The `while` loop at the start of the function exists to ensure that the class cards are actually built before trying to register them. *(It is best practice to do this to ensure no errors occur in the registration of your class)*
* The next line informs the manager that "Juggernaut" is an entry point to a class.
* The following 3 lines tell it that the cards "Conditioning", "Size Matters", and "Armor Plating" are each normal class cards that require "Juggernaut" in order to see.

<sub>We will go into detail about how the registration function works in the next section</sub>

Once you have implemented the `ClassHandler`, that is all you have to do. As long as your mod depends on CMR by adding `[BepInDependency("root.classes.manager.reborn")]` as an attribute on your `BaseUnityPlugin`, CMR will find and instantiate any `ClassHandler`s your mod defines.

# The `ClassesRegistry`
The `ClassesRegistry` is the class that keeps track of all cards registered to CMR. While it is a complex and powerful tool, this guide will only cover the basics of how to use it.

### Card types
The `CardType` enum is a list of flags to give extra information about the nature of a card.
* `Entry` is used to indicate that the card is an entry point to a class <sub>Note: under normal gameplay a player can have only 1 class.</sub>
* `SubClass` is used to indicate that a card is an entry point to a sub class <sub>Note: just like classes, a player can only have 1 sub class</sub>
* `Branch`, much like SubClass, should be used to indicate that taking the card locks the player out of certain other cards *(often other branches)* <sub>Note: unlike SubClass this has no programmatic meaning by default and you must add the blacklist yourself</sub>
* `Gate` is used to indicate that other cards are locked behind this card, but taking it does not lock the player out of any other cards
* `Card` is used simply to indicate that the card is a normal class card that has no other cards locked behind it
* `NonClassCard` is used to flag to the manager *(and other mods)* that this card is not actually a class card and is using CMR simply for the purposes of forming a "tech tree" style requirement chain <sub>Note: this flag will disable the blacklisting functionality of `Entry` and `SubClass` for this card if either of those flags are also present<sub>

<sub>Note: while only the flags `Entry`, `SubClass`, and `NonClassCard` have strict programmatic meaning; you should still use the appropriate flags when registering your cards so that other mods interfacing with CMR can understand the nature of your cards.</sub>

### The `Register` function
The basic form of the `Register` function takes 2-4 parameters.
* A `CardInfo` that indicates which card is actually being registered
* A set of `CardType` flags to indicate the nature of the card
* Optionally, the `CardInfo` of the card that is a prerequisite of the card <sub> Note: this should only not be set for cards with the `Entry` flag </sub>
* Optionally, an `int` indicating the maximum number of copies of the card the player can have <sub> Note: this is forcibly set to 1 if the card has `AllowMultiple` set to false</sub>

After registering the card, a `ClassObject` is returned. This allows you to provide and edit extra information about the card.

### The `ClassObject`

The `ClassObject` class is a wrapper for a normal `CardInfo` that holds all of the extra data CMR needs to function, as well as extra functions for providing additional information to the manager.

The primary use-cases for the end user are the Blacklist and Whitelist functions. These are generally only needed for `Branch` type cards and are currently ignored for all `NonClassCard` type cards.

Adding cards to the Blacklist of a `ClassObject` locks the player out of having that class card if they already have any cards on the list.

Adding cards to the Whitelist of a `ClassObject` will lock the player out of having that class card if thy already have *any* class cards **not** contained on the list.

# The `ClassNameMono`
Finally in order to give a visual indication to the player that your card is part of a class, the `ClassNameMono` should be added to all of your class cards.

The `className` field on it indicates the name of the class that the card is part of. If the card is an entry point to a class, the `className` should be left as the default value of "Class"

The mono also adds functionality to change the colours of the top corners of cards that are entry points or sub classes. This is used to further communicate to the player the nature of the card. While you can edit these colours *(or outright disable the colour change)*, it is best practice to leave them as they are.