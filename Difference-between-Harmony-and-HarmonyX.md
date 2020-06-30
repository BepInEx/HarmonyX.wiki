While HarmonyX attempts to be mostly binary compatible with Harmony 2, there are some differences between how the two operate.  
This document attempts to list all possible differences that are relevant to a developer coming from Harmony and wishing to use HarmonyX. 
Along with that, the document provides rationale for each of the changes.

**Note that these are not bugs! All items listed here are intentional changes from original Harmony API!**  
If some difference is not listed here, it can be a bug, in which case please report it.

## All prefix patchers are always run even if original method is skipped
### Description

When applying multiple prefix patches on the same method, cancelling running a prefix will not cancel running the subsequent prefixes.

### Example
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

### Rationale

Consider a profiling library that applies Harmony patches to time execution time of a method. In that case, the library would install a prefix to capture the time when method execution started and prefix to capture the time when method code is done. Now, if another prefix were to be patched in that wanted to skip the original method, it would not only skip the original method, but it would also break the profiling library because it never got the start time nor any indication that original method was skipped.

We have observed the same kind of issue while developing various BepInEx plugins and tools. Many developers assume that prefix and postfix behaviours are symmetric: if a postfix is run, many assume the prefix has been run as well. The issue gets complicated when developers don't even have a simple way to check if their prefix was skipped. Even with transpilers a proper workaround is not possible, as transpilers are applied on the original method only.

### Workaround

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

## Patching `extern` methods as managed

### Description

Methods marked with `extern` can have prefixes, postfixes, transpilers and finalizers applied to them.

### Example

```csharp
[DllImport("my_native_library.dll")]
static extern void Original();

[HarmonyPatch(typeof(Foo), "Original"), HarmonyPrefix]
void Prefix()
{
    Console.WriteLine("Patch!");
}
```

On **Harmony**, applying the patch fails with `method has no body` exception.  
On **HarmonyX**, applying the patch works and calling `Original` will print `Patch!`.

### Rationale

With the help of MonoMod.RuntimeDetours it's possible to easily patch native methods as well. While Harmony does support patching native methods, it does only so via an empty transpiler while exposing a way to easily call the original method. Considering this lacking support and importance of patching native methods -- especially Mono internal calls when working with BepInEx -- we decided to properly implement full support for native method patching.

The only noticeable breaking change is that transpiler won't provide an empty instruction list. Instead, the HarmonyX provides a special wrapper method that the transpiler can run on.
