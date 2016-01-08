TADS3 is a pretty sloppy language. 

Prose written into code like this is inherently unreadable, and TADS3 shouldn't be blamed for that. However, the TADS3 language has some fairly nasty JavaScript-esque pitfalls, stemming from its informally-specified, implicit syntax: semicolons are optional in some contexts, templates allow properties to be strung together after object definitions, and function call parens are optional if there are no arguments.

The TADS3 syntax exacerbates the mess inherent in this sort of code-prose, and a more rigid formatting convention should help to curtail the negative effects.

A few guidelines:

- Don't use the `+` syntax for things that move, or even for things which are static in the game, but are prone to being moved about in the code. The `+` syntax assigns the `location` property, effectively attaching it to whatever comes before it in the source. 

- Use the full scope block `{}` style for object definitions unless there are no properties, and you're just using the template. The weird semicolon-terminated blocks might even rely on whitespace, I don't know. They're weird and confusing. The `{}` style looks much more like the code we all know and love.

- Don't do weird things with the `modify` keyword. Some uses of `modify` are fine, like adding verbs to the **`Thing`** class. Other times, it's just silly and confusing, because your version of the builtin classes will be different than the ones in the docs.

- Use `template`s sparingly. They're nice for very common objects like **`Room`**s and **`Actor`**s, but become confusing very quickly, especially when there are many properties of the same type next to each other in the `template`. You'll spend more time wondering if the first single quoted string in the template was `vocabWords` or `name` than it would take to just write it out without the `template`.

- Except for really short properties, most templated properties belong on their own line, as the list of inherited classes can become quite long, or the `vocabWords` might be pretty complex. These things usually warrant their own lines anyways. The example at the bottom is a good example of this.

- Use triple-quoted string literals for anything longer than a few lines, or for anything which has a lot of markup or escape characters. This is perhaps the most specific / important guideline, as it has pretty significant effects on the readability and the cleanliness of the code and the prose. 

First, an anti-example.

```coffee
room : Room, RandomFiringScript, WhateverElse 'Harold\'s Dorm' 'the dorm room'
"It's a standard-issue dwelling: there's random furniture crammed into all sorts 
of odd angles, and the effects of a roommate you haven't seen in months, not 
including his wallet, unfortunately.\bWhen you look at this room, you exclaim, 
<q>Wow, I live here!<q> "
    out = root_door_0
    west asExit(out)
;
```

The above is pretty sloppy. While **`Room`** probably should not inherit from **`RandomFiringScript`**, you get the idea. Inherited class lists can get long, and so can properties. Also, the semicolon-as-block-termination is just weird. It's ok in cases where the whole object definition is templates, e.g.,

```coffee
+ drafting_table : Surface, Fixture 'desk/desks/table/surface' 'desk'
"You've been using this old-style drafting table as a desk for as long as 
you've needed a desk. It's edged with a dented but sturdy aluminum frame. 
It has a hefty steel pivot, its arc stretching 135° or more. Four 
triangularly trussed legs extend to spherical rubber feet which match 
perfectly your dented floor.";
```

The desk has no other properties, and this looks OK with the semicolon.

Even if a description doesn't have characters it needs to escape, the triple-quoted syntax allows them to have line breaks and cleaner formatting, so I prefer them in almost every case. The triple-quotes also makes the prose aesthetically cleaner, as all writing is on it's own line, free of code syntax, and also spaced out by a line on both sides by the triple quotes. The below code is much more readable and manageable, IMO.


```coffee
room : Room, RandomFiringScript, WhateverElse
'''Harold\'s Dorm''' 'the dorm room'
"""
It's a standard-issue dwelling: there's random furniture crammed 
into all sorts of odd angles, and the effects of a roommate you 
haven't seen in months, not including his wallet, unfortunately.

When you look at this room, you exclaim, "Wow, I live here!" 
""" {
    out = root_door_0;
    west asExit(out);
}

+ drafting_table : Surface, Fixture
'desk/desks/table/surface' 'desk'
"""
You've been using this old-style drafting table as a desk for as
long as you've needed a desk. It's edged with a dented but sturdy 
aluminum frame. It has a hefty steel pivot, its arc stretching 
135° or more. Four triangularly trussed legs extend to spherical 
rubber feet which match perfectly your dented floor.
""";
```

Do note that I broke up the text with line breaks, but that's just because the github code formatter doesn't wrap lines. Tads does, and you shouldn't wrap things to a certain width unless you want it to show up like that in the game. Otherwise, the interpreter will do this for you.



