# Patching with Harmony


Once you have a Harmony instance, you can start patching! Harmony provides three ways to patch: *attribute-based targeting a type*, *attribute-based targeting an assembly* and *manual*.

You can apply patches multiple times with different methods.


## Attribute-based for assemblies

This is the original Harmony way to patch methods.
For that, simply call `Harmony.PatchAll` and pass an assembly that contains [classes annotated with `HarmonyPatch`](TODO):  

```csharp
harmony.PatchAll(Assembly.GetExecutingAssembly());
```

This will search the give assembly for all classes that are annotated with Harmony annotations. All patches are registered automatically and you're done.

## Attribute-based for types

This is a new HarmonyX addition which allows you to instead selectively apply all patches defined in a single type. Call `Harmony.PatchAll` and pass a type that contains [methods annotated with `HarmonyPatch`](TODO):

```csharp
harmony.PatchAll(typeof(Patches));
```

This will search a type for all methods annotated with `HarmonyPatch` and other Harmony annotations and will apply patches to the targeted methods accordingly. 

This method is recommended for small patches or in cases where you need to selectively apply a large number of patches.

## Manual patching

For more control, you can use `Harmony.Patch` to apply patches manually:

```csharp
var harmony = new Harmony("com.company.project.product")

var original = typeof(TheClass).GetMethod("TheMethod");
var prefix = typeof(MyPatchClass1).GetMethod("SomeMethod");
var postfix = typeof(MyPatchClass2).GetMethod("SomeMethod");

harmony.Patch(original, 
              prefix:  new HarmonyMethod(prefix), 
              postfix: new HarmonyMethod(postfix));
```

## Helper methods

Most of the cases you'll want to simply create an instance, call `PatchAll` and be done with patching. For that, HarmonyX provides helper methods to both create an instance and apply a patch:

```csharp
Harmony.CreateAndPatchAll(Assembly.GetExecutingAssembly());
// or
Harmony.CreateAndPatchAll(typeof(Patch));
```

Note that you don't have to specify an ID -- HarmonyX generates a unique one for you. **Note** that having HarmonyX generate an ID means that other patches can't easily unpatch or reorder your patches.

Helper methods all return the created harmony instance so you can further apply additional patches.