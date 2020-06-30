While HarmonyX attempts to be mostly binary compatible with Harmony 2, there are some differences between how the two operate.  
This document attempts to list all possible differences that are relevant to a developer coming from Harmony and wishing to use HarmonyX. 
Along with that, the document provides rationale for each of the changes.

**Note that these are not bugs! All items listed here are intentional changes from original Harmony API!**  
If some difference is not listed here, it can be a bug, in which case please report it.

### All prefix patchers are always run even if original method is skipped
#### Description

When applying multiple prefix patches on the same method, cancelling running a prefix will not cancel running the subsequent prefixes.

#### Example
Given the following pseudocode:

```csharp
void Original();

bool Prefix1()
{
    Console.WriteLine("Patch1");
    return false; // Skip running original
}

bool Prefix1()
{
    Console.WriteLine("Patch2");
    return true;
}
```

Applying this on **Harmony** and running `Original` prints
```
Patch1
```

However, on **HarmonyX**, the following is printed:
```
Patch1
Patch2
```

#### Rationale

Consider a profiling library that applies Harmony patches to time execution time of a method. In that case, the library would install a prefix to capture the time when method execution started and prefix to capture the time when method code is done. Now, if another prefix were to be patched in that wanted to skip the original method, it would not only skip the original method, but it would also break the profiling library because it never got the start time nor any indication that original method was skipped.

We have observed the same kind of issue while developing various BepInEx plugins and tools. Many developers assume that prefix and postfix behaviours are symmetric: if a postfix is run, many assume the prefix has been run as well. The issue gets complicated when developers don't even have a simple way to check if their prefix was skipped. Even with transpilers a proper workaround is not possible, as transpilers are applied on the original method only.

#### Workaround

HarmonyX provides a new `__runOriginal` parameter you can specify in prefixes/postfixes that allow you to check if the original method should be run (or was run).

For example:

```csharp
void Original();

bool Prefix1()
{
    Console.WriteLine("Patch1");
    return false;
}

void Prefix2(bool __runOriginal)
{
    if (!__runOriginal)
    {
        Console.WriteLine("Some prefix wants to skip original, skipping this prefix!");
        return;
    }
    Console.WriteLine("Patch2");
}
```