A **`Person`** can be one of the most complicated construct in a game (or they can be real dolts). A **`Person`** is capable of carrying out complicated conversations, holding objects, killing other people, and there's actually a [built-in feature](www.tads.org/t3doc/doc/libref/object/FollowAction.html) which allows them to creep around behind you and follow you into town and stuff. 

**`Person`** inherits from **`Actor`**, and therefore, its `template`, which I have reproduced here (from [en_us.h](www.tads.org/t3doc/doc/libref/source/en_us.h.html#94)) for convenience. 

```c
/*
 *   For actors, we generally override the npcDesc or pcDesc rather than the
 *   base desc.  For the standard templates, set the npcDesc, since most
 *   actors are NPC's rather than the player character.  
 */
Actor template 'vocabWords' 'name' @location? "npcDesc";
```

Which I have redefined in [macros.h][] for anyone who wishes to put fewer properties in the template than the above template allows, which I have also pasted below.

```c
/** `Person` : **`template`**
 *
 * Reorganizes the usual `Person` `template`
 **/
Person template 'name' @location? "desc";
```

Whether or not you use `templates` is up to you, however it does touch on what the most common properties of a **`Person`** are:
- `name` is an override property, inherited from **`Thing`**. It does what usual names do.
- `vocabWords` is either a usual **`regex`** or some sort of knockoff, but in most use cases, you don't really need to be using full negative lookbehinds and capturing groups and whatnot when trying to name someone. Anyways, if an input string matches this, then the interpreter knows that this instance of a **`Person`** is the subject.
- `@location` is a special syntax, which allows you to place a definition of a person in a room by using `@name_of_room`. Of course, when using `location` as a regular property, the `@` should be omitted. I would strongly recommend against using the `+` syntax for placing people or items into the game, as they tend to move. It's also cluttery and weird. I would only use `+` for things that can't move, like scenery or help topics, etc.
- `desc` is the description of a **`Person`**. People tend to be significant, and so S&P is to use `specialDesc` instead, so that a person's description is printed along with a room's description when entering or looking around a room.

All of these properties can be put after the Person's instance name and type declarations, as seen in the example definition below.

```c
/** `person_example` : **`Person`**
 *
 * This is a basic setup for a person.
 **/
person_example : Person 'John Cena' @dh_entrance
"This is the description of this person. " {


    /** `initSpecialDesc`
     *
     * This is a special kind of description that prints with
     * the `Room`'s description, in most cases it's only used
     * once, or until the user does something to this object,
     * and then setting `isInInitState` to `null` keeps it
     * from printing after that.
     **/
    initSpecialDesc {


        /** `isInInitState`
         *
         * Setting this to `null` once it's been run indicates
         * that the user has seen/read this description. While
         * this is usually an automatic behavior, sometimes it
         * is adventageous to have manual control over this.
         **/
        isInInitState = null;
        "This is the first time you're seeing this person.
        This message will not be displayed again. ";
    }


    /** `specialDesc`
     *
     * This property also prints with the room, but does so
     * persistently, unlike `initSpecialDesc`, which is only
     * evaluated until `isInInitState` is set to `null`. This
     * evaluates the associated list, `ben_scott_list`, and
     * will print a "random"-ish element from that list (the
     * precise nature of what it will do is described below).
     **/
    specialDesc { person_example_list.doScript(); }


    /** `vocabWords`
     *
     * This pseudo-regex pattern is what allows users to type 
     * something similar to either **examine cool kid** or 
     * **look at ben scott**, and since `ben_scott` matches
     * `/cool kid/`, these two seemingly disparate commands 
     * have the same effect.
     **/
    vocabWords = 'person/man/that guy/him';
}

/** `ShuffledEventList`
 *
 * These are pretty useful: they iterate through the first list
 * in the `template` in order, and then run any of the elements
 * in the second list chaotically, i.e., with no element played
 * twice in a row. Again, the weird syntax is the result of a
 * pretty useful `template`.
 **/
person_example_list : ShuffledEventList
    ['These descriptions will be printed in sequence.',
     'One after the other, linearly.']
    ['These will not appear linearly.',
     'These will appear in an almost random order.',
     'This will only happen after the first list of descriptions is exhausted.',
     'This format is suprisingly useful when trying to write complicated events and interactions, as it lends a sense of randomness to the game.',
     'Being that this is "Shuffled" not "Random", and given the nature of these games, it will not print the same element twice in a row. This makes things more believeable for the reader.'];

```

The above uses the `template` defined in [macros.h], but use whichever you please.
Also making an appearance is the **`ShuffledEventList`**, which is an invaluable resource when trying to print dynamic, believable output from NPCs.

[macros.h]: <https://github.com/evan-erdos/cmu-adv/blob/master/src/macros.h>