All new functions at this point in time are declared in the `PAPER_SKSEFunctions` global script. This means that, in order to access them in your scripts, you may write the following `import` statement:

```papyrus
import PAPER_SKSEFunctions
```

## Table of Contents
* [Resources](#resources)
* [Other](#other)

## Resources

The following functions are related to resources (e.g. files for meshes, textures, animations, and so on), and checking whether or not they exist.

---

```papyrus
bool Function ResourceExists(String asResourcePath) global native
```

- This function can be used to determine whether or not a resource with a given path (`asResourcePath`) exists.
- Should work for loose files as well as files in BSA archives.
- Provided path should be relative to `<Skyrim installation directory>/Data/`. 
- May be useful for determining whether or not the user has meshes/textures from certain mods (e.g., armor/clothing/weapon mods) installed, even if their plugins (esp/esl/esm files) are not active (or they do not come with any).
- Included as of version 1.0.0.

**Example 1:** in the following example, the condition should always be satisfied, since the file that we check for is included in one of the BSA archives of the base game. Any user should have this installed.

```papyrus
if (ResourceExists("meshes/Magic/ParalyzeTargetFX.nif"))
    ; This should always run!
endIf
```

**Example 2:** in the following, where we add an extra slash in front of the path, the condition will generally not be satisfied. However, it appears that such paths (with the extra slash prepended) *do in fact work for loose files*, but not for files in BSA archives. So, if a user happens to have unpacked the BSA archive (or installed a mod with a loose file that overrides this one), the condition would be satisfied.

```papyrus
if (ResourceExists("/meshes/Magic/ParalyzeTargetFX.nif"))
    ; This may or may not run depending on whether the file exists as loose file.
endIf
```

## Other

The following functions are miscellaneous functions that do not fit into any of the particular categories used above.

---

```papyrus
int[] Function GetPaperVersion() global native
```

- This function returns an array with three entries, representing the currently-loaded version of the PAPER plugin.
  - The first entry is the MAJOR version, the second MINOR, and the third PATCH.
- May be used to check whether the user has a correct version installed if your mod requires a certain minimum version.
- Included as of version 1.0.0.