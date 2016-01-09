I had a hard time figuring out exactly what defined the `vocabWords` property, and for a long time, I just thought of it as a weird regex knockoff. 

This is not the case, it has a very specific structure. From [en_us.t][]:

[en_us.t]: <http://www.tads.org/t3doc/doc/libref/source/en_us.t.html#373>

>The vocabulary initializer string for the object - this string can be initialized (most conveniently via a template) to a string of this format:
>
>`'adj adj adj noun/noun/noun*plural plural plural'`
>
>The noun part of the string can be a hyphen, '-', in which case it means that the string doesn't specify a noun or plural at all. 
>This can be useful when nouns and plurals are all inherited from base classes, and only adjectives are to be specified. (In fact, any word that consists of a single hyphen will be ignored, but this is generally only useful for the adjective-only case.)

Wow! Who knew! Also:

> You can use the special wildcard `#` to match any numeric adjective.  
>This only works as a wildcard when it stands alone, so a string like `"7#"` is matched as that literal string, not as a wildcard.  
>If you want to use a pound sign as a literal adjective, just put it in double quotes, e.g., `"#"`.
>
> If you want to match any string for a noun and/or adjective...add the property value noun=`'*'` to the object.

Additionally, we have this little nugget of wisdom from the [TADS 3 Tour Guide][]:

[TADS 3 Tour Guide]: <http://www.tads.org/t3doc/doc/tourguide/vocabwords.htm>

>In this definition the format of the `vocabWords` property defined through the `template` is: 
>
>`'(weakToken) adjective noun/noun*plural'`
>
> A weak token is a word that may be included among the words used to identify an object, but which is not sufficient to do so by itself.

To review:

- `'(word)'` when in parens, indicates a `weakToken`, which can be used to disambiguate, but not specify an item.
- adjectives come first, and are whitespace-separated, e.g., usually one space between each
- nouns come next, and are `/` backslash separated
- after the `*` come the plural forms, which are again whitespace-separated
- using `*` in any other context means it is a wildcard, and can match anything

Is it silly? That's a matter of opinion. Would straight regexes be better? Who knows. For now, this is the way to write `vocabWords` in TADS 3.