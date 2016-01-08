TADS 3 has two ways for objects to delimit scopes, inside which we usually declare properties and functions. 

The more implicit style is as such:

```coffee
my_object : SomeKindOfObject 'templatedProperty'
"Long description that should have triple-quotes."
    property_0 = true
    has_player_seen_this_thing = null
    times_seen = 4
;
```

I personally find this to be confusing and error prone, and it also bears no resemblance to any other programming language, so I almost universally prefer the braced style:

```coffee
my_object : SomeKindOfObject 'templatedProperty'
"""
Long description, formatted nicely.
""" {
    property_0 = true;
    has_player_seen_this_thing = null;
    times_seen = 4;
}
```

There is one case in which the delimiting semicolon `;` looks nice. When you define an object, and you don't need to define any properties, or they are all covered by the `template`, then you can write a definition as such:

```coffee
my_object : SomeKindOfObject 'templatedProperty'
"Long description, formatted acceptably, given the circumstance.";
```
