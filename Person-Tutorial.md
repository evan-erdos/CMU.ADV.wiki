A **`Person`** can be one of the most complicated construct in a game (or they can be real dolts). A **`Person`** is capable of carrying out complicated conversations, holding objects, killing other people, and there's actually a [built-in feature](www.tads.org/t3doc/doc/libref/object/FollowAction.html) which allows them to creep around behind you and follow you into town and stuff. 

**`Person`** inherits from **`Actor`**, and therefore, its `template`, which I have reproduced here (from [en_us.h](www.tads.org/t3doc/doc/libref/source/en_us.h.html#94) for convenience. 

```c
/*
 *   For actors, we generally override the npcDesc or pcDesc rather than the
 *   base desc.  For the standard templates, set the npcDesc, since most
 *   actors are NPC's rather than the player character.  
 */
Actor template 'vocabWords' 'name' @location? "npcDesc";
```
