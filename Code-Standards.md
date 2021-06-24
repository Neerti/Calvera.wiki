This page was ported from Polaris (https://github.com/PolarisSS13/Polaris/wiki/Code-Standards) and then adapted.
The original genesis for this is the standards page for NTstation (https://github.com/NTStation/NTstation13)

This is a collection of requirements that code submitted to Calvera must follow in order to be accepted. Failing to follow these requirements may result in being asked to change your code.

Code that already exists in the repo may actually not be compliant with these rules. It's strongly encouraged to fix that while editing that code.

## Mapping
### Map Format
All map files submitted to the repo must be in TGM format. This is to cut down on diff size and reduce the odds of map merge conflicts.
Maps already in the repo may not already be TGM, but should be converted to TGM if modified.

[StrongDMM](https://github.com/SpaiR/StrongDMM) can open and save in both native and TGM format. Dreammaker can open both TGM and native, but can only save in native.

## Type Paths
### Absolute vs Relative Path Definitions
An 'absolute' path define is one that has the whole path in one line, for example,
```
/mob/living
    var/foo = FALSE

/mob/living/foo
    foo = TRUE
    var/bar = TRUE
```

A 'relative' path define is one that has the path split between different lines, for example, 
```
/mob
    /living
        var/foo = FALSE

        /foo
            foo = TRUE
            var/bar = TRUE
```

All typepath definitions are required to be absolute. Some really old code may still exist in relative form. They should be converted to absolute when feasible.

## Operators
### Do Not Use Colon (`:`) Operator
The colon operator `:` acts similar to `.`, as both are used to access variables on an object. The big difference is that `.` requires that the object actually has the variable. The compiler knows whether or not the object has the variable by having the object be typecasted. The `:` operator, on the other hand, does not require that the object actually has the var, and instead has the compiler 'trust' you that you know what you're doing.

Using `:` is disallowed, as it deliberately lacks the compile-time checks of `.`, and thus changes to the code could cause errors that are unlikely to be caught until after something breaks. Accessing a variable on an object must use the `.` operator, which means you will need to typecast the object.

Note that using `.` can still cause issues. There are a few situations where `.` acts more like `:`, such as doing `var/foo = list_instance[1].bar`. The linter will warn you if you do that.