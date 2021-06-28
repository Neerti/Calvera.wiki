This is a collection of requirements that code submitted to Calvera must follow in order to be accepted. Failing to follow these requirements may result in being asked to change your code.

Code that already exists in the repo may actually not be compliant with these rules. It's strongly encouraged to fix that while editing that code.

# Acknowledgements
Writing this was helped by looking at a number of other codebases' standards.
* https://github.com/PolarisSS13/Polaris/wiki/Code-Standards
* https://github.com/NTStation/NTstation13/wiki/Code-Standards
* https://github.com/NebulaSS13/Nebula/blob/dev/CONTRIBUTING.md
* https://github.com/tgstation/tgstation/blob/master/.github/CONTRIBUTING.md

# Mapping
### TGM Map Format Is Required
All map files submitted to the repo must be in TGM format. This is to cut down on diff size and reduce the odds of map merge conflicts.
Maps already in the repo may not already be TGM, but should be converted to TGM if modified.

[StrongDMM](https://github.com/SpaiR/StrongDMM) is the preferred way to edit maps, as it can save in TGM. You should configure it to always save in TGM, to be sure.

Dreammaker can still open map files saved in TGM format, but it can only save in native format.

# Code

## Type Paths
### Paths Must Be Absolute
An 'absolute' path define is one that has the whole path in one line, for example,
```
/mob/living
    var/is_foo = FALSE

/mob/living/foo
    is_foo = TRUE
    var/bar = TRUE
```

A 'relative' path define is one that has the path split between different lines, for example, 
```
/mob
    /living
        var/is_foo = FALSE

        /foo
            is_foo = TRUE
            var/bar = TRUE
```

All typepath definitions are required to be absolute. Some really old code may still exist in relative form. They should be converted to absolute when feasible.

## Indentation
All `.dm` code must be indented using tabs, and not spaces.

## Operators
### Do Not Use Colon (`:`) Operator
The colon operator `:` acts similar to `.`, as both are used to access variables on an object. The big difference is that `.` requires that the object actually has the variable. The compiler knows whether or not the object has the variable by having the object be typecasted. The `:` operator, on the other hand, does not require that the object actually has the var, and instead has the compiler 'trust' you that you know what you're doing.

**Using `:` is disallowed**, as it deliberately lacks the compile-time checks of `.`, and thus changes to the code could cause errors that are unlikely to be caught until after something breaks. Accessing a variable on an object must use the `.` operator, which means you will need to typecast the object.

Note that using `.` can still cause issues. There are a few situations where `.` acts more like `:`, such as doing `var/foo = list_instance[1].bar`. The linter will warn you if you do that.

The compiler also cannot protect you if you typecast a variable to a specific object type, but then put an unrelated object in it instead.

## Prefer `/image` Over `/icon`
`/image` is more efficient and should generally be used in place of `/icon` whenever possible. The reason for it being more efficient is that new `/icon`s have to be sent to every client's resource cache, causing significant network overhead.

## Do Not Use `goto`

## Prefer Constants Over Magic Numbers/Bare Strings
'Magic Number' refers to "Unique values with unexplained meaning or multiple occurrences which could (preferably) be replaced with named constants", according to [Wikipedia](https://en.wikipedia.org/wiki/Magic_number_(programming)).

'Bare String' refers to using a string as a literal, especially when used to compare values or otherwise in a logic context, such as inside an if statement (`if(foo == "bar")`) statement, or an associative list index (`var/foo = assoc_list["bar"]`).

In both cases, using a constant value instead of a number or string literal is better. Generally, using a `#define` is the best way to accomplish that, as it allows for giving context, and protects from typos.

## String Formatting
The BYOND text macros for color (e.g. `"\red Foo"`) are deprecated. Use span classes instead (like `"<span class='danger'>Foo</span>"`.

You can use helper macros like `SPAN_DANGER()` to reduce typing, like `SPAN_DANGER("Foo")`

## Message Outputting
The traditional way to display a message of text to a player is with `mob_ref << "Blah blah."`.

This is however outdated, and now it is much more preferred to use `to_chat(mob_ref, "Blah blah.")` instead, which will accomplish what the old way did but allow for future functionality by redirecting most output to a common proc.

## Setting `loc`
Unless you have a really good reason, you should never directly set `loc`, like this:
```
var/turf/foo = locate(50, 50, 1)
if(foo)
    bar.loc = foo
```
You should avoid setting an atom's loc variable as a means of teleporting it somewhere else. The reason for this is that setting loc directly does not inform the atom that it moved, or that if the atom was inside something, that it is now outside it, which can cause things to break.

Instead, use the forceMove() proc, which will unconditionally move the atom to where you want it to go but also tell everything that it has moved. Here is a better way to teleport objects.
```
var/turf/foo = locate(50, 50, 1)
if(foo)
    bar.forceMove(foo)
```

# Style
These are more subjective compared to the above requirements.

## Casing
The three most common casings in the code is camelCase, PascalCase, and underscore_delimiter_case.

underscore_delimiter_case is the preferred casing to use in a `.dm` file, however all three are accepted.

### Variable Names
Object members (aka variables attached to objects) should be cased with `underscore_delimiter_case`, for example, `var/foo = "bar"`, and not `var/Foo` or `var/FOO`.

Temporary variables in local scope can be capitalized, and oftentimes consists of one or two letters that abbreviate the casted typepath. Commonly used examples are `var/atom/A`, `var/mob/M`, `var/atom/movable/AM`, and `var/mob/living/carbon/human/H`.

### Proc/Verb Names


### Typepaths
Typepaths should be all lowercase, e.g. `/mob/living/foo`, and not `/mob/living/Foo`

### Pre-Processor Macros
Macros (aka `#define`s) should be in all uppercase.

### Object Names
The string inside of `name` on all `/atom`s should generally be in all lowercase, e.g. `"floor"`, `"steel table"`, and `"emergency softsuit"`.
Exceptions include:
* The `/atom` in question is a `/mob` with an actual name, like `"Ian"`, which in that case, the name should be capitalized. 'Generic' mobs without a proper name should still use lowercase for their name string (like `"space carp"`).
* Area names can be capitalized, such as `"Kitchen"`. The `\improper` text macro should precede the name.
* Airlocks can have capitalized names if they describe where the airlock goes, e.g. `"Bridge"`. The `\improper` text macro should precede the name.



