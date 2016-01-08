**`Room`**s are an integral part of any text adventure, as they are the setting's primary building blocks. Many aspects of a game's atmosphere and environment can be conveyed through their descriptions, and many of the interactions that occur during play are mediated through rooms in some way or another. Also, the size of a room is (typically) the standard distance that a user can see, as things outside the room are not (usually) visible.

Like many other common object definitions, **`Room`** has a `template`, which I have reproduced below (from [en_us.h](www.tads.org/t3doc/doc/libref/source/en_us.h.html#87)) for convenience.

```c
/*
 *   For rooms, we normally have no vocabulary words, but we do have a name
 *   and description, and optionally a "destination name" to use to describe
 *   connectors from adjoining rooms.  
 */
Room template 'roomName' 'destName'? 'name'? "desc"?;
```

Whether or not you use `template`s is up to you, however it does touch on what the most common properties of a **`Room`** are:
- `roomName` is the full title of the room, printed in the `banner`.
- `destName` is what is printed when referring to the room from elsewhere. 
- `name` is the printed name of the room, which, if not specified, is just a lowercase `roomName`.
- `desc` is an override of the same `desc` property that every other **`Thing`** has.


All of these properties can be put after the room's instance name and type declarations, as seen in the example room definition below.

```c
/** `room_example` : **`Room`**
 *
 * This is a basic setup for a room. It isn't connected to
 * anything yet, as the directions have been commented out to
 * prevent it from screwing with the real rooms elsewhere in
 * the build.
 **/
room_example : Room 
'Room Example' 'that room over there'
"""
This is definitely a room, with all of the usual... room 
trimmings. Rooms typically have longer descriptions than most
other objects, and as a convention, they should be triple-
quoted, unless they're really short.
""" {

    north = room_that_is_north_from_here; // north!
    south = the_south; // south of here!
    se = another_room_southeast; // southeast of here!
    down = weird_ladder; // down the hatch!
}

/** `weird_ladder` : **`SecretDoor`**
 *
 * This is an example of a nested object which uses the `+`
 * syntax to put this object in the room.
 **/
+ weird_ladder : Lockable, SecretDoor
'(metal) grate/grating/hatch' 'metal grating'
"""
A metal grating is set in the ground here, as well. 
An inscription on the handle reads, "Big Joe's Grate LLC".
""";
```

Some best practices for rooms include using one line each if the `roomName`, `destName`, etc., are extremely long for some reason. I would also maybe not have full-on doc comments for insignificant rooms, or for "weird ladders", they're just here as examples for the sorts of documentation comments you might feel like putting on really important things. 

Room descriptions, however, should almost always be triple quoted. It's much cleaner, easier to read, and also removes the need for any character escaping, and you don't need to use `\n` either.

For a more in-depth study on **`Room`**s, I recommend some of the tutorials which can be found on the [TADS 3 Bookshelf](www.tads.org/t3doc/doc/index.htm), particularly the [Tour Guide](http://www.tads.org/t3doc/doc/tourguide/index.html) for the usual programmer, and the [Reference Manual](http://www.tads.org/t3doc/doc/libref/) for the *real* programmers.