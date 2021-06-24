This page was ported from Polaris (https://github.com/PolarisSS13/Polaris/wiki/Code-Standards) and then adapted.
The original genesis for this is the standards page for NTstation (https://github.com/NTStation/NTstation13)

## Mapping
### Map Format
All map files submitted to the repo must be in TGM format. This is to cut down on diff size and reduce the odds of map merge conflicts.
Maps already in the repo may not already be TGM, but should be converted to TGM if modified.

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